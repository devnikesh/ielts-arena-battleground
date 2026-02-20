# 🏟️ IELTS Arena Battleground

> An interactive platform where students take timed, realistic IELTS Reading mock tests — with instant scoring, progress tracking, and a competitive multiplayer mode in progress.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

---

## 📺 Demo & Links

|                      |                                                                                |
| -------------------- | ------------------------------------------------------------------------------ |
| 🌐 Live App          | _[ieltsarena.nikeshshrestha.me](https://www.ieltsarena.nikeshshrestha.me/)_    |
| 🎥 Video Walkthrough | _[Watch on Loom](https://www.loom.com/share/a8e006ac790e4f75bae16238ca206479)_ |
| 🔒 Full Source       | Private repo — available on request                                            |

---

## 📌 What It Does

IELTS Arena Battleground simulates the Reading section of the IELTS exam. Students can:

- Take **timed mock tests** under realistic exam conditions
- Get **instant scoring** with section-level and total band score breakdown
- Track **progress over time** via a personal dashboard
- Compete on a **leaderboard** against other users
- Register and log in securely with **JWT-based authentication**
- _(In progress)_ **Battle mode** — real-time multiplayer where two students race through the same test

---

## 🏗️ Project Structure

The project is split into two clearly separated packages — a React frontend and an Express backend — sharing the same repository.

```
ielts-battle-arena/
├── client/                        # React + TypeScript frontend (Vite)
│   └── src/
│       ├── components/
│       │   ├── dashboard/         # LeaderboardCard, StatsCard
│       │   ├── game/              # GameBoard, GameLobby, QuestionCard, ScoreBoard, Timer
│       │   ├── layout/            # AuthGuard, Header, Protected route wrapper
│       │   └── ui/                # Shadcn UI base components
│       ├── contexts/              # AuthContext — global auth state
│       ├── hooks/                 # TanStack Query data hooks
│       ├── lib/                   # Utility functions
│       └── pages/                 # Auth, Dashboard, FindMatch, Game, Leaderboard, Practice, Profile
│
└── server/                        # Node.js + Express backend
   └── src/
       ├── config/                # db.js — MongoDB connection
       ├── controller/            # authController, dashboardController, practiceController
       ├── middleware/            # auth.js — JWT guard
       ├── model/                 # questionModel, userModel, practiceSessionModel
       ├── routes/                # authRoute, dashboardRoute, practiceRoute
       └── utils/                 # generateToken.js, swagger.js
```

> **On the roadmap:** Migrate to an NPM Workspaces monorepo to enable shared TypeScript types between client and server, eliminating any risk of data shape mismatches across the stack.

---

## 🔐 Technical Highlights

### 1. Security-First API — Answers Never Leave the Server Early

The single most important design constraint: **the API never exposes correct answers before a test is submitted.** This prevents any client-side interception or cheating — mirroring how a real exam platform works.

```javascript
// server/src/controller/practiceController.js

const getTest = async (req, res) => {
 const test = await Question.findById(req.params.id).lean();

 if (!test) return res.status(404).json({ message: "Test not found" });

 // Strip correct_answer from every question before sending to client.
 // The client receives questions and passage content ONLY.
 // Answers are returned only after POST /practice/:id/submit — once already locked in.
 const safeQuestions = test.questions.map(({ correct_answer, ...rest }) => rest);

 res.json({ ...test, questions: safeQuestions });
};
```

Scoring happens **entirely server-side**. The client never has access to the answer key.

---

### 2. JWT Authentication with Protected Routes (Full-Stack)

Auth is handled end-to-end — `bcrypt` for password hashing on the server, JWT for stateless sessions, and a React `AuthGuard` component that blocks unauthenticated access on the frontend.

```javascript
// server/src/middleware/auth.js

const protect = (req, res, next) => {
 const token = req.headers.authorization?.split(" ")[1]; // Bearer <token>

 if (!token) return res.status(401).json({ message: "Not authorized" });

 try {
   const decoded = jwt.verify(token, process.env.JWT_SECRET);
   req.user = decoded; // Attach decoded user to request for downstream controllers
   next();
 } catch {
   res.status(401).json({ message: "Token invalid or expired" });
 }
};
```

```tsx
// client/src/components/layout/AuthGuard.tsx

// Wraps routes that require authentication.
// Redirects unauthenticated users to /auth before the page even renders.
const AuthGuard = ({ children }: { children: ReactNode }) => {
 const { user, loading } = useAuth();

 if (loading) return <LoadingSpinner />;
 if (!user) return <Navigate to="/auth" replace />;

 return <>{children}</>;
};
```

---

### 3. TanStack Query for Server State

All server data is managed with TanStack Query instead of manual `useEffect` + `useState`. This gives smart caching, background refetching, and consistent loading/error states across the app.

```typescript
// client/src/hooks/usePractice.ts

// Fetches a test — result is cached for 5 minutes since test content doesn't change
export const useTest = (testId: string) => {
 return useQuery({
   queryKey: ['test', testId],
   queryFn: () => api.getTest(testId),
   staleTime: 1000 * 60 * 5,
 });
};

// On successful submission, invalidate the dashboard and leaderboard cache
// so the user's stats and ranking update immediately without a manual refresh
export const useSubmitTest = () => {
 const queryClient = useQueryClient();

 return useMutation({
   mutationFn: (payload: SubmitPayload) => api.submitTest(payload),
   onSuccess: () => {
     queryClient.invalidateQueries({ queryKey: ['dashboard'] });
     queryClient.invalidateQueries({ queryKey: ['leaderboard'] });
   },
 });
};
```

---

### 4. Self-Documented API with Swagger

The API is documented with Swagger UI — all endpoints are explorable without needing Postman or reading route files.

```javascript
// server/src/utils/swagger.js
// Swagger UI is mounted at /api-docs in development
// Covers all auth, practice, and dashboard endpoints with request/response schemas
```

> API docs available at `http://localhost:5000/api-docs` when running locally.

---

### 5. Multiplayer Battle Mode — UI Ready, Logic In Progress

The game components (`GameBoard.tsx`, `GameLobby.tsx`, `FindMatch.tsx`) are scaffolded and the UI is in place. The real-time game logic is actively being built.

The planned approach:

- **WebSockets (Socket.io)** for live game state sync between two players
- **Server-side game rooms** — each match is managed on the server so neither client can manipulate state
- **Matchmaking queue** via `FindMatch` page — pairs users by availability

This is the feature that makes "Battleground" more than just a name.

---

## 🧩 Data Models

### Question Schema (simplified)

```javascript
// server/src/model/questionModel.js

const questionSchema = new Schema({
 question_number: Number,
 question_text: String,
 question_type: {
   type: String,
   enum: ['multiple_choice', 'true_false_ng', 'fill_blank']
 },
 options: [String],       // For multiple choice questions
 correct_answer: String,  // ⚠️ Never sent to client before submission
});

const testSchema = new Schema({
 title: String,
 passage: String,
 time_limit: Number,      // In seconds
 questions: [questionSchema],
 created_at: { type: Date, default: Date.now },
});
```

## 🔭 What's Next

- **WebSocket multiplayer** — complete the battle mode game logic with Socket.io
- **NPM Workspaces monorepo** — unify client and server under one root, enabling shared TypeScript types across the full stack
- **Migrate server to TypeScript** — improves type safety and aligns the server with the existing TypeScript frontend
- **Rate limiting** on submission endpoints to prevent answer brute-forcing
- **Redis caching** for question/passage content — it never changes, no reason to hit MongoDB on every request
- **Admin panel** for managing and seeding test content without touching the database directly

---

## 📁 This Showcase Repo

This is a **curated highlight reel**, not the full source. It contains annotated versions of the most technically interesting files.

```
ielts-arena-showcase/
├── README.md
└── snippets/
   ├── practiceController.js   # Answer-stripping security pattern
   ├── auth.js                 # JWT middleware
   ├── usePractice.ts          # TanStack Query hooks
   ├── questionModel.js        # Mongoose schema
   └── AuthGuard.tsx           # Frontend route protection
```

> Full source code is available on request or during a technical interview.

---

<p align="center">Built by <strong>Nikesh Shrestha</strong> · <a href="https://nikeshshrestha.me/">Portfolio</a> · <a href="https://www.linkedin.com/in/iamnikesh/">LinkedIn</a></p>
