# OpenCode Architecture Analysis: Tools, Streaming, and Context Management

This document provides a deep architectural breakdown of how OpenCode implements robust tool/function calling, LLM stream parsing, and context management. It includes conceptual patterns that can be applied to any stack, accompanied by precise code snippets from the OpenCode (TypeScript + Effect.js + Vercel AI SDK) codebase.

## 1. Tool Definition and Execution Architecture

### Concept
OpenCode defines tools strictly, combining input validation (via Zod), context injection, and effectful execution. Rather than executing tools directly in the LLM response handler, they use a centralized Tool Registry. This allows tools to be wrapped in middleware that handles:
- **Tracing / Logging**: Automatically tagging executions with Session IDs and Tool Call IDs.
- **Error Handling**: Gracefully catching validation or execution errors and formatting them nicely for the LLM to auto-correct.
- **Output Truncation**: Enforcing strict length limits on tool outputs before returning them to the context window to prevent the LLM from being overwhelmed by massive logs or file reads.

### Implementation Snippet (`src/tool/tool.ts`)

Tools are defined as objects containing an ID, a description, Zod parameters, and an execute function returning an `Effect`.

```typescript
export interface Def<Parameters extends z.ZodType = z.ZodType, M extends Metadata = Metadata> {
  id: string
  description: string
  parameters: Parameters
  execute(args: z.infer<Parameters>, ctx: Context): Effect.Effect<ExecuteResult<M>>
  formatValidationError?(error: z.ZodError): string
}

// Wrapping tool execution to inject error handling and output truncation
function wrap<Parameters extends z.ZodType, Result extends Metadata>(
  id: string,
  init: Init<Parameters, Result>,
  truncate: Truncate.Interface,
  agents: Agent.Interface,
) {
  return () =>
    Effect.gen(function* () {
      const toolInfo = typeof init === "function" ? { ...(yield* init()) } : { ...init }
      const execute = toolInfo.execute

      toolInfo.execute = (args, ctx) => {
        return Effect.gen(function* () {
          // 1. Validate Input
          yield* Effect.try({
            try: () => toolInfo.parameters.parse(args),
            catch: (error) => {
              return new Error(
                `The ${id} tool was called with invalid arguments: ${error}.\nPlease rewrite the input so it satisfies the expected schema.`,
                { cause: error },
              )
            },
          })

          // 2. Execute Tool
          const result = yield* execute(args, ctx)

          if (result.metadata.truncated !== undefined) {
            return result
          }

          // 3. Truncate Output to protect context window
          const agent = yield* agents.get(ctx.agent)
          const truncated = yield* truncate.output(result.output, {}, agent)

          return {
            ...result,
            output: truncated.content,
            metadata: {
              ...result.metadata,
              truncated: truncated.truncated,
            },
          }
        }).pipe(Effect.orDie, Effect.withSpan("Tool.execute", /* telemetry attrs */))
      }
      return toolInfo
    })
}
```

## 2. Robust Streaming and LLM Response Parsing

### Concept
OpenCode processes LLM streams as reactive event pipelines rather than simple string concatenations. It relies heavily on the `Vercel AI SDK` (`streamText`) to parse the raw HTTP stream into discrete events (`text-delta`, `tool-call`, `tool-result`, `finish`).

To manage this statefully, they utilize a `SessionProcessor`. As chunks arrive, the processor incrementally updates a local database/state map so the UI can instantly reflect:
- **Reasoning**: Thinking steps parsed out before the actual response.
- **Text Deltas**: Standard text output.
- **Tool States**: `pending` (tool requested) -> `running` (arguments streaming/parsed) -> `completed` (tool executed and result returned) or `error`.

Crucially, the tool executions happen asynchronously in the background while the stream remains open, allowing multiple tools to run in parallel.

### Implementation Snippet (`src/session/processor.ts`)

