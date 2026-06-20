# PROJECT CONTEXT — AI Agent Reference Guide

> This file is the source of truth for any AI agent working on this codebase.
> Read it fully before generating any code, suggesting changes, or scaffolding new features.

---

## 1. Project Overview

This is a **monorepo** containing both the frontend and backend of the application.
All code lives in a single repository, organized into clearly separated workspaces.

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React + Vite (TypeScript)           |
| UI Library | Material UI (MUI v5)                |
| Routing    | React Router v6                     |
| Data Layer | TanStack React Query v5             |
| Backend    | NestJS (TypeScript)                 |
| Validation | class-validator + class-transformer |
| ORM        | Sequelize + sequelize-typescript    |
| Database   | PostgreSQL                          |
| API Docs   | Swagger / OpenAPI                   |
| Container  | Docker / Docker Compose             |

---

## 2. Monorepo Folder Structure

```
root/
├── apps/
│   ├── client/                   # React + Vite frontend
│   └── server/                   # NestJS backend
├── docker/
│   ├── Dockerfile.client
│   ├── Dockerfile.server
│   └── nginx.conf
├── docker-compose.yml
├── docker-compose.dev.yml
├── .env                          # Do not commit
├── .env.example
├── package.json                  # Root workspaces
└── tsconfig.base.json
```

---

## 3. Frontend — `apps/client/`

**Stack:** React 18, Vite, TypeScript, MUI v5, React Router v6, React Query v5

```
apps/client/
├── public/
├── src/
│   ├── assets/
│   │
│   ├── components/                # ALL UI components live here
│   │   ├── pages/                 # Page-level components
│   │   │   ├── Com/
│   │   │   │   ├── ControlPanel/
│   │   │   │   │   ├── HistoryTable/
│   │   │   │   │   │   └── index.tsx
│   │   │   │   │   ├── MetricsRow/
│   │   │   │   │   │   └── index.tsx
│   │   │   │   │   ├── ProcessManager/
│   │   │   │   │   │   └── index.tsx
│   │   │   │   │   └── index.tsx
│   │   │   │   └── index.tsx
│   │   │   ├── Events/
│   │   │   │   └── index.tsx
│   │   │   ├── Personnel/
│   │   │   │   └── index.tsx
│   │   │   ├── Home/
│   │   │   │   └── index.tsx
│   │   │   ├── NotFound/
│   │   │   │   └── index.tsx
│   │   │   ├── Profile/
│   │   │   │   └── index.tsx
│   │   │   └── Search/
│   │   │       └── index.tsx
│   │   │
│   │   └── shared/                # Components used in 2+ places
│   │       ├── Hierarchy/
│   │       │   └── BranchNode/
│   │       │       └── index.tsx
│   │       └── Navbar/
│   │           └── index.tsx
│   │
│   ├── queries/                   # ALL data fetching lives here — replaces services/
│   │   └── users/                 # One folder per DB table / domain
│   │       ├── users.ts           # React Query hooks (useGetUsers, useCreateUser…)
│   │       └── usersQuery.ts      # Raw fetch functions that call the backend
│   │
│   ├── types/                     # Central TS types — one file per domain
│   │   ├── users.types.ts
│   │   ├── articles.types.ts
│   │   └── common.types.ts
│   │
│   ├── hooks/                     # Generic custom React hooks
│   ├── theme/
│   │   └── index.ts               # MUI createTheme — light + dark palette
│   ├── utils/
│   ├── constants/
│   ├── App.tsx                    # Route definitions + providers
│   ├── main.tsx
│   └── vite-env.d.ts
├── index.html
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## 4. Queries Folder — Data Fetching Pattern

> There is **no `services/` folder**. All backend communication lives in `queries/`.

Each database table gets its own subfolder inside `queries/`.
Every folder contains exactly **two files**:

| File             | Role |
|------------------|------|
| `users.ts`       | React Query **hooks** — consumed by components |
| `usersQuery.ts`  | **Raw async functions** that call the backend API |

### `usersQuery.ts` — raw fetch functions

```ts
// queries/users/usersQuery.ts
import { User, CreateUserPayload } from '../../types/users.types';

export const fetchUsers = (): Promise<User[]> =>
  fetch('/api/users').then(res => res.json());

export const fetchUserById = (id: number): Promise<User> =>
  fetch(`/api/users/${id}`).then(res => res.json());

export const postUser = (payload: CreateUserPayload): Promise<User> =>
  fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  }).then(res => res.json());
