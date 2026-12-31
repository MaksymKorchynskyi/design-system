# 🎨 AI-Powered Web Design Service — Глибокий Аналіз

> Комплексне дослідження для бакалаврської роботи (2027 рік)
> Дата: Серпень 2026
>
> **Статус:** ранні нотатки проєкту. Чинні рішення описано в [концепції продукту](product_concept.md) і [технічній архітектурі](technical_architecture.md); якщо документи розходяться, пріоритет мають вони.

---

## Зміст

1. [Огляд концепції](#1-огляд-концепції)
2. [Оцінка складності та доцільності](#2-оцінка-складності-та-доцільності)
3. [Ландшафт існуючих рішень](#3-ландшафт-існуючих-рішень)
4. [Рекомендований технічний стек](#4-рекомендований-технічний-стек)
5. [AI-моделі та інструменти](#5-ai-моделі-та-інструменти)
6. [Open-Source репозиторії для підсилення](#6-open-source-репозиторії-для-підсилення)
7. [Архітектура системи](#7-архітектура-системи)
8. [Вартість та безкоштовні рішення](#8-вартість-та-безкоштовні-рішення)
9. [Прогнози на 2027 рік](#9-прогнози-на-2027-рік)
10. [Рекомендації для бакалаврської роботи](#10-рекомендації-для-бакалаврської-роботи)
11. [Дорожня карта розробки](#11-дорожня-карта-розробки)
12. [Тема бакалаврської роботи — варіанти назв та нотатки для викладача](#12-тема-бакалаврської-роботи--варіанти-назв-та-нотатки-для-викладача)
13. [Як зробити проєкт на рівні Senior + Бібліотека шаблонів та компонентів](#13-як-зробити-проєкт-на-рівні-senior--бібліотека-шаблонів-та-компонентів)

---

## 1. Огляд концепції

Сервіс, який ти описуєш — це **AI Design Studio** з такою архітектурою:

```
┌──────────────────────────────────────────────────────────────────┐
│                        AI Design Studio                         │
├─────────────────────────┬────────────────────────────────────────┤
│                         │                                        │
│   📝 ЧАТИ З AI          │   🎨 РОБОЧИЙ ПРОСТІР (Canvas)          │
│                         │                                        │
│  ┌───────────────────┐  │  ┌──────────────────────────────────┐  │
│  │ Проєкт 1          │  │  │                                  │  │
│  │  ├── Чат: Лого    │  │  │   [Header]  [Nav]  [Logo]       │  │
│  │  ├── Чат: Лендінг │  │  │                                  │  │
│  │  └── Чат: Іконки  │  │  │   [Hero Section ████████]       │  │
│  │                    │  │  │                                  │  │
│  │ Проєкт 2          │  │  │   [Card] [Card] [Card]          │  │
│  │  └── Чат: Dashboard│  │  │                                  │  │
│  └───────────────────┘  │  │   [Footer Component]            │  │
│                         │  │                                  │  │
│  User: "Зроби hero     │  │  │  🔄 Drag & Drop               │  │
│  секцію з градієнтом"  │  │  │  📐 Resize / Transform         │  │
│                         │  │  │  🎯 Snap to Grid               │  │
│  AI: "Ось ваш hero..." │  │  └──────────────────────────────────┘  │
│  [Елемент з'являється→] │  │                                        │
└─────────────────────────┴────────────────────────────────────────┘
```

**Ключові функції:**

- Чат-інтерфейс з AI (ліва панель) — користувач пише промти
- Інтерактивний Canvas (права панель) — згенеровані елементи з'являються тут
- Drag & Drop, масштабування, обертання елементів
- Генерація: UI-компоненти, картинки, логотипи, іконки
- Мульти-чат в рамках проєкту (збереження контексту)
- Мульти-проєкт (ізольовані контексти)

---

## 2. Оцінка складності та доцільності

### Чи складно? Чесна відповідь:

> [!IMPORTANT]
> **Складність: 7/10** — це амбітний, але реалістичний проєкт для бакалаврської роботи у 2027 році, якщо обрати правильну стратегію.

| Аспект                                                | Складність | Коментар                                                                            |
| :---------------------------------------------------------- | :------------------: | :------------------------------------------------------------------------------------------ |
| Chat UI з AI                                               |      ⭐⭐ (2/5)      | Стандартний паттерн, багато готових бібліотек       |
| Інтерактивний Canvas (drag & drop)             |    ⭐⭐⭐⭐ (4/5)    | Найскладніша частина UI — але є потужні бібліотеки |
| AI генерація UI-компонентів             |     ⭐⭐⭐ (3/5)     | Використовуємо готові моделі + structured output                  |
| AI генерація зображень/логотипів |     ⭐⭐⭐ (3/5)     | Готові open-source моделі (FLUX, SDXL)                                          |
| Мульти-чат + мульти-проєкт             |      ⭐⭐ (2/5)      | Стандартна CRUD-логіка                                                      |
| Інтеграція всього воєдино            |    ⭐⭐⭐⭐ (4/5)    | Оркестрація AI + real-time canvas + state                                        |
| **Зробити безкоштовно**             |    ⭐⭐⭐⭐ (4/5)    | Можливо з open-source моделями, але потрібен GPU                 |

### Чи вартує робити на бакалаврську?

> [!TIP]
> **Однозначно ТАК.** Ось чому:
>
> 1. 🎓 **Актуальність** — AI + Web Design = одна з найгарячіших тем 2026–2027
> 2. 🔬 **Наукова новизна** — можна дослідити якість генерації, порівняти моделі, запропонувати свій pipeline
> 3. 💼 **Портфоліо** — навіть MVP такого сервісу = сильний проєкт для резюме
> 4. 📊 **Матеріал для роботи** — є що описувати: архітектура, AI pipeline, UX, бенчмарки
> 5. 🛠️ **Open-source база** — 80% компонентів вже існують, потрібно грамотно з'єднати

---

## 3. Ландшафт існуючих рішень

### Комерційні продукти (конкуренти/аналоги)

```mermaid
mindmap
  root((AI Design<br/>Tools))
    Design & Prototyping
      Figma AI
        First Draft генерація
        Нативна інтеграція в canvas
      Framer AI
        Prompt → Marketing Site
        Анімації і хостинг
      Relume
        Sitemap планування
        Бібліотека 1000+ блоків
      Galileo AI
        Text → Figma UI
        Дизайн-токени
      Uizard
        Sketch → Prototype
        Autodesigner 2.0
    Vibe Coding
      v0.dev
        React + Tailwind + shadcn
        Streaming preview
      Lovable.dev
        Full-stack app builder
        Supabase інтеграція
      Bolt.new
        WebContainer в браузері
        Будь-який npm пакет
    AI Canvas
      tldraw Make Real
        Sketch → Working HTML
        Vision моделі
      Creatie AI
        Figma-конкурент з AI
        Design linting
```

### Детальне порівняння ключових гравців

| Інструмент            | Підхід                     | Що робить добре                                | Обмеження                                         |
| :------------------------------ | :------------------------------- | :---------------------------------------------------------- | :--------------------------------------------------------- |
| **v0.dev** (Vercel)       | Prompt → React/Tailwind/shadcn  | Чистий production-ready React код                  | Не freeform canvas; тільки компоненти    |
| **Lovable.dev**           | Prompt → Full-Stack App         | Frontend + Backend + Auth + DB                              | Vendor lock-in; регресії при ітераціях |
| **Bolt.new** (StackBlitz) | WebContainer в браузері | Повне Node.js середовище в браузері | Обмеження пам'яті WebContainers             |
| **Figma AI**              | Нативний Canvas AI       | Редаговані вектори, auto-layout            | Не генерує production код                      |
| **Framer AI**             | Prompt → Marketing Site         | Красиві анімації, хостинг             | Тільки маркетингові сайти           |
| **Galileo AI**            | Text → Figma UI screens         | Чисті layered дизайни                           | Редагування тільки в Figma               |

### Де твій сервіс відрізняється?

> [!NOTE]
> **Твоя ніша — між Figma AI і v0.dev**: інтерактивний Canvas + AI чат + генерація всього (UI, картинки, лого) в одному інтерфейсі. Жоден існуючий інструмент не робить це **повністю безкоштовно і open-source**.

---

## 4. Рекомендований технічний стек

### Архітектура на високому рівні

```mermaid
flowchart LR
    subgraph Frontend["🖥️ Frontend — React 19 + Vite"]
        ChatUI["💬 Chat Interface<br/>(Vercel AI SDK)"]
        CanvasUI["🎨 Infinite Canvas<br/>(Konva.js / Excalidraw)"]
        Store["📦 State Manager<br/>(Zustand)"]
    end

    subgraph Gateway["⚡ API Gateway — FastAPI (Python)"]
        API["REST + WebSocket API"]
        Auth["🔐 Auth (JWT)"]
        Projects["📁 Projects & Chats CRUD"]
    end

    subgraph AIEngine["🤖 AI Engine — Python"]
        Orch["🧠 LangGraph Orchestrator"]
        UIGen["📐 UI Component Generator"]
        ImgGen["🖼️ Image Generator"]
        LogoGen["✏️ Logo/SVG Generator"]
    end

    subgraph Data["💾 Data Layer"]
        PG[("PostgreSQL 16<br/>+ JSONB + pgvector")]
        Redis[("Redis<br/>Cache + PubSub")]
        S3[("MinIO / S3<br/>Assets Storage")]
    end

    subgraph Models["🔮 AI Models"]
        LLM["Qwen2.5-Coder-32B<br/>(vLLM)"]
        VLM["Qwen2.5-VL-72B"]
        Img["FLUX.1 / SDXL"]
        SVG["StarVector / LLM SVG"]
    end

    ChatUI <-->|SSE Stream| API
    CanvasUI <-->|WebSocket| API
    API <--> Orch
    Orch <--> UIGen & ImgGen & LogoGen
    UIGen --> LLM
    ImgGen --> Img
    LogoGen --> SVG
    Gateway <--> PG & Redis & S3
    Orch --> VLM
```

---

### 4.1 Frontend

| Технологія                        | Роль         | Чому саме вона                                                                                                 |
| :------------------------------------------ | :--------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **React 19** + **Vite**         | UI Framework     | 90%+ AI/canvas бібліотек — React-first. React 19 Compiler прибирає потребу в useMemo/useCallback |
| **TypeScript**                        | Мова         | Type safety для складного canvas state                                                                         |
| **Tailwind CSS v4**                   | Стилі       | Швидка стилізація, відповідає тому, що генерує AI                                   |
| **shadcn/ui** + Radix                 | UI Kit           | Headless, доступні компоненти для Chat UI та панелей                                         |
| **Zustand**                           | State Management | Легкий, працює з canvas state без boilerplate                                                              |
| **Vercel AI SDK** (`@ai-sdk/react`) | AI Chat          | `useChat`, `streamText`, `streamObject` — streaming AI з коробки                                            |

#### Canvas бібліотека — Порівняння та рекомендація

| Бібліотека             | Тип                       | Ліцензія                                           | Найкраще для                              | Рекомендація                                                |
| :------------------------------- | :--------------------------- | :--------------------------------------------------------- | :--------------------------------------------------- | :---------------------------------------------------------------------- |
| **Konva.js / react-konva** | 2D Canvas Scene Graph        | ✅ MIT                                                     | Drag & Drop, transform handles, 10k+ об'єктів | ⭐**Рекомендовано для твого проєкту** |
| **Excalidraw**             | Infinite Canvas (hand-drawn) | ✅ MIT                                                     | Wireframing, sketch-to-code                          | 🥈 Альтернатива                                             |
| **Fabric.js v6**           | Object Canvas Engine         | ✅ MIT                                                     | SVG manipulation, vector editors                     | 🥉 Для SVG-фокусу                                              |
| **tldraw SDK**             | AI-Native Canvas             | ⚠️ Комерційна ліцензія ~\$6,000/рік | AI canvas agents, Make Real                          | ❌ Не безкоштовно для production                        |
| **React Flow**             | Node/Graph Builder           | ✅ MIT                                                     | Sitemap tree, компонентне дерево    | Додатково                                                      |
| **LeaferJS**               | WebGL/Canvas Engine          | ✅ MIT                                                     | Ultra-high performance (60-120 FPS)                  | Альтернатива Konva                                          |

> [!TIP]
> **Рекомендація: Konva.js + react-konva** — MIT ліцензія (повністю безкоштовно), потужний drag & drop, transform handles (resize/rotate), layering, і відмінна продуктивність. Для бакалаврської — ідеальний вибір.

---

### 4.2 Backend

| Технологія   | Роль                | Чому                                                                                          |
| :--------------------- | :---------------------- | :------------------------------------------------------------------------------------------------ |
| **Python 3.12+** | Основна мова | Найкраща екосистема для AI (PyTorch, LangChain, HuggingFace)                 |
| **FastAPI**      | Web Framework           | Async, WebSocket support, Pydantic v2 для валідації, автодокументація |
| **Pydantic v2**  | Schema validation       | Structured output від AI моделей, валідація canvas елементів          |
| **LangGraph**    | AI Orchestration        | Multi-agent workflows, tool calling, state machines                                               |
| **LiteLLM**      | Model Proxy             | Єдиний API для всіх LLM (OpenAI, Anthropic, local vLLM)                              |
| **Celery / ARQ** | Task Queue              | Асинхронна генерація зображень (важкі GPU задачі)          |

---

### 4.3 База даних

| Технологія                      | Роль            | Чому, а не альтернативи                                                                                          |
| :---------------------------------------- | :------------------ | :---------------------------------------------------------------------------------------------------------------------------------- |
| **PostgreSQL 16**                   | Основна БД | ACID, реляційна цілісність (Users → Projects → Chats → Messages)                                              |
| **JSONB** (в PostgreSQL)           | Canvas стан     | Зберігає дерево canvas елементів — як MongoDB, але в одній БД                                  |
| **pgvector** (розширення) | Vector search / RAG | Embeddings для контексту дизайн-системи — замість окремого Pinecone/Qdrant                 |
| **Redis**                           | Cache + PubSub      | Кешування, real-time pub/sub для canvas синхронізації                                                      |
| **MinIO** (self-hosted S3)          | Asset Storage       | Зберігання згенерованих картинок, SVG, лого — безкоштовна S3-альтернатива |

> [!NOTE]
> **PostgreSQL замість MongoDB** — один раз налаштувати PostgreSQL з JSONB + pgvector = отримати реляційну БД + документну БД + вектор search в одному сервісі. Це спрощує архітектуру і дешевше в обслуговуванні.

#### Приклад схеми БД

```sql
-- Користувачі
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Проєкти (ізольовані контексти)
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    canvas_state JSONB DEFAULT '{}',  -- Весь стан canvas
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Чати (кілька чатів в одному проєкті)
CREATE TABLE chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id),
    title VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Повідомлення (контекст кожного чату)
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_session_id UUID REFERENCES chat_sessions(id),
    role VARCHAR(20) NOT NULL,  -- 'user' | 'assistant' | 'system'
    content TEXT NOT NULL,
    metadata JSONB,  -- згенеровані елементи, помилки, тощо
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Canvas елементи (окремо для пошуку та маніпуляцій)
CREATE TABLE canvas_elements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id),
    element_type VARCHAR(50),  -- 'component' | 'image' | 'logo' | 'icon'
    content JSONB NOT NULL,     -- HTML/CSS/SVG дані
    position JSONB,             -- {x, y, width, height, rotation}
    z_index INTEGER DEFAULT 0,
    generated_by UUID REFERENCES messages(id),  -- яке повідомлення згенерувало
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Vector embeddings для RAG контексту
CREATE TABLE design_embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id),
    content_type VARCHAR(50),
    content_text TEXT,
    embedding vector(1536),  -- pgvector
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON design_embeddings 
    USING hnsw (embedding vector_cosine_ops);
```

---

### 4.4 Real-Time комунікація

| Протокол                   | Для чого                             | Чому                                                                                                                  |
| :--------------------------------- | :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------ |
| **SSE (Server-Sent Events)** | Streaming AI відповідей в чат | Односторонній потік; вбудований reconnect; нативна підтримка в Vercel AI SDK |
| **WebSockets**               | Canvas синхронізація           | Двосторонній зв'язок, <20ms латентність для drag & drop операцій                  |

---

## 5. AI-моделі та інструменти

### 5.1 Генерація UI-коду (HTML/React/Tailwind)

| Модель                           | Параметри    | Контекст | Якість для UI                                                       | Ліцензія |
| :------------------------------------- | :-------------------- | :--------------- | :--------------------------------------------------------------------------- | :--------------- |
| ⭐**Qwen2.5-Coder-32B-Instruct** | 32B                   | 128k             | **#1 open-source для frontend**. HTML5, Tailwind, React, TypeScript | Apache 2.0       |
| **DeepSeek-V3**                  | 671B MoE (37B active) | 128k             | Складна інтерактивна логіка, анімації       | Open weight      |
| **Codestral 22B** (Mistral)      | 22B                   | 32k              | Швидка генерація, 80+ мов                                  | Research         |
| **Llama 3.3 70B**                | 70B                   | 128k             | Архітектурне планування, scaffolding                   | Llama License    |
| **StarCoder2 15B**               | 15B                   | 16k              | Чиста ліцензія для fine-tuning                               | OpenRAIL-M       |

> [!IMPORTANT]
> **Головна рекомендація: Qwen2.5-Coder-32B-Instruct** — конкурує з GPT-4o і Claude 3.5 Sonnet на frontend бенчмарках. Розуміє Flexbox, CSS Grid, responsive Tailwind, semantic HTML, shadcn/ui компоненти. Повністю безкоштовний (Apache 2.0).

### 5.2 Генерація зображень

| Модель               | Тип    | Найкраще для                                                   | Ліцензія | VRAM    |
| :------------------------- | :-------- | :------------------------------------------------------------------------ | :--------------- | :------ |
| ⭐**FLUX.1 Schnell** | 12B DiT   | Hero банери, UI mockups, точна типографіка          | Apache 2.0       | 16-24GB |
| **FLUX.1 Dev**       | 12B DiT   | Вища якість, повільніший                             | Non-commercial   | 16-24GB |
| **SDXL 1.0**         | 2.6B UNet | Найбільша екосистема LoRA (іконки, лого, 3D) | Open             | 8-12GB  |
| **SD 3.5 Large**     | 8B MMDiT  | Геометрична композиція, типографіка       | Open             | 12-16GB |

### 5.3 Генерація логотипів та SVG

| Підхід                                    | Інструмент              | Як працює                                                                               |
| :---------------------------------------------- | :-------------------------------- | :---------------------------------------------------------------------------------------------- |
| ⭐**Нативний SVG через LLM** | Qwen2.5-Coder + промт        | LLM генерує SVG XML код напряму (`<path>`, `<rect>`, `<circle>`)         |
| **Dedicated Vector Model**                | StarVector (8B)                   | Мультимодальна модель, навчена на 2M SVG файлах              |
| **Гібридний pipeline**           | FLUX.1 → RMBG → VTracer → SVGO | Растр → видалення фону → векторизація → оптимізація |
| **ControlNet + LoRA**                     | SDXL + Logo LoRA                  | Спеціалізовані LoRA для мінімалістичних лого                |

### 5.4 Мультимодальні моделі (Vision + Language)

Потрібні для: screenshot-to-code, візуальна перевірка згенерованого коду, ітеративне покращення дизайну.

| Модель               | Параметри | Для чого в сервісі                                                                     |
| :------------------------- | :----------------- | :---------------------------------------------------------------------------------------------------- |
| ⭐**Qwen2.5-VL-72B** | 72B                | Основний візуальний агент: bounding boxes, layout аналіз, CSS фікси |
| **InternVL 2.5-78B** | 78B                | OCR, парсинг складних UI layouts                                                       |
| **MiniCPM-V 2.6**    | 8B                 | Швидка локальна верифікація на consumer GPU                                |
| **Pixtral 12B**      | 12B                | Порівняння дизайнів side-by-side                                                    |

### 5.5 Model Serving (як запускати моделі)

| Інструмент | Для чого                   | Коментар                                              |
| :------------------- | :-------------------------------- | :------------------------------------------------------------ |
| ⭐**vLLM**     | LLM inference                     | PagedAttention, continuous batching, OpenAI-compatible API    |
| **ComfyUI**    | Image generation pipelines        | Візуальний workflow builder для FLUX/SDXL        |
| **Ollama**     | Локальна розробка | Простий запуск моделей для dev/testing |
| **LiteLLM**    | Unified proxy                     | Один API для всіх моделей (local + cloud)   |

---

## 6. Open-Source репозиторії для підсилення

### Ключові репозиторії, які можна інтегрувати або використати як основу

| Репозиторій                                                      | ⭐ Stars | Що дає твоєму проєкту                                                                                                                  |
| :-------------------------------------------------------------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[bolt.diy](https://github.com/stackblitz-labs/bolt.diy)**            | 15k+     | Open-source Bolt.new — "Bring Your Own LLM", WebContainer, Vercel AI SDK.**Найближчий аналог для chat+preview частини** |
| **[screenshot-to-code](https://github.com/abi/screenshot-to-code)**    | 50k+     | Конвертація скріншотів → HTML/React/Tailwind. Можна інтегрувати як фічу                                      |
| **[openui](https://github.com/wandb/openui)**                          | 18k+     | Real-time генерація UI з live preview. Підтримка Ollama                                                                               |
| **[open-canvas](https://github.com/langchain-ai/open-canvas)**         | 5k+      | Chat + editable canvas workspace на LangGraph.**Дуже близька архітектура до твоєї ідеї**                        |
| **[openv0](https://github.com/myriade-ai/open-v0)**                    | 3k+      | Open-source v0.dev — генерація shadcn/ui компонентів                                                                                |
| **[penpot](https://github.com/penpot/penpot)**                         | 35k+     | Open-source Figma. MCP інтеграція для AI агентів                                                                                     |
| **[make-real](https://github.com/tldraw/make-real)**                   | 5k+      | tldraw canvas → sketch → working HTML через vision models                                                                                         |
| **[Design2Code](https://github.com/SALT-NLP/Design2Code)**             | 2k+      | Бенчмарк і dataset для webpage-to-code                                                                                                       |
| **[WebSight](https://huggingface.co/datasets/HuggingFaceM4/WebSight)** | —       | 2M пар HTML/Tailwind + rendered screenshots для fine-tuning                                                                                        |
| **[StarVector](https://huggingface.co/ServiceNow)**                    | —       | Мультимодальна модель для прямої генерації SVG                                                                     |
| **[VTracer](https://github.com/visioncortex/vtracer)**                 | 3k+      | Rust-based растр → вектор конвертер                                                                                                 |

### Стратегія використання

```mermaid
flowchart TD
    A["Твій AI Design Studio"] --> B["Архітектура chat+canvas<br/>← open-canvas / bolt.diy"]
    A --> C["UI Code Generation<br/>← openui / openv0"]
    A --> D["Screenshot → Code<br/>← screenshot-to-code"]
    A --> E["SVG/Logo Generation<br/>← StarVector + VTracer"]
    A --> F["Fine-tuning Data<br/>← WebSight + Design2Code"]
    A --> G["Canvas Engine<br/>← Konva.js (MIT)"]
  
    style A fill:#4CAF50,color:white
```

---

## 7. Архітектура системи

### Повна архітектура

```mermaid
flowchart TB
    subgraph Client["🖥️ Browser Client"]
        UI["React 19 + Vite + TypeScript"]
        Chat["Chat Panel<br/>Vercel AI SDK useChat()"]
        Canvas["Canvas Panel<br/>react-konva"]
        ProjectNav["Project Navigator<br/>Multi-chat sidebar"]
    end

    subgraph API["⚡ FastAPI Backend"]
        REST["REST API<br/>Projects, Chats, Auth"]
        WS["WebSocket Server<br/>Canvas real-time sync"]
        SSEEndpoint["SSE Endpoint<br/>AI response streaming"]
    end

    subgraph AI["🧠 AI Orchestration Layer"]
        Router["LangGraph Router<br/>Визначає тип запиту"]
        UIAgent["UI Agent<br/>Генерує React/HTML"]
        ImageAgent["Image Agent<br/>Генерує картинки"]
        LogoAgent["Logo Agent<br/>Генерує SVG/лого"]
        CriticAgent["Critic Agent<br/>Перевіряє якість"]
    end

    subgraph Inference["🔮 Model Inference"]
        vllm["vLLM Server<br/>Qwen2.5-Coder-32B"]
        comfy["ComfyUI<br/>FLUX.1 / SDXL"]
        vlm["VLM Server<br/>Qwen2.5-VL"]
    end

    subgraph Storage["💾 Storage"]
        PG[("PostgreSQL 16<br/>+ pgvector")]
        Redis2[("Redis")]
        MinIO[("MinIO<br/>S3-compatible")]
    end

    Chat -->|SSE| SSEEndpoint
    Canvas -->|WebSocket| WS
    ProjectNav -->|REST| REST

    SSEEndpoint --> Router
    Router -->|"UI request"| UIAgent
    Router -->|"Image request"| ImageAgent
    Router -->|"Logo request"| LogoAgent

    UIAgent --> vllm
    ImageAgent --> comfy
    LogoAgent --> vllm
    CriticAgent --> vlm

    UIAgent -->|"Generated component"| CriticAgent
    CriticAgent -->|"Feedback loop"| UIAgent

    API <--> PG & Redis2 & MinIO
    comfy -->|"Save images"| MinIO
```

### AI Pipeline: від промту до елемента на canvas

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      AI GENERATION PIPELINE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. USER PROMPT                                                         │
│     "Зроби красиву hero секцію з градієнтом і кнопкою CTA"             │
│                            ↓                                            │
│  2. ROUTER (LangGraph)                                                  │
│     Класифікує: UI_COMPONENT | IMAGE | LOGO | MIXED                     │
│                            ↓                                            │
│  3. CONTEXT RETRIEVAL (RAG)                                             │
│     Витягує з pgvector: дизайн-токени проєкту,                          │
│     попередні елементи, стиль-гайд                                      │
│                            ↓                                            │
│  4. STRUCTURED GENERATION                                               │
│     Qwen2.5-Coder-32B генерує JSON:                                     │
│     {                                                                    │
│       "type": "component",                                               │
│       "html": "<section class='bg-gradient-to-r...'>...</section>",      │
│       "css": "...",                                                      │
│       "preview_width": 800,                                              │
│       "preview_height": 400                                              │
│     }                                                                    │
│                            ↓                                            │
│  5. VALIDATION & RENDERING                                              │
│     - Парсинг через Babel/Tree-sitter                                   │
│     - Рендеринг через Playwright (headless)                             │
│     - Скріншот → Qwen2.5-VL перевіряє якість                           │
│                            ↓                                            │
│  6. CANVAS PLACEMENT                                                    │
│     Елемент з'являється на canvas через WebSocket                       │
│     Користувач може drag & drop, resize, edit                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Вартість та безкоштовні рішення

### Чи можна побудувати повністю безкоштовно?

> [!WARNING]
> **Майже.** Весь софт — безкоштовний (open-source). Єдина реальна витрата — **GPU для inference AI моделей**. Але є стратегії мінімізації.

### Повний breakdown

| Компонент                   | Вартість          | Рішення                           |
| :----------------------------------- | :------------------------ | :--------------------------------------- |
| Frontend (React, Konva.js, Tailwind) | ✅\$0                     | Все MIT/open-source                   |
| Backend (FastAPI, Python)            | ✅\$0                     | Open-source                              |
| PostgreSQL + pgvector                | ✅\$0                     | Self-hosted або Supabase Free Tier    |
| Redis                                | ✅\$0                     | Self-hosted                              |
| MinIO (S3 storage)                   | ✅\$0                     | Self-hosted                              |
| LLM (Qwen2.5-Coder-32B)              | ⚠️ Потрібен GPU | Варіанти нижче ↓           |
| Image Gen (FLUX.1 Schnell)           | ⚠️ Потрібен GPU | Варіанти нижче ↓           |
| Хостинг web app               | ✅\$0                     | Vercel Free / Fly.io Free / Railway Free |

### Стратегії для GPU (від безкоштовних до дешевих)

| Стратегія                                        | Вартість                 | Підходить для                                         |
| :-------------------------------------------------------- | :------------------------------- | :---------------------------------------------------------------- |
| **Google Colab Free** (T4 GPU)                      | ✅\$0                            | Демонстрація, тестування                    |
| **Hugging Face Spaces** (ZeroGPU)                   | ✅\$0                            | Демо з обмеженнями                                |
| **Kaggle Notebooks** (T4/P100)                      | ✅\$0 (30 год/тиждень) | Бенчмарки для бакалаврської              |
| **Google Cloud Free Credits** (студент)      | ✅\$0-300                        | \$300 кредитів для студентів                  |
| **Ollama на своєму ПК** (якщо є GPU) | ✅\$0                            | Розробка з квантизованими моделями |
| **Together AI / Groq Free Tier**                    | ✅\$0 (лімітований)   | MVP з API-доступом                                       |
| **RunPod Serverless**                               | ~\$0.0002/сек                 | Коли потрібно масштабування              |
| **Fal.ai** (FLUX.1 images)                          | ~\$0.003-0.02/image              | Генерація картинок через API                |

> [!TIP]
> **Для бакалаврської роботи:** Використовуй **Ollama** для локальної розробки (Qwen2.5-Coder-7B квантизована на 8GB VRAM), а для демонстрації — **Together AI / Groq free tier** або **Google Cloud студентські кредити**.

---

## 9. Прогнози на 2027 рік

### Що зміниться до захисту бакалаврської

| Тренд                                                                 | Що це означає для твого проєкту                                                                                                      |
| :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Уніфіковані мультимодальні моделі** | Одна модель буде генерувати і код, і зображення, і SVG одночасно → спрощення архітектури |
| **WebGPU/WebAssembly inference**                                     | Моделі 3B–14B зможуть працювати прямо в браузері → zero server cost для невеликих задач                 |
| **Figma Scene Graph Native AI**                                      | Моделі будуть нативно розуміти design trees → точніша генерація                                                    |
| **W3C Design Tokens стандарт**                               | Моделі будуть pre-trained на стандартних дизайн-токенах → краща консистентність                      |
| **Агентні системи**                                    | AI зможе автономно генерувати multi-page сайти за 30 секунд                                                               |
| **Дешевший GPU inference**                                   | Ціни на GPU продовжать падати; квантизація стане ще ефективнішою                                           |
| **Кращі open-source моделі**                              | Qwen3, Llama 4, DeepSeek-V4+ — будуть ще потужнішими і ефективнішими                                                         |

> [!NOTE]
> **Важливо:** До 2027 року open-source моделі, ймовірно, зрівняються з поточними комерційними (GPT-4o, Claude 3.5). Це означає, що твій сервіс з open-source моделями буде працювати на рівні поточних платних аналогів.

---

## 10. Рекомендації для бакалаврської роботи

### Наукова складова

Бакалаврська робота потребує не тільки реалізації, а й **наукового внеску**. Ось можливі напрямки:

#### Варіант A: Порівняльний аналіз AI моделей для UI генерації

- Порівняти Qwen2.5-Coder vs DeepSeek-V3 vs Llama 3.3 vs StarCoder2
- Метрики: якість CSS, адаптивність, accessibility (WCAG), час генерації
- Бенчмарк на Design2Code dataset
- **Наукова цінність:** Систематичний порівняльний аналіз з кількісними метриками

#### Варіант B: Архітектура multi-agent AI системи для дизайну

- Дослідити оптимальну декомпозицію: Router → Generator → Critic → Fixer
- Порівняти single-agent vs multi-agent pipeline
- Виміряти вплив visual verification loop на якість
- **Наукова цінність:** Архітектурний внесок в область AI-driven design

#### Варіант C: RAG для дизайн-систем

- Як контекст дизайн-системи (токени, компоненти) впливає на якість генерації
- Порівняти: без RAG vs з RAG vs з fine-tuning
- **Наукова цінність:** Практичне застосування RAG в нестандартній області

### Структура бакалаврської роботи (орієнтовна)

```
1. Вступ
   - Актуальність AI-driven web design
   - Мета та задачі дослідження

2. Аналітичний огляд
   - Існуючі AI design tools (комерційні та open-source)
   - Огляд LLM для генерації коду
   - Огляд генеративних моделей для зображень

3. Проєктування системи
   - Архітектура (діаграми, data flow)
   - Вибір технічного стеку (обґрунтування)
   - AI pipeline (Router → Generator → Critic)
   - Модель даних

4. Реалізація
   - Frontend: Chat + Canvas
   - Backend: API + AI Orchestration
   - Інтеграція AI моделей
   - Ключові алгоритми та рішення

5. Експериментальне дослідження
   - Методологія оцінки якості генерації
   - Порівняння моделей (таблиці, графіки)
   - Бенчмарки продуктивності
   - Юзабіліті тестування

6. Висновки та перспективи
```

### Що включити в MVP (мінімальний обсяг для захисту)

> [!IMPORTANT]
> **Не намагайся зробити все одразу.** Ось пріоритети для MVP:

| Пріоритет | Функція                                                  | Складність |
| :----------------- | :-------------------------------------------------------------- | :------------------- |
| 🔴 Must            | Chat з AI (один промт → відповідь)          | Низька         |
| 🔴 Must            | Canvas з drag & drop елементів                        | Середня       |
| 🔴 Must            | AI генерація UI-компонентів (HTML/Tailwind) | Середня       |
| 🔴 Must            | Мульти-проєкт, мульти-чат                  | Низька         |
| 🟡 Should          | AI генерація зображень                        | Середня       |
| 🟡 Should          | AI генерація логотипів/SVG                    | Середня       |
| 🟡 Should          | Streaming відповідей (SSE)                            | Низька         |
| 🟢 Nice            | Visual verification loop (VLM перевірка)               | Висока         |
| 🟢 Nice            | Collaborative editing (multiplayer)                             | Висока         |
| 🟢 Nice            | Export to Figma / HTML файл                                 | Середня       |

---

## 11. Дорожня карта розробки

### Орієнтовний таймлайн (6 місяців до захисту)

```mermaid
gantt
    title Дорожня карта AI Design Studio
    dateFormat  YYYY-MM
    axisFormat  %b %Y

    section Дослідження
    Огляд літератури та аналогів     :done, research, 2026-09, 2026-10
    Вибір моделей та бенчмарки       :active, bench, 2026-10, 2026-11

    section MVP розробка
    Backend API + DB                 :backend, 2026-11, 2026-12
    Chat UI + AI інтеграція          :chat, 2026-11, 2026-12
    Canvas (Konva.js) + Drag&Drop    :canvas, 2026-12, 2027-01
    AI UI Generation pipeline        :aigen, 2027-01, 2027-02
    Image & Logo generation          :imggen, 2027-02, 2027-03

    section Фіналізація
    Експерименти та бенчмарки        :experiments, 2027-03, 2027-04
    Написання тексту роботи          :writing, 2027-03, 2027-05
    Тестування та полірування        :polish, 2027-04, 2027-05
    Захист                           :milestone, defense, 2027-06, 0d
```

---

## 12. Тема бакалаврської роботи — варіанти назв та нотатки для викладача

### Варіанти офіційної назви теми

> [!IMPORTANT]
> Назва теми має відображати і **технічну складову** (AI/ML, веб-технології), і **прикладну область** (дизайн, UI/UX). Нижче — варіанти від більш академічних до більш практичних.

#### 🎓 Академічні (класичний стиль)

| № | Назва теми (українською)                                                                                                                                                                | Акцент                                                                                     |
| :- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| 1  | Розробка веб-сервісу автоматизованого проєктування інтерфейсів користувача на основі великих мовних моделей | Класична, нейтральна, безпечна для будь-якої комісії |
| 2  | Дослідження та реалізація системи генерації UI-компонентів з використанням методів штучного інтелекту               | Наголос на дослідницькій складовій                                |
| 3  | Архітектура та реалізація інтелектуальної системи автоматизованої генерації веб-дизайну                                      | Наголос на архітектурі                                                       |
| 4  | Розробка платформи для AI-асистованого веб-дизайну з використанням мультиагентного підходу                                    | Якщо робити multi-agent pipeline                                                       |
| 5  | Порівняльний аналіз та інтеграція open-source LLM для задач генерації коду інтерфейсів користувача                                 | Наголос на порівняльному дослідженні моделей             |

#### 💡 Сучасні (з акцентом на технології)

| № | Назва теми (українською)                                                                                                                                                                     | Акцент                                                      |
| :- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| 6  | Розробка AI Design Studio — інтерактивного веб-сервісу генерації дизайну на базі LLM та генеративних моделей                         | Продуктовий підхід                               |
| 7  | Проєктування та реалізація системи інтелектуальної генерації веб-інтерфейсів з інтерактивним Canvas-редактором      | Наголос на Canvas + AI                                   |
| 8  | Застосування методів Retrieval-Augmented Generation (RAG) для генерації UI-компонентів на основі дизайн-систем                                     | Вузький, але сильний науковий фокус |
| 9  | Розробка системи перетворення текстових описів у веб-інтерфейси з використанням відкритих генеративних моделей | Text-to-UI фокус                                             |
| 10 | Інтелектуальна система підтримки веб-дизайну на основі оркестрації AI-моделей генерації коду та зображень              | Оркестрація як ключове слово             |

#### 🌐 Англійською (якщо кафедра дозволяє)

| № | Назва теми (англійською)                                                         | Акцент                  |
| :- | :--------------------------------------------------------------------------------------------------- | :---------------------------- |
| 11 | AI-Powered Web Design Studio: Architecture and Implementation of an LLM-Based UI Generation Platform | Повна назва         |
| 12 | Design-to-Code: A Multi-Agent System for Automated Web Interface Generation Using Open-Source LLMs   | Multi-agent + open-source     |
| 13 | Text-to-UI: Leveraging Large Language Models and Generative AI for Automated Web Design              | Text-to-UI концепція |

---

### 📋 Нотатки для викладача (наукового керівника)

> [!NOTE]
> Цей блок — підказки та аргументи, які допоможуть **пояснити викладачу** суть проєкту, його актуальність та наукову цінність. Можна використовувати при обговоренні теми.

#### Що це за проєкт простими словами

Студент розробляє **веб-платформу**, де користувач через чат-інтерфейс (як ChatGPT) описує бажаний дизайн, а система на основі AI автоматично генерує:

- **UI-компоненти** (кнопки, форми, секції) у вигляді HTML/CSS коду
- **Зображення** (банери, фони) через генеративні моделі
- **Логотипи та іконки** у векторному форматі (SVG)

Згенеровані елементи з'являються на інтерактивному полотні (Canvas), де їх можна перетягувати, масштабувати та компонувати у готовий макет.

#### Чому це актуально (аргументи для комісії)

1. **Тренд індустрії** — Figma (куплена Adobe за $20 млрд) впровадила AI-функції у 2025; всі великі гравці (Canva, Framer, Wix) інтегрують AI у дизайн-інструменти
2. **Наукова новизна** — порівняльний аналіз open-source LLM (Qwen, DeepSeek, Llama) для задач UI-генерації **ще не проводився систематично** в українській академічній літературі
3. **Практична цінність** — готовий MVP можна використовувати як реальний інструмент для швидкого прототипування
4. **Міждисциплінарність** — проєкт поєднує: ML/AI, веб-розробку, UX/UI дизайн, системну архітектуру

#### Наукова складова (що досліджується)

| Дослідницький компонент                  | Опис                                                                                                                       | Метод                                                                  |
| :------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| **Порівняльний аналіз моделей** | Qwen2.5-Coder vs DeepSeek-V3 vs Llama 3.3 для генерації UI                                                         | Кількісні метрики (якість CSS, accessibility, час) |
| **Multi-agent vs Single-agent**                          | Чи покращує розділення на агентів (Router → Generator → Critic) якість генерації | A/B тестування pipeline                                           |
| **Вплив RAG**                                       | Як контекст дизайн-системи впливає на консистентність                           | Порівняння з/без RAG                                          |
| **Бенчмаркінг**                               | Оцінка на Design2Code dataset                                                                                          | Стандартизовані метрики                               |

#### Технічний рівень роботи

> [!TIP]
> **Для викладача:** Цей проєкт демонструє компетенції рівня **Junior-Middle розробника** в галузі AI/ML та Full-Stack:
>
> - **Backend:** Python (FastAPI), PostgreSQL, Redis, WebSocket/SSE
> - **Frontend:** React 19, HTML5 Canvas (Konva.js), State Management
> - **AI/ML:** Інференс LLM (vLLM/Ollama), prompt engineering, structured output, RAG
> - **DevOps:** Docker, GPU-інстанси, оптимізація моделей (квантизація)
> - **Наукова методологія:** Бенчмаркінг, порівняльний аналіз, метрики якості

#### Що відрізняє від курсової / типової роботи

```
Типова бакалаврська (CRUD):          Цей проєкт:
────────────────────────────         ─────────────────────────
✗ Стандартний веб-додаток             ✓ AI-driven система
✗ Без наукової новизни                ✓ Порівняльне дослідження моделей
✗ REST API + React (базовий)          ✓ AI orchestration + Canvas + streaming
✗ Немає що показати на захисті        ✓ Live demo: написав промт → отримав дизайн
✗ Повторює існуючі проєкти            ✓ Унікальна комбінація open-source AI
```

#### Можливі питання комісії та відповіді

| Питання                                             | Відповідь                                                                                                                                                                                                                                                                                 |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| «Яка наукова новизна?»                  | Систематичний порівняльний аналіз open-source LLM для UI-генерації з кількісними метриками. Такого дослідження в українських джерелах немає.                                             |
| «Чим це відрізняється від ChatGPT?» | ChatGPT генерує код у текстовому вікні. Наша система — це спеціалізований інструмент з візуальним Canvas, де результат одразу візуалізується та редагується drag&drop.     |
| «Це просто API-обгортка?»                | Ні. Система включає: multi-agent AI pipeline, інтерактивний Canvas з drag&drop, RAG для дизайн-систем, оркестрацію кількох AI-моделей (текст + зображення + SVG).                                             |
| «Чому open-source, а не GPT-4?»                   | 1) Безкоштовно та без залежності від API; 2) Можна досліджувати та порівнювати моделі; 3) Повний контроль над інференсом; 4) Наукова цінність — порівняльний аналіз. |
| «Де наукова частина?»                    | Розділ "Експериментальне дослідження": бенчмарки моделей, метрики якості CSS/HTML, порівняльні таблиці, графіки.                                                                                            |

#### Рекомендовані ключові слова для роботи

```
Українською: штучний інтелект, великі мовні моделі, генерація коду,
веб-дизайн, інтерфейс користувача, мультиагентна система,
генеративні моделі, open-source, автоматизація проєктування

Англійською: artificial intelligence, large language models (LLM),
code generation, web design, user interface, multi-agent system,
generative AI, open-source, design automation, text-to-UI
```

## 13. Як зробити проєкт на рівні Senior + Бібліотека шаблонів та компонентів

> [!IMPORTANT]
> Цей розділ описує, як перетворити бакалаврський MVP у **production-grade систему рівня Senior/Lead**, а також детально розкриває концепцію **Template & Component Library** — функціоналу, який підніме проєкт на принципово інший рівень.

---

### 🏆 Що відрізняє Junior/Mid/Senior рівень реалізації

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    РІВНІ РЕАЛІЗАЦІЇ ПРОЄКТУ                            │
├─────────────────┬───────────────────┬────────────────────────────────────┤
│   🟢 JUNIOR     │   🟡 MID          │   🔴 SENIOR                       │
│                 │                   │                                    │
│ • Один промт →  │ • Multi-turn чат  │ • Multi-agent pipeline            │
│   одна відповідь│ • Streaming (SSE) │ • Visual verification loop (VLM)  │
│ • Статичний HTML│ • Responsive CSS  │ • Self-healing code generation     │
│ • Без кешування │ • Redis cache     │ • Distributed cache + CDN         │
│ • console.log   │ • Структуровані   │ • OpenTelemetry + Grafana          │
│   дебагінг      │   логи (JSON)     │ • Distributed tracing             │
│ • Без тестів    │ • Unit тести      │ • E2E + visual regression tests   │
│ • Один юзер     │ • Auth + сесії    │ • RBAC + team workspaces          │
│ • SQLite        │ • PostgreSQL      │ • PG + Redis + S3 + Vector DB     │
│ • Синхронний    │ • Async FastAPI    │ • Event-driven + message queue    │
│ • Hardcoded     │ • Config файли    │ • Feature flags + A/B testing     │
│   конфігурація  │                   │ • Template & Component Library    │
└─────────────────┴───────────────────┴────────────────────────────────────┘
```

---

### 🔧 Деталізація: Як піднятися до Senior рівня

#### 1. Архітектура: від монолітку до Event-Driven

**Junior:**

```python
# Все в одному endpoint
@app.post("/generate")
def generate(prompt: str):
    result = model.generate(prompt)
    return result
```

**Senior:**

```python
# Event-driven з чергами задач
@app.post("/generate")
async def generate(request: GenerateRequest):
    # 1. Валідація через Pydantic v2
    # 2. Rate limiting (Redis + sliding window)
    # 3. Публікація задачі в чергу (Celery/ARQ/Dramatiq)
    job = await task_queue.enqueue(
        "ai.generate_ui",
        payload=request.model_dump(),
        priority=request.user.tier.priority,
        timeout=120,
        retry_policy=RetryPolicy(max_retries=3, backoff="exponential")
    )
    # 4. Streaming результату через SSE
    return EventSourceResponse(stream_job_updates(job.id))
```

```mermaid
graph LR
    A[Client] -->|REST/WS| B[API Gateway]
    B -->|Auth + Rate Limit| C[FastAPI]
    C -->|Pub/Sub| D[Redis Streams]
    D -->|Consume| E[AI Worker Pool]
    E -->|Result| F[Redis Cache]
    F -->|SSE/WS| A
    E -->|Store| G[(PostgreSQL)]
    E -->|Assets| H[(S3/MinIO)]
    E -->|Embeddings| I[(Vector DB)]
  
    style B fill:#ff6b6b,color:#fff
    style E fill:#4ecdc4,color:#fff
    style I fill:#45b7d1,color:#fff
```

#### 2. Observability Stack (моніторинг як у FAANG)

| Компонент         | Junior                           | Senior                                                                                |
| :------------------------- | :------------------------------- | :------------------------------------------------------------------------------------ |
| **Логи**         | `print()` / `logging.info()` | Structured JSON logs → Loki/ELK                                                      |
| **Метрики**   | Нема                         | Prometheus + custom метрики (latency p50/p95/p99, token usage, cache hit rate) |
| **Трейсинг** | Нема                         | OpenTelemetry → Jaeger (trace кожного AI pipeline кроку)                 |
| **Дашборди** | Нема                         | Grafana дашборди: AI performance, system health, бізнес метрики  |
| **Алерти**     | Нема                         | Alertmanager: model latency > 10s, error rate > 5%, GPU utilization > 90%             |

```python
# Senior-level tracing приклад
from opentelemetry import trace

tracer = trace.get_tracer("ai.pipeline")

async def generate_ui(prompt: str):
    with tracer.start_as_current_span("ui_generation") as span:
        span.set_attribute("prompt.length", len(prompt))
      
        with tracer.start_as_current_span("routing"):
            agent = await router.classify(prompt)  # 50ms
          
        with tracer.start_as_current_span("generation"):
            code = await agent.generate(prompt)     # 3-8s
            span.set_attribute("tokens.output", len(code))
          
        with tracer.start_as_current_span("validation"):
            score = await critic.evaluate(code)     # 1-2s
            span.set_attribute("quality.score", score)
          
        with tracer.start_as_current_span("fix_loop"):
            if score < 0.8:
                code = await fixer.improve(code)    # 2-4s
  
    return code
```

#### 3. Тестування: від «воно працює» до «воно гарантовано працює»

| Тип тестів         | Що тестуємо                                                                        | Інструменти       |
| :-------------------------- | :------------------------------------------------------------------------------------------- | :--------------------------- |
| **Unit**              | Окремі функції (парсинг, валідація, утиліти)             | pytest, pytest-asyncio       |
| **Integration**       | API endpoints, DB queries, Redis cache                                                       | testcontainers-python, httpx |
| **E2E**               | Повний user flow: промт → Canvas                                                 | Playwright                   |
| **Visual Regression** | Скріншоти згенерованих UI не зламались                       | Playwright + pixelmatch      |
| **AI Quality**        | Якість генерації не деградувала після змін моделі | Custom benchmark suite       |
| **Load**              | API витримує N concurrent users                                                      | Locust / k6                  |
| **Contract**          | API schema не зламалась                                                           | Schemathesis                 |

```python
# Visual regression test приклад
async def test_generated_hero_section():
    result = await ai_pipeline.generate("Create a hero section with gradient")
  
    # Рендеримо в headless browser
    screenshot = await playwright_render(result.html, result.css)
  
    # Порівнюємо з baseline
    diff = pixelmatch(screenshot, baseline="hero_section_baseline.png")
    assert diff.mismatch_percentage < 2.0  # Менше 2% відмінностей
```

#### 4. Security: як у production

| Аспект                 | Реалізація                                                                |
| :--------------------------- | :---------------------------------------------------------------------------------- |
| **Auth**               | JWT + refresh tokens, OAuth 2.0 (Google, GitHub)                                    |
| **Rate Limiting**      | Redis sliding window: 10 req/min free, 100 req/min pro                              |
| **Input Sanitization** | Prompt injection protection, HTML sanitization (bleach/DOMPurify)                   |
| **CORS**               | Strict origin whitelist                                                             |
| **CSP**                | Content Security Policy headers для Canvas                                       |
| **Secrets**            | HashiCorp Vault або AWS Secrets Manager, не .env файли                    |
| **Audit Log**          | Кожна AI-генерація логується з user_id, prompt, result_hash |
| **GDPR**               | Data export, right to delete, prompt anonymization                                  |

#### 5. Performance Optimization

```
┌─────────────────────────────────────────────────────────────────┐
│                   PERFORMANCE LAYERS                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  L1: Browser Cache ──── Static assets, font files (∞ cache)    │
│          ↓                                                      │
│  L2: CDN ───────────── Generated images, SVG assets             │
│          ↓                                                      │
│  L3: Redis Cache ────── Repeated prompts (semantic hash)        │
│          ↓                  Similar prompt → cached result       │
│  L4: Vector DB ─────── RAG context (pre-computed embeddings)    │
│          ↓                                                      │
│  L5: Model Cache ────── vLLM KV-cache, prefix caching           │
│          ↓                                                      │
│  L6: GPU Optimization ─ Quantization, batching, speculative    │
│                          decoding                               │
│                                                                 │
│  🎯 Target: First token < 500ms, Full response < 5s            │
└─────────────────────────────────────────────────────────────────┘
```

**Semantic Caching (Senior-level фіча):**

```python
async def generate_with_cache(prompt: str):
    # Обчислюємо embedding промту
    embedding = await embed_model.encode(prompt)
  
    # Шукаємо семантично схожий промт у кеші
    cached = await vector_db.search(
        embedding, 
        threshold=0.95,  # 95% схожість
        collection="prompt_cache"
    )
  
    if cached:
        metrics.cache_hit.inc()
        return cached.result  # Instant response!
  
    # Генеруємо новий результат
    result = await ai_pipeline.generate(prompt)
  
    # Зберігаємо в кеш
    await vector_db.upsert(embedding, result, ttl=86400)
    return result
```

#### 6. CI/CD Pipeline

```mermaid
graph LR
    A[Git Push] --> B[GitHub Actions]
    B --> C{Lint + Type Check}
    C -->|Pass| D[Unit Tests]
    C -->|Fail| X[❌ Block]
    D --> E[Integration Tests]
    E --> F[Build Docker]
    F --> G[AI Quality Benchmark]
    G -->|Score > 0.75| H[Deploy Staging]
    G -->|Score < 0.75| X
    H --> I[E2E + Visual Tests]
    I -->|Pass| J[Deploy Production]
    I -->|Fail| X
    J --> K[Smoke Tests]
    K --> L[✅ Done]
  
    style X fill:#ff4444,color:#fff
    style L fill:#00c851,color:#fff
```

---

### 📚 Бібліотека шаблонів та компонентів (Template & Component Library)

> [!TIP]
> Це **killer feature**, яка перетворює проєкт із простого AI-чату у повноцінну **дизайн-платформу**. Жоден з конкурентів (v0.dev, Bolt.new) не має такого функціоналу в повному обсязі.

#### Концепція

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    TEMPLATE & COMPONENT LIBRARY                          │
│                                                                          │
│  ┌─────────────┐   ┌─────────────────────────────────────────────────┐  │
│  │  🌐 ДЖЕРЕЛА │   │              📚 БІБЛІОТЕКА                      │  │
│  │             │   │                                                 │  │
│  │ ┌─────────┐ │   │  ┌───────────────────────────────────────────┐  │  │
│  │ │Shadcn UI│─┼──▶│  │ 🏗️ ПОВНІ ШАБЛОНИ (Full Page Templates)   │  │  │
│  │ └─────────┘ │   │  │                                           │  │  │
│  │ ┌─────────┐ │   │  │  Landing Page    Dashboard    E-commerce  │  │  │
│  │ │ Chakra  │─┼──▶│  │  Blog            Portfolio    SaaS        │  │  │
│  │ └─────────┘ │   │  └───────────────────────────────────────────┘  │  │
│  │ ┌─────────┐ │   │                                                 │  │
│  │ │ daisyUI │─┼──▶│  ┌───────────────────────────────────────────┐  │  │
│  │ └─────────┘ │   │  │ 🧩 КОМПОНЕНТИ (Individual Components)     │  │  │
│  │ ┌─────────┐ │   │  │                                           │  │  │
│  │ │ Flowbite│─┼──▶│  │  Hero    Card    Navbar    Footer    Form │  │  │
│  │ └─────────┘ │   │  │  Table   Modal   Sidebar   Pricing  CTA  │  │  │
│  │ ┌─────────┐ │   │  └───────────────────────────────────────────┘  │  │
│  │ │Aceternity│─┼──▶│                                                │  │
│  │ └─────────┘ │   │  ┌───────────────────────────────────────────┐  │  │
│  │ ┌─────────┐ │   │  │ 🎨 СЕКЦІЇ (Page Sections)                 │  │  │
│  │ │ MagicUI │─┼──▶│  │                                           │  │  │
│  │ └─────────┘ │   │  │  Testimonials  Features  FAQ  Stats       │  │  │
│  │ ┌─────────┐ │   │  │  Team          Gallery   Blog  Contact    │  │  │
│  │ │Community│─┼──▶│  └───────────────────────────────────────────┘  │  │
│  │ │Templates│ │   │                                                 │  │
│  │ └─────────┘ │   └─────────────────────────────────────────────────┘  │
│  └─────────────┘                                                         │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐   │
│  │                    👤 USER WORKFLOW                                │   │
│  │                                                                   │   │
│  │  Browse Library ──▶ Preview ──▶ ❤️ Save to Favorites ──▶          │   │
│  │                                                                   │   │
│  │  ──▶ 📎 Drag to Chat as Reference ──▶ AI generates similar ──▶   │   │
│  │                                                                   │   │
│  │  ──▶ ✏️ Edit on Canvas ──▶ 💾 Save as Custom Template             │   │
│  └───────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

#### Джерела шаблонів та компонентів (API інтеграції)

> [!NOTE]
> Нижче — реальні джерела, з яких можна стягувати шаблони. Більшість мають API або структуровані дані, які можна парсити.

| Джерело                                            | Тип контенту                             | Як інтегрувати                         | Ліцензія                            |
| :-------------------------------------------------------- | :-------------------------------------------------- | :-------------------------------------------------- | :------------------------------------------ |
| **[shadcn/ui](https://ui.shadcn.com)**               | React компоненти (Card, Dialog, Table...) | GitHub API → raw файли, є JSON registry      | MIT                                         |
| **[Aceternity UI](https://ui.aceternity.com)**       | Анімовані React компоненти       | GitHub API → парсинг компонентів | MIT                                         |
| **[Magic UI](https://magicui.design)**               | Animated components                                 | GitHub API                                          | MIT                                         |
| **[Flowbite](https://flowbite.com)**                 | Tailwind компоненти (200+ штук)       | Офіційний API + npm registry               | MIT                                         |
| **[daisyUI](https://daisyui.com)**                   | Tailwind CSS компоненти                   | GitHub API + документація               | MIT                                         |
| **[Tailwind UI](https://tailwindui.com)**            | Premium шаблони (preview only)               | Парсинг preview HTML                         | Комерційна (тільки preview) |
| **[HyperUI](https://hyperui.dev)**                   | Free Tailwind компоненти                  | GitHub API → raw HTML                              | MIT                                         |
| **[Meraki UI](https://merakiui.com)**                | Tailwind компоненти                       | GitHub → JSON index                                | MIT                                         |
| **[Chakra Templates](https://chakra-templates.dev)** | Chakra UI шаблони                            | GitHub API                                          | MIT                                         |
| **[Cruip](https://cruip.com)**                       | Landing page templates                              | GitHub (free tier)                                  | MIT (free)                                  |
| **[HTML5 UP](https://html5up.net)**                  | Повні HTML шаблони сайтів         | Direct download API                                 | CC BY 3.0                                   |
| **[Colorlib](https://colorlib.com)**                 | 1000+ HTML шаблонів                         | Web scraping → index                               | Free                                        |
| **[Templatemo](https://templatemo.com)**             | HTML/CSS шаблони                             | Direct links + API                                  | Free                                        |

#### Архітектура Template Library

```mermaid
graph TB
    subgraph "Template Aggregator Service"
        A[Scheduler<br/>Cron: 1x/day] --> B[Source Crawlers]
        B --> C1[shadcn Crawler]
        B --> C2[Flowbite Crawler]
        B --> C3[Aceternity Crawler]
        B --> C4[HyperUI Crawler]
        B --> C5[HTML5UP Crawler]
      
        C1 --> D[Template Normalizer]
        C2 --> D
        C3 --> D
        C4 --> D
        C5 --> D
      
        D --> E[Metadata Extractor]
        E --> F[Screenshot Generator<br/>Playwright]
        F --> G[Embedding Generator]
    end
  
    subgraph "Storage"
        G --> H[(PostgreSQL<br/>Metadata + Index)]
        F --> I[(S3/MinIO<br/>Screenshots + Code)]
        G --> J[(Vector DB<br/>Embeddings)]
    end
  
    subgraph "API"
        K[Browse / Search / Filter] --> H
        L[Semantic Search<br/>'modern dark dashboard'] --> J
        M[Preview / Download] --> I
    end
  
    style D fill:#4ecdc4,color:#fff
    style G fill:#45b7d1,color:#fff
    style J fill:#ff6b6b,color:#fff
```

#### Модель даних

```python
# models/template.py

class TemplateCategory(str, Enum):
    FULL_PAGE = "full_page"          # Повний шаблон сайту
    SECTION = "section"              # Секція сторінки (Hero, Footer...)
    COMPONENT = "component"          # Окремий компонент (Card, Button...)
    LAYOUT = "layout"                # Layout pattern (Grid, Sidebar...)

class TemplateSource(str, Enum):
    SHADCN = "shadcn"
    FLOWBITE = "flowbite"
    ACETERNITY = "aceternity"
    MAGIC_UI = "magic_ui"
    HYPER_UI = "hyper_ui"
    HTML5UP = "html5up"
    COMMUNITY = "community"          # User-created
    AI_GENERATED = "ai_generated"    # Збережені AI-генерації

class Template(BaseModel):
    id: UUID
    name: str                        # "Modern SaaS Landing Page"
    slug: str                        # "modern-saas-landing"
    description: str
    category: TemplateCategory
    source: TemplateSource
    source_url: str                  # Оригінальне посилання
  
    # Код
    html: str
    css: str
    js: Optional[str] = None
    framework: str                   # "tailwind", "vanilla", "chakra"
  
    # Метадані
    tags: list[str]                  # ["dark", "gradient", "animated"]
    color_palette: list[str]         # ["#1a1a2e", "#16213e", "#0f3460"]
    style: str                       # "modern", "minimal", "brutalist"
    industry: Optional[str]          # "saas", "ecommerce", "portfolio"
  
    # Візуальне
    thumbnail_url: str               # Preview зображення
    screenshot_url: str              # Повний скріншот
  
    # Vectors для semantic search
    embedding: list[float]           # 768-dim vector
  
    # Статистика
    likes_count: int = 0
    uses_count: int = 0              # Скільки разів використали як reference
  
    # Timestamps
    created_at: datetime
    updated_at: datetime
    source_updated_at: datetime      # Коли оновилось в джерелі


class UserFavorite(BaseModel):
    user_id: UUID
    template_id: UUID
    folder: Optional[str] = None     # "My Landing Pages", "Card Ideas"
    notes: Optional[str] = None      # Особисті нотатки
    created_at: datetime


class UserCustomTemplate(BaseModel):
    """Шаблони, створені користувачем (збережені AI-генерації)"""
    id: UUID
    user_id: UUID
    base_template_id: Optional[UUID]  # Якщо базувався на існуючому
    name: str
    html: str
    css: str
    is_public: bool = False           # Поділитися з community
    tags: list[str]
```

#### API Endpoints

```python
# routes/templates.py

# ── Browse & Search ──────────────────────────────────────────
GET    /api/templates                          # Всі шаблони (пагінація + фільтри)
GET    /api/templates?category=component&tags=card,dark
GET    /api/templates?source=shadcn&style=modern
GET    /api/templates/search?q=modern+dark+dashboard  # Semantic search
GET    /api/templates/{id}                     # Деталі шаблону
GET    /api/templates/{id}/preview             # Live preview (iframe)
GET    /api/templates/{id}/code                # Отримати код (HTML/CSS/JS)

# ── Favorites ────────────────────────────────────────────────
GET    /api/me/favorites                       # Мої збережені
POST   /api/me/favorites                       # Додати в обране
DELETE /api/me/favorites/{template_id}         # Видалити з обраного
PATCH  /api/me/favorites/{template_id}         # Оновити (folder, notes)

# ── User Templates ───────────────────────────────────────────
GET    /api/me/templates                       # Мої створені шаблони
POST   /api/me/templates                       # Зберегти AI-генерацію як шаблон
PATCH  /api/me/templates/{id}                  # Редагувати
DELETE /api/me/templates/{id}                  # Видалити
POST   /api/me/templates/{id}/publish          # Опублікувати в community

# ── AI Integration ───────────────────────────────────────────
POST   /api/chat/generate-with-reference       # Генерація з шаблоном як reference
       # Body: { "prompt": "...", "reference_template_id": "uuid" }
POST   /api/templates/{id}/variations          # AI генерує варіації шаблону
POST   /api/templates/suggest                  # AI рекомендує шаблони під промт
```

#### UX Flow: Як це виглядає для користувача

```
┌─────────────────────────────────────────────────────────────────────────┐
│  AI Design Studio                                          [👤] [⚙️]  │
├──────────┬──────────────────────────────────────────────────────────────┤
│          │                                                              │
│ 📁 Chats │  ┌─ TEMPLATE LIBRARY ──────────────────────────────────────┐ │
│          │  │                                                          │ │
│ Проєкт 1 │  │  🔍 Search: "modern card with hover effect"             │ │
│  Chat 1  │  │                                                          │ │
│  Chat 2  │  │  [All] [Components] [Sections] [Full Pages] [My Saved]  │ │
│          │  │                                                          │ │
│ ─────── │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │ │
│          │  │  │ ████████ │  │ ████████ │  │ ████████ │  │ ███████ │ │ │
│ 📚Library│  │  │ █ Card █ │  │ █ Card █ │  │ █ Card █ │  │ █ Card█ │ │ │
│  ← ТУТ  │  │  │ ████████ │  │ ████████ │  │ ████████ │  │ ███████ │ │ │
│          │  │  │ ──────── │  │ ──────── │  │ ──────── │  │ ─────── │ │ │
│          │  │  │ Glassmor-│  │ Dark Gra-│  │ Minimal  │  │ Neumor- │ │ │
│          │  │  │ phism    │  │ dient    │  │ Clean    │  │ phism   │ │ │
│          │  │  │          │  │          │  │          │  │         │ │ │
│          │  │  │ shadcn   │  │ Aceter.  │  │ Flowbite │  │ Custom  │ │ │
│          │  │  │ ❤️ 234   │  │ ❤️ 189   │  │ ❤️ 156   │  │ ❤️ 12   │ │ │
│          │  │  │[Preview] │  │[Preview] │  │[Preview] │  │[Preview]│ │ │
│          │  │  │[Use ▶️]  │  │[Use ▶️]  │  │[Use ▶️]  │  │[Use ▶️] │ │ │
│          │  │  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │ │
│          │  │                                                          │ │
│          │  └──────────────────────────────────────────────────────────┘ │
│          │                                                              │
│          │  ─── Або drag шаблон прямо в чат: ───                       │
│          │                                                              │
│          │  ┌─ CHAT ──────────────────────────────────────────────────┐ │
│          │  │                                                          │ │
│          │  │  You: Зроби мені щось схоже на цю картку, але з         │ │
│          │  │       градієнтом і для e-commerce продукту               │ │
│          │  │       📎 [Glassmorphism Card - shadcn] ← reference       │ │
│          │  │                                                          │ │
│          │  │  AI: Ось ваша картка в стилі glassmorphism для           │ │
│          │  │      e-commerce! Я зберіг структуру оригіналу,           │ │
│          │  │      але додав градієнт та ціну/рейтинг...               │ │
│          │  │      [Елемент додано на Canvas →]                         │ │
│          │  │                                                          │ │
│          │  └──────────────────────────────────────────────────────────┘ │
└──────────┴──────────────────────────────────────────────────────────────┘
```

#### Як працює "Reference в промті" (технічна реалізація)

```python
# services/reference_generation.py

async def generate_with_reference(
    prompt: str, 
    reference_template_id: UUID,
    creativity: float = 0.7  # 0 = точна копія, 1 = повна свобода
):
    # 1. Отримуємо шаблон-reference
    template = await template_repo.get(reference_template_id)
  
    # 2. Аналізуємо стиль reference
    style_analysis = await analyze_template_style(template)
    # → { colors: [...], layout: "grid", style: "glassmorphism", 
    #     spacing: "relaxed", typography: "modern" }
  
    # 3. Формуємо enhanced промт для AI
    enhanced_prompt = f"""
    USER REQUEST: {prompt}
  
    REFERENCE TEMPLATE (use as style inspiration, creativity level: {creativity}):
    - Style: {style_analysis.style}
    - Color palette: {style_analysis.colors}
    - Layout pattern: {style_analysis.layout}
    - Typography: {style_analysis.typography}
    - Key CSS patterns: {style_analysis.css_patterns}
  
    REFERENCE CODE:
    ```html
    {template.html}
    ```
    ```css
    {template.css}
    ```
  
    INSTRUCTIONS:
    - Use the reference as INSPIRATION, not a direct copy
    - Adapt the style to match the user's specific request
    - Maintain the visual quality level of the reference
    - Creativity level {creativity}: {'closely follow the reference style' 
      if creativity < 0.3 else 'use reference as loose inspiration'}
    """
  
    # 4. Генеруємо через AI pipeline
    result = await ai_pipeline.generate(enhanced_prompt)
  
    # 5. Зберігаємо зв'язок для аналітики
    await analytics.track_reference_usage(
        template_id=reference_template_id,
        prompt=prompt,
        result_quality=result.quality_score
    )
  
    return result
```

#### Crawler приклад (shadcn/ui)

```python
# crawlers/shadcn_crawler.py

class ShadcnCrawler:
    """Стягує компоненти з shadcn/ui через GitHub API"""
  
    REGISTRY_URL = "https://ui.shadcn.com/registry"
    GITHUB_RAW = "https://raw.githubusercontent.com/shadcn-ui/ui/main"
  
    async def crawl(self) -> list[TemplateData]:
        templates = []
      
        # 1. Отримуємо реєстр компонентів
        registry = await self.fetch_json(f"{self.REGISTRY_URL}/index.json")
      
        for component in registry:
            # 2. Завантажуємо код компонента
            code = await self.fetch_component_code(component["name"])
          
            # 3. Конвертуємо React → HTML/CSS для preview
            html, css = await self.react_to_html(code)
          
            # 4. Генеруємо скріншот
            screenshot = await self.take_screenshot(html, css)
          
            # 5. Генеруємо embedding для semantic search
            description = f"{component['name']}: {component.get('description', '')}"
            embedding = await self.generate_embedding(description + html)
          
            templates.append(TemplateData(
                name=component["name"],
                source=TemplateSource.SHADCN,
                category=TemplateCategory.COMPONENT,
                html=html,
                css=css,
                screenshot=screenshot,
                embedding=embedding,
                tags=self.extract_tags(component),
                source_url=f"https://ui.shadcn.com/docs/components/{component['name']}"
            ))
      
        return templates
  
    async def react_to_html(self, react_code: str) -> tuple[str, str]:
        """Конвертує React JSX у чистий HTML/CSS для preview"""
        # Використовуємо AI для конвертації (або SSR)
        result = await ai_model.generate(
            f"Convert this React component to plain HTML + Tailwind CSS. "
            f"Keep the exact same visual appearance:\n{react_code}"
        )
        return result.html, result.css
```

#### Semantic Search по бібліотеці

```python
# services/template_search.py

async def search_templates(
    query: str,
    category: Optional[TemplateCategory] = None,
    style: Optional[str] = None,
    limit: int = 20
) -> list[TemplateSearchResult]:
    """
    Семантичний пошук: 'dark glassmorphism card with hover animation'
    → знаходить візуально схожі компоненти, навіть якщо слова не збігаються
    """
  
    # 1. Генеруємо embedding запиту
    query_embedding = await embed_model.encode(query)
  
    # 2. Пошук у Vector DB
    results = await vector_db.search(
        collection="templates",
        query_vector=query_embedding,
        limit=limit * 2,  # Беремо більше для пост-фільтрації
        filters={
            **({"category": category.value} if category else {}),
            **({"style": style} if style else {}),
        }
    )
  
    # 3. Re-rank результати
    reranked = await reranker.rerank(query, results, top_k=limit)
  
    return reranked
```

#### Що це дає проєкту

| Аспект                                      | Без Template Library                                            | З Template Library                                                                                    |
| :------------------------------------------------ | :----------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| **UX**                                      | Користувач починає з порожнього Canvas | Користувач бачить 1000+ готових прикладів для натхнення    |
| **Якість AI**                         | AI генерує «з голови»                              | AI має reference → генерація точніша і красивіша                         |
| **Engagement**                              | Одноразове використання                      | Користувач повертається переглядати нові шаблони           |
| **Наукова цінність**         | —                                                                 | Дослідження: як reference впливає на якість генерації (з/без) |
| **Конкурентна перевага** | Як у всіх AI-генераторів                         | Унікальна фіча — агрегатор + AI в одному                                 |
| **Community**                               | Немає                                                         | Користувачі діляться своїми шаблонами                                |
| **Портфоліо**                      | Стандартний AI-проєкт                             | Full-stack платформа з data pipeline, search, AI                                             |

#### Вплив на назву теми

> [!TIP]
> Якщо включити Template Library, можна уточнити тему бакалаврської:
>
> **«Розробка платформи AI-асистованого веб-дизайну з інтеграцією бібліотеки шаблонів та генеративних моделей»**
>
> або
>
> **«Інтелектуальна система проєктування веб-інтерфейсів на основі агрегації дизайн-шаблонів та великих мовних моделей»**
>
> Це додає ще один дослідницький вектор: **як наявність reference-шаблону впливає на якість AI-генерації** (порівняння метрик з reference та без).

---

### 📊 Підсумок: Roadmap до Senior-level проєкту

```
Phase 1 (MVP — бакалаврська):
  ✅ Chat + Canvas + AI генерація
  ✅ Базова Template Library (100-200 компонентів з 2-3 джерел)
  ✅ Favorites + drag-to-chat reference
  ✅ Базові тести + Docker

Phase 2 (Після захисту — Senior):
  🔄 Event-driven архітектура + message queue
  🔄 Full observability (OpenTelemetry + Grafana)
  🔄 Semantic caching + Vector search
  🔄 10+ джерел шаблонів + auto-update crawler
  🔄 Community templates + ratings
  🔄 CI/CD pipeline з AI quality gates
  🔄 Load testing + performance optimization

Phase 3 (Production — Lead):
  🔮 Multi-tenant з team workspaces
  🔮 Plugin system для custom AI моделей
  🔮 Real-time collaboration (multiplayer Canvas)
  🔮 Figma/Framer export + import
  🔮 Self-hosted marketplace для шаблонів
  🔮 White-label рішення для агенцій
```

## Фінальний підсумок

### Рекомендований стек (одне речення)

> **React 19 + Konva.js + FastAPI + PostgreSQL + LangGraph + Qwen2.5-Coder-32B (vLLM) + FLUX.1 Schnell + StarVector**

### Відповідь на головне питання

> [!TIP]
> **Чи вартує?** Абсолютно так. Це амбітний, актуальний, і реалістичний проєкт для бакалаврської 2027 року. Завдяки зрілій open-source екосистемі, ти не будуєш з нуля — ти **оркеструєш** потужні готові компоненти в унікальний продукт. Це саме те, що цінується і в академії, і в індустрії.
