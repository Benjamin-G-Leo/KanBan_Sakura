<div align="center">

# KanBan Sakura

**A Kanban board in a pixel-art cherry blossom garden,<br>with optional AI that breaks big tasks into small ones.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![OpenRouter](https://img.shields.io/badge/AI-bring_your_own_key-F472B6)

[**Live demo**](https://kanbansakura.vercel.app) · [**Features**](#features) · [**Quick start**](#quick-start) · [**How it works**](#how-it-works) · [**API**](#api)

<a href="https://kanbansakura.vercel.app"><img src="docs/screenshots/board.jpg" width="820" alt="The board: four columns over a pixel-art scene of cherry trees by the water"></a>

</div>

---

## About

KanBan Sakura is a sandbox for trying out new tools, and in particular for building web interfaces with AI coding agents.
The result is a working task board with a few firm rules about how work moves.

## Features

- **Four stages.** To Do → In Progress → Review → Done, each with its own colour.
- **One step at a time.** Tasks move one stage forward or back, by button or drag-and-drop. Drags that skip a stage are
  rejected, and nothing can be created directly in Done.
- **Done clears itself.** Finished tasks are removed after 24 hours, and a toast tells you, even if the app was closed.
- **Quick edits.** Click a title or description to change it. Each card has a High, Med or Low tag.
- **Looks after your eyes.** Dark mode is remembered, and the layout works on phones.

**With AI Mode on** (needs your own [OpenRouter](https://openrouter.ai) key):

- **Task breakdown** turns a task into 3–5 subtasks.
- **Smart suggestions** reads the board and gives three tips about bottlenecks, idle columns and priorities.

## Quick start

You need Node.js 20.19+ (or 22.12+) and npm.

```bash
git clone https://github.com/Benjamin-G-Leo/KanBan_Sakura.git
cd KanBan_Sakura
npm install
npm --prefix backend install
npm --prefix frontend install
npm run dev
```

The app opens on http://localhost:5173 and the API on http://localhost:3002.

**To turn on AI,** open the key settings in the header, paste your OpenRouter key and switch on **AI Mode**.

## How it works

```mermaid
flowchart LR
  U["Browser<br/>React + dnd-kit"] -->|"/api/tasks"| E["Express API"]
  U -->|"/api/ai + your key"| E
  E <--> M[("Tasks<br/>in memory")]
  E -->|"your key, per request"| O["OpenRouter<br/>free model"]
```

- **Your key stays yours.** It is kept in your browser's `localStorage` and sent with each AI request. The server never
  stores it.
- **The server enforces the rules.** Stage order and the Done timer are checked in the API, not just in the interface.
- **No timers.** Expired tasks are cleared on the next request, so it works on serverless hosting.
- **AI can fail safely.** If the model's suggestions can't be read, the backend uses built-in rules instead.

> **Tasks are kept in memory.** They reset whenever the backend restarts, and there is no database.

## Built with

| Area | Technology |
|---|---|
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, dnd-kit, Context with `useReducer` |
| **Backend** | Node.js, Express |
| **AI** | OpenRouter (`openrouter/free`) |
| **Tooling** | oxlint, concurrently |
| **Hosting** | Vercel, with the frontend and backend as separate services |

## API

| Method | Endpoint | What it does |
|---|---|---|
| `GET` | `/api/tasks` | List all tasks |
| `POST` | `/api/tasks` | Create a task: `{title, description?, status?, priority?, isAI?}` |
| `PATCH` | `/api/tasks/:id` | Update a task; `status` may move one stage only |
| `DELETE` | `/api/tasks/:id` | Delete a task |
| `GET` | `/api/tasks/expired?since=<ms>` | Tasks cleared from Done since a given time |
| `POST` | `/api/ai/breakdown` | Subtasks for `{taskId, title, description?}` |
| `POST` | `/api/ai/suggestions` | Three tips for `{boardState}` |

**Statuses:** `todo`, `in-progress`, `review`, `done`. **Priorities:** `low`, `medium`, `high`.
Invalid data returns `400`, a missing task `404`, and an AI request without a key `401`.

<details>
<summary><b>Request examples</b></summary>

```bash
# Create a task
curl -X POST http://localhost:3002/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"New feature","status":"todo","priority":"high"}'

# Break a task down
curl -X POST http://localhost:3002/api/ai/breakdown \
  -H "Content-Type: application/json" \
  -H "x-user-api-key: $OPENROUTER_API_KEY" \
  -d '{"taskId":4,"title":"Design database schema","description":"Create tables"}'
```

```json
{ "subtasks": ["List the entities", "Define the relationships", "Write the migration"] }
```

The suggestions endpoint takes the state of the board:

```json
{
  "boardState": {
    "columns": { "todo": 5, "in-progress": 0, "review": 3, "done": 2 },
    "tasks": []
  }
}
```

</details>

## Development

| Command | What it does |
|---|---|
| `npm run dev` | Run the frontend and backend together |
| `npm run dev:backend` | Backend only, on port 3002 |
| `npm run dev:frontend` | Frontend only |
| `npm run build` | Build the frontend into `frontend/dist` |
| `npm --prefix frontend run lint` | Lint with oxlint |
| `vercel dev -L` | Run both with Vercel's routing |

Running `npm run dev` inside `backend/` uses port **3001**, which is also the frontend's default when `VITE_API_URL` is
not set. To test the Done timer, shorten it: `DONE_TTL_MS=60000 npm run dev`.

| Path | What's there |
|---|---|
| [`backend/server.js`](backend/server.js) | The task API and the stage rules |
| [`backend/services/aiService.js`](backend/services/aiService.js) | The OpenRouter client |
| [`frontend/src/context/`](frontend/src/context) | App state and API sync |
| [`frontend/src/components/`](frontend/src/components) | The board, cards, dialogs and pixel-art background |
| [`vercel.json`](vercel.json) | Routes `/api/*` to the backend and everything else to the frontend |

## License

MIT

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