```typescript
const handleEvent = Effect.fnUntraced(function* (value: StreamEvent) {
  switch (value.type) {
    case "text-delta":
      // Append text delta incrementally
      if (!ctx.currentText) return
      ctx.currentText.text += value.text
      yield* session.updatePartDelta({
        sessionID: ctx.currentText.sessionID,
        partID: ctx.currentText.id,
        field: "text",
        delta: value.text,
      })
      return

    case "tool-call": {
      // Stream parsed a complete tool call from the LLM
      yield* updateToolCall(value.toolCallId, (match) => ({
        ...match,
        tool: value.toolName,
        state: {
          ...match.state,
          status: "running",
          input: value.input,
          time: { start: Date.now() },
        },
      }))

      // Doom Loop Prevention: Check if the LLM is repeatedly calling the same tool with the same arguments
      const parts = MessageV2.parts(ctx.assistantMessage.id)
      const recentParts = parts.slice(-DOOM_LOOP_THRESHOLD)
      // ... check if all recent parts match this tool call ...
      return
    }

    case "tool-result": {
      // Vercel AI SDK executed the tool, result is ready
      yield* completeToolCall(value.toolCallId, value.output)
      return
    }
  }
})

// The processor subscribes to the LLM stream
const process = Effect.fn("SessionProcessor.process")(function* (streamInput: LLM.StreamInput) {
  const stream = llm.stream(streamInput) // wraps Vercel AI SDK streamText

  yield* stream.pipe(
    Stream.tap((event) => handleEvent(event)),
    Stream.takeUntil(() => ctx.needsCompaction), // Halt immediately if context overflows
    Stream.runDrain,
  )
})
```

## 3. Context Management System

### Concept
Long-running agents quickly exceed token limits. OpenCode approaches Context Management via a two-pronged strategy:
1. **Aggressive Pruning**: Dropping old, irrelevant tool logs from the history context while keeping the system prompt and instructions intact.
2. **Session Compaction**: When the context limit is hit, the process is halted, and a specialized `compaction` agent creates a dense summary of "What we did, what we learned, and what we have left to do." A new session thread is initialized with this summary as the starting context.

### Implementation Snippet (`src/session/compaction.ts`)

#### Pruning
OpenCode loops backward through the message parts. Once it ensures the most recent `PRUNE_PROTECT` tokens are kept intact, it removes the heavy `output` from older completed tool calls.

```typescript
const prune = Effect.fn("SessionCompaction.prune")(function* (input: { sessionID: SessionID }) {
  // ... fetch messages
  let total = 0

  loop: for (let msgIndex = msgs.length - 1; msgIndex >= 0; msgIndex--) {
    const msg = msgs[msgIndex]

    for (let partIndex = msg.parts.length - 1; partIndex >= 0; partIndex--) {
      const part = msg.parts[partIndex]

      if (part.type === "tool" && part.state.status === "completed") {
        if (part.state.time.compacted) break loop

        const estimate = Token.estimate(part.state.output)
        total += estimate

        // If we've passed the safe threshold, mark older tools to be pruned
        if (total > PRUNE_PROTECT) {
           part.state.time.compacted = Date.now()
           yield* session.updatePart(part) // This strips the massive output from DB
        }
      }
    }
  }
})
```

#### Compaction
If pruning isn't enough (or a massive file causes an overflow), a Compaction Agent summarizes the entire thread.

```typescript
const processCompaction = Effect.fn("SessionCompaction.process")(function* (input) {
  // 1. Gather all existing messages
  const modelMessages = yield* MessageV2.toModelMessagesEffect(msgs, model, { stripMedia: true })

  // 2. Instruct a separate compaction agent to summarize the whole thread
  const defaultPrompt = `Provide a detailed prompt for continuing our conversation above.
Focus on information that would be helpful for continuing the conversation, including what we did, what we're doing, which files we're working on, and what we're going to do next.
Do not call any tools. Respond only with the summary text...`

  const result = yield* processor.process({
    agent: compactionAgent,
    messages: [
      ...modelMessages,
      { role: "user", content: [{ type: "text", text: defaultPrompt }] },
    ],
  })

  // 3. Auto-continue the session
  if (result === "continue" && input.auto) {
    const continueMsg = yield* session.updateMessage({
       // Start a fresh message with the generated summary context
       role: "user",
       sessionID: input.sessionID,
    })

    yield* session.updatePart({
      messageID: continueMsg.id,
      type: "text",
      text: "Continue if you have next steps, or stop and ask for clarification if you are unsure how to proceed."
    })
  }
})
```

## Summary Checklist for Building a Similar System
- **Abstract Tool Definitions**: Don't define tools directly in the LLM call. Define them centrally so you can apply middleware (truncation, validation).
- **Reactive Streaming**: Use a tool like Vercel AI SDK to emit strongly-typed stream events (`text`, `tool-call`, `tool-result`). Do not rely on regex parsing manual JSON streams.
- **Stateful Event Processor**: Keep the stream processing decoupled from UI rendering. As events fire, update a database or persistent state machine object.
- **Doom-Loop Protection**: Always track the last N tool calls. If the LLM repeats the exact same tool and arguments, halt execution.
- **Two-Tier Context Limits**: Use lightweight pruning for old tool logs, and heavy-duty LLM summarization (Compaction) when limits are truly exhausted.