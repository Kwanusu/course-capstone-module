---
title: React, Vite and the API Client
---

# React, Vite and the API Client

You've built a React app against a Django API before (Django course 3.4, *Integrating Django Backend with React and Vite*). This lesson extends that in the ways a real product needs: routing, auth state, a single API client, protected routes, environment handling and a dev proxy.

It also changes two things from that lesson, because your capstone ships on **one domain behind NGINX**:

| Django course 3.4 | This lesson | Why |
|---|---|---|
| Install `django-cors-headers` | Use a **Vite dev proxy** | In production there is one origin, so there is no CORS. The proxy makes dev behave the same way. |
| Token in `localStorage`, called directly | One **API client** that owns the token | Components should never touch tokens or URLs. |

## 1. Create the app

```bash
cd my-project
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install react-router-dom
```

## 2. The dev proxy (instead of CORS)

In production, NGINX serves your React app at `/` and forwards `/api/` to Django, so the browser sees one origin. Make development behave the same way:

```js
// frontend/vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': 'http://localhost:8000',
      '/media': 'http://localhost:8000',
    },
  },
})
```

Now React code calls `/api/tickets/` (a relative URL). Vite forwards it to Django. The browser thinks it's all one site, so **no CORS configuration is needed**, and the same code works unchanged in production behind NGINX.

> If you ever call Django directly from the browser on another port, you'll need `django-cors-headers` again. The proxy is what lets you skip it.

## 3. Environment variables

```env
# frontend/.env.example
VITE_API_BASE_URL=/api
```

```js
const BASE = import.meta.env.VITE_API_BASE_URL ?? '/api'
```

Two rules to remember:

- **Only variables starting with `VITE_` reach the browser.** Everything else is invisible to React.
- **They are baked in at build time, and public.** `npm run build` copies the values into the JavaScript files, and anyone can read them. **Never put a secret in a `VITE_` variable.** In week 2 this matters again: the value must be set when the Docker image is *built*, not when the container starts.

Keep `.env` out of git and commit `.env.example`.

## 4. One API client

Every network call goes through one file. Components never build URLs, set headers or touch the token.

```js
// src/api/client.js
const BASE = import.meta.env.VITE_API_BASE_URL ?? '/api'
const TOKEN_KEY = 'auth_token'

export const tokenStore = {
  get: () => localStorage.getItem(TOKEN_KEY),
  set: (t) => localStorage.setItem(TOKEN_KEY, t),
  clear: () => localStorage.removeItem(TOKEN_KEY),
}

export class ApiError extends Error {
  constructor(status, data) {
    super(data?.detail ?? `Request failed (${status})`)
    this.status = status
    this.data = data            // field errors from DRF, e.g. { title: ["Required."] }
  }
}

let onUnauthorized = () => {}
export const setUnauthorizedHandler = (fn) => { onUnauthorized = fn }

export async function request(path, { method = 'GET', body, params, signal } = {}) {
  const url = new URL(BASE + path, window.location.origin)
  Object.entries(params ?? {}).forEach(([k, v]) => {
    if (v !== '' && v != null) url.searchParams.set(k, v)
  })

  const headers = {}
  const token = tokenStore.get()
  if (token) headers.Authorization = `Token ${token}`

  let payload = body
  if (body && !(body instanceof FormData)) {   // FormData sets its own content type
    headers['Content-Type'] = 'application/json'
    payload = JSON.stringify(body)
  }

  const res = await fetch(url, { method, headers, body: payload, signal })
  const data = res.status === 204 ? null : await res.json().catch(() => null)

  if (!res.ok) {
    if (res.status === 401 && token) onUnauthorized()   // token expired or revoked
    throw new ApiError(res.status, data)
  }
  return data
}

export const api = {
  get: (path, opts) => request(path, { ...opts, method: 'GET' }),
  post: (path, body, opts) => request(path, { ...opts, method: 'POST', body }),
  patch: (path, body, opts) => request(path, { ...opts, method: 'PATCH', body }),
  delete: (path, opts) => request(path, { ...opts, method: 'DELETE' }),
}
```

What this buys you:

- **One place to change.** If you move from token to session auth, you edit this file, not forty components.
- **Consistent errors.** Every failure is an `ApiError` with a status and DRF's field errors.
- **Global 401 handling.** An expired token logs the user out once, in one place.
- **Uploads work.** A `FormData` body is passed through untouched.

> **Token or session cookies?** You'll justify the choice in decision record #1.
>
> | | Token in `localStorage` | Session cookie |
> |---|---|---|
> | Simplicity in React | Easy: you set a header | Needs CSRF handling |
> | If an attacker injects script (XSS) | Can read the token | Cookie is `HttpOnly`, not readable |
> | If a malicious site tricks the browser | Not vulnerable | Needs CSRF protection |
> | Same-origin deploy | Works | Works well, since it's one domain |
>
> Both are acceptable for this project. Whichever you pick, name the risk and the mitigation in the record. The client above isolates the choice: switching to sessions means sending `credentials: 'same-origin'` and a CSRF header from here, and nowhere else.

## 5. Auth state

Keep the current user, including the **role from `/api/auth/me/`**, in React context:

```jsx
// src/auth/AuthContext.jsx
import { createContext, useCallback, useContext, useEffect, useState } from 'react'
import { api, setUnauthorizedHandler, tokenStore } from '../api/client'

const AuthContext = createContext(null)
export const useAuth = () => useContext(AuthContext)

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(Boolean(tokenStore.get()))

  const logout = useCallback(() => {
    tokenStore.clear()
    setUser(null)
  }, [])

  // Any 401 from the API client logs the user out
  useEffect(() => { setUnauthorizedHandler(logout) }, [logout])

  // On first load, if we have a token, find out who it belongs to
  useEffect(() => {
    if (!tokenStore.get()) return
    api.get('/auth/me/')
      .then(setUser)
      .catch(logout)
      .finally(() => setLoading(false))
  }, [logout])

  const login = async (username, password) => {
    const { token } = await api.post('/auth/login/', { username, password })
    tokenStore.set(token)
    setUser(await api.get('/auth/me/'))
  }

  return (
    <AuthContext.Provider value={{ user, loading, login, logout }}>
      {children}
    </AuthContext.Provider>
  )
}
```

The user object comes **from the server**, so the role you show is the role the API believes. Don't decode it from anything the browser could edit, and don't store it separately in `localStorage`.

## 6. Routing and protected routes

```jsx
// src/auth/guards.jsx
import { Navigate, Outlet, useLocation } from 'react-router-dom'
import { useAuth } from './AuthContext'

export function RequireAuth() {
  const { user, loading } = useAuth()
  const location = useLocation()
  if (loading) return <p>Loading…</p>
  if (!user) return <Navigate to="/login" replace state={{ from: location }} />
  return <Outlet />
}

export function RequireRole({ roles }) {
  const { user } = useAuth()
  return roles.includes(user.role) ? <Outlet /> : <Navigate to="/" replace />
}
```

```jsx
// src/App.jsx
import { Route, Routes } from 'react-router-dom'
import { RequireAuth, RequireRole } from './auth/guards'
import Layout from './Layout'
import LoginPage from './pages/LoginPage'
import TicketList from './pages/TicketList'
import TicketDetail from './pages/TicketDetail'
import TicketNew from './pages/TicketNew'
import Dashboard from './pages/Dashboard'

export default function App() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      <Route element={<RequireAuth />}>
        <Route element={<Layout />}>
          <Route index element={<TicketList />} />
          <Route path="tickets/new" element={<TicketNew />} />
          <Route path="tickets/:id" element={<TicketDetail />} />
          <Route element={<RequireRole roles={['agent', 'admin']} />}>
            <Route path="dashboard" element={<Dashboard />} />
          </Route>
        </Route>
      </Route>
    </Routes>
  )
}
```

```jsx
// src/main.jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App'
import { AuthProvider } from './auth/AuthContext'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </StrictMode>,
)
```

**This is a convenience, not security.** `RequireRole` hides screens so users don't land on pages that would just show errors. Anyone can open DevTools and call `/api/dashboard/stats/` directly. The **API** is what refuses them (lesson 2's matrix), and your React views must cope with receiving a 403 anyway.

After login, send the user back to where they were headed:

```jsx
// src/pages/LoginPage.jsx
import { useState } from 'react'
import { Navigate, useLocation, useNavigate } from 'react-router-dom'
import { useAuth } from '../auth/AuthContext'

export default function LoginPage() {
  const { user, login } = useAuth()
  const navigate = useNavigate()
  const location = useLocation()
  const [error, setError] = useState(null)
  const [busy, setBusy] = useState(false)

  if (user) return <Navigate to="/" replace />

  async function onSubmit(e) {
    e.preventDefault()
    const form = new FormData(e.currentTarget)
    setBusy(true)
    setError(null)
    try {
      await login(form.get('username'), form.get('password'))
      navigate(location.state?.from?.pathname ?? '/', { replace: true })
    } catch (err) {
      setError(err.data?.non_field_errors?.[0] ?? 'Could not log in.')
    } finally {
      setBusy(false)
    }
  }

  return (
    <form onSubmit={onSubmit}>
      <h1>Log in</h1>
      {error && <p role="alert">{error}</p>}
      <input name="username" placeholder="Username" required autoComplete="username" />
      <input name="password" type="password" placeholder="Password" required autoComplete="current-password" />
      <button disabled={busy}>{busy ? 'Logging in…' : 'Log in'}</button>
    </form>
  )
}
```

## 7. A list with filters

Put filters **in the URL** (`/?status=open`) rather than in component state. Refreshing, sharing the link and the back button then all work.

```jsx
// src/pages/TicketList.jsx
import { useEffect, useState } from 'react'
import { Link, useSearchParams } from 'react-router-dom'
import { api } from '../api/client'

export default function TicketList() {
  const [params, setParams] = useSearchParams()
  const status = params.get('status') ?? ''
  const [state, setState] = useState({ loading: true, error: null, items: [] })

  useEffect(() => {
    const controller = new AbortController()
    setState((s) => ({ ...s, loading: true, error: null }))
    api.get('/tickets/', { params: { status }, signal: controller.signal })
      .then((data) => setState({ loading: false, error: null, items: data.results ?? data }))
      .catch((err) => {
        if (err.name !== 'AbortError') {
          setState({ loading: false, error: err.message, items: [] })
        }
      })
    return () => controller.abort()      // cancel if the filter changes or the page closes
  }, [status])

  return (
    <section>
      <h1>Tickets</h1>
      <select value={status} onChange={(e) => setParams(e.target.value ? { status: e.target.value } : {})}>
        <option value="">All statuses</option>
        <option value="open">Open</option>
        <option value="in_progress">In progress</option>
        <option value="resolved">Resolved</option>
        <option value="closed">Closed</option>
      </select>

      {state.loading && <p>Loading…</p>}
      {state.error && <p role="alert">{state.error}</p>}
      {!state.loading && !state.error && state.items.length === 0 && <p>Nothing here yet.</p>}
      <ul>
        {state.items.map((t) => (
          <li key={t.id}><Link to={`/tickets/${t.id}`}>{t.title}</Link> ({t.status})</li>
        ))}
      </ul>
    </section>
  )
}
```

Every data-fetching view needs all **three states**: loading, error and empty. They are the difference between an app that feels finished and one that feels broken. The rubric looks for them.

`data.results ?? data` handles both a paginated response (`{count, results}`) and a plain list.

## 8. A form with a file and server errors

