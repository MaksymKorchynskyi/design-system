# 🚀 AI Design Studio — Практичний гайд з розробки

> Від нуля до працюючого продукту: архітектура, порядок розробки, інтеграція AI моделей
>
> **Статус:** ранні нотатки проєкту. Чинні рішення описано в [концепції продукту](product_concept.md) і [технічній архітектурі](technical_architecture.md); якщо документи розходяться, пріоритет мають вони.

---

## Зміст

1. [З чого починати — порядок розробки](#1-з-чого-починати--порядок-розробки)
2. [Структура проєкту (монорепо)](#2-структура-проєкту-монорепо)
3. [Фаза 1: Фундамент — Backend API](#3-фаза-1-фундамент--backend-api)
4. [Фаза 2: Frontend Shell — Chat + Canvas](#4-фаза-2-frontend-shell--chat--canvas)
5. [Фаза 3: AI інтеграція — LLM для UI генерації](#5-фаза-3-ai-інтеграція--llm-для-ui-генерації)
6. [Фаза 4: Image Generation Pipeline](#6-фаза-4-image-generation-pipeline)
7. [Фаза 5: Logo/SVG Generation](#7-фаза-5-logosvg-generation)
8. [Фаза 6: Polish — RAG, Critic Agent, Export](#8-фаза-6-polish--rag-critic-agent-export)
9. [Як підключити кожну AI модель](#9-як-підключити-кожну-ai-модель)
10. [State Management та Data Flow](#10-state-management-та-data-flow)
11. [API контракти](#11-api-контракти)

---

## 1. З чого починати — порядок розробки

> [!IMPORTANT]
> **Золоте правило:** Будуй вертикально, не горизонтально. Кожна фаза = повний працюючий шматок (від UI до DB), а не "спочатку весь backend, потім весь frontend".

```
Фаза 1 ██████░░░░░░░░░░░░░░░░░░░░░░░░  Backend API + DB
Фаза 2 ░░░░░░██████░░░░░░░░░░░░░░░░░░  Frontend Shell (Chat + Canvas)
Фаза 3 ░░░░░░░░░░░░██████████░░░░░░░░  AI: UI Component Generation
Фаза 4 ░░░░░░░░░░░░░░░░░░░░░░████░░░░  AI: Image Generation
Фаза 5 ░░░░░░░░░░░░░░░░░░░░░░░░░░██░░  AI: Logo/SVG Generation
Фаза 6 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░██  Polish, RAG, Export
```

### Конкретний порядок дій:

| Крок | Що робимо | Результат | Час |
|:---|:---|:---|:---|
| **1.1** | Ініціалізація монорепо, Docker Compose, PostgreSQL | `docker compose up` → БД працює | 1 день |
| **1.2** | FastAPI backend: CRUD для Projects, Chats, Messages | API endpoints працюють в Swagger | 3-4 дні |
| **1.3** | React app: layout (sidebar + chat + canvas panels) | Бачимо 3 панелі в браузері | 2 дні |
| **1.4** | Chat UI: відправка повідомлень, історія, мульти-чат | Працюючий чат (поки без AI) | 3 дні |
| **1.5** | Canvas: Konva.js, drag & drop прямокутників | Можемо перетягувати елементи | 3-4 дні |
| **1.6** | **Перший AI: Ollama + Qwen2.5-Coder-7B** | Пишемо промт → отримуємо HTML | 2-3 дні |
| **1.7** | З'єднати AI з Canvas: згенерований HTML → елемент | Промт → компонент на canvas! 🎉 | 3-4 дні |
| **1.8** | SSE streaming відповідей AI | Текст з'являється поступово | 2 дні |
| **1.9** | Image generation (FLUX.1 через API) | Промт → картинка на canvas | 3-4 дні |
| **1.10** | SVG/Logo generation | Промт → вектор лого на canvas | 2-3 дні |
| **1.11** | RAG контекст, visual verification | Якісніша генерація | 3-5 днів |
| **1.12** | Export, polish, тести | Готовий MVP | 3-5 днів |

---

## 2. Структура проєкту (монорепо)

```
ai-design-studio/
├── docker-compose.yml              # Вся інфраструктура
├── .env.example                     # Змінні середовища
├── README.md
│
├── backend/                         # Python FastAPI
│   ├── Dockerfile
│   ├── pyproject.toml               # Poetry / uv
│   ├── alembic/                     # DB міграції
│   │   └── versions/
│   ├── app/
│   │   ├── main.py                  # FastAPI app entry point
│   │   ├── config.py                # Settings (pydantic-settings)
│   │   ├── database.py              # SQLAlchemy async engine
│   │   │
│   │   ├── models/                  # SQLAlchemy ORM models
│   │   │   ├── user.py
│   │   │   ├── project.py
│   │   │   ├── chat_session.py
│   │   │   ├── message.py
│   │   │   └── canvas_element.py
│   │   │
│   │   ├── schemas/                 # Pydantic schemas (API contracts)
│   │   │   ├── project.py
│   │   │   ├── chat.py
│   │   │   ├── message.py
│   │   │   ├── canvas.py
│   │   │   └── ai_output.py         # Structured AI output schemas
│   │   │
│   │   ├── api/                     # API routes
│   │   │   ├── router.py            # Main router
│   │   │   ├── projects.py          # CRUD endpoints
│   │   │   ├── chats.py
│   │   │   ├── messages.py
│   │   │   ├── canvas.py
│   │   │   └── ai_generate.py       # SSE streaming endpoint
│   │   │
│   │   ├── services/                # Business logic
│   │   │   ├── project_service.py
│   │   │   ├── chat_service.py
│   │   │   └── canvas_service.py
│   │   │
│   │   ├── ai/                      # 🧠 AI Engine (ГОЛОВНА ЧАСТИНА)
│   │   │   ├── orchestrator.py      # LangGraph: роутер запитів
│   │   │   ├── agents/
│   │   │   │   ├── ui_agent.py      # Генерація UI компонентів
│   │   │   │   ├── image_agent.py   # Генерація зображень
│   │   │   │   ├── logo_agent.py    # Генерація SVG/логотипів
│   │   │   │   └── critic_agent.py  # Перевірка якості
│   │   │   ├── prompts/
│   │   │   │   ├── system.py        # Системні промти
│   │   │   │   ├── ui_generation.py
│   │   │   │   └── routing.py
│   │   │   ├── providers/
│   │   │   │   ├── llm_provider.py  # LiteLLM / vLLM клієнт
│   │   │   │   ├── image_provider.py # FLUX.1 / SDXL клієнт
│   │   │   │   └── svg_provider.py   # StarVector / LLM SVG
│   │   │   └── schemas/
│   │   │       ├── ui_component.py  # Pydantic schema для UI output
│   │   │       ├── image_result.py
│   │   │       └── canvas_action.py # Дії на canvas
│   │   │
│   │   └── websocket/               # WebSocket handlers
│   │       ├── canvas_ws.py         # Canvas real-time sync
│   │       └── manager.py           # Connection manager
│   │
│   └── tests/
│       ├── test_api/
│       └── test_ai/
│
├── frontend/                        # React + Vite + TypeScript
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   ├── src/
│   │   ├── main.tsx                 # Entry point
│   │   ├── App.tsx                  # Layout: Sidebar + Chat + Canvas
│   │   │
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── AppLayout.tsx    # 3-panel layout
│   │   │   │   ├── Sidebar.tsx      # Project/Chat navigator
│   │   │   │   ├── ChatPanel.tsx    # Chat з AI
│   │   │   │   └── CanvasPanel.tsx  # Wrapper для canvas
│   │   │   │
│   │   │   ├── chat/
│   │   │   │   ├── ChatInput.tsx    # Input + Send button
│   │   │   │   ├── MessageList.tsx  # Список повідомлень
│   │   │   │   ├── MessageBubble.tsx
│   │   │   │   └── StreamingText.tsx # Анімація друку
│   │   │   │
│   │   │   ├── canvas/
│   │   │   │   ├── DesignCanvas.tsx     # Головний canvas (react-konva)
│   │   │   │   ├── CanvasToolbar.tsx    # Інструменти (select, pan, zoom)
│   │   │   │   ├── elements/
│   │   │   │   │   ├── UIComponentNode.tsx   # HTML preview елемент
│   │   │   │   │   ├── ImageNode.tsx         # Картинка на canvas
│   │   │   │   │   ├── SVGNode.tsx           # SVG/Logo елемент
│   │   │   │   │   └── TextNode.tsx          # Текстовий блок
│   │   │   │   ├── TransformHandle.tsx  # Resize/rotate controls
│   │   │   │   └── SnapGrid.tsx         # Grid snapping
│   │   │   │
│   │   │   └── ui/                  # shadcn/ui компоненти
│   │   │       ├── button.tsx
│   │   │       ├── input.tsx
│   │   │       ├── scroll-area.tsx
│   │   │       └── ...
│   │   │
│   │   ├── stores/                  # Zustand state management
│   │   │   ├── useProjectStore.ts   # Projects + Chats state
│   │   │   ├── useCanvasStore.ts    # Canvas elements + transforms
│   │   │   ├── useChatStore.ts      # Messages + streaming state
│   │   │   └── useAIStore.ts        # AI generation status
│   │   │
│   │   ├── hooks/
│   │   │   ├── useAIChat.ts         # SSE streaming hook
│   │   │   ├── useCanvasSync.ts     # WebSocket canvas sync
│   │   │   └── useCanvasDragDrop.ts # Drag & drop logic
│   │   │
│   │   ├── lib/
│   │   │   ├── api.ts               # Axios/fetch client
│   │   │   ├── websocket.ts         # WebSocket client
│   │   │   └── utils.ts
│   │   │
│   │   └── types/
│   │       ├── project.ts
│   │       ├── canvas.ts            # CanvasElement, Position, etc.
│   │       └── ai.ts                # AI response types
│   │
│   └── public/
│
└── infra/                           # Docker та інше
    ├── postgres/
    │   └── init.sql                 # Початкова схема + pgvector
    ├── redis/
    │   └── redis.conf
    └── nginx/
        └── nginx.conf               # Reverse proxy (production)
```

---

## 3. Фаза 1: Фундамент — Backend API

### 3.1 Docker Compose — стартова точка

Це **перше**, що ти створюєш. Одна команда = вся інфраструктура працює:

```yaml
# docker-compose.yml
services:
  # === База даних ===
  postgres:
    image: pgvector/pgvector:pg16  # PostgreSQL 16 + pgvector з коробки
    environment:
      POSTGRES_DB: design_studio
      POSTGRES_USER: studio
      POSTGRES_PASSWORD: studio_dev_2027
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./infra/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  # === Object Storage (для картинок, SVG) ===
  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"   # S3 API
      - "9001:9001"   # Web Console
    volumes:
      - minio_data:/data

  # === Backend ===
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://studio:studio_dev_2027@postgres:5432/design_studio
      REDIS_URL: redis://redis:6379
      MINIO_ENDPOINT: minio:9000
      MINIO_ACCESS_KEY: minioadmin
      MINIO_SECRET_KEY: minioadmin
      # AI Model endpoints (налаштовуються пізніше)
      LLM_BASE_URL: http://host.docker.internal:11434  # Ollama
      LLM_MODEL: qwen2.5-coder:7b
    volumes:
      - ./backend:/app
    depends_on:
      - postgres
      - redis
      - minio

  # === Frontend ===
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules
    depends_on:
      - backend

volumes:
  postgres_data:
  minio_data:
```

### 3.2 FastAPI — Entry Point та конфігурація

```python
# backend/app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager

from app.config import settings
from app.database import init_db
from app.api.router import api_router
from app.websocket.canvas_ws import canvas_ws_router


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Startup / Shutdown."""
    await init_db()
    yield


app = FastAPI(
    title="AI Design Studio",
    version="0.1.0",
    lifespan=lifespan,
)

# CORS для frontend
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# REST API routes
app.include_router(api_router, prefix="/api/v1")

# WebSocket routes
app.include_router(canvas_ws_router)
```

```python
# backend/app/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    # extra="ignore": у .env є також ключі провайдерів (GROQ_API_KEY тощо)
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    # Database
    DATABASE_URL: str
    REDIS_URL: str = "redis://localhost:6379"

    # MinIO / S3
    MINIO_ENDPOINT: str = "localhost:9000"
    MINIO_ACCESS_KEY: str = "minioadmin"
    MINIO_SECRET_KEY: str = "minioadmin"
    MINIO_BUCKET: str = "design-assets"

    # AI Models
    LLM_BASE_URL: str = "http://localhost:11434"  # Ollama default
    LLM_MODEL: str = "qwen2.5-coder:7b"
    IMAGE_GEN_PROVIDER: str = "fal"  # "fal" | "comfyui" | "local"
    IMAGE_GEN_API_KEY: str = ""
    COMFYUI_URL: str = "http://localhost:8188"


settings = Settings()
```

### 3.3 Pydantic Schemas — AI Output (найважливіша схема)

Це контракт між AI і Canvas — **структурований вихід від LLM**:

```python
# backend/app/ai/schemas/canvas_action.py
from pydantic import BaseModel, Field
from typing import Literal
from enum import Enum


class ElementType(str, Enum):
    UI_COMPONENT = "ui_component"
    IMAGE = "image"
    LOGO_SVG = "logo_svg"
    TEXT = "text"
    ICON = "icon"


class Position(BaseModel):
    x: float = Field(default=100, description="X coordinate on canvas")
    y: float = Field(default=100, description="Y coordinate on canvas")
    width: float = Field(default=400, description="Element width in pixels")
    height: float = Field(default=300, description="Element height in pixels")


class GeneratedUIComponent(BaseModel):
    """Structured output schema for UI component generation."""
    element_type: Literal["ui_component"] = "ui_component"
    title: str = Field(description="Short name, e.g. 'Hero Section'")
    description: str = Field(description="What this component does")
    html: str = Field(description="Complete HTML with inline Tailwind CSS classes")
    position: Position = Field(default_factory=Position)


class GeneratedImage(BaseModel):
    """Result of image generation."""
    element_type: Literal["image"] = "image"
    title: str
    prompt_used: str
    image_url: str  # URL in MinIO
    position: Position = Field(default_factory=Position)


class GeneratedSVG(BaseModel):
    """Result of SVG/logo generation."""
    element_type: Literal["logo_svg"] = "logo_svg"
    title: str
    svg_code: str  # Raw SVG XML
    position: Position = Field(default_factory=Position)


# Union type для всіх можливих canvas елементів
CanvasAction = GeneratedUIComponent | GeneratedImage | GeneratedSVG
```

### 3.4 AI Generation SSE Endpoint

```python
# backend/app/api/ai_generate.py
import json

from fastapi import APIRouter, Depends
from fastapi.responses import StreamingResponse
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_session
from app.ai.orchestrator import AIOrchestrator
from app.schemas.message import MessageCreate

router = APIRouter(prefix="/ai", tags=["ai"])


@router.post("/generate/{chat_session_id}")
async def generate(
    chat_session_id: str,
    request: MessageCreate,
    db: AsyncSession = Depends(get_session),
):
    """
    Main AI generation endpoint.
    Returns SSE stream with:
      - text chunks (AI відповідь в чат)
      - canvas_action events (елементи для canvas)
    """
    orchestrator = AIOrchestrator(db=db)

    async def event_stream():
        async for event in orchestrator.process(
            chat_session_id=chat_session_id,
            user_message=request.content,
        ):
            if event["type"] == "text_chunk":
                # Текстова відповідь AI (streaming в чат).
                # JSON екранує переноси рядків, які інакше розірвали б SSE-подію
                data = json.dumps(event["content"], ensure_ascii=False)
                yield f"event: text\ndata: {data}\n\n"

            elif event["type"] == "canvas_action":
                # Новий елемент для canvas (JSON)
                yield f"event: canvas_action\ndata: {event['payload']}\n\n"

            elif event["type"] == "status":
                # Статус генерації ("Generating image...", тощо)
                yield f"event: status\ndata: {event['content']}\n\n"

            elif event["type"] == "done":
                yield f"event: done\ndata: {{}}\n\n"

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
        },
    )
```

---

## 4. Фаза 2: Frontend Shell — Chat + Canvas

### 4.1 Головний Layout (3 панелі)

```tsx
// frontend/src/App.tsx
import { Sidebar } from './components/layout/Sidebar'
import { ChatPanel } from './components/layout/ChatPanel'
import { CanvasPanel } from './components/layout/CanvasPanel'

export default function App() {
  return (
    <div className="flex h-screen bg-zinc-950 text-zinc-100">
      {/* Ліва панель: навігація проєктів і чатів */}
      <Sidebar className="w-64 border-r border-zinc-800" />

      {/* Центр: чат з AI */}
      <ChatPanel className="w-[400px] border-r border-zinc-800" />

      {/* Права панель: canvas (займає решту місця) */}
      <CanvasPanel className="flex-1" />
    </div>
  )
}
```

### 4.2 Canvas з Konva.js — базова реалізація

```tsx
// frontend/src/components/canvas/DesignCanvas.tsx
import { Stage, Layer, Group, Rect, Text, Image as KonvaImage } from 'react-konva'
import { useCanvasStore } from '../../stores/useCanvasStore'
import { useRef, useState, useCallback } from 'react'
import { KonvaEventObject } from 'konva/lib/Node'
import { TransformHandle } from './TransformHandle'
import { UIComponentNode } from './elements/UIComponentNode'
import { ImageNode } from './elements/ImageNode'
import { SVGNode } from './elements/SVGNode'

export function DesignCanvas() {
  const stageRef = useRef(null)
  const {
    elements,
    selectedId,
    setSelectedId,
    updateElementPosition,
    stageScale,
    stagePosition,
    setStageScale,
    setStagePosition,
  } = useCanvasStore()

  // Zoom (scroll)
  const handleWheel = useCallback((e: KonvaEventObject<WheelEvent>) => {
    e.evt.preventDefault()
    const stage = stageRef.current
    if (!stage) return

    const scaleBy = 1.05
    const oldScale = stageScale
    const pointer = stage.getPointerPosition()

    const newScale = e.evt.deltaY > 0
      ? oldScale / scaleBy
      : oldScale * scaleBy

    // Clamp scale
    const clampedScale = Math.max(0.1, Math.min(5, newScale))

    const mousePointTo = {
      x: (pointer.x - stagePosition.x) / oldScale,
      y: (pointer.y - stagePosition.y) / oldScale,
    }

    setStageScale(clampedScale)
    setStagePosition({
      x: pointer.x - mousePointTo.x * clampedScale,
      y: pointer.y - mousePointTo.y * clampedScale,
    })
  }, [stageScale, stagePosition])

  // Drag element
  const handleDragEnd = useCallback((id: string, e: KonvaEventObject<DragEvent>) => {
    updateElementPosition(id, {
      x: e.target.x(),
      y: e.target.y(),
    })
  }, [])

  // Render element based on type
  const renderElement = (element: CanvasElement) => {
    const isSelected = selectedId === element.id

    const commonProps = {
      key: element.id,
      id: element.id,
      x: element.position.x,
      y: element.position.y,
      draggable: true,
      onClick: () => setSelectedId(element.id),
      onDragEnd: (e: any) => handleDragEnd(element.id, e),
    }

    switch (element.type) {
      case 'ui_component':
        return <UIComponentNode {...commonProps} element={element} isSelected={isSelected} />
      case 'image':
        return <ImageNode {...commonProps} element={element} isSelected={isSelected} />
      case 'logo_svg':
        return <SVGNode {...commonProps} element={element} isSelected={isSelected} />
      default:
        return null
    }
  }

  return (
    <div className="relative w-full h-full bg-zinc-900">
      {/* Canvas toolbar */}
      <div className="absolute top-4 left-4 z-10 flex gap-2">
        <span className="text-xs text-zinc-500 bg-zinc-800 px-2 py-1 rounded">
          {Math.round(stageScale * 100)}%
        </span>
      </div>

      {/* Konva Stage */}
      <Stage
        ref={stageRef}
        width={window.innerWidth}
        height={window.innerHeight}
        scaleX={stageScale}
        scaleY={stageScale}
        x={stagePosition.x}
        y={stagePosition.y}
        draggable  // Pan на порожньому місці
        onWheel={handleWheel}
        onClick={(e) => {
          // Deselect при кліку на порожній canvas
          if (e.target === e.target.getStage()) {
            setSelectedId(null)
          }
        }}
      >
        {/* Grid Layer (background) */}
        <Layer listening={false}>
          {/* Dot grid pattern — рисується через Konva Rects */}
        </Layer>

        {/* Elements Layer */}
        <Layer>
          {elements.map(renderElement)}
        </Layer>

        {/* Selection / Transform Layer */}
        <Layer>
          {selectedId && (
            <TransformHandle elementId={selectedId} />
          )}
        </Layer>
      </Stage>
    </div>
  )
}
```

### 4.3 UI Component Node — HTML Preview на Canvas

> [!IMPORTANT]
> Konva.js працює з Canvas 2D, а не з DOM. Для рендерингу HTML всередині canvas є два підходи. Рекомендую **iframe-overlay підхід** — HTML рендериться поверх canvas і прив'язується до координат:

```tsx
// frontend/src/components/canvas/elements/UIComponentNode.tsx
import { Group, Rect, Text } from 'react-konva'
import { Html } from 'react-konva-utils'  // npm: react-konva-utils

interface UIComponentNodeProps {
  element: {
    id: string
    title: string
    html: string
    position: { x: number; y: number; width: number; height: number }
  }
  isSelected: boolean
  x: number
  y: number
  draggable: boolean
  onClick: () => void
  onDragEnd: (e: any) => void
}

export function UIComponentNode({
  element,
  isSelected,
  ...konvaProps
}: UIComponentNodeProps) {
  return (
    <Group {...konvaProps}>
      {/* Background card */}
      <Rect
        width={element.position.width}
        height={element.position.height}
        fill="#18181b"
        stroke={isSelected ? '#3b82f6' : '#27272a'}
        strokeWidth={isSelected ? 2 : 1}
        cornerRadius={8}
        shadowColor="black"
        shadowBlur={10}
        shadowOpacity={0.3}
      />

      {/* Title bar */}
      <Rect
        width={element.position.width}
        height={28}
        fill="#27272a"
        cornerRadius={[8, 8, 0, 0]}
      />
      <Text
        text={element.title}
        x={8}
        y={6}
        fontSize={12}
        fill="#a1a1aa"
        fontFamily="Inter, sans-serif"
      />

      {/* HTML Preview — рендериться як real DOM overlay */}
      <Html
        divProps={{
          style: {
            pointerEvents: isSelected ? 'auto' : 'none',
          }
        }}
      >
        <div
          style={{
            width: element.position.width,
            height: element.position.height - 28,
            marginTop: 28,
            overflow: 'hidden',
            borderRadius: '0 0 8px 8px',
          }}
        >
          <iframe
            srcDoc={wrapInHTMLDocument(element.html)}
            style={{
              width: '100%',
              height: '100%',
              border: 'none',
              pointerEvents: isSelected ? 'auto' : 'none',
            }}
            sandbox="allow-scripts"
            title={element.title}
          />
        </div>
      </Html>
    </Group>
  )
}

/** Wraps raw HTML/Tailwind in a full document with Tailwind CDN */
function wrapInHTMLDocument(html: string): string {
  return `<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { margin: 0; background: #18181b; overflow: hidden; }
  </style>
</head>
<body>${html}</body>
</html>`
}
```

### 4.4 Chat з SSE Streaming

```tsx
// frontend/src/hooks/useAIChat.ts
import { useState, useCallback, useRef } from 'react'
import { useCanvasStore } from '../stores/useCanvasStore'
import { useChatStore } from '../stores/useChatStore'

export function useAIChat(chatSessionId: string) {
  const [isGenerating, setIsGenerating] = useState(false)
  const [streamingText, setStreamingText] = useState('')
  const { addElement } = useCanvasStore()
  const { addMessage, updateLastAssistantMessage } = useChatStore()
  const abortRef = useRef<AbortController | null>(null)

  const sendMessage = useCallback(async (content: string) => {
    // Додати повідомлення користувача
    addMessage({ role: 'user', content })
    setIsGenerating(true)
    setStreamingText('')

    // Створити placeholder для відповіді AI
    addMessage({ role: 'assistant', content: '' })

    // Підключитися до SSE
    abortRef.current = new AbortController()

    try {
      const response = await fetch(
        `/api/v1/ai/generate/${chatSessionId}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ content }),
          signal: abortRef.current.signal,
        }
      )

      const reader = response.body!.getReader()
      const decoder = new TextDecoder()
      let buffer = ''
      let currentEvent = ''  // Зберігається між рядками та чанками

      while (true) {
        const { done, value } = await reader.read()
        if (done) break

        buffer += decoder.decode(value, { stream: true })
        const lines = buffer.split('\n')
        buffer = lines.pop() || ''

        for (const line of lines) {
          if (line.startsWith('event: ')) {
            currentEvent = line.slice(7)
            continue
          }
          if (line.startsWith('data: ')) {
            const data = line.slice(6)

            if (currentEvent === 'text') {
              // Streaming текст у чат
              const chunk: string = JSON.parse(data)
              setStreamingText(prev => prev + chunk)
              updateLastAssistantMessage(prev => prev + chunk)
            }

            if (currentEvent === 'canvas_action') {
              // 🎯 Новий елемент на canvas!
              const element = JSON.parse(data)
              addElement({
                id: crypto.randomUUID(),
                type: element.element_type,
                title: element.title,
                ...element,
              })
            }

            if (currentEvent === 'status') {
              // Показати статус ("Generating image...")
            }
          }
        }
      }
    } catch (err) {
      if (err.name !== 'AbortError') {
        console.error('Generation error:', err)
      }
    } finally {
      setIsGenerating(false)
    }
  }, [chatSessionId])

  const stopGeneration = useCallback(() => {
    abortRef.current?.abort()
    setIsGenerating(false)
  }, [])

  return { sendMessage, stopGeneration, isGenerating, streamingText }
}
```

---

## 5. Фаза 3: AI інтеграція — LLM для UI генерації

### 5.1 LangGraph Orchestrator (роутер запитів)

Це **мозок** сервісу — визначає, що саме потрібно згенерувати:

```python
# backend/app/ai/orchestrator.py
import json
from typing import AsyncGenerator
from langgraph.graph import StateGraph, START, END
from pydantic import BaseModel

from app.ai.agents.ui_agent import UIAgent
from app.ai.agents.image_agent import ImageAgent
from app.ai.agents.logo_agent import LogoAgent
from app.ai.providers.llm_provider import get_llm


class OrchestratorState(BaseModel):
    user_message: str
    chat_history: list[dict] = []
    request_type: str | None = None  # "ui" | "image" | "logo" | "mixed"
    results: list[dict] = []
    text_response: str = ""


class AIOrchestrator:
    def __init__(self, db):
        self.db = db
        self.llm = get_llm()
        self.ui_agent = UIAgent(self.llm)
        self.image_agent = ImageAgent()
        self.logo_agent = LogoAgent(self.llm)

    async def process(
        self,
        chat_session_id: str,
        user_message: str,
    ) -> AsyncGenerator[dict, None]:
        """Main entry point. Yields SSE events."""

        # 1. Завантажити історію чату для контексту
        chat_history = await self._load_chat_history(chat_session_id)

        # 2. Класифікувати запит
        request_type = await self._classify_request(user_message, chat_history)

        yield {"type": "status", "content": f"Визначено тип: {request_type}"}

        # 3. Роутинг до відповідного агента
        if request_type == "ui":
            async for event in self.ui_agent.generate(user_message, chat_history):
                yield event

        elif request_type == "image":
            yield {"type": "status", "content": "Генерую зображення..."}
            async for event in self.image_agent.generate(user_message):
                yield event

        elif request_type == "logo":
            yield {"type": "status", "content": "Генерую логотип..."}
            async for event in self.logo_agent.generate(user_message, chat_history):
                yield event

        elif request_type == "mixed":
            # Спочатку UI, потім картинки
            async for event in self.ui_agent.generate(user_message, chat_history):
                yield event
            async for event in self.image_agent.generate(user_message):
                yield event

        # 4. Зберегти в БД
        await self._save_messages(chat_session_id, user_message, request_type)

        yield {"type": "done", "content": ""}

    async def _classify_request(
        self, message: str, history: list[dict]
    ) -> str:
        """Використовує LLM для класифікації типу запиту."""
        response = await self.llm.chat(
            messages=[
                {
                    "role": "system",
                    "content": """Classify the user's design request into ONE category:
- "ui" — wants a UI component (button, card, hero section, navbar, form, etc.)
- "image" — wants a generated image, photo, illustration, banner
- "logo" — wants a logo, icon, or SVG graphic
- "mixed" — wants multiple types combined

Respond with ONLY the category word, nothing else."""
                },
                {"role": "user", "content": message},
            ],
            max_tokens=10,
        )
        return response.strip().lower()

    async def _load_chat_history(self, chat_session_id: str) -> list[dict]:
        # Завантажити останні N повідомлень з БД
        # ... SQLAlchemy query ...
        return []

    async def _save_messages(self, chat_session_id, user_msg, req_type):
        # Зберегти user message та AI response в БД
        pass
```

### 5.2 UI Agent — генерація компонентів

```python
# backend/app/ai/agents/ui_agent.py
import json
from typing import AsyncGenerator

from app.ai.prompts.ui_generation import UI_SYSTEM_PROMPT
from app.ai.schemas.canvas_action import GeneratedUIComponent


class UIAgent:
    def __init__(self, llm):
        self.llm = llm

    async def generate(
        self,
        user_message: str,
        chat_history: list[dict],
    ) -> AsyncGenerator[dict, None]:
        """Generate a UI component and stream the response."""

        messages = [
            {"role": "system", "content": UI_SYSTEM_PROMPT},
            *chat_history[-10:],  # Останні 10 повідомлень для контексту
            {"role": "user", "content": user_message},
        ]

        # Stream text response
        full_response = ""
        async for chunk in self.llm.stream_chat(messages):
            full_response += chunk
            yield {"type": "text_chunk", "content": chunk}

        # Витягти HTML з відповіді
        html_code = self._extract_html(full_response)

        if html_code:
            component = GeneratedUIComponent(
                title=self._extract_title(user_message),
                description=user_message,
                html=html_code,
            )

            yield {
                "type": "canvas_action",
                "payload": component.model_dump_json(),
            }

    def _extract_html(self, response: str) -> str | None:
        """Extract HTML from markdown code blocks."""
        import re
        # Шукаємо ```html ... ``` блоки
        match = re.search(
            r'```(?:html)?\s*\n(.*?)\n```',
            response,
            re.DOTALL
        )
        return match.group(1).strip() if match else None

    def _extract_title(self, message: str) -> str:
        """Generate a short title from user message."""
        words = message.split()[:4]
        return " ".join(words).title()
```

### 5.3 System Prompt для UI генерації

```python
# backend/app/ai/prompts/ui_generation.py

UI_SYSTEM_PROMPT = """You are an expert Frontend Design Engineer.
You generate beautiful, responsive UI components using HTML and Tailwind CSS.

## Rules:
1. Use ONLY Tailwind CSS classes for styling. No custom CSS, no <style> tags.
2. Use semantic HTML5 elements: <header>, <section>, <nav>, <main>, <footer>.
3. Make everything responsive using Tailwind breakpoints: sm:, md:, lg:, xl:.
4. Use a dark theme by default (bg-zinc-900, text-zinc-100, etc.).
5. Use modern design patterns: rounded corners, subtle shadows, gradients.
6. Include interactive elements where appropriate (hover states, transitions).
7. Use Lucide icons via inline SVG when icons are needed.
8. Make the component self-contained — it should look complete on its own.

## Output Format:
Always wrap your HTML code in a ```html code block.
Before the code, briefly explain what you created.

## Example:
User: "Make a pricing card"
Response: "Here's a modern pricing card with gradient accent..."
```html
<div class="max-w-sm mx-auto bg-zinc-800 rounded-2xl p-6 shadow-xl border border-zinc-700">
  <h3 class="text-lg font-semibold text-zinc-100">Pro Plan</h3>
  <p class="text-4xl font-bold text-white mt-2">$29<span class="text-lg text-zinc-400">/mo</span></p>
  <ul class="mt-4 space-y-2 text-zinc-300">
    <li class="flex items-center gap-2">✓ Unlimited projects</li>
    <li class="flex items-center gap-2">✓ Priority support</li>
  </ul>
  <button class="w-full mt-6 py-2 bg-blue-600 hover:bg-blue-500 text-white rounded-lg transition">
    Get Started
  </button>
</div>
```"""
```

---

## 6. Фаза 4: Image Generation Pipeline

### 6.1 Два шляхи підключення FLUX.1

```
Шлях A (Простий, рекомендовано для старту):
  User Prompt → fal.ai API → FLUX.1 Schnell → Image URL → Canvas
  Вартість: ~$0.003-0.02 за картинку

Шлях B (Self-hosted, для бакалаврської демо):
  User Prompt → ComfyUI Server → FLUX.1 Schnell local → Image → MinIO → Canvas
  Вартість: $0 (потрібен GPU 12GB+ VRAM)
```

### 6.2 Image Agent

```python
# backend/app/ai/agents/image_agent.py
import httpx
import uuid
from typing import AsyncGenerator

from app.config import settings
from app.ai.schemas.canvas_action import GeneratedImage


class ImageAgent:
    """Generates images using FLUX.1 via fal.ai or local ComfyUI."""

    async def generate(self, prompt: str) -> AsyncGenerator[dict, None]:
        yield {"type": "text_chunk", "content": f"🖼️ Generating image: *{prompt}*\n\n"}

        if settings.IMAGE_GEN_PROVIDER == "fal":
            image_url = await self._generate_via_fal(prompt)
        elif settings.IMAGE_GEN_PROVIDER == "comfyui":
            image_url = await self._generate_via_comfyui(prompt)
        else:
            image_url = await self._generate_via_fal(prompt)

        if image_url:
            # Зберегти в MinIO і отримати локальний URL
            stored_url = await self._store_image(image_url)

            result = GeneratedImage(
                title=prompt[:30],
                prompt_used=prompt,
                image_url=stored_url,
            )

            yield {
                "type": "canvas_action",
                "payload": result.model_dump_json(),
            }
            yield {
                "type": "text_chunk",
                "content": f"✅ Image generated and added to canvas!\n"
            }

    async def _generate_via_fal(self, prompt: str) -> str | None:
        """Generate image using fal.ai FLUX.1 Schnell API."""
        async with httpx.AsyncClient(timeout=60.0) as client:
            response = await client.post(
                "https://fal.run/fal-ai/flux/schnell",
                headers={
                    "Authorization": f"Key {settings.IMAGE_GEN_API_KEY}",
                    "Content-Type": "application/json",
                },
                json={
                    "prompt": prompt,
                    "image_size": "landscape_16_9",
                    "num_inference_steps": 4,  # Schnell is fast
                    "num_images": 1,
                    "enable_safety_checker": True,
                },
            )
            data = response.json()
            return data["images"][0]["url"] if data.get("images") else None

    async def _generate_via_comfyui(self, prompt: str) -> str | None:
        """Generate image using local ComfyUI server."""
        # ComfyUI API workflow для FLUX.1
        workflow = {
            "prompt": {
                "3": {  # KSampler
                    "inputs": {
                        "seed": -1,
                        "steps": 4,
                        "cfg": 1.0,
                        "sampler_name": "euler",
                        "scheduler": "simple",
                        "denoise": 1,
                        "model": ["4", 0],
                        "positive": ["6", 0],
                        "negative": ["7", 0],
                        "latent_image": ["5", 0],
                    },
                    "class_type": "KSampler",
                },
                "6": {  # CLIP Text Encode (positive)
                    "inputs": {"text": prompt, "clip": ["4", 1]},
                    "class_type": "CLIPTextEncode",
                },
                # ... інші ноди workflow ...
            }
        }

        async with httpx.AsyncClient(timeout=120.0) as client:
            resp = await client.post(
                f"{settings.COMFYUI_URL}/prompt",
                json=workflow,
            )
            # Poll for result...
            # Return image URL
            return None  # Simplified

    async def _store_image(self, url: str) -> str:
        """Download image and store in MinIO."""
        from minio import Minio

        client = Minio(
            settings.MINIO_ENDPOINT,
            access_key=settings.MINIO_ACCESS_KEY,
            secret_key=settings.MINIO_SECRET_KEY,
            secure=False,
        )

        # Download image
        async with httpx.AsyncClient() as http:
            resp = await http.get(url)
            image_data = resp.content

        # Upload to MinIO
        filename = f"images/{uuid.uuid4()}.png"
        import io
        client.put_object(
            settings.MINIO_BUCKET,
            filename,
            io.BytesIO(image_data),
            len(image_data),
            content_type="image/png",
        )

        return f"http://localhost:9000/{settings.MINIO_BUCKET}/{filename}"
```

---

## 7. Фаза 5: Logo/SVG Generation

### 7.1 Logo Agent — SVG через LLM

```python
# backend/app/ai/agents/logo_agent.py
import re
from typing import AsyncGenerator

from app.ai.schemas.canvas_action import GeneratedSVG


LOGO_SYSTEM_PROMPT = """You are an expert logo and icon designer.
You create clean, modern, scalable SVG logos and icons.

## Rules:
1. Output ONLY valid SVG code wrapped in ```svg code block.
2. Use a viewBox of "0 0 200 200" for logos, "0 0 24 24" for icons.
3. Use clean geometric shapes: <circle>, <rect>, <path>, <polygon>.
4. Use a modern, minimalist style.
5. Limit to 3-4 colors maximum.
6. Make the SVG look professional — balanced, centered, with proper spacing.
7. Do NOT include <text> for complex typography — use paths instead.

## Example:
User: "Logo for a coffee shop called Bean"
```svg
<svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
  <circle cx="100" cy="100" r="80" fill="#4A2C2A"/>
  <path d="M70 90 Q100 50 130 90 Q100 130 70 90" fill="#D4A574"/>
  <circle cx="100" cy="90" r="15" fill="#2C1810"/>
</svg>
```"""


class LogoAgent:
    def __init__(self, llm):
        self.llm = llm

    async def generate(
        self,
        user_message: str,
        chat_history: list[dict],
    ) -> AsyncGenerator[dict, None]:
        messages = [
            {"role": "system", "content": LOGO_SYSTEM_PROMPT},
            *chat_history[-5:],
            {"role": "user", "content": user_message},
        ]

        full_response = ""
        async for chunk in self.llm.stream_chat(messages):
            full_response += chunk
            yield {"type": "text_chunk", "content": chunk}

        # Extract SVG
        svg_code = self._extract_svg(full_response)

        if svg_code:
            result = GeneratedSVG(
                title=f"Logo: {user_message[:25]}",
                svg_code=svg_code,
            )
            yield {
                "type": "canvas_action",
                "payload": result.model_dump_json(),
            }

    def _extract_svg(self, response: str) -> str | None:
        match = re.search(
            r'```(?:svg|xml)?\s*\n(.*?)\n```',
            response,
            re.DOTALL,
        )
        if match:
            return match.group(1).strip()

        # Fallback: шукаємо <svg ...> ... </svg> напряму
        match = re.search(
            r'(<svg[\s\S]*?</svg>)',
            response,
            re.DOTALL,
        )
        return match.group(1).strip() if match else None
```

---

## 8. Фаза 6: Polish — RAG, Critic Agent, Export

### 8.1 Design System RAG

```python
# backend/app/ai/rag/design_context.py
from langchain_community.embeddings import HuggingFaceEmbeddings
from pgvector.sqlalchemy import Vector

class DesignRAG:
    """Retrieves relevant design tokens and component specs for context."""

    def __init__(self, db):
        self.db = db
        self.embeddings = HuggingFaceEmbeddings(
            model_name="BAAI/bge-small-en-v1.5"  # Lightweight, free
        )

    async def get_context(self, project_id: str, query: str) -> str:
        """Fetch relevant design context for the project."""
        # 1. Embed query
        query_embedding = self.embeddings.embed_query(query)

        # 2. Search pgvector for similar design elements
        results = await self.db.execute(
            """
            SELECT content_text, content_type,
                   1 - (embedding <=> :query_vec) as similarity
            FROM design_embeddings
            WHERE project_id = :project_id
            ORDER BY embedding <=> :query_vec
            LIMIT 5
            """,
            {"query_vec": str(query_embedding), "project_id": project_id}
        )

        # 3. Build context string
        context_parts = []
        for row in results:
            context_parts.append(
                f"[{row.content_type}] (similarity: {row.similarity:.2f})\n"
                f"{row.content_text}"
            )

        return "\n---\n".join(context_parts)
```

### 8.2 Critic Agent (Visual Verification)

```python
# backend/app/ai/agents/critic_agent.py
import re


class CriticAgent:
    """Uses a Vision-Language Model to verify generated UI quality."""

    def __init__(self, vlm):
        self.vlm = vlm  # Qwen2.5-VL або MiniCPM-V

    async def verify(
        self,
        html_code: str,
        original_request: str,
    ) -> dict:
        """
        1. Render HTML to screenshot (Playwright)
        2. Send screenshot + request to VLM
        3. Get feedback
        """
        # 1. Рендер через Playwright
        screenshot_base64 = await self._render_to_screenshot(html_code)

        # 2. Перевірити через VLM
        response = await self.vlm.chat(
            messages=[
                {
                    "role": "system",
                    "content": """You are a UI design critic. Analyze the screenshot
                    and compare it to the original request. Start with a line "Score: N",
                    where N is from 1 to 10, then suggest specific improvements
                    using Tailwind CSS classes."""
                },
                {
                    "role": "user",
                    "content": [
                        {"type": "text", "text": f"Request: {original_request}"},
                        {
                            "type": "image_url",
                            "image_url": {
                                "url": f"data:image/png;base64,{screenshot_base64}"
                            }
                        },
                    ]
                },
            ]
        )

        match = re.search(r"Score:\s*(\d+)", response)
        score = int(match.group(1)) if match else None

        return {
            "feedback": response,
            "score": score,
            "needs_revision": score is not None and score <= 3,
        }

    async def _render_to_screenshot(self, html: str) -> str:
        """Render HTML to PNG screenshot using Playwright."""
        from playwright.async_api import async_playwright
        import base64

        async with async_playwright() as p:
            browser = await p.chromium.launch()
            page = await browser.new_page(viewport={"width": 800, "height": 600})
            await page.set_content(self._wrap_html(html))
            screenshot = await page.screenshot(type="png")
            await browser.close()

        return base64.b64encode(screenshot).decode()
```

---

## 9. Як підключити кожну AI модель

### 9.1 Unified LLM Provider (LiteLLM)

```python
# backend/app/ai/providers/llm_provider.py
import litellm
from typing import AsyncGenerator

from app.config import settings


class LLMProvider:
    """
    Unified LLM interface via LiteLLM.
    Supports: Ollama (local), vLLM (self-hosted), OpenAI, Anthropic, Together AI.
    Switch models by changing one env variable!
    """

    def __init__(self):
        self.model = settings.LLM_MODEL

        # Configure based on provider
        base_url = settings.LLM_BASE_URL.rstrip("/")

        if "ollama" in base_url or base_url.endswith(":11434"):
            # Ollama: ollama/qwen2.5-coder:7b
            self.model = f"ollama/{settings.LLM_MODEL}"
            litellm.api_base = settings.LLM_BASE_URL

        elif base_url.endswith("/v1"):
            # vLLM (OpenAI-compatible API): openai/Qwen/Qwen2.5-Coder-32B-Instruct
            self.model = f"openai/{settings.LLM_MODEL}"
            litellm.api_base = settings.LLM_BASE_URL

    async def chat(self, messages: list[dict], **kwargs) -> str:
        """Single completion."""
        response = await litellm.acompletion(
            model=self.model,
            messages=messages,
            temperature=kwargs.get("temperature", 0.7),
            max_tokens=kwargs.get("max_tokens", 4096),
        )
        return response.choices[0].message.content

    async def stream_chat(
        self, messages: list[dict], **kwargs
    ) -> AsyncGenerator[str, None]:
        """Streaming completion — yields text chunks."""
        response = await litellm.acompletion(
            model=self.model,
            messages=messages,
            temperature=kwargs.get("temperature", 0.7),
            max_tokens=kwargs.get("max_tokens", 4096),
            stream=True,
        )

        async for chunk in response:
            delta = chunk.choices[0].delta.content
            if delta:
                yield delta


def get_llm() -> LLMProvider:
    return LLMProvider()
```

### 9.2 Як перемикати моделі — один рядок в `.env`

```bash
# .env — Варіанти підключення моделей

# ═══════════════════════════════════════════
# Варіант 1: Ollama (локальна розробка, безкоштовно)
# ═══════════════════════════════════════════
# Встановити: curl -fsSL https://ollama.ai/install.sh | sh
# Завантажити модель: ollama pull qwen2.5-coder:7b
LLM_BASE_URL=http://localhost:11434
LLM_MODEL=qwen2.5-coder:7b

# ═══════════════════════════════════════════
# Варіант 2: Ollama з більшою моделлю (якщо є 24GB+ RAM)
# ═══════════════════════════════════════════
# ollama pull qwen2.5-coder:32b
# LLM_BASE_URL=http://localhost:11434
# LLM_MODEL=qwen2.5-coder:32b

# ═══════════════════════════════════════════
# Варіант 3: Together AI (cloud, free tier 25M tokens)
# ═══════════════════════════════════════════
# LLM_BASE_URL=https://api.together.xyz
# LLM_MODEL=together_ai/Qwen/Qwen2.5-Coder-32B-Instruct
# TOGETHER_AI_API_KEY=your_key_here

# ═══════════════════════════════════════════
# Варіант 4: vLLM на RunPod (production)
# ═══════════════════════════════════════════
# LLM_BASE_URL=https://your-runpod-endpoint.runpod.ai/v1
# LLM_MODEL=Qwen/Qwen2.5-Coder-32B-Instruct

# ═══════════════════════════════════════════
# Варіант 5: Groq (ultra-fast, free tier)
# ═══════════════════════════════════════════
# LLM_BASE_URL=https://api.groq.com
# LLM_MODEL=groq/llama-3.3-70b-versatile
# GROQ_API_KEY=your_key_here

# ═══════════════════════════════════════════
# Image Generation
# ═══════════════════════════════════════════
IMAGE_GEN_PROVIDER=fal     # "fal" | "comfyui"
IMAGE_GEN_API_KEY=your_fal_key  # Для fal.ai
# COMFYUI_URL=http://localhost:8188  # Для local ComfyUI
```

### 9.3 Як запустити Ollama + Qwen2.5-Coder (перший день)

```bash
# Крок 1: Встановити Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Крок 2: Завантажити модель
# Маленька (4GB RAM): для початку розробки
ollama pull qwen2.5-coder:7b

# Або середня (16GB RAM): краща якість
ollama pull qwen2.5-coder:14b

# Або повна (32GB+ RAM): найкраща якість
ollama pull qwen2.5-coder:32b

# Крок 3: Перевірити що працює
ollama run qwen2.5-coder:7b "Generate a Tailwind CSS hero section"

# Крок 4: Ollama автоматично піднімає API на :11434
# Тепер backend може робити запити до http://localhost:11434
```

### 9.4 Як запустити vLLM (production / потужніша модель)

```bash
# Потрібен GPU з 24GB+ VRAM (RTX 4090, A100, L40S)

# Крок 1: Встановити vLLM
pip install vllm

# Крок 2: Запустити сервер (OpenAI-compatible API)
vllm serve Qwen/Qwen2.5-Coder-32B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.9 \
  --dtype auto

# Або через Docker:
docker run --gpus all \
  -p 8000:8000 \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-Coder-32B-Instruct \
  --max-model-len 32768

# Тепер доступний на http://localhost:8000/v1
# Повністю сумісний з OpenAI API format
```

### 9.5 Як запустити FLUX.1 для генерації картинок

```bash
# Варіант A: Через fal.ai API (рекомендовано для початку)
# Зареєструватися на https://fal.ai
# Отримати API key
# Готово — немає потреби в GPU!

# Варіант B: Локально через ComfyUI
# Потрібен GPU з 12GB+ VRAM

# Крок 1: Встановити ComfyUI
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt

# Крок 2: Завантажити FLUX.1 Schnell модель
# Завантажити з https://huggingface.co/black-forest-labs/FLUX.1-schnell
# Покласти в ComfyUI/models/checkpoints/

# Крок 3: Запустити
python main.py --listen 0.0.0.0 --port 8188

# API доступний на http://localhost:8188
```

---

## 10. State Management та Data Flow

### 10.1 Zustand Stores

```typescript
// frontend/src/stores/useCanvasStore.ts
import { create } from 'zustand'

export interface CanvasElement {
  id: string
  type: 'ui_component' | 'image' | 'logo_svg' | 'text'
  title: string
  position: { x: number; y: number; width: number; height: number }
  zIndex: number

  // Type-specific data
  html?: string         // for ui_component
  imageUrl?: string     // for image
  svgCode?: string      // for logo_svg
}

interface CanvasStore {
  // Elements
  elements: CanvasElement[]
  addElement: (element: CanvasElement) => void
  removeElement: (id: string) => void
  updateElementPosition: (id: string, pos: Partial<CanvasElement['position']>) => void

  // Selection
  selectedId: string | null
  setSelectedId: (id: string | null) => void

  // Viewport
  stageScale: number
  stagePosition: { x: number; y: number }
  setStageScale: (scale: number) => void
  setStagePosition: (pos: { x: number; y: number }) => void
}

export const useCanvasStore = create<CanvasStore>((set, get) => ({
  elements: [],

  addElement: (element) =>
    set((state) => ({
      elements: [
        ...state.elements,
        {
          ...element,
          zIndex: state.elements.length,
        },
      ],
    })),

  removeElement: (id) =>
    set((state) => ({
      elements: state.elements.filter((el) => el.id !== id),
      selectedId: state.selectedId === id ? null : state.selectedId,
    })),

  updateElementPosition: (id, pos) =>
    set((state) => ({
      elements: state.elements.map((el) =>
        el.id === id
          ? { ...el, position: { ...el.position, ...pos } }
          : el
      ),
    })),

  selectedId: null,
  setSelectedId: (id) => set({ selectedId: id }),

  stageScale: 1,
  stagePosition: { x: 0, y: 0 },
  setStageScale: (scale) => set({ stageScale: scale }),
  setStagePosition: (pos) => set({ stagePosition: pos }),
}))
```

```typescript
// frontend/src/stores/useProjectStore.ts
import { create } from 'zustand'

interface Project {
  id: string
  name: string
  chatSessions: ChatSession[]
}

interface ChatSession {
  id: string
  title: string
}

interface ProjectStore {
  projects: Project[]
  activeProjectId: string | null
  activeChatId: string | null

  setActiveProject: (id: string) => void
  setActiveChat: (id: string) => void
  createProject: (name: string) => Promise<void>
  createChat: (projectId: string, title: string) => Promise<void>
  loadProjects: () => Promise<void>
}

export const useProjectStore = create<ProjectStore>((set, get) => ({
  projects: [],
  activeProjectId: null,
  activeChatId: null,

  setActiveProject: (id) => set({ activeProjectId: id }),
  setActiveChat: (id) => set({ activeChatId: id }),

  createProject: async (name) => {
    const resp = await fetch('/api/v1/projects', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name }),
    })
    const project = await resp.json()
    set((state) => ({
      projects: [...state.projects, project],
      activeProjectId: project.id,
    }))
  },

  createChat: async (projectId, title) => {
    const resp = await fetch(`/api/v1/projects/${projectId}/chats`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title }),
    })
    const chat = await resp.json()
    // Update project's chat list
    set((state) => ({
      projects: state.projects.map((p) =>
        p.id === projectId
          ? { ...p, chatSessions: [...p.chatSessions, chat] }
          : p
      ),
      activeChatId: chat.id,
    }))
  },

  loadProjects: async () => {
    const resp = await fetch('/api/v1/projects')
    const projects = await resp.json()
    set({ projects })
  },
}))
```

### 10.2 Повний Data Flow (діаграма)

```mermaid
sequenceDiagram
    participant U as User
    participant Chat as Chat Panel
    participant Store as Zustand Store
    participant API as FastAPI Backend
    participant Orch as AI Orchestrator
    participant LLM as Qwen2.5-Coder (Ollama/vLLM)
    participant Canvas as Canvas Panel

    U->>Chat: Пише "Зроби hero секцію"
    Chat->>Store: addMessage({role: 'user', content: '...'})
    Chat->>API: POST /api/v1/ai/generate/{chatId}

    API->>Orch: process(message, history)
    Orch->>LLM: classify_request("hero секцію")
    LLM-->>Orch: "ui"

    Orch->>LLM: stream_chat([system_prompt, history, user_msg])

    loop Streaming
        LLM-->>Orch: text chunk
        Orch-->>API: yield {type: "text_chunk", content: "..."}
        API-->>Chat: SSE: event: text, data: "..."
        Chat->>Store: updateLastAssistantMessage()
    end

    Orch->>Orch: extract_html(full_response)
    Orch-->>API: yield {type: "canvas_action", payload: {...}}
    API-->>Chat: SSE: event: canvas_action, data: {html, position}

    Chat->>Store: addElement({type: 'ui_component', html: '...', ...})
    Store-->>Canvas: React re-render з новим елементом

    Canvas->>Canvas: Render UIComponentNode
    Note over Canvas: Елемент з'являється!<br/>User може drag & drop

    API-->>Chat: SSE: event: done
