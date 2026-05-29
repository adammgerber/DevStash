# 🚀 DevStash — Project Overview

> **Store Smarter. Build Faster.**
> A centralized, AI-enhanced knowledge hub for code snippets, prompts, docs, commands, links, and more.

**Status:** 🟡 In planning — ready for environment setup & UI scaffolding

---

## 📌 The Problem

Developers keep their essentials scattered across too many places:

- 🧩 Code snippets in VS Code or Notion
- 🤖 AI prompts buried in chat history
- 📄 Context files lost inside projects
- 🔖 Useful links drowning in bookmarks
- 📁 Docs in random folders
- ⌨️ Commands in stray `.txt` files
- 📦 Project templates scattered across GitHub gists
- 🐚 One-liners lost in `bash` history

The result: **constant context switching, lost knowledge, and inconsistent workflows.**

➡️ **DevStash provides ONE searchable, AI-enhanced hub for all developer knowledge and resources.**

---

## 🧑‍💻 Target Users

| Persona                        | Core Needs                                  |
| ------------------------------ | ------------------------------------------- |
| 👩‍💻 **Everyday Developer**     | Quick access to snippets, commands, links   |
| 🤖 **AI-First Developer**       | Store prompts, workflows, and context files |
| 🎓 **Content Creator / Educator** | Save course notes and reusable code         |
| 🏗️ **Full-Stack Builder**       | Patterns, boilerplates, API references      |

---

## ✨ Core Features

### A) Items & System Item Types

Every item belongs to one type. Built-in (system) types:

| Type        | Icon | Notes                          |
| ----------- | ---- | ------------------------------ |
| Snippet     | `</>` | Syntax-highlighted code        |
| Prompt      | 💬   | Reusable AI prompts            |
| Note        | 📝   | Markdown-rendered text         |
| Command     | ⌨️   | Shell / CLI one-liners         |
| File        | 📎   | Uploaded documents/templates   |
| Image       | 🖼️   | Screenshots, diagrams, assets  |
| URL         | 🔗   | Bookmarked references          |

> 🔒 **Custom item types** are available to Pro users.

### B) Collections

Organize items into collections — **mixed item types allowed**.
Examples: *React Patterns*, *Context Files*, *Python Snippets*.

### C) Search 🔍

Full-text search across **content, tags, titles, and types**.

### D) Authentication 🔐

- Email + Password
- GitHub OAuth

### E) Additional Features

- ⭐ Favorites & 📌 pinned items
- 🕒 Recently used
- 📥 Import from files
- ✍️ Markdown editor for text items
- 📤 File uploads (images, docs, templates)
- 💾 Export (JSON / ZIP)
- 🌙 Dark mode (default)

### F) AI Superpowers 🧠

- 🏷️ Auto-tagging
- 📋 AI summaries
- 💡 Explain Code
- ⚡ Prompt optimization

> Powered by **OpenAI `gpt-5-nano`** · Pro-tier feature

---

## 🗄️ Data Model

> ⚠️ **Rough draft.** This schema is a starting point and **will evolve** as features firm up. Cascade rules, indexes, and NextAuth tables below are suggestions, not final.

```prisma
// schema.prisma — DEVSTASH (DRAFT)

model User {
  id                   String   @id @default(cuid())
  email                String   @unique
  password             String?  // null for OAuth-only accounts
  isPro                Boolean  @default(false)
  stripeCustomerId     String?
  stripeSubscriptionId String?

  items       Item[]
  itemTypes   ItemType[]
  collections Collection[]
  tags        Tag[]

  // NextAuth relations (see block below)
  accounts    Account[]
  sessions    Session[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model Item {
  id          String   @id @default(cuid())
  title       String
  contentType String   // "text" | "file"
  content     String?  // used for text-based types
  fileUrl     String?
  fileName    String?
  fileSize    Int?
  url         String?
  description String?
  language    String?  // for syntax highlighting (e.g. "ts", "py")
  isFavorite  Boolean  @default(false)
  isPinned    Boolean  @default(false)

  userId String
  user   User @relation(fields: [userId], references: [id], onDelete: Cascade)

  typeId String
  type   ItemType @relation(fields: [typeId], references: [id])

  collectionId String?
  collection   Collection? @relation(fields: [collectionId], references: [id], onDelete: SetNull)

  tags ItemTag[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
  @@index([collectionId])
  @@index([typeId])
}

model ItemType {
  id       String  @id @default(cuid())
  name     String
  icon     String?
  color    String?
  isSystem Boolean @default(false) // seeded system types vs. user-created

  userId String? // null for system types
  user   User?   @relation(fields: [userId], references: [id], onDelete: Cascade)

  items Item[]

  @@index([userId])
}

model Collection {
  id          String  @id @default(cuid())
  name        String
  description String?
  isFavorite  Boolean @default(false)

  userId String
  user   User @relation(fields: [userId], references: [id], onDelete: Cascade)

  items Item[]

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
}

model Tag {
  id     String @id @default(cuid())
  name   String
  userId String
  user   User @relation(fields: [userId], references: [id], onDelete: Cascade)

  items ItemTag[]

  @@unique([userId, name]) // no duplicate tag names per user
  @@index([userId])
}

model ItemTag {
  itemId String
  tagId  String

  item Item @relation(fields: [itemId], references: [id], onDelete: Cascade)
  tag  Tag  @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([itemId, tagId])
}
```