```

### `users.ts` — React Query hooks

```ts
// queries/users/users.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { fetchUsers, fetchUserById, postUser } from './usersQuery';
import { CreateUserPayload } from '../../types/users.types';

export const useGetUsers = () =>
  useQuery({ queryKey: ['users'], queryFn: fetchUsers });

export const useGetUserById = (id: number) =>
  useQuery({ queryKey: ['users', id], queryFn: () => fetchUserById(id) });

export const useCreateUser = () => {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (payload: CreateUserPayload) => postUser(payload),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['users'] }),
  });
};
```

### Rules
- Components **only import from `users.ts`** (the hooks file) — never from `usersQuery.ts` directly.
- `usersQuery.ts` is only imported by its sibling `users.ts`.
- One folder per DB table. Example: `queries/articles/`, `queries/events/`, `queries/personnel/`.
- Query keys always match the folder name: `['users']`, `['articles']`, etc.

---

## 5. Current Logged-In User

The current user is fetched and cached via **React Query** — not stored in context or global state.

```ts
// queries/auth/authQuery.ts
export const fetchCurrentUser = (): Promise<User> =>
  fetch('/api/auth/me').then(res => res.json());

// queries/auth/auth.ts
export const useCurrentUser = () =>
  useQuery({ queryKey: ['currentUser'], queryFn: fetchCurrentUser, staleTime: Infinity });
```

### Usage in any component

```tsx
import { useCurrentUser } from '../../../queries/auth/auth';

export default function Navbar() {
  const { data: currentUser } = useCurrentUser();

  return <Typography>Welcome, {currentUser?.name}</Typography>;
}
```

### Rules
- `useCurrentUser` follows the same two-file pattern as all other queries.
- `staleTime: Infinity` — the current user is not re-fetched on every render.
- Never pass the current user down as props through multiple levels — call `useCurrentUser()` directly in the component that needs it.
- Never duplicate user state in a separate context or store.

---

## 6. Component Hierarchy System — THE MOST IMPORTANT RULE

> Every AI agent must fully understand and strictly follow this system before creating or moving any component.

### The Two Top-Level Folders Inside `components/`

| Folder               | Purpose |
|----------------------|---------|
| `components/pages/`  | Every page and all components that belong exclusively to that page |
| `components/shared/` | Components used in **more than one** place in the app |

---

### Rule 1 — A new component lives inside the folder of the component that uses it

```
# ✅ CORRECT — HistoryTable is only used by ControlPanel
components/pages/Com/ControlPanel/HistoryTable/index.tsx

# ❌ WRONG — do not hoist it to the page level if only one component uses it
components/pages/Com/HistoryTable/index.tsx
```

---

### Rule 2 — Nesting goes as many levels deep as needed

There is no depth limit. Sub-components of sub-components nest further inside.

```
pages/
└── Com/
    └── ControlPanel/
        ├── index.tsx
        ├── MetricsRow/
        │   ├── index.tsx
        │   └── MetricBadge/         ← used only by MetricsRow
        │       └── index.tsx
        └── HistoryTable/
            ├── index.tsx
            └── HistoryRow/          ← used only by HistoryTable
                └── index.tsx
```

---

### Rule 3 — Move to `shared/` only when used in 2+ places

If a component that lives inside one page folder needs to be used by a second page or component, **move it to `shared/`** before importing it.

> ⚠️ Never import a component from one page folder into another page folder.
> Move to `shared/` first, then import from there.

---

### Rule 4 — `shared/` can have group folders

A group folder is an organizer — not a component itself (no `index.tsx` at group level).

```
shared/
├── Hierarchy/             ← group folder, not a component
│   ├── BranchNode/
│   │   └── index.tsx
│   └── TreeLine/
│       └── index.tsx
└── Navbar/
    └── index.tsx
```

---

### Rule 5 — Every component is a PascalCase folder with a single `index.tsx`

- All component logic + MUI styling in one file.
- No `.css`, `.module.css`, or `.styles.ts` files.
- Props interface defined **inside** the same `index.tsx`.

---

### Decision Tree — Where Does a New Component Go?

```
Is this component used in more than one page or shared component?
│
├── YES → components/shared/<ComponentName>/index.tsx
│
└── NO  → Place it inside the folder of its direct parent
          │
          ├── Parent is a page?
          │     → components/pages/<PageName>/<ComponentName>/index.tsx
          │
          └── Parent is another component?
                → components/pages/<PageName>/.../<ParentName>/<ComponentName>/index.tsx
