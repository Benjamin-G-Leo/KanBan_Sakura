<div align="center">

<img src="frontend/public/favicon.svg" width="88" alt="Pixel-art cherry blossom">

# KanBan Sakura

**A Kanban board in a pixel-art cherry blossom garden,<br>with optional AI that breaks big tasks into small ones.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![OpenRouter](https://img.shields.io/badge/AI-bring_your_own_key-F472B6)

[**Live demo**](https://kanbansakura.vercel.app) · [**Features**](#features) · [**Quick start**](#quick-start) · [**How it works**](#how-it-works) · [**The logic**](#the-logic) · [**API**](#api)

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

## The logic

**Moving a task.** The API keeps the stages in order: `todo`, `in-progress`, `review`, `done`. When a task moves, it
subtracts the old position from the new one. Anything other than one step forward or back is refused with a `400`.

**Clearing Done.** Entering Done stamps the task with the server's time, and leaving Done removes the stamp. Before every
task request, the API deletes Done tasks older than 24 hours and notes them in a short log. The browser asks for that log
every minute and shows a toast for each one.

**Breaking a task down.** The browser sends the task and your key. The backend asks the model for JSON only, reads the reply
and returns a clean list of subtasks.

**Suggesting next steps.** The model gets the current state of the board. If its reply can't be read, fixed rules take over: for
example, more than 4 tasks in To Do, more than 3 in Review, or nothing in progress.

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **React 19** | Draws the board and cards | Each card is a component that redraws when its task changes |
| **Context + `useReducer`** | Holds the board state | One place for every change, with no extra state library |
| **dnd-kit** | Drag-and-drop | Made for sortable lists in React, with touch support |
| **Tailwind CSS 4** | Styling and dark mode | Colours and spacing stay next to the markup |
| **Vite 8** | Dev server and build | Starts fast and updates the page as you edit |
| **Express** | The task and AI API | A few routes and checks are all it needs; same language as the frontend |
| **OpenRouter** | Runs the AI model | One API with free models, using each visitor's own key |
| **Vercel** | Hosting | Serves the frontend and API from one address |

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

## What each file does

**Backend**

| File | What it does |
|---|---|
| [`server.js`](backend/server.js) | The task API: validation, stage rules, Done timer and the in-memory task list |
| [`aiRoutes.js`](backend/routes/aiRoutes.js) | The two AI endpoints, the key check and the built-in fallback tips |
| [`aiService.js`](backend/services/aiService.js) | Builds the prompt and calls OpenRouter |

**Frontend**

| File | What it does |
|---|---|
| [`App.jsx`](frontend/src/App.jsx), [`main.jsx`](frontend/src/main.jsx) | Page shell, header and suggestions drawer; `main.jsx` starts the app |
| [`KanbanContext.jsx`](frontend/src/context/KanbanContext.jsx) | All board state, API calls, AI mode and the check for cleared tasks |
| [`KanbanContextValue.js`](frontend/src/context/KanbanContextValue.js), [`useKanban.js`](frontend/src/context/useKanban.js) | The shared context and the hook that reads it |
| [`KanbanBoard.jsx`](frontend/src/components/KanbanBoard.jsx) | The board and its drag-and-drop area |
| [`Column.jsx`](frontend/src/components/Column.jsx), [`TaskCard.jsx`](frontend/src/components/TaskCard.jsx) | One stage, and one task with its buttons and subtasks |
| [`AddTaskForm.jsx`](frontend/src/components/AddTaskForm.jsx) | The add-task form in every column except Done |
| [`SettingsModal.jsx`](frontend/src/components/SettingsModal.jsx) | Where you enter your OpenRouter key |
| [`Toasts.jsx`](frontend/src/components/Toasts.jsx) | Pop-up notices |
| [`PixelArtBackground.jsx`](frontend/src/components/PixelArtBackground.jsx) | Draws the animated scene on a canvas |
| [`constants.js`](frontend/src/components/constants.js) | Stage names, their order and the API address |
| [`aiService.js`](frontend/src/services/aiService.js) | Calls the backend's AI endpoints |
| [`index.css`](frontend/src/index.css) | Animations and stage colours |

**Project:** [`package.json`](package.json) runs both parts together, and [`vercel.json`](vercel.json) sends `/api/*` to the
backend and everything else to the frontend.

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

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
