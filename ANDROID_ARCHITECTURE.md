# OpenCode for Android: Architectural Plan & Implementation Guide

This document outlines the complete architectural plan, implementation guide, and edge-case analysis for converting OpenCode into a standalone Android application by combining it with a modified Termux environment.

## 1. Executive Summary
The goal is to create a standalone custom Android APK that seamlessly bundles OpenCode. Upon installation and launch, the user is presented with a rich graphical user interface (GUI) without ever interacting with a raw terminal. Under the hood, the app leverages a fork of the `termux-app`, utilizing `proot` to run a full, lightweight Linux distribution that hosts the OpenCode server, which then communicates with the frontend GUI.

## 2. High-Level Architecture
The system consists of three primary layers:
1.  **Frontend (UI Layer):** A rich Android GUI (Native or WebView) that the user interacts with.
2.  **Middle Layer (Service/Bridge):** A modified Termux Android service running as a Foreground Service, ensuring continuous execution without being killed by the Android OS.
3.  **Backend (Linux/proot Layer):** A `proot` isolated Linux environment (Debian or Arch) running the OpenCode backend (Node.js/Bun, git, LSP, and other dev tools).

```text
+-------------------------------------------------------------+
|                     Android Application                     |
|                                                             |
|  +---------------------------+                              |
|  |       User Interface      |                              |
|  |  (Native UI / WebView)    | <------- API / WebSockets    |
|  +---------------------------+              |               |
|                                             |               |
|  +------------------------------------------v------------+  |
|  |                  Termux Service Fork                  |  |
|  |  - Manages Android Lifecycle (Foreground Service)     |  |
|  |  - Handles Storage Permissions                        |  |
|  |  - Bootstraps and monitors proot                      |  |
|  +-------------------------------------------------------+  |
|                               |                             |
|  +----------------------------v--------------------------+  |
|  |               Proot Linux Environment                 |  |
|  |  (Debian/Arch Linux via proot-distro)                 |  |
|  |                                                       |  |
|  |    +---------------------------------------------+    |  |
|  |    |               OpenCode Server               |    |  |
|  |    | - Bun / Node.js Runtime                     |    |  |
|  |    | - Git, LSPs, CLI Tools                      |    |  |
|  |    +---------------------------------------------+    |  |
|  +-------------------------------------------------------+  |
+-------------------------------------------------------------+
```

## 3. OS Base: Arch Linux vs. Debian (via Proot)

Termux native packages lack full glibc support and standard directory structures, causing issues with complex node/bun tools like OpenCode. A `proot` environment solves this by creating a simulated root file system.

### Option A: Debian (Recommended)
Debian is the most stable and compatible environment for server-side applications.
*   **Pros:**
    *   **Maximum Compatibility:** Uses standard `glibc`. Pre-built binaries for Node.js, Bun, and LSPs will run seamlessly on ARM64.
    *   **Stability:** Packages are thoroughly tested; an update is less likely to break the OpenCode server mid-operation.
    *   **Extensive Package Ecosystem:** `apt` has everything needed for development environments out of the box.
*   **Cons:**
    *   **Size:** Slightly larger base image footprint compared to Alpine (but comparable to Arch).
    *   **Older Packages:** Sometimes ships with older versions of standard tools, though Node/Bun can be managed independently.

### Option B: Arch Linux (ARM)
Arch Linux ARM provides a rolling-release model with bleeding-edge packages.
*   **Pros:**
    *   **Up-to-Date Tools:** Always has the latest versions of git, compilers, and LSPs natively in the package manager.
    *   **Customizability:** Extremely lean base image; you only install exactly what you need.
    *   **AUR:** Access to the Arch User Repository for easy installation of obscure development tools.
*   **Cons:**
    *   **Rolling Release Breakage:** An `pacman -Syu` in the background could potentially break the OpenCode backend if a shared library updates unpredictably.
    *   **ARM64 Support:** While Arch Linux ARM is great, it is technically an unofficial port of Arch, sometimes leading to slightly delayed package availability compared to x86_64.
    *   **Glibc Upgrades:** Rolling glibc updates in a proot environment occasionally cause obscure kernel/syscall mismatches on heavily modified Android vendor kernels.

**Recommendation:** Go with **Debian**. For a productized Android APK where reliability is paramount, the static release cycle and absolute glibc compatibility of Debian ARM64 will drastically reduce support tickets related to broken backend dependencies.

## 4. User Interface Strategy: Native vs. WebView

Since OpenCode already has a desktop UI (Tauri/React), we have two main paths for the Android frontend.

### Approach 1: WebView (Reusing Existing Desktop/Web UI)
Instead of Tauri, we use an Android WebView (or Capacitor/Ionic wrapper) to render the existing React frontend, pointing it to the local OpenCode server running in proot.

*   **Pros:**
    *   **Speed to Market:** 90% of the UI work is already done.
    *   **Feature Parity:** Any new feature added to the main OpenCode repository is immediately available on Android.
    *   **Familiarity:** Users get the exact same experience as the desktop app.
*   **Cons:**
    *   **Mobile UX:** Desktop UIs rarely translate well to 6-inch touch screens. Text editing, terminal views, and hovering are fundamentally different on mobile.
    *   **Performance:** WebViews have overhead. Running a React app + a DOM-based terminal emulator (like xterm.js) + a full proot backend might strain lower-end devices.
    *   **Virtual Keyboard Issues:** Handling complex coding keystrokes (Ctrl, Alt, Esc) and resizing the view when the Android keyboard appears is notoriously difficult in WebViews.

