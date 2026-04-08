# AGENTS.md

This file provides guidance to Qoder (qoder.com) when working with code in this repository.

## Project Overview

PaiAgent is an AI Workflow Platform with a visual drag-and-drop editor. Users can build AI pipelines by connecting nodes (LLM, TTS, Input, Output, Tool) on a canvas and execute them.

- **Backend**: Spring Boot 3.4.4 (Java 17) + MyBatis-Plus + MySQL
- **Frontend**: React 19 + TypeScript + Vite + Ant Design + React Flow (@xyflow/react) + Zustand

## Directory Structure

```
PaiAgent-One/
├── backend/                  # Spring Boot application
│   ├── src/main/java/com/paiagent/
│   │   ├── controller/       # REST endpoints
│   │   ├── service/          # Business logic
│   │   │   ├── engine/       # Workflow execution engine (topological sort + node executors)
│   │   │   ├── llm/          # LLM provider services (DeepSeek, Qwen)
│   │   │   ├── tts/          # TTS service (CosyVoice)
│   │   │   └── workflow/     # Workflow CRUD service
│   │   ├── mapper/           # MyBatis-Plus mappers
│   │   ├── model/            # DTOs, entities, enums
│   │   ├── config/           # Spring configs (CORS, MyBatis, WebClient)
│   │   ├── exception/        # Global exception handler
│   │   └── util/             # TopologicalSorter
│   └── src/main/resources/
│       ├── application.yml   # App config (DB, LLM keys, TTS keys)
│       └── db/schema.sql     # Database schema
├── frontend/                 # React SPA
│   └── src/
│       ├── components/       # UI components (Canvas, NodeLibrary, ConfigPanel, DebugDrawer)
│       ├── nodes/            # React Flow custom node types
│       ├── stores/           # Zustand stores (workflow, ui, debug)
│       ├── api/              # Axios client and API functions
│       ├── types/            # TypeScript type definitions
│       └── constants/        # Node registry
```

## Architecture

### Backend

- **Workflow Engine** (`WorkflowEngine`): Parses the workflow graph JSON, performs topological sort via `TopologicalSorter`, then executes nodes sequentially in order using `NodeExecutorFactory` to dispatch to the right executor (InputNodeExecutor, LLMNodeExecutor, TTSNodeExecutor, OutputNodeExecutor).
- **Node Executor Pattern**: Each node type has a dedicated executor implementing `NodeExecutor` interface. The factory (`NodeExecutorFactory`) maps node type strings to executors.
- **LLM Services**: `LLMServiceFactory` creates provider instances (DeepSeek, Qwen). Each implements `LLMService` interface. Uses Spring WebFlux `WebClient` for non-blocking HTTP calls.
- **TTS**: CosyVoice service for text-to-speech, produces audio files stored in `./storage/audio`.
- **API Endpoints**:
  - `GET/POST/PUT/DELETE /api/workflows` - Workflow CRUD
  - `POST /api/workflows/{id}/execute` - Execute saved workflow
  - `POST /api/workflows/execute-adhoc` - Execute unsaved workflow JSON
  - `GET/POST /api/audio/*` - Audio file operations

### Frontend

- **Canvas**: Built on `@xyflow/react` (React Flow). Custom node types in `src/nodes/` (InputNode, LLMNode, ToolNode, OutputNode, BaseNode).
- **State Management**: Three Zustand stores:
  - `workflow-store.ts` - Nodes, edges, graph serialization
  - `ui-store.ts` - UI state (selected node, modals)
  - `debug-store.ts` - Execution debugging
- **Node Registry**: `constants/node-registry.ts` defines available node types with default configs. Categories: 大模型节点 (LLM) and 工具节点 (Tools).
- **API client**: Axios instance targeting `http://localhost:8080/api`

## Development Commands

### Backend (Maven)

```bash
cd backend

# Run the application
mvn spring-boot:run

# Build (produces JAR in target/)
mvn clean package

# Run tests
mvn test

# Run a single test class
mvn test -Dtest=ClassName

# Run a single test method
mvn test -Dtest=ClassName#methodName
```

### Frontend (npm)

```bash
cd frontend

# Development server with HMR
npm run dev

# Production build
npm run build

# Lint
npm run lint

# Preview production build
npm run preview
```

## Database

MySQL database `paiagent` with two tables:
- `workflow` - Workflow definitions (name, graph JSON)
- `execution_log` - Execution history with results and audio URLs

Schema is in `backend/src/main/resources/db/schema.sql`. Run this SQL to initialize the database.

## Key Configuration

- **Backend port**: 8080
- **Database**: MySQL on localhost:3306, database `paiagent`
- **API base URL**: `http://localhost:8080/api`
- **Audio storage**: `backend/storage/audio/`