> 📌 **NextAuth v5** with the Prisma adapter expects the following tables. Include them if you use database sessions; if you use JWT sessions with the Credentials provider you may only need `Account` for GitHub linking.

```prisma
model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String?
  access_token      String?
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime
  @@unique([identifier, token])
}
```

---

## 🧱 Tech Stack

| Category         | Choice                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| 🖼️ Framework      | [Next.js (React 19)](https://nextjs.org/)                              |
| 🔤 Language       | [TypeScript](https://www.typescriptlang.org/)                          |
| 🗄️ Database       | [Neon PostgreSQL](https://neon.tech/) + [Prisma ORM](https://www.prisma.io/) |
| ⚡ Caching        | [Redis](https://redis.io/) / [Upstash](https://upstash.com/) *(optional)* |
| 📦 File Storage   | [Cloudflare R2](https://developers.cloudflare.com/r2/)                 |
| 🎨 CSS / UI       | [Tailwind CSS v4](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) |
| 🔐 Auth           | [NextAuth v5](https://authjs.dev/) (email + GitHub)                    |
| 🧠 AI             | [OpenAI](https://platform.openai.com/) `gpt-5-nano`                    |
| ☁️ Deployment     | [Vercel](https://vercel.com/) *(likely)*                               |
| 🩺 Monitoring     | [Sentry](https://sentry.io/) *(later)*                                 |
| 💳 Payments       | [Stripe](https://stripe.com/) (subscriptions + webhooks)              |

### 🔑 Expected Environment Variables

```bash
# Database
DATABASE_URL=
DIRECT_URL=                 # Neon pooled vs. direct connection

# Auth
AUTH_SECRET=
GITHUB_ID=
GITHUB_SECRET=

# Storage (Cloudflare R2)
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=

# AI
OPENAI_API_KEY=

# Payments
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PRICE_ID_MONTHLY=
NEXT_PUBLIC_STRIPE_PRICE_ID_YEARLY=

# Cache (optional)
REDIS_URL=
```

---

## 💰 Monetization

| Plan     | Price             | Limits                       | Features                                                |
| -------- | ----------------- | ---------------------------- | ------------------------------------------------------- |
| 🆓 **Free** | $0                | 50 items · 3 collections     | Basic search, image uploads, **no AI**                  |
| 💎 **Pro**  | $8/mo or $72/yr   | Unlimited                    | File uploads, custom types, AI features, export         |

> 💳 **Stripe** handles subscriptions; **webhooks** keep `isPro` and subscription state in sync.

---

## 🎨 UI / UX

- 🌙 **Dark mode first**
- ✨ Minimal, developer-friendly UI
- 🌈 Syntax highlighting for code
- 💡 Inspired by **Notion, Linear, and Raycast**

### Layout

- 📂 **Collapsible sidebar** with filters & collections
- 🗂️ Main grid/list workspace
- 🖥️ Full-screen item editor

### Responsive

- 📱 Mobile drawer for the sidebar
- 👆 Touch-optimized icons and buttons

---

## 🔌 System Architecture

```mermaid
graph TD;
  Client["🖥️ Client (Next.js / React 19)"] <--> API["⚙️ Next.js API / Server Actions"];
  API --> Postgres[("🗄️ Neon PostgreSQL")];
  API --> R2[("📦 Cloudflare R2")];
  API --> OpenAI["🧠 OpenAI gpt-5-nano"];
  API --> Redis[("⚡ Redis Cache")];
  API --> Stripe["💳 Stripe"];
```

### 🔐 Auth Flow

```mermaid
flowchart LR
  User["👤 User"] --> Login["🔑 Login"]
  Login --> NextAuth["NextAuth v5"]
  NextAuth --> Providers{"Email / GitHub"}
  Providers --> Session["🪪 Session"]
  Session --> AppAccess["✅ App Access"]
```

### 🧠 AI Feature Flow

```mermaid
flowchart TD
  ItemContent["📄 Item Content"] --> API["⚙️ API"]
  API --> Gate{"💎 Pro user?"}
  Gate -->|No| Blocked["🚫 Upsell to Pro"]
  Gate -->|Yes| OpenAI["🧠 OpenAI"]
  OpenAI --> Suggestions{{"🏷️ Tags / 📋 Summary / 💡 Explain Code"}}
  Suggestions --> UI_Update["✨ UI Update"]
```

---

## 🗂️ Development Workflow *(for the course)*

- 🌿 **One branch per lesson** — students can follow along and compare
- 🛠️ Use **Cursor / Claude Code / ChatGPT** for assistance
- 🩺 **Sentry** for runtime monitoring & error tracking
- ⚙️ **GitHub Actions** *(optional)* for CI

**Branch example:**

```bash
git switch -c lesson-01-setup
```

---

## 🧭 Roadmap

### ✅ MVP

- Items CRUD
- Collections
- Search
- Basic tags
- Free-tier limits

### 💎 Pro Phase

- AI features
- Custom item types
- File uploads
- Export
- Billing & upgrade flow

### 🔮 Future Enhancements

- 🤝 Shared collections
- 🏢 Team / Org plans
- 🧩 VS Code extension
- 🌐 Browser extension
- ⌨️ API + CLI tool

---

🏗️ **DevStash — Store Smarter. Build Faster.**