```jsx
// src/pages/TicketNew.jsx
import { useState } from 'react'
import { useNavigate } from 'react-router-dom'
import { ApiError, api } from '../api/client'

export default function TicketNew() {
  const navigate = useNavigate()
  const [errors, setErrors] = useState({})
  const [busy, setBusy] = useState(false)

  async function onSubmit(e) {
    e.preventDefault()
    setBusy(true)
    setErrors({})
    try {
      const ticket = await api.post('/tickets/', new FormData(e.currentTarget))
      navigate(`/tickets/${ticket.id}`)
    } catch (err) {
      if (err instanceof ApiError && err.status === 400) setErrors(err.data)
      else setErrors({ detail: [err.message] })
    } finally {
      setBusy(false)
    }
  }

  const fieldError = (name) => errors[name] && <p role="alert">{errors[name].join(' ')}</p>

  return (
    <form onSubmit={onSubmit}>
      <h1>New ticket</h1>
      {fieldError('detail')}
      <input name="title" placeholder="Title" required />
      {fieldError('title')}
      <textarea name="description" placeholder="Describe the problem" required />
      {fieldError('description')}
      <select name="priority" defaultValue="medium">
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>
      <button disabled={busy}>{busy ? 'Saving…' : 'Create ticket'}</button>
    </form>
  )
}
```

DRF returns validation errors as `{ "title": ["This field is required."] }`, and the API client puts that in `ApiError.data`, so showing them next to the right field takes two lines.

(In this example the file attachment is a separate upload to `/api/tickets/{id}/attachments/` after the ticket exists. Either design is fine. Pick one and document it in your endpoint list.)

## 9. Role-aware UI, and what it isn't

Show or hide navigation by role, for convenience:

```jsx
const { user } = useAuth()
{user.role !== 'customer' && <Link to="/dashboard">Dashboard</Link>}
```

The rule to remember: **the UI decides what to *show*, and the API decides what's *allowed*.** If you notice yourself writing a permission rule only in React, stop and put it in the API first.

## 10. Build and check

```bash
cd frontend
npm run build        # outputs frontend/dist/
npm run preview      # serves the build locally to check it
```

`dist/` is plain static files, which is what NGINX will serve in week 2. Notice what you don't need: no Node server in production. Node is only the *builder*.

## Gotchas

- **Calling `http://localhost:8000` directly.** It works in dev and fails in production. Use relative paths through the client.
- **Forgetting the trailing slash.** DRF routes end in `/`. `/api/tickets` redirects, and a redirect can drop the `Authorization` header or the request body.
- **Setting `Content-Type` yourself for `FormData`.** The browser has to set it (with the multipart boundary). The client above skips it for `FormData`.
- **Fetching in `useEffect` without cleanup.** Fast filter changes cause old responses to overwrite new ones. Use `AbortController`, as above.
- **A refresh logs me out.** The token is in `localStorage`, but your `loading` flag and `/auth/me/` call are what restore the user. Check both.
- **Deep links 404 after build.** `npm run preview` handles them, but NGINX needs the `index.html` fallback. That's week 2.

## Apply to your project

- [ ] Vite app created, dev proxy set up, app calls only relative `/api/...` paths
- [ ] `VITE_API_BASE_URL` in `.env.example`, and no secret in any `VITE_` variable
- [ ] One API client. No component builds URLs or reads the token
- [ ] Auth context loads the user and role from `/api/auth/me/` on refresh
- [ ] Login, protected routes, and at least one role-specific route
- [ ] A list view with filters held in the URL, with loading, error and empty states
- [ ] A create or edit form that shows DRF's field errors
- [ ] A detail view. Your own role-specific view
- [ ] `npm run build` succeeds

## Key Takeaways

- **A dev proxy** makes development match production (one origin) and removes the need for CORS.
- **One API client** owns URLs, headers, the token, errors and 401 handling.
- **The server says who you are,** through `/api/auth/me/`. Don't store the role anywhere a user can edit.
- **Route guards are convenience,** and the API is the security.
- **`VITE_` variables are public and fixed at build time.**
- **Every data view needs loading, error and empty states.**

Next: slow work shouldn't block a request. You'll move it to a background task with Celery and Redis.