### Approach 2: Native Android UI (Kotlin & Jetpack Compose)
Build a completely new Android frontend from scratch using Jetpack Compose, interacting with the OpenCode server via REST/WebSockets.

*   **Pros:**
    *   **Superior Mobile UX:** Tailored for touch. Custom native keyboards can be built with coding-specific keys (Tab, Esc, {}). Gestures can be mapped to OpenCode actions.
    *   **Performance:** Native rendering is significantly faster and uses less battery than a WebView.
    *   **Integration:** Deeper integration with Android OS features (file pickers, sharing intents, notifications).
*   **Cons:**
    *   **High Development Cost:** Requires building and maintaining a completely separate frontend codebase.
    *   **Feature Lag:** New OpenCode features will need to be explicitly implemented in the Android app.
    *   **Complex Terminal Emulation:** Implementing a native terminal emulator (if needed for raw terminal output) or native code editor view (like Monaco editor natively) is a massive undertaking.

**Recommendation:**
*   **Phase 1 (MVP):** Use the **WebView** approach but inject custom CSS/JS to make it mobile-responsive. Use an Android wrapper to handle the virtual keyboard resizing.
*   **Phase 2 (Ideal):** Move to a **Native UI** for the core chat/agent interface, and open a fullscreen WebView *only* when the user explicitly needs to see the Monaco code editor.

## 5. Step-by-Step Implementation Guide

### Phase 1: The Termux Core Modification
1.  **Fork Termux-App:** Clone the main `termux-app` repository.
2.  **Remove UI:** Strip out the `TerminalView`, `TerminalActivity`, and all UI components. We want Termux to act purely as a headless service.
3.  **Create Headless Service:** Modify `TermuxService` to start automatically on app launch. Make it a **Foreground Service** with a persistent notification (e.g., "OpenCode is running").
4.  **Automate Bootstrap:** Inject a custom bootstrap script into the Termux environment that automatically installs `proot-distro`.

### Phase 2: The Proot & Backend Setup
1.  **Bundle RootFS:** Download a minimal Debian ARM64 rootfs tarball. Bundle this into the Android APK assets.
2.  **Extract on First Boot:** On first app launch, the Termux service extracts the rootfs to the app's private storage (`/data/data/com.opencode.app/files/`).
3.  **The Init Script:** Write a bash script that runs inside the proot environment on boot. This script must:
    *   Install Node.js/Bun (if not pre-baked into the rootfs).
    *   Start the OpenCode server.
    *   Output a ready signal (via a log file or local socket) that the Android Java layer monitors.

### Phase 3: The Frontend Bridge
1.  **Activity Launch:** The main Android `MainActivity` launches. It shows a splash screen.
2.  **Wait for Backend:** The Activity polls the `TermuxService` until the OpenCode server is verified as running on localhost.
3.  **Load UI:**
    *   *If WebView:* A full-screen WebView points to the local server port.
    *   *If Native:* The Compose UI initializes and opens WebSockets to the backend.

## 6. Critical Edge Cases & Mitigations

### 1. Android Lifecycle & Background Execution (The "Doze" Problem)
*   **Issue:** Android aggressively kills background processes to save battery. If the user switches to Chrome to read documentation, Android might kill the proot OpenCode server, losing unsaved state.
*   **Mitigation:** The Termux backend *must* run as an Android Foreground Service. The user will see a persistent notification. Additionally, the app should request the `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` permission to prevent the OS from sleeping the CPU while a long-running agent task is executing.

### 2. The Android Process Limits (OOM Killer)
*   **Issue:** Running Android UI + Termux + Proot + Node/Bun + LSPs + AI Agent takes significant RAM. On 4GB or 6GB RAM devices, the Out-Of-Memory (OOM) killer will target the app.
*   **Mitigation:**
    *   Configure OpenCode to use strict memory limits for the Node/Bun processes.
    *   Configure `proot` to use minimal memory overhead.
    *   If using WebView, be aware that the system Chromium process consumes massive memory. Native UI is highly preferred to mitigate this.

### 3. Storage Permissions & File System Access
*   **Issue:** Android 11+ enforces Scoped Storage. A `proot` environment inside `/data/data/` cannot natively access user files in `/sdcard/Documents` without explicit, complex Android permissions (`MANAGE_EXTERNAL_STORAGE`).
*   **Mitigation:**
    *   The proot environment should primarily operate entirely within its own isolated `/home/user` directory inside the app's private storage.
    *   Provide a UI mechanic in the Android app to "Import Folder" which copies files from Android's Storage Access Framework (SAF) into the proot workspace, and "Export" them back out. Do not attempt direct symlinking to `/sdcard/` via proot, as SELinux and modern Android storage APIs will block it and cause silent crashes.

### 4. ARM64 Binary Compatibility & `proot` Overhead
*   **Issue:** `proot` translates syscalls. It is fundamentally slower than native execution. Specifically, `ptrace` (which proot uses) has high overhead for heavily multi-threaded workloads like Node.js compilation.
*   **Mitigation:** Avoid running heavy build steps (like `npm install` with native C++ compilation) directly inside the mobile proot if possible. Cloud-offloading for heavy builds, or ensuring pre-built ARM64 binaries are used for all dependencies is crucial.

### 5. Port Collisions
*   **Issue:** If the OpenCode server tries to bind to a specific port, but another Android app is using it, the backend will crash silently inside the proot.
*   **Mitigation:** The OpenCode server must be configured to bind to port `0` (random available port), write the assigned port to a file, and the Android frontend must read that file to know which URL/WebSocket to connect to.
