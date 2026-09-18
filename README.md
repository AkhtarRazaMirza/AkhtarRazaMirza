# Hi, I'm Akhtar Raza 👋

### Full-Stack Developer · Product Builder

I like building things from scratch and figuring out how all the pieces fit together.

Most of my work is around **TypeScript, React, Next.js, Node.js, PostgreSQL, and modern backend architecture**. Recently, I've also been spending a lot of time exploring **AI-powered products and agentic workflows**.

I started with small JavaScript projects and gradually moved into full-stack applications, authentication systems, real-time applications, monorepos, third-party integrations, and products with real users and real deployment constraints.

I care less about having a long list of technologies and more about understanding **why something should be built a certain way**.

---

## What I'm working on

I'm currently focused on building larger projects instead of jumping between small tutorials.

A few things I've been working on:

* Full-stack SaaS applications
* AI-powered productivity tools
* Developer tools
* Job and career platforms
* Form and workflow systems
* Authentication and API infrastructure
* Real-time applications
* Type-safe monorepos

I'm especially interested in the part of software engineering where a project goes from:

**idea → architecture → implementation → deployment → debugging → improvement**

That's the part I enjoy the most.

---

# Featured Projects

## 🧠 Stelix

### AI-powered productivity command center

Stelix started with a simple question:

**What if email, calendar, and common productivity workflows could be handled from one place?**

Instead of building another isolated productivity app, I experimented with connecting existing tools and putting a workflow layer on top of them.

Users can work with Gmail, Google Calendar, and AI-assisted workflows from a single workspace.

### What I worked with

`Next.js` · `React` · `TypeScript` · `Express` · `PostgreSQL` · `Drizzle ORM` · `JWT` · `Gmail` · `Google Calendar`

### Things I learned building it

* OAuth and third-party integrations
* Backend API design
* Database modelling
* Authentication flows
* AI-assisted workflows
* Service/repository architecture
* Handling production deployment issues
* Working with systems that depend on external APIs

