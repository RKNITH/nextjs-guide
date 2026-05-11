# Next.js with TypeScript — Complete Guide

> A deep-dive reference covering theory, concepts, patterns, and real-world examples for building production-grade apps with Next.js and TypeScript.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Project Setup](#2-project-setup)
3. [TypeScript Fundamentals in Next.js](#3-typescript-fundamentals-in-nextjs)
4. [File & Folder Structure](#4-file--folder-structure)
5. [App Router vs Pages Router](#5-app-router-vs-pages-router)
6. [Routing Deep Dive](#6-routing-deep-dive)
7. [Server Components vs Client Components](#7-server-components-vs-client-components)
8. [Data Fetching Patterns](#8-data-fetching-patterns)
9. [API Routes & Route Handlers](#9-api-routes--route-handlers)
10. [Layouts, Templates & Metadata](#10-layouts-templates--metadata)
11. [Middleware](#11-middleware)
12. [State Management](#12-state-management)
13. [Forms & Server Actions](#13-forms--server-actions)
14. [Authentication Patterns](#14-authentication-patterns)
15. [Performance Optimization](#15-performance-optimization)
16. [Error Handling](#16-error-handling)
17. [Testing](#17-testing)
18. [Deployment](#18-deployment)
19. [Advanced Patterns](#19-advanced-patterns)
20. [Best Practices Cheatsheet](#20-best-practices-cheatsheet)

---

## 1. Introduction

### What is Next.js?

Next.js is a **React meta-framework** built by Vercel. It adds critical production features on top of React:

| Feature | What it solves |
|---|---|
| File-based routing | No need to manually configure React Router |
| Server-Side Rendering (SSR) | SEO and faster First Contentful Paint |
| Static Site Generation (SSG) | Pre-rendered HTML for max performance |
| API Routes / Route Handlers | Full-stack in one codebase |
| Image & Font optimization | Automatic performance tuning |
| Streaming & Suspense | Progressive rendering |

### Why TypeScript?

TypeScript adds a **static type system** to JavaScript. In a Next.js context this means:

- Catch bugs at **compile time**, not runtime
- Full **IntelliSense** for props, API responses, route params
- Self-documenting code — types ARE the documentation
- Safe refactoring at scale

---

## 2. Project Setup

### Create a New Project

```bash
npx create-next-app@latest my-app --typescript --tailwind --eslint --app
cd my-app
npm run dev
```

### What Gets Created

```
my-app/
├── app/                  # App Router root
│   ├── layout.tsx        # Root layout
│   ├── page.tsx          # Home page (/)
│   └── globals.css
├── public/               # Static assets
├── next.config.ts        # Next.js config
├── tsconfig.json         # TypeScript config
├── package.json
└── tailwind.config.ts
```

### tsconfig.json Essentials

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "strict": true,               // Enable all strict checks
    "noEmit": true,               // Next.js handles compilation
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./*"]              // Path alias: import from "@/components/..."
    },
    "plugins": [{ "name": "next" }]
  }
}
```

> **Pro Tip:** Always keep `"strict": true`. It enables `strictNullChecks`, `noImplicitAny`, and more — the real power of TypeScript.

---

## 3. TypeScript Fundamentals in Next.js

### Typing Props

```tsx
// ✅ Using an interface (preferred for object shapes)
interface UserCardProps {
  name: string;
  age: number;
  email?: string;          // Optional prop
  onDelete: (id: string) => void;
}

export default function UserCard({ name, age, email, onDelete }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      {email && <p>Email: {email}</p>}
      <button onClick={() => onDelete("123")}>Delete</button>
    </div>
  );
}
```

### Common TypeScript Patterns

```tsx
// Union types — value can be one of several types
type Status = "loading" | "success" | "error";

// Generic components
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}

function List<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map((item, i) => <li key={i}>{renderItem(item)}</li>)}</ul>;
}

// Usage
<List items={["a", "b", "c"]} renderItem={(item) => <span>{item}</span>} />

// Discriminated unions — great for API responses
type ApiResponse<T> =
  | { status: "success"; data: T }
  | { status: "error"; error: string };

// Type narrowing
function handleResponse<T>(res: ApiResponse<T>) {
  if (res.status === "success") {
    console.log(res.data); // TypeScript knows `data` exists here
  } else {
    console.error(res.error); // TypeScript knows `error` exists here
  }
}
```

### Utility Types (Built-in Helpers)

```tsx
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// Partial — all fields optional (useful for update payloads)
type UpdateUserPayload = Partial<User>;

// Required — all fields required
type FullUser = Required<User>;

// Pick — select specific fields
type PublicUser = Pick<User, "id" | "name" | "email">;

// Omit — exclude specific fields
type UserWithoutPassword = Omit<User, "password">;

// Record — key-value map
type UserMap = Record<string, User>;

// ReturnType — infer a function's return type
async function fetchUser() { return { id: "1", name: "Alice" }; }
type FetchedUser = Awaited<ReturnType<typeof fetchUser>>;
// → { id: string; name: string }
```

---

## 4. File & Folder Structure

### Recommended Structure (App Router)

```
app/
├── (auth)/                   # Route group (no URL segment)
│   ├── login/
│   │   └── page.tsx          # /login
│   └── register/
│       └── page.tsx          # /register
├── (dashboard)/
│   ├── layout.tsx            # Dashboard-specific layout
│   ├── dashboard/
│   │   └── page.tsx          # /dashboard
│   └── settings/
│       └── page.tsx          # /settings
├── api/
│   └── users/
│       └── route.ts          # /api/users
├── layout.tsx                # Root layout
├── page.tsx                  # / (home)
├── loading.tsx               # Loading UI
├── error.tsx                 # Error boundary
└── not-found.tsx             # 404 page

components/
├── ui/                       # Generic, reusable UI
│   ├── Button.tsx
│   ├── Input.tsx
│   └── Modal.tsx
├── features/                 # Feature-specific components
│   ├── auth/
│   └── dashboard/
└── layouts/

lib/
├── db.ts                     # Database client
├── auth.ts                   # Auth utilities
├── validations.ts            # Zod schemas
└── utils.ts                  # General helpers

types/
├── index.ts                  # Shared types
└── api.ts                    # API-specific types

hooks/
├── useUser.ts
└── useDebounce.ts
```

---

## 5. App Router vs Pages Router

Next.js 13+ introduced the **App Router** (`app/` directory). The older **Pages Router** (`pages/` directory) is still fully supported.

| | App Router | Pages Router |
|---|---|---|
| Default component type | **Server Component** | Client Component |
| Data fetching | `async/await` in component | `getServerSideProps`, `getStaticProps` |
| Layouts | Nested `layout.tsx` files | Custom `_app.tsx` |
| Streaming | Built-in via Suspense | Limited |
| Introduced | Next.js 13 | Next.js v1 |

> **Recommendation:** Use the **App Router** for all new projects. It's the future of Next.js.

---

## 6. Routing Deep Dive

### Basic Routes

```
app/page.tsx              → /
app/about/page.tsx        → /about
app/blog/page.tsx         → /blog
```

### Dynamic Routes

```tsx
// app/blog/[slug]/page.tsx
interface PageProps {
  params: Promise<{ slug: string }>;         // Next.js 15+: params is a Promise
  searchParams: Promise<{ [key: string]: string | string[] }>;
}

export default async function BlogPost({ params }: PageProps) {
  const { slug } = await params;             // Await the promise
  const post = await fetchPost(slug);

  return <article><h1>{post.title}</h1></article>;
}

// Generate static paths at build time
export async function generateStaticParams() {
  const posts = await fetchAllPosts();
  return posts.map((post) => ({ slug: post.slug }));
}
```

### Nested Dynamic Routes

```
app/shop/[category]/[product]/page.tsx

// params will be: { category: string; product: string }
```

### Catch-all Routes

```
app/docs/[...slug]/page.tsx    → /docs/a/b/c
// params: { slug: ["a", "b", "c"] }

app/docs/[[...slug]]/page.tsx  → /docs AND /docs/a/b/c (optional)
```

### Route Groups

Parentheses `()` create groups that **don't affect the URL**:

```
app/(marketing)/about/page.tsx  → /about
app/(marketing)/contact/page.tsx → /contact
app/(app)/dashboard/page.tsx    → /dashboard
```

Great for sharing layouts between related pages without a URL prefix.

### Parallel Routes

```
app/
├── @modal/
│   └── (.)photo/[id]/page.tsx   # Intercepted route (modal)
├── @feed/
│   └── page.tsx
└── layout.tsx                   # Receives @modal and @feed as props
```

---

## 7. Server Components vs Client Components

This is the **most important concept** in modern Next.js.

### Server Components (Default)

```tsx
// app/users/page.tsx — Server Component (no "use client" directive)
// ✅ Can: async/await, access DB, read env vars, no bundle size
// ❌ Cannot: useState, useEffect, browser APIs, event handlers

import { db } from "@/lib/db";

export default async function UsersPage() {
  // Direct database access — no API needed!
  const users = await db.user.findMany();

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Client Components

```tsx
"use client"; // Must be at the very top

// ✅ Can: useState, useEffect, event handlers, browser APIs
// ❌ Cannot: async/await at component level, direct DB access

import { useState } from "react";

interface CounterProps {
  initialCount: number;
}

export default function Counter({ initialCount }: CounterProps) {
  const [count, setCount] = useState(initialCount);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}
```

### The Composition Pattern

Keep Server Components as the outer layer; push Client Components down:

```tsx
// app/dashboard/page.tsx — Server Component
import InteractiveChart from "@/components/InteractiveChart"; // Client Component

export default async function DashboardPage() {
  const data = await fetchDashboardData(); // Server-side fetch

  // Pass serializable data to the Client Component
  return (
    <main>
      <h1>Dashboard</h1>
      <InteractiveChart data={data} />  {/* Client boundary */}
    </main>
  );
}
```

```tsx
// components/InteractiveChart.tsx
"use client";
import { useState } from "react";

interface ChartProps {
  data: { label: string; value: number }[];
}

export default function InteractiveChart({ data }: ChartProps) {
  const [activeIndex, setActiveIndex] = useState(0);
  // ... interactive chart logic
}
```

> **Mental Model:** Think of `"use client"` as a **boundary**, not a label for the whole component tree. Everything below it becomes a client bundle.

---

## 8. Data Fetching Patterns

### Server Component Fetch (Recommended)

```tsx
// app/products/page.tsx
interface Product {
  id: number;
  title: string;
  price: number;
  category: string;
}

async function getProducts(): Promise<Product[]> {
  const res = await fetch("https://fakestoreapi.com/products", {
    // Caching strategies:
    next: { revalidate: 3600 },   // ISR: revalidate every hour
    // cache: "force-cache",      // SSG: cache indefinitely
    // cache: "no-store",         // SSR: never cache (always fresh)
  });

  if (!res.ok) throw new Error("Failed to fetch products");
  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div className="grid grid-cols-3 gap-4">
      {products.map((product) => (
        <div key={product.id} className="border p-4 rounded">
          <h3>{product.title}</h3>
          <p>${product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

### Parallel Data Fetching

```tsx
// ✅ Fetch in parallel — don't waterfall!
export default async function ProfilePage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  // Both requests start simultaneously
  const [user, posts] = await Promise.all([
    fetchUser(id),
    fetchUserPosts(id),
  ]);

  return (
    <div>
      <h1>{user.name}</h1>
      <p>Posts: {posts.length}</p>
    </div>
  );
}
```

### SWR / React Query (Client-Side)

```tsx
"use client";
import useSWR from "swr";

interface Post {
  id: number;
  title: string;
  body: string;
}

const fetcher = (url: string): Promise<Post[]> =>
  fetch(url).then((r) => r.json());

export default function PostsFeed() {
  const { data, error, isLoading } = useSWR<Post[]>(
    "/api/posts",
    fetcher,
    { refreshInterval: 5000 }  // Poll every 5s
  );

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {data?.map((post) => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

---

## 9. API Routes & Route Handlers

### Basic Route Handler

```ts
// app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";

interface User {
  id: string;
  name: string;
  email: string;
}

// GET /api/users
export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const limit = searchParams.get("limit") ?? "10";

  try {
    const users = await db.user.findMany({ take: parseInt(limit) });
    return NextResponse.json(users);
  } catch (error) {
    return NextResponse.json(
      { error: "Failed to fetch users" },
      { status: 500 }
    );
  }
}

// POST /api/users
export async function POST(request: NextRequest) {
  const body: Omit<User, "id"> = await request.json();

  // Validate input
  if (!body.name || !body.email) {
    return NextResponse.json(
      { error: "Name and email are required" },
      { status: 400 }
    );
  }

  const user = await db.user.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}
```

### Dynamic Route Handler

```ts
// app/api/users/[id]/route.ts
interface RouteContext {
  params: Promise<{ id: string }>;
}

export async function GET(request: NextRequest, { params }: RouteContext) {
  const { id } = await params;
  const user = await db.user.findUnique({ where: { id } });

  if (!user) {
    return NextResponse.json({ error: "User not found" }, { status: 404 });
  }

  return NextResponse.json(user);
}

export async function DELETE(request: NextRequest, { params }: RouteContext) {
  const { id } = await params;
  await db.user.delete({ where: { id } });
  return new NextResponse(null, { status: 204 });
}
```

### Typed API Client

```ts
// lib/api.ts — Type-safe fetch wrapper
async function apiFetch<T>(
  url: string,
  options?: RequestInit
): Promise<T> {
  const res = await fetch(url, {
    headers: { "Content-Type": "application/json" },
    ...options,
  });

  if (!res.ok) {
    const error = await res.json();
    throw new Error(error.message ?? "API error");
  }

  return res.json() as Promise<T>;
}

// Usage
const users = await apiFetch<User[]>("/api/users");
const newUser = await apiFetch<User>("/api/users", {
  method: "POST",
  body: JSON.stringify({ name: "Alice", email: "alice@example.com" }),
});
```

---

## 10. Layouts, Templates & Metadata

### Root Layout

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

// Static metadata
export const metadata: Metadata = {
  title: {
    template: "%s | My App",   // Page title template
    default: "My App",
  },
  description: "A Next.js application",
  openGraph: {
    type: "website",
    url: "https://myapp.com",
  },
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

### Dynamic Metadata

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from "next";

interface Props {
  params: Promise<{ slug: string }>;
}

// Dynamic metadata — called before rendering
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await fetchPost(slug);

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      images: [{ url: post.coverImage }],
    },
  };
}

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  return <article>{post.content}</article>;
}
```

### Nested Layouts

```tsx
// app/(dashboard)/layout.tsx
import Sidebar from "@/components/Sidebar";
import Header from "@/components/Header";

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <div className="flex-1 flex flex-col">
        <Header />
        <main className="flex-1 overflow-auto p-6">{children}</main>
      </div>
    </div>
  );
}
```

---

## 11. Middleware

Middleware runs **before** a request completes — on the Edge Runtime.

```ts
// middleware.ts (at the project root)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("auth-token")?.value;
  const isAuthPage = request.nextUrl.pathname.startsWith("/login");
  const isProtected = request.nextUrl.pathname.startsWith("/dashboard");

  // Redirect unauthenticated users
  if (isProtected && !token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // Redirect authenticated users away from auth pages
  if (isAuthPage && token) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  // Add custom headers
  const response = NextResponse.next();
  response.headers.set("x-pathname", request.nextUrl.pathname);
  return response;
}

// Only run on these paths
export const config = {
  matcher: ["/dashboard/:path*", "/login"],
};
```

---

## 12. State Management

### useState & useReducer (Local State)

```tsx
"use client";
import { useReducer } from "react";

interface CartItem {
  id: string;
  name: string;
  quantity: number;
  price: number;
}

type CartAction =
  | { type: "ADD_ITEM"; item: CartItem }
  | { type: "REMOVE_ITEM"; id: string }
  | { type: "UPDATE_QUANTITY"; id: string; quantity: number }
  | { type: "CLEAR" };

function cartReducer(state: CartItem[], action: CartAction): CartItem[] {
  switch (action.type) {
    case "ADD_ITEM":
      const existing = state.find((i) => i.id === action.item.id);
      if (existing) {
        return state.map((i) =>
          i.id === action.item.id ? { ...i, quantity: i.quantity + 1 } : i
        );
      }
      return [...state, action.item];

    case "REMOVE_ITEM":
      return state.filter((i) => i.id !== action.id);

    case "UPDATE_QUANTITY":
      return state.map((i) =>
        i.id === action.id ? { ...i, quantity: action.quantity } : i
      );

    case "CLEAR":
      return [];

    default:
      return state;
  }
}

export default function Cart() {
  const [cart, dispatch] = useReducer(cartReducer, []);
  const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);

  return (
    <div>
      <p>Total: ${total.toFixed(2)}</p>
      <button onClick={() => dispatch({ type: "CLEAR" })}>Clear Cart</button>
    </div>
  );
}
```

### React Context with TypeScript

```tsx
// contexts/ThemeContext.tsx
"use client";
import { createContext, useContext, useState, ReactNode } from "react";

type Theme = "light" | "dark";

interface ThemeContextType {
  theme: Theme;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggleTheme = () => setTheme((t) => (t === "light" ? "dark" : "light"));

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Custom hook with null guard
export function useTheme(): ThemeContextType {
  const context = useContext(ThemeContext);
  if (!context) throw new Error("useTheme must be used within ThemeProvider");
  return context;
}
```

---

## 13. Forms & Server Actions

### Server Action (No API Route Needed)

```tsx
// app/contact/page.tsx
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";

// Validation schema
const ContactSchema = z.object({
  name: z.string().min(2, "Name too short"),
  email: z.string().email("Invalid email"),
  message: z.string().min(10, "Message too short"),
});

// Server Action — runs on the server
async function submitContact(formData: FormData) {
  "use server";

  const raw = {
    name: formData.get("name"),
    email: formData.get("email"),
    message: formData.get("message"),
  };

  const result = ContactSchema.safeParse(raw);
  if (!result.success) {
    // Return errors — use useFormState for this in real apps
    throw new Error(result.error.issues[0].message);
  }

  await db.contact.create({ data: result.data });
  revalidatePath("/admin/contacts");
  redirect("/contact/success");
}

export default function ContactPage() {
  return (
    <form action={submitContact} className="space-y-4">
      <input name="name" placeholder="Your name" required />
      <input name="email" type="email" placeholder="Email" required />
      <textarea name="message" placeholder="Message" required />
      <button type="submit">Send Message</button>
    </form>
  );
}
```

### useActionState (Client + Server)

```tsx
"use client";
import { useActionState } from "react";

interface FormState {
  errors?: { name?: string[]; email?: string[] };
  message?: string;
}

async function createUser(
  prevState: FormState,
  formData: FormData
): Promise<FormState> {
  "use server";
  // ... validation and DB logic
  return { message: "User created!" };
}

export default function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(createUser, {});

  return (
    <form action={formAction}>
      <input name="name" />
      {state.errors?.name && <p className="text-red-500">{state.errors.name[0]}</p>}

      <input name="email" type="email" />
      {state.errors?.email && <p className="text-red-500">{state.errors.email[0]}</p>}

      <button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Create User"}
      </button>

      {state.message && <p className="text-green-500">{state.message}</p>}
    </form>
  );
}
```

---

## 14. Authentication Patterns

### Next-Auth v5 (Auth.js) Setup

```ts
// auth.ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";
import Credentials from "next-auth/providers/credentials";
import { z } from "zod";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    GitHub,
    Credentials({
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        const parsed = z.object({
          email: z.string().email(),
          password: z.string().min(8),
        }).safeParse(credentials);

        if (!parsed.success) return null;

        const user = await db.user.findUnique({
          where: { email: parsed.data.email },
        });

        if (!user || !verifyPassword(parsed.data.password, user.passwordHash)) {
          return null;
        }

        return { id: user.id, email: user.email, name: user.name };
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) token.id = user.id;
      return token;
    },
    session({ session, token }) {
      session.user.id = token.id as string;
      return session;
    },
  },
});
```

```tsx
// app/api/auth/[...nextauth]/route.ts
import { handlers } from "@/auth";
export const { GET, POST } = handlers;
```

```tsx
// Accessing session in a Server Component
import { auth } from "@/auth";

export default async function ProfilePage() {
  const session = await auth();
  if (!session?.user) redirect("/login");

  return <h1>Welcome, {session.user.name}</h1>;
}
```

---

## 15. Performance Optimization

### Image Optimization

```tsx
import Image from "next/image";

// Always use next/image — automatic WebP, lazy loading, size optimization
export default function ProductImage() {
  return (
    <Image
      src="/product.jpg"
      alt="Product photo"
      width={800}
      height={600}
      priority          // Use for above-the-fold images
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,..."
      className="rounded-lg"
    />
  );
}
```

### Dynamic Imports (Code Splitting)

```tsx
import dynamic from "next/dynamic";

// Only loads when rendered
const HeavyChart = dynamic(() => import("@/components/HeavyChart"), {
  loading: () => <p>Loading chart...</p>,
  ssr: false,  // Don't render on server (e.g., for window-dependent libs)
});

// Usage is the same as a normal import
export default function Dashboard() {
  return <HeavyChart data={data} />;
}
```

### Suspense & Streaming

```tsx
// app/dashboard/page.tsx
import { Suspense } from "react";
import SlowAnalytics from "./SlowAnalytics";
import QuickStats from "./QuickStats";

export default function DashboardPage() {
  return (
    <div>
      {/* Renders immediately */}
      <QuickStats />

      {/* Streams in when ready — doesn't block the page */}
      <Suspense fallback={<div className="animate-pulse h-64 bg-gray-200 rounded" />}>
        <SlowAnalytics />
      </Suspense>
    </div>
  );
}
```

### React `cache` for Deduplication

```ts
// lib/data.ts
import { cache } from "react";

// Identical calls are deduplicated within one render
export const getUser = cache(async (id: string) => {
  console.log("Fetching user:", id); // Only logs once even if called many times
  return db.user.findUnique({ where: { id } });
});
```

---

## 16. Error Handling

### Error Boundary (`error.tsx`)

```tsx
// app/blog/error.tsx
"use client"; // Error boundaries must be Client Components

import { useEffect } from "react";

interface ErrorProps {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function BlogError({ error, reset }: ErrorProps) {
  useEffect(() => {
    // Log to an error reporting service
    console.error(error);
  }, [error]);

  return (
    <div className="text-center py-12">
      <h2 className="text-2xl font-bold text-red-600">Something went wrong</h2>
      <p className="text-gray-600 mt-2">{error.message}</p>
      <button
        onClick={reset}
        className="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
      >
        Try again
      </button>
    </div>
  );
}
```

### Not Found (`not-found.tsx`)

```tsx
// app/not-found.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="text-center py-24">
      <h1 className="text-6xl font-bold text-gray-300">404</h1>
      <p className="mt-4 text-xl text-gray-600">Page not found</p>
      <Link href="/" className="mt-8 inline-block text-blue-500 hover:underline">
        Go back home
      </Link>
    </div>
  );
}
```

### `notFound()` in Server Components

```tsx
// app/blog/[slug]/page.tsx
import { notFound } from "next/navigation";

export default async function BlogPost({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetchPost(slug);

  if (!post) notFound(); // Renders not-found.tsx automatically

  return <article>{post.content}</article>;
}
```

---

## 17. Testing

### Setup

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom ts-jest
```

```ts
// jest.config.ts
import type { Config } from "jest";
import nextJest from "next/jest.js";

const createJestConfig = nextJest({ dir: "./" });

const config: Config = {
  coverageProvider: "v8",
  testEnvironment: "jsdom",
  setupFilesAfterFramework: ["<rootDir>/jest.setup.ts"],
};

export default createJestConfig(config);
```

### Component Test

```tsx
// __tests__/Counter.test.tsx
import { render, screen, fireEvent } from "@testing-library/react";
import Counter from "@/components/Counter";

describe("Counter", () => {
  it("renders initial count", () => {
    render(<Counter initialCount={5} />);
    expect(screen.getByText("Count: 5")).toBeInTheDocument();
  });

  it("increments on button click", () => {
    render(<Counter initialCount={0} />);
    fireEvent.click(screen.getByRole("button", { name: /increment/i }));
    expect(screen.getByText("Count: 1")).toBeInTheDocument();
  });
});
```

### API Route Test

```ts
// __tests__/api/users.test.ts
import { GET, POST } from "@/app/api/users/route";
import { NextRequest } from "next/server";

describe("GET /api/users", () => {
  it("returns users array", async () => {
    const req = new NextRequest("http://localhost/api/users");
    const res = await GET(req);

    expect(res.status).toBe(200);
    const data = await res.json();
    expect(Array.isArray(data)).toBe(true);
  });
});
```

---

## 18. Deployment

### Environment Variables

```bash
# .env.local (development — never commit)
DATABASE_URL="postgresql://user:pass@localhost:5432/mydb"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# .env.production (set in hosting platform)
# .env (shared defaults)
NEXT_PUBLIC_API_URL="https://api.myapp.com"  # NEXT_PUBLIC_ prefix = exposed to browser
```

```ts
// lib/env.ts — Type-safe env validation with Zod
import { z } from "zod";

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  NEXTAUTH_SECRET: z.string().min(32),
  NEXT_PUBLIC_API_URL: z.string().url(),
});

export const env = envSchema.parse(process.env);
// Now use env.DATABASE_URL instead of process.env.DATABASE_URL
```

### Vercel Deployment

```bash
npm install -g vercel
vercel         # Deploy to preview
vercel --prod  # Deploy to production
```

### Docker

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

```ts
// next.config.ts — Enable standalone output for Docker
const config = {
  output: "standalone",
};
export default config;
```

---

## 19. Advanced Patterns

### Custom Hooks

```tsx
// hooks/useLocalStorage.ts
"use client";
import { useState, useEffect } from "react";

function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === "undefined") return initialValue;
    try {
      const stored = window.localStorage.getItem(key);
      return stored ? (JSON.parse(stored) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    window.localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

export default useLocalStorage;

// Usage
const [theme, setTheme] = useLocalStorage<"light" | "dark">("theme", "light");
```

### Higher-Order Components (HOC)

```tsx
// hocs/withAuth.tsx
import { redirect } from "next/navigation";
import { auth } from "@/auth";
import type { ComponentType } from "react";

function withAuth<P extends object>(Component: ComponentType<P>) {
  return async function AuthenticatedComponent(props: P) {
    const session = await auth();
    if (!session) redirect("/login");
    return <Component {...props} />;
  };
}

export default withAuth;

// Usage
const ProtectedDashboard = withAuth(DashboardPage);
```

### Zod for Runtime Validation

```ts
// lib/validations.ts
import { z } from "zod";

export const CreatePostSchema = z.object({
  title: z.string().min(3).max(100),
  content: z.string().min(10),
  tags: z.array(z.string()).max(5),
  published: z.boolean().default(false),
});

export type CreatePostInput = z.infer<typeof CreatePostSchema>;

// In a Server Action:
export async function createPost(data: unknown) {
  const result = CreatePostSchema.safeParse(data);
  if (!result.success) {
    return { error: result.error.flatten() };
  }
  // result.data is fully typed here
  return db.post.create({ data: result.data });
}
```

---

## 20. Best Practices Cheatsheet

### Component Rules

```
✅ Default to Server Components
✅ Use "use client" only when needed (state, events, browser APIs)
✅ Push Client Components as far down the tree as possible
✅ Co-locate types with the component they belong to
✅ Use Suspense for async boundaries
```

### TypeScript Rules

```
✅ Enable strict mode in tsconfig.json
✅ Avoid `any` — use `unknown` instead
✅ Use Zod/Valibot for runtime validation (types don't exist at runtime)
✅ Use Omit/Pick/Partial utility types to derive types
✅ Use `satisfies` operator for type inference with literals
```

### Performance Rules

```
✅ Always use next/image for images
✅ Use next/font for fonts (no layout shift)
✅ Use dynamic() for heavy client-side libraries
✅ Fetch in parallel with Promise.all
✅ Use React cache() to deduplicate server requests
✅ Use generateStaticParams for known dynamic routes
```

### Security Rules

```
✅ Never expose sensitive env vars without NEXT_PUBLIC_ prefix
✅ Validate all inputs in Server Actions and API Routes with Zod
✅ Use CSRF protection for mutations (Next-Auth handles this)
✅ Sanitize user content before rendering
✅ Use Content Security Policy headers in next.config.ts
```

### File Naming Conventions

```
app/page.tsx            → Page component (route)
app/layout.tsx          → Layout wrapper
app/loading.tsx         → Suspense loading UI
app/error.tsx           → Error boundary (must be "use client")
app/not-found.tsx       → 404 UI
app/route.ts            → API route handler (no JSX)
components/Button.tsx   → PascalCase for components
lib/utils.ts            → camelCase for utilities
hooks/useUser.ts        → camelCase, prefixed with "use"
types/index.ts          → Types and interfaces
```

---

## Quick Reference

### Next.js Special Files

| File | Purpose |
|---|---|
| `page.tsx` | UI for a route, makes the route publicly accessible |
| `layout.tsx` | Shared UI for a segment and its children |
| `loading.tsx` | Loading UI shown while the page/layout loads |
| `error.tsx` | Error UI, must be a Client Component |
| `not-found.tsx` | UI for 404 errors from `notFound()` |
| `route.ts` | API endpoint, no UI |
| `middleware.ts` | Runs before every request (project root) |
| `template.tsx` | Like layout but re-renders on each navigation |

### Caching at a Glance

| Option | Behavior | Use Case |
|---|---|---|
| `cache: "force-cache"` | Cache forever (default) | Static content |
| `next: { revalidate: N }` | Revalidate every N seconds | ISR — product listings |
| `cache: "no-store"` | Never cache | User-specific data |
| `revalidatePath("/path")` | Manually purge a path's cache | After form submission |
| `revalidateTag("tag")` | Purge all fetches with a tag | After data changes |

---

*Built with ❤️ using Next.js 15 + TypeScript 5*