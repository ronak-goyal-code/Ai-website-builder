# AI App Builder Platform

An AI-powered full-stack application that transforms natural language prompts into production-ready React applications. Users can generate, preview, improve, and export complete web applications using advanced AI models and autonomous coding agents.

## 🚀 Overview

AI App Builder enables users to describe an application in plain English and instantly receive working React code with a live preview environment.

The platform combines Generative AI, autonomous coding agents, real-time code rendering, and a credit-based SaaS architecture to deliver an end-to-end application development experience similar to modern AI coding platforms.

---

## ✨ Key Features

### AI-Powered Application Generation

* Generate complete React applications from natural language prompts
* Structured JSON-based code generation workflow
* Automatic dependency validation
* Real-time streaming AI responses

### Interactive Workspace

* Persistent chat history
* Live application preview using Sandpack
* File explorer and code viewer
* Real-time project updates

### AI Agent Improvements

* Autonomous code enhancement using Cline SDK
* File-by-file code modifications
* Streaming reasoning and progress updates
* Incremental application improvements without full regeneration

### Error Detection & Auto Fix

* Runtime and compilation error monitoring
* One-click AI-powered bug fixing
* Context-aware code corrections

### Media Support

* Image upload integration
* Cloud-based asset storage
* AI-assisted image context understanding

### Subscription & Credit System

* Multi-tier subscription plans
* Usage-based credit management
* Secure billing integration
* Plan-aware feature access

### Project Management

* Workspace persistence
* Project history tracking
* Project deletion and management
* Export generated projects as ZIP packages

---

## 🛠 Tech Stack

### Frontend

* Next.js 15
* TypeScript
* Tailwind CSS
* Shadcn UI
* Sandpack
* React Markdown

### Backend

* Next.js API Routes
* Prisma ORM
* PostgreSQL (Supabase)

### Authentication & Billing

* Clerk Authentication
* Google OAuth

### Artificial Intelligence

* Groq Ai
* Cline SDK
* Prompt Engineering Pipeline

### Infrastructure

* Supabase Database
* Supabase Storage
* Arcjet Rate Limiting

---

## 🏗 System Architecture

User Prompt
↓
Groq AI Processing
↓
Structured Code Generation
↓
Dependency Validation
↓
Database Persistence
↓
Sandpack Live Preview
↓
AI Agent Improvements (Cline SDK)

---

## 📊 Core Functionalities

### Workspace Model

Stores:

* Chat Messages
* Generated Files
* Dependencies
* Project Metadata

### User Model

Stores:

* Authentication Data
* Subscription Plan
* Credits
* Project Ownership

---

## ⚙️ Environment Variables

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=

DATABASE_URL=

Groq_API_KEY=

ARCJET_KEY=
```

---

## 🚀 Installation

```bash
git clone <repository-url>

cd ai-app-builder

npm install

npx prisma generate

npx prisma db push

npm run dev
```

Application runs on:

```bash
http://localhost:3000
```

---

## 🎯 Highlights

* AI-driven code generation platform
* Autonomous agent-based code improvements
* Real-time code preview environment
* SaaS subscription architecture
* Production-ready full-stack implementation
* Modern developer experience

---

## 📈 Future Enhancements

* Multi-model AI support
* Team collaboration
* Version history
* GitHub integration
* One-click deployment
* Custom design system generation

---

Built using Next.js, Gemini AI, Supabase, Prisma, Clerk, Sandpack, and Cline SDK.
