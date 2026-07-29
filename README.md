# Vibe Editor (Vibe Coding Platform)

> **An Exhaustive, Production-Grade, In-Browser AI Cloud IDE & WebContainer Execution Engine**
> 
> Vibe Editor is a state-of-the-art web application development workspace that combines real-time in-browser Node.js runtime execution (**WebContainers**), full Monaco Code Editor integration with **Ghost-Text AI Code Completion**, an **Interactive AI Assistant (CodeLlama)**, and full project lifecycle management across multiple web frameworks.

---

## Table of Contents

1. [Executive Summary](#-executive-summary)
2. [Key Capabilities & Achievements](#-key-capabilities--achievements)
3. [System Architecture](#-system-architecture)
4. [Flow of Work & Operational Lifecycles](#-flow-of-work--operational-lifecycles)
   - [1. User Authentication & Session Lifecycle](#1-user-authentication--session-lifecycle)
   - [2. Project Creation & Template JSON Serialization](#2-project-creation--template-json-serialization)
   - [3. WebContainer Mounting & Hot Server Startup](#3-webcontainer-mounting--hot-server-startup)
   - [4. Inline Ghost-Text AI Code Completion Engine](#4-inline-ghost-text-ai-code-completion-engine)
   - [5. AI Chat Assistant & Code Review Pipeline](#5-ai-chat-assistant--code-review-pipeline)
5. [Directory & Project File Hierarchy](#-directory--project-file-hierarchy)
6. [Core Modules Deep Dive](#-core-modules-deep-dive)
   - [`modules/webcontainers`](#moduleswebcontainers)
   - [`modules/playground`](#modulesplayground)
   - [`modules/ai-chat`](#modulesai-chat)
   - [`modules/dashboard`](#modulesdashboard)
   - [`modules/auth`](#modulesauth)
7. [Database Schema Reference (Prisma & MongoDB)](#-database-schema-reference-prisma--mongodb)
8. [Starter Templates Catalog (`vibecode-starters/`)](#-starter-templates-catalog-vibecode-starters)
9. [API Reference](#-api-reference)
10. [Local Development & Environment Setup](#-local-development--environment-setup)
11. [Technology Stack Summary](#-technology-stack-summary)

---

## Executive Summary

**Vibe Editor** is designed for modern developers who need an instantaneous, zero-latency development workspace directly inside the browser. By leveraging **StackBlitz WebContainer API**, the platform boots full-fledged Node.js operating environments inside browser tabs without needing remote virtual machines or container hosting servers.

Integrated directly into the editor is an intelligence suite powered by local or cloud-hosted **CodeLlama** models (via Ollama). As developers type, contextual AI completions appear in real-time as ghost inline text (accept with `Tab`, reject with `Esc`), while an AI sidebar assistant answers questions, generates code snippets, audits code quality, and fixes runtime errors with full Markdown and KaTeX mathematical rendering support.

---

## Key Capabilities & Achievements

- **Zero-Server In-Browser Node.js Execution**: Uses `@webcontainer/api` to run web servers, install npm packages, and execute shell scripts straight inside the client's WebAssembly sandbox.
- **Monaco Editor with Ghost Text Suggestions**: Customized Microsoft Monaco Editor featuring dynamic syntax highlighting, custom dark/light themes, inline code suggestions, and keyboard shortcut listeners.
- **Context-Aware Inline AI Completion**: Analyzes 10 lines of preceding and succeeding code, automatically detects programming languages and framework structures, and queries CodeLlama for smart completions.
- **Embedded xterm.js Terminal**: Complete terminal emulator featuring WebSockets/streams execution, process management, ANSI color themes, text search, clipboard copying, and raw session log downloading.
- **Automated Directory JSON Serialization**: `path-to-json` engine recursively scans boilerplate projects on disk, cleans node_modules/git overhead, and serializes whole multi-file trees into MongoDB JSON structures for instant workspace cloning.
- **Framework Agnostic Starters**: Supports instant bootstrapping for **React (TypeScript)**, **Next.js**, **Express**, **Vue**, **Hono**, and **Angular**.
- **Enterprise Authentication & Session Management**: Built on **NextAuth v5 (Auth.js)** with JWT session strategy, MongoDB Prisma Adapter, role-based user management (`ADMIN`, `USER`, `PREMIUM_USER`), and protected route middleware.
- **Interactive Workspace Dashboard**: Allows searching, starring/bookmarking projects, editing project metadata, duplicating playgrounds, and tracking user-created sandboxes.

---

## System Architecture

```
+----------------------------------------------------------------------------------------------------+
|                                         CLIENT BROWSER                                             |
|                                                                                                    |
|  +---------------------------+  +--------------------------------+  +---------------------------+  |
|  |     PlaygroundExplorer    |  |        PlaygroundEditor        |  |    WebContainerPreview    |  |
|  | (File Tree, Add/Del File) |  |   (Monaco Editor + AI Ghost)   |  |   (IFrame + xterm Terminal) |  |
|  +---------------------------+  +--------------------------------+  +---------------------------+  |
|                                                |                                                   |
|                                                v                                                   |
|                                  +---------------------------+                                     |
|                                  |     AIChatSidePanel       |                                     |
|                                  |   (Markdown + KaTeX AI)   |                                     |
|                                  +---------------------------+                                     |
+----------------------------------------------------------------------------------------------------+
                                                 |
                                         HTTP / REST / Streams
                                                 |
                                                 v
+----------------------------------------------------------------------------------------------------+
|                                      NEXT.JS SERVER LAYER                                          |
|                                                                                                    |
|  +--------------------------+    +----------------------------+    +----------------------------+  |
|  |     Middleware & Auth    |    |      Template Generator    |    |  AI Route Handler Proxy    |  |
|  | (NextAuth v5 + JWT Sec)  |    |  (/api/template/[id]/route)|    |  (/api/code-completion)    |  |
|  +--------------------------+    +----------------------------+    +----------------------------+  |
+----------------------------------------------------------------------------------------------------+
                                |                                                 |
                                v                                                 v
                  +---------------------------+                     +---------------------------+
                  |     MongoDB Database      |                     |      Ollama AI Engine      |
                  | (Users, Playgrounds,      |                     |   (http://localhost:11434) |
                  |  TemplateFiles, Chats)    |                     |   (CodeLlama model)       |
                  +---------------------------+                     +---------------------------+
```

---

## Flow of Work & Operational Lifecycles

### 1. User Authentication & Session Lifecycle
1. The user navigates to `/auth/sign-in`. NextAuth v5 evaluates session tokens via `middleware.ts`.
2. Upon OAuth login (Google/GitHub), the `signIn` callback in `auth.ts` inspects MongoDB via Prisma:
   - If the user does not exist, a new `User` document and associated `Account` document are created.
   - If the user exists, accounts are automatically linked.
3. The JWT callback populates `sub`, `email`, `name`, and `role` (`USER`, `ADMIN`, `PREMIUM_USER`) into the encrypted JSON Web Token.
4. Route middleware redirects authenticated users to `/dashboard`.

### 2. Project Creation & Template JSON Serialization
1. The user selects a starter template (e.g., React, Express, Hono) in `template-selecting-modal.tsx`.
2. Server Action `createPlayground()` inserts a new `Playground` record in MongoDB.
3. When the user opens `/playground/[id]`, the server queries `/api/template/[id]`.
4. `/api/template/[id]` resolves the template path defined in `lib/template.ts` (e.g., `/vibecode-starters/react-ts`).
5. `path-to-json.ts` scans the folder recursively:
   - Filters out `.git`, `node_modules`, `lockfiles`, `.env` secrets.
   - Truncates binary files over 1MB.
   - Serializes files into a structured `TemplateFolder` tree object.
6. The serialized tree is stored in MongoDB under `TemplateFile` and loaded into frontend state.

### 3. WebContainer Mounting & Hot Server Startup
1. The `useWebContainer` hook initializes `@webcontainer/api` in client memory (`WebContainer.boot()`).
2. `WebContainerPreview` transforms the `TemplateFolder` JSON into WebContainer tree format via `transformer.ts`.
3. Execution progress updates sequentially:
   - **Step 1**: Transforming template data.
   - **Step 2**: `instance.mount(files)` mounts virtual files into WebAssembly FS.
   - **Step 3**: `instance.spawn("npm", ["install"])` streams npm logs into `xterm.js`.
   - **Step 4**: `instance.spawn("npm", ["run", "start"])` launches dev server.
4. Once WebContainer fires `server-ready` event with a virtual URL (e.g. `https://...webcontainer.io`), the preview iframe renders live.
5. Edits in Monaco Editor trigger `writeFileSync(path, content)`, instantly updating the virtual WebContainer file system and live-reloading the preview.

### 4. Inline Ghost-Text AI Code Completion Engine
1. In `playground-editor.tsx`, cursor movements or keystrokes invoke `useAISuggestion.tsx`.
2. The current editor value, line number, column number, and file name are sent to `/api/code-completion`.
3. `route.ts` analyzes code context:
   - Extracts 10 lines of `beforeContext` and `afterContext`.
   - Detects language (`TypeScript`, `JavaScript`, `Python`, `Go`, `Rust`).
   - Detects framework (`React`, `Vue`, `Angular`, `Next.js`).
   - Checks structural scopes (`isInFunction`, `isInClass`, `isAfterComment`, `incompletePatterns`).
4. Constructs a system prompt and dispatches to Ollama (`http://localhost:11434/api/generate`) with `model: "codellama:latest"`.
5. The generated completion string is returned to Monaco Editor's `provideInlineCompletions` API and rendered as faint ghost text. Pressing `Tab` accepts the completion.

### 5. AI Chat Assistant & Code Review Pipeline
1. Opening `AIChatSidePanel` provides an interactive chat interface.
2. Messages sent by the user are validated and posted to `/api/chat`.
3. The API formats conversation history and dispatches a structured system prompt to Ollama.
4. Responses are returned to the client and formatted using `react-markdown`, `remark-gfm`, `remark-math`, and `rehype-katex` for code syntax highlighting and math rendering.

---

## Directory & Project File Hierarchy

```
vibe-editor/
├── app/                        # Next.js 15 App Router pages & API routes
│   ├── (auth)/                 # Authentication routes (/auth/sign-in)
│   ├── (root)/                 # Public landing page
│   ├── api/                    # Serverless API Endpoints
│   │   ├── auth/[...nextauth]/ # Auth.js API handler
│   │   ├── chat/               # Ollama Chat API endpoint
│   │   ├── code-completion/    # Ollama Code Completion engine endpoint
│   │   └── template/[id]/      # Template serialization API endpoint
│   ├── dashboard/              # User workspace dashboard
│   ├── playground/[id]/        # Main Cloud IDE & WebContainer workspace
│   ├── globals.css             # TailwindCSS v4 global styling
│   └── layout.tsx              # Root HTML & Providers layout
├── components/                 # Shared UI components (Radix UI, Shadcn)
│   └── ui/                     # Dialogs, Buttons, Tabs, Tooltips, Resizable Panels
├── hooks/                      # Global React hooks
├── lib/                        # Infrastructure & utility scripts
│   ├── db.ts                   # Prisma client singleton instance
│   ├── template.ts             # Starter template mapping dictionary
│   └── utils.ts                # Tailwind class merger (clsx + tailwind-merge)
├── modules/                    # Feature-based modular architecture
│   ├── ai-chat/                # AI Chat Sidebar component & message indicators
│   ├── auth/                   # Auth forms, user actions, session hooks
│   ├── dashboard/              # Project tables, star toggles, starter selector
│   ├── home/                   # Landing page components
│   ├── playground/             # Monaco editor, file tree explorer, AI hooks
│   └── webcontainers/          # WebContainer boot hook, xterm terminal, preview
├── prisma/                     # Database ORM definition
│   └── schema.prisma           # Prisma MongoDB schema definition
├── public/                     # Static assets, logos, icons
├── vibecode-starters/          # Pre-built template repositories (React, Next, Vue, etc.)
├── auth.ts                     # Auth.js NextAuth configuration & callbacks
├── auth.config.ts              # Authentication providers config (Google/GitHub)
├── middleware.ts               # Next.js protected route middleware
├── routes.ts                   # Route definition constants (public, auth, protected)
├── package.json                # Project dependencies & package scripts
├── tsconfig.json               # TypeScript compiler config
└── next.config.ts              # Next.js framework configuration
```

---

## Core Modules Deep Dive

### `modules/webcontainers`

- **`useWebContainer.ts`**: React hook that boots WebContainer instance via `WebContainer.boot()`, provides `writeFileSync` for updating virtual filesystem files, and cleans up resources on unmount via `.teardown()`.
- **`webcontainer-preview.tsx`**: Renders loading progress state, mounts template files into WebContainer, spawns `npm install` and `npm run start`, connects to WebContainer `server-ready` event, and renders the application inside an iframe.
- **`terminal.tsx`**: Advanced xterm.js terminal integration featuring:
  - `FitAddon` for auto-resizing.
  - `SearchAddon` for search within terminal logs.
  - `WebLinksAddon` for clickable URLs inside terminal output.
  - Command input parser with command history (`Up`/`Down` arrow navigation), `Ctrl+C` process termination, log clearing (`clear`), and log file exporting.
- **`transformer.ts`**: Converts `TemplateFolder` JSON hierarchy into WebContainer's expected binary file object map format (`FileSystemTree`).

---

### `modules/playground`

- **`playground-editor.tsx`**: Monaco Editor component wrapping `@monaco-editor/react`. Configures theme options, language detection, cursor event listeners, tab command bindings, and registers custom inline ghost-text completion providers.
- **`playground-explorer.tsx`**: Interactive tree file browser. Supports creating files/folders, deleting items, renaming items, expanding/collapsing directories, and tracking the active open file tab.
- **`useAISuggestion.tsx`**: State manager for inline suggestions. Calls `/api/code-completion`, handles acceptance of suggestions via Monaco range edits, and manages rejection or cancellation.
- **`useFileExplorer.tsx`**: Manages open file tabs, modified state, file creation, deletion, and active tab switching.
- **`usePlayground.tsx`**: Fetches playground metadata and file structure from Prisma DB, syncs changes to local storage/database, and manages auto-saving.
- **`path-to-json.ts`**: Recursive file scanner utility. Reads template directories on disk, ignores node_modules and binary files over 1MB, and formats them into a clean JSON structure.

---

### `modules/ai-chat`

- **`ai-chat-sidebarpanel.tsx`**: Drawer panel providing real-time conversation with CodeLlama. Features message filter categories (`Chat`, `Code Review`, `Suggestion`, `Error Fix`, `Optimization`), message history preservation, copyable code blocks, and formula rendering via KaTeX.

---

### `modules/dashboard`

- **`project-table.tsx`**: Data table displaying all user playgrounds with sorting, filtering, template badges, creation timestamps, and action dropdowns (Edit, Duplicate, Delete, Open).
- **`template-selecting-modal.tsx`**: Interactive modal dialog showing framework starter cards with logos, descriptions, and tag filters for quick project creation.
- **`marked-toggle.tsx`**: Star bookmarking component connected to `toggleStarMarked` server action.

---

### `modules/auth`

- **`actions/index.ts`**: Server actions for resolving current user session (`currentUser()`), fetching database user profile (`getUserById()`), and fetching linked accounts (`getAccountByUserId()`).

---

## Database Schema Reference (Prisma & MongoDB)

Defined in [`prisma/schema.prisma`](file:///c:/Users/HP/OneDrive/Desktop/webdev/vibe-editor/prisma/schema.prisma):

```prisma
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}

enum UserRole {
  ADMIN
  USER
  PREMIUM_USER
}

enum Templates {
  REACT
  NEXTJS
  EXPRESS
  VUE
  HONO
  ANGULAR
}

model User {
  id              String        @id @default(cuid()) @map("_id")
  name            String?
  email           String        @unique
  image           String?
  accounts        Account[]
  role            UserRole      @default(USER)
  myPlayground    Playground[]
  staredPlayground StarMark[]
  chatMessages    ChatMessage[]
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
}

model Account {
  id                String  @id @default(cuid()) @map("_id")
  userId            String  @map("user_id")
  type              String
  provider          String
  providerAccountId String
  refreshToken      String? @map("refresh_token")
  accessToken       String? @map("access_token")
  expiresAt         Int?    @map("expires_at")
  tokenType         String? @map("token_type")
  scope             String?
  idToken           String? @map("id_token")
  sessionState      String? @map("session_state")
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@index([userId])
}

model Playground {
  id            String         @id @default(cuid()) @map("_id")
  title         String
  description   String?
  template      Templates      @default(REACT)
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
  Starmark      StarMark[]
  userId        String
  user          User           @relation(fields: [userId], references: [id], onDelete: Cascade)
  templateFiles TemplateFile[]
}

model StarMark {
  id           String     @id @default(cuid()) @map("_id")
  userId       String
  playgroundId String
  isMarked     Boolean
  createdAt    DateTime   @default(now())
  user         User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  playground   Playground @relation(fields: [playgroundId], references: [id], onDelete: Cascade)

  @@unique([userId, playgroundId])
}

model TemplateFile {
  id           String     @id @default(cuid()) @map("_id")
  content      Json
  createdAt    DateTime   @default(now())
  updatedAt    DateTime   @updatedAt
  playgroundId String     @unique
  playground   Playground @relation(fields: [playgroundId], references: [id], onDelete: Cascade)
}

model ChatMessage {
  id        String   @id @default(cuid()) @map("_id")
  userId    String
  role      String   // "user" or "assistant"
  content   String
  createdAt DateTime @default(now())
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}
```

---

## Starter Templates Catalog (`vibecode-starters/`)

| Template ID | Directory | Target Framework | Key Features |
| :--- | :--- | :--- | :--- |
| **`REACT`** | `react-ts` | React 19 + TypeScript + Vite | TailwindCSS, fast HMR, TypeScript types |
| **`NEXTJS`** | `nextjs-shadcn` | Next.js App Router | React Server Components, Shadcn UI components |
| **`EXPRESS`** | `express-simple` | Express.js / Node.js | REST APIs, routing, middleware setup |
| **`VUE`** | `vue` | Vue 3 + Vite | Single File Components (`.vue`), Reactive Pinia/State |
| **`HONO`** | `hono-nodejs-starter` | Hono Web Framework | Ultra-fast edge routing, lightweight Node server |
| **`ANGULAR`** | `angular` | Angular CLI | TypeScript services, RxJS reactive patterns |

---

## API Reference

### 1. Template Resolver API
- **Endpoint**: `GET /api/template/[id]`
- **Description**: Resolves playground template, scans filesystem starter directory, serializes directory tree into JSON format, and updates playground files.
- **Response**:
  ```json
  {
    "success": true,
    "templateJson": {
      "folderName": "react-ts",
      "items": [...]
    }
  }
  ```

### 2. Code Completion Engine API
- **Endpoint**: `POST /api/code-completion`
- **Payload**:
  ```json
  {
    "fileContent": "function sum(a, b) {\n  return ",
    "cursorLine": 1,
    "cursorColumn": 9,
    "suggestionType": "inline",
    "fileName": "index.ts"
  }
  ```
- **Response**:
  ```json
  {
    "suggestion": "a + b;\n}",
    "context": {
      "language": "TypeScript",
      "framework": "None"
    }
  }
  ```

### 3. AI Assistant Chat API
- **Endpoint**: `POST /api/chat`
- **Payload**:
  ```json
  {
    "message": "How do I fix a hydration mismatch in Next.js?",
    "history": [
      { "role": "user", "content": "Hello!" },
      { "role": "assistant", "content": "Hi! How can I help you write code today?" }
    ]
  }
  ```
- **Response**:
  ```json
  {
    "response": "Hydration mismatches occur when...",
    "timestamp": "2026-07-29T21:30:00.000Z"
  }
  ```

---

## 🛠️ Local Development & Environment Setup

### Prerequisites
1. **Node.js**: `v18.0.0` or higher (`v20+` recommended).
2. **MongoDB**: A running MongoDB instance or MongoDB Atlas Connection String.
3. **Ollama AI (For Local AI Completion & Chat)**:
   - Install Ollama from [ollama.ai](https://ollama.ai).
   - Run command: `ollama pull codellama`
   - Ensure Ollama server is running on `http://localhost:11434`.

### Environment Configuration (`.env`)
Create a `.env` file in the root directory:

```env
# Database Connection String
DATABASE_URL="mongodb+srv://<username>:<password>@cluster.mongodb.net/vibe-editor?retryWrites=true&w=majority"

# NextAuth v5 Secret & URL
AUTH_SECRET="your-super-secret-nextauth-key"
NEXTAUTH_URL="http://localhost:3000"

# Optional OAuth Client Keys
GITHUB_CLIENT_ID="your-github-client-id"
GITHUB_CLIENT_SECRET="your-github-client-secret"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# Ollama Model Config
OLLAMA_BASE_URL="http://localhost:11434"
```

### Installation Steps

```bash
# 1. Clone the repository
git clone https://github.com/Shriyans406/Vibe_Coding.git
cd vibe-editor

# 2. Install dependencies
npm install

# 3. Synchronize Prisma Database Schema
npx prisma db push
npx prisma generate

# 4. Launch the local development server (with Turbopack)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to start vibe coding!

---

## Technology Stack Summary

| Layer | Technologies Used |
| :--- | :--- |
| **Framework & Router** | Next.js 15 (App Router, Turbopack), React 19, TypeScript 5 |
| **Code Editor Engine** | `@monaco-editor/react`, `monaco-editor` v0.52 |
| **In-Browser Runtime** | `@webcontainer/api` v1.6.1 |
| **Terminal Emulator** | `@xterm/xterm`, `xterm-addon-fit`, `xterm-addon-search`, `xterm-addon-web-links` |
| **Styling & Components** | TailwindCSS v4, Radix UI Primitives, Lucide Icons, Sonner Toasts |
| **Authentication** | NextAuth v5 (Auth.js beta), `@auth/prisma-adapter` |
| **Database & ORM** | MongoDB, Prisma ORM v6.14 |
| **AI Completion & Chat** | Ollama local API, CodeLlama model, `react-markdown`, `rehype-katex` |
| **State Management** | Zustand v5, React Hooks |

---