→ **[View Stelix](https://github.com/AkhtarRazaMirza/stelix)**

---

## 🧩 Form Engine

### A full-stack form builder

Form Engine is a form product where users can create forms, arrange fields, publish them, share a public URL, and manage responses.

The project became an opportunity to go deeper into backend architecture rather than simply building CRUD screens.

### Highlights

* Visual form builder
* Drag-and-drop field ordering
* Public/private form flows
* Authentication
* Per-resource authorization
* Response management
* CSV export
* Dashboard analytics
* Type-safe API contracts
* OpenAPI documentation
* Transaction-based operations

### Architecture

```text
Next.js
   │
   │ tRPC
   ▼
Express API
   │
   ▼
Service Layer
   │
   ▼
Drizzle ORM
   │
   ▼
PostgreSQL
```

The project uses a pnpm/Turborepo workspace with separate applications and shared packages.

One of the things I focused on was keeping the boundaries between the web application, API, services, and database clear.

### Stack

`Next.js 16` · `React 19` · `TypeScript` · `tRPC` · `Express 5` · `PostgreSQL` · `Drizzle` · `Turborepo` · `pnpm` · `Tailwind CSS`

→ **[View Form Engine](https://github.com/AkhtarRazaMirza/Form-Engine)**

---

## 📊 PollBoard

### Real-time polling and analytics

PollBoard is a polling platform designed for classrooms, teams, events, demo days, clubs, and hackathons.

The interesting part wasn't creating a poll form.

It was making the application behave like a real-time system.

### Features

* Multi-question polls
* Anonymous and authenticated voting
* Poll expiration
* Duplicate vote protection
* Live analytics
* Socket.IO rooms
* Viewer presence
* CSV export
* Responsive dashboard
* JWT authentication
* Zod validation
* API rate limiting

### Realtime architecture

Instead of broadcasting every update to every connected client, polls use dedicated Socket.IO rooms.

```text
Poll A
 ├── Creator
 ├── Viewer
 └── Viewer

Poll B
 ├── Creator
 └── Viewer
```

An update to Poll A stays inside Poll A's room.

This was a good project for understanding how realtime communication changes the way you think about backend state and client updates.

### Stack

`React` · `Vite` · `Node.js` · `Express` · `MongoDB` · `Mongoose` · `Socket.IO` · `JWT` · `Zod`

→ **[View PollBoard](https://github.com/AkhtarRazaMirza/PollBoard)**

---

## 🤖 NoteBook-ML

### AI-powered learning workspace

NoteBook-ML is one of my projects focused specifically on practical AI applications.

The idea is to explore how AI can be integrated into an actual product rather than simply putting a chatbot on a page.

The project has pushed me to work with areas such as:

* AI-assisted workflows
* Document processing
* Retrieval-based systems
* Embeddings
* Vector search
* AI-generated content
* Product-oriented AI interfaces

### Stack

`Next.js` · `React` · `TypeScript` · `AI` · `PostgreSQL`

→ **[View NoteBook-ML](https://github.com/AkhtarRazaMirza/NoteBook-ML)**

---

## 💼 Job Hub

### AI-assisted job discovery platform

Job Hub is an application I'm building around the job-search workflow.

The goal is to make searching for remote opportunities more structured instead of treating job hunting as a collection of browser tabs and spreadsheets.

I'm approaching it as a proper product, with attention to:

* Candidate profiles
* Job discovery
* Matching
* Backend architecture
* Data modelling
* AI-assisted workflows
* Scalability
* Maintainable project structure

This project is still under active development, so the repository documents both what exists today and what is planned.

→ **[View Job Hub](https://github.com/AkhtarRazaMirza/job-Hub)**

---

# 🛠️ My Main Stack

I don't consider this a list of everything I've ever touched.

These are the technologies I use most often when building my current projects.

### Frontend

```text
TypeScript
JavaScript
React
Next.js
Tailwind CSS
HTML
CSS / SCSS
```

### Backend

```text
Node.js
Express.js
REST APIs
tRPC
JWT Authentication
Zod
```

### Database

```text
PostgreSQL
MongoDB
Drizzle ORM
Mongoose
```

### Engineering & Tooling

```text
Git
GitHub
pnpm
Turborepo
Docker
Docker Compose
Vite
ESLint
Prettier
```

### AI / Data

```text
LLM APIs
AI Agents
RAG
Embeddings
Vector Search
AI Workflow Automation
```

---

# 🧱 How I Like to Build

Over time I've started paying more attention to things that aren't immediately visible in a UI.

For example:

**Authentication**

Not just:

> "There is a login page."

But:

> How are sessions stored?
> What happens when a session expires?
> Can one user access another user's resources?
> What happens when an external OAuth provider fails?

**Database**

Not just:

> "The app uses PostgreSQL."

But:

> How should relationships work?
> Where should constraints live?
> Which operations need transactions?
> What happens when the data grows?

**APIs**

Not just:

> "The frontend calls an API."

But:

> Where should validation happen?
> Where should authorization happen?
> How should errors be represented?
> How do we keep the contract consistent?

**Performance**

Not just:

> "The page works."

But:

> What is actually slowing it down?
> Is the problem the frontend, API, database, network, or deployment environment?

Those questions have become a bigger part of how I approach projects.

---

# 🔍 Things I'm Currently Learning

There is still a lot I don't know.

Some areas I'm actively improving:

* Distributed systems fundamentals
* Better database design
* Backend scalability
* Caching strategies
* Queues and background jobs
* Observability
* Testing larger applications
* System design
* AI agents and tool calling
* RAG architectures
* Production deployment
* Performance optimization

I prefer learning these through projects because it forces me to deal with the parts that tutorials usually skip.

---

# 📈 My Development Journey

My GitHub is basically a record of how I've learned.

It started with small projects:

```text
HTML
  ↓
CSS
  ↓
JavaScript
  ↓
React
  ↓
TypeScript
  ↓
Node.js / Express
  ↓
Databases
  ↓
Authentication
  ↓
Full-Stack Applications
  ↓
Monorepos & Architecture
  ↓
AI-powered Products
```

Some of the older repositories are intentionally kept around because they show where I started.

The newer repositories are where I'm trying to apply what I've learned at a larger scale.

---

# 🧪 I Build, Break, Fix, Repeat

A large part of my learning comes from things going wrong.

Production bugs.

Slow pages.

Authentication edge cases.

Bad database queries.

Deployment failures.

CORS issues.

Environment variables.

Third-party API problems.

Things that work perfectly on localhost and then decide to behave differently in production.

Those problems are frustrating, but they're also where I usually learn the most.

---

# 🌐 Find Me

### Portfolio

**[akhtarraza.in](https://www.akhtarraza.in/)**

My portfolio contains my resume, projects, and other work.

### GitHub

**[github.com/AkhtarRazaMirza](https://github.com/AkhtarRazaMirza)**

You're already here.

### LinkedIn

**[Add your LinkedIn profile here]**

---

# 📌 A few repositories worth exploring

| Project           | What it demonstrates                                    |
| ----------------- | ------------------------------------------------------- |
| **Stelix**        | AI workflows, integrations, full-stack architecture     |
| **Form Engine**   | Type-safe architecture, auth, authorization, PostgreSQL |
| **PollBoard**     | Realtime systems, Socket.IO, analytics                  |
| **NoteBook-ML**   | AI product development                                  |
| **Job Hub**       | Product architecture and job-platform workflows         |
| **Portfolio**     | Personal website and frontend work                      |
| **Auth-Service**  | Backend authentication                                  |
| **trpc-monorepo** | Type-safe monorepo architecture                         |

---

## Currently building

**Products, not just projects.**

I'm trying to move from:

> "Can I make this work?"

to:

> "Can I make this reliable, understandable, maintainable, and useful?"

That's the direction I'm taking my engineering journey.

---

### Thanks for stopping by.

If you find something interesting in one of my repositories, feel free to explore the code.
