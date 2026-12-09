# Real-Time Voice Transcription & Agent Assist (Monorepo)

End-to-end microservices reference implementation exploring low-latency WebSocket audio streaming, cryptographic request signing, event-driven Pub/Sub pipelines, distributed Redis state management, and analytical warehouse exports.

## Architecture Overview

\\\mermaid
flowchart LR
    Client[Telephony WebSocket Client] -->|WS /connect + HMAC-SHA256| AH[audiohook-interceptor :8003]
    AH -->|REST POST /mappings| UI[ui-connector :8001]
    AH -->|gRPC / Async Stream| AI[Conversational AI / Mock Stream]
    AI -->|Push Webhook| PS[pubsub-interceptor :8002]
    UI <-->|Read/Write Session State| Redis[(Redis :6379)]
    PS -->|Write Transcripts & Suggestions| Redis
    BQ[insights-bq-export :8004] -->|Read Completed Sessions| Redis
\\\

## Services
- **audiohook-interceptor/** (\:8003\): WebSocket audio streaming middleware, RFC 9421 HMAC-SHA256 signature verification, async queue buffering, and streaming AI client.
- **ui-connector/** (\:8001\): FastAPI Backend-for-Frontend managing \conversation_id\ mappings and real-time session state in Redis.
- **pubsub-interceptor/** (\:8002\): Push webhook consumer handling idempotent transcript/suggestion ingestion into Redis.
- **insights-bq-export/** (\:8004\): Post-call batch/async pipeline exporting conversation analytics.
- **common/**: Shared Pydantic schemas and structured JSON correlation-ID logging.