```

---

## 7. Component Rules

### Props Interface
Define props interfaces **inside the component's `index.tsx`** — not in `types/` and not in a separate file.

```tsx
// components/shared/UserCard/index.tsx

interface UserCardProps {       // ← defined right here, in the same file
  name: string;
  email: string;
}

export default function UserCard({ name, email }: UserCardProps) {
  // ...
}
```

---

### Styling — Dark / Light Mode

All colors must come from the **MUI theme palette** — never hardcode hex values or color strings.
This ensures every component automatically respects dark/light mode.

**Two allowed patterns:**

**Pattern A — `useTheme()` hook** (use when you need the color in logic or outside `sx`):
```tsx
import { useTheme } from '@mui/material/styles';

export default function StatusBadge({ active }: { active: boolean }) {
  const theme = useTheme();

  return (
    <Box sx={{
      backgroundColor: active
        ? theme.palette.success.main
        : theme.palette.error.main,
      color: theme.palette.common.white,
      borderRadius: 1,
      px: 1,
    }}>
      {active ? 'Online' : 'Offline'}
    </Box>
  );
}
```

**Pattern B — `sx` theme callback** (use for purely style-driven color access):
```tsx
<Box
  sx={(theme) => ({
    backgroundColor: theme.palette.background.paper,
    color: theme.palette.text.primary,
    border: `1px solid ${theme.palette.divider}`,
  })}
>
  content
</Box>
```

### Color Rules
- ✅ Use `theme.palette.primary.main`, `theme.palette.text.secondary`, `theme.palette.background.default`, etc.
- ✅ Use `theme.palette.success / warning / error / info` for status colors.
- ❌ Never use hardcoded colors: `color: '#333'`, `backgroundColor: 'white'`, `border: '1px solid gray'`.
- ❌ Never use Tailwind classes or CSS variables for color — MUI palette only.

---

## 8. Theme Provider

The MUI theme (including light/dark palette) is defined in `src/theme/index.ts` and applied once at the root in `App.tsx`.

```ts
// src/theme/index.ts
import { createTheme } from '@mui/material/styles';

export const lightTheme = createTheme({
  palette: {
    mode: 'light',
    primary: { main: '#1976d2' },
    background: { default: '#f5f5f5', paper: '#ffffff' },
  },
});

export const darkTheme = createTheme({
  palette: {
    mode: 'dark',
    primary: { main: '#90caf9' },
    background: { default: '#121212', paper: '#1e1e1e' },
  },
});
```

```tsx
// App.tsx
import { ThemeProvider, CssBaseline } from '@mui/material';
import { lightTheme, darkTheme } from './theme';

export default function App() {
  const [isDark, setIsDark] = useState(false);

  return (
    <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
      <CssBaseline />               {/* resets browser defaults + applies bg color */}
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/personnel" element={<Personnel />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </ThemeProvider>
  );
}
```

### Rules
- `ThemeProvider` wraps the entire app — defined once in `App.tsx`, never nested inside individual components.
- `CssBaseline` must always be placed directly inside `ThemeProvider`.
- No component should create its own `ThemeProvider`.
- To toggle dark/light mode, lift the `isDark` state up to `App.tsx` or manage it in a dedicated hook.

---

## 9. Routing — React Router v6

Routes are defined **inline in `App.tsx`** using `<Route>` elements — not in a separate router file.

```tsx
// App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home       from './components/pages/Home';
import Personnel  from './components/pages/Personnel';
import Events     from './components/pages/Events';
import Profile    from './components/pages/Profile';
import Search     from './components/pages/Search';
import NotFound   from './components/pages/NotFound';

export default function App() {
  return (
    <BrowserRouter>
      <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
        <CssBaseline />
        <Routes>
          <Route path="/"          element={<Home />} />
          <Route path="/personnel" element={<Personnel />} />
          <Route path="/events"    element={<Events />} />
          <Route path="/profile"   element={<Profile />} />
          <Route path="/search"    element={<Search />} />
          <Route path="*"          element={<NotFound />} />
        </Routes>
      </ThemeProvider>
    </BrowserRouter>
  );
}
```

### Rules
- Routes are **not** lazy-loaded unless explicitly requested.
- All `<Route>` elements live in `App.tsx` — do not split them into a separate `router/` file.
- Use `<Route path="..." element={<Component />}>` syntax — not the object-based `createBrowserRouter`.
- Nested routes use child `<Route>` elements inside a parent `<Route>`.

---

## 10. Types System — `src/types/`

One file per domain. Never one combined types file.

```
src/types/
├── users.types.ts        # User, UserRole, CreateUserPayload …
├── articles.types.ts     # Article, ArticleStatus …
└── common.types.ts       # ApiResponse<T>, PaginatedResult<T>, SelectOption …
```

### Rules
- Files named `<domain>.types.ts` in camelCase.
- Use `interface` for object shapes, `type` for unions/aliases.
- All exports are **named** — no default exports.
- Props interfaces for components stay **inside their `index.tsx`** — not here.

```ts
// types/users.types.ts
export interface User {
  id: number;
  name: string;
  email: string;
  role: UserRole;
}