```

---

## 11. API контракти

### REST API Endpoints

```
# Projects
GET    /api/v1/projects                    → List<Project>
POST   /api/v1/projects                    → Project
GET    /api/v1/projects/:id                → Project (with chat sessions)
PUT    /api/v1/projects/:id                → Project
DELETE /api/v1/projects/:id                → void

# Chat Sessions
GET    /api/v1/projects/:id/chats          → List<ChatSession>
POST   /api/v1/projects/:id/chats          → ChatSession
GET    /api/v1/chats/:id                   → ChatSession (with messages)
DELETE /api/v1/chats/:id                   → void

# Messages (read-only, created via AI generation)
GET    /api/v1/chats/:id/messages          → List<Message>

# AI Generation (SSE)
POST   /api/v1/ai/generate/:chatId         → SSE Stream
  Body: { "content": "string" }
  Events:
    - event: text,          data: "chunk of text" (JSON string)
    - event: canvas_action, data: { GeneratedUIComponent | GeneratedImage | GeneratedSVG }
    - event: status,        data: "Generating image..."
    - event: done,          data: {}

# Canvas Elements
GET    /api/v1/projects/:id/canvas         → List<CanvasElement>
PUT    /api/v1/canvas/elements/:id         → CanvasElement (update position, etc.)
DELETE /api/v1/canvas/elements/:id         → void

# Assets
POST   /api/v1/assets/upload               → { url: string }
GET    /api/v1/assets/:filename             → Binary (image/svg)

# WebSocket
WS     /ws/canvas/:projectId               → Canvas real-time sync
  Messages:
    - { type: "element_moved", id, position }
    - { type: "element_added", element }
    - { type: "element_deleted", id }
```

---

## Підсумок — старт за 5 кроків

> [!TIP]
> **Сьогодні ти можеш зробити перші 3 кроки:**

```bash
# 1. Створити проєкт
mkdir ai-design-studio && cd ai-design-studio
git init

# 2. Встановити Ollama + модель
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull qwen2.5-coder:7b

# 3. Створити docker-compose.yml (PostgreSQL + Redis + MinIO)
# (скопіювати з секції 3.1 вище)
docker compose up -d

# 4. Ініціалізувати backend
mkdir backend && cd backend
uv init  # або poetry init
uv add fastapi uvicorn sqlalchemy asyncpg pydantic-settings litellm

# 5. Ініціалізувати frontend
cd .. && npm create vite@latest frontend -- --template react-ts
cd frontend
npm install react-konva konva zustand @tanstack/react-query
npx shadcn-ui@latest init
```