export type UserRole = 'admin' | 'viewer' | 'editor';

export interface CreateUserPayload {
  name: string;
  email: string;
  role: UserRole;
}
```

---

## 11. MUI — General Usage Rules

- All styling via MUI `sx` prop or `styled()` — no CSS files.
- Layout: use `Box`, `Stack`, `Grid2` — avoid raw `<div>`.
- Icons: import from `@mui/icons-material`.
- Top-level imports: `import { Button, Typography } from '@mui/material'`.

---

## 12. Backend — `apps/server/`

**Stack:** NestJS, TypeScript, Sequelize ORM, PostgreSQL, Swagger, class-validator

```
apps/server/src/
├── main.ts                       # Bootstrap, Swagger, global ValidationPipe
├── app.module.ts
├── config/
│   ├── database.config.ts
│   └── app.config.ts
├── database/
│   ├── database.module.ts        # SequelizeModule.forRootAsync(...)
│   └── migrations/
│       └── YYYYMMDD-create-users.js
├── modules/                      # One folder per domain
│   └── users/
│       ├── users.module.ts
│       ├── users.controller.ts
│       ├── users.service.ts
│       ├── users.repository.ts
│       ├── dto/
│       │   ├── create-user.dto.ts
│       │   └── update-user.dto.ts
│       └── entities/
│           └── user.entity.ts
├── common/
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   ├── middlewares/
│   └── pipes/
└── shared/
    ├── utils/
    └── constants/
```

---

## 13. NestJS — Architecture Rules

- **Controllers** — HTTP layer only, no business logic.
- **Services** — all business logic, called by controllers.
- **Repositories** — all Sequelize queries, called by services only.
- **DTOs** — validate all incoming data with `class-validator` decorators.
- All endpoints must have `@ApiTags`, `@ApiOperation`, `@ApiResponse` for Swagger.

```ts
// dto/create-user.dto.ts
export class CreateUserDto {
  @ApiProperty()
  @IsString()
  @IsNotEmpty()
  name: string;

  @ApiProperty()
  @IsEmail()
  email: string;
}
```

---

## 14. Sequelize ORM — Conventions

### Entity
```ts
@Table({ tableName: 'users', timestamps: true })
export class User extends Model {
  @Column({ type: DataType.STRING, allowNull: false })
  name: string;

  @Column({ type: DataType.STRING, unique: true, allowNull: false })
  email: string;
}
```

### Repository
```ts
@Injectable()
export class UsersRepository {
  constructor(@InjectModel(User) private readonly userModel: typeof User) {}

  findAll(): Promise<User[]>  { return this.userModel.findAll(); }
  findById(id: number)        { return this.userModel.findByPk(id); }
}
```

### Naming

| Thing        | Convention                              |
|--------------|-----------------------------------------|
| Table names  | `snake_case`, plural (`users`)          |
| Column names | `snake_case`                            |
| Model class  | `PascalCase`, singular (`User`)         |
| DTO class    | `PascalCase` + suffix (`CreateUserDto`) |

### Migrations
- Run via: `npx sequelize-cli db:migrate`
- Never use `sync({ force: true })` outside throwaway local dev.
- Filename: `YYYYMMDD-description.js`

---

## 15. Swagger / OpenAPI

Swagger UI at `/api/docs` in development.

```ts
const config = new DocumentBuilder()
  .setTitle('App API')
  .setVersion('1.0')
  .addBearerAuth()
  .build();
SwaggerModule.setup('api/docs', app, SwaggerModule.createDocument(app, config));
```

---

## 16. Docker

| File                       | Purpose                             |
|----------------------------|-------------------------------------|
| `docker-compose.yml`       | Production service orchestration    |
| `docker-compose.dev.yml`   | Dev overrides — volumes, hot reload |
| `docker/Dockerfile.client` | Builds the Vite React app           |
| `docker/Dockerfile.server` | Builds the NestJS app               |

Services: `client`, `server`, `db` (PostgreSQL).
All environment variables injected from `.env` at repo root.
