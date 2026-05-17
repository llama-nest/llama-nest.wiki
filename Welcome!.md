<img width="1429" height="968" alt="Llama Nest Context Management UI" src="https://github.com/user-attachments/assets/de3485f4-08b1-4f11-83a4-523a24faafd4" />

# 🦙 llama-nest

> Persistent memory infrastructure for local AI systems.

llama-nest is a local-first memory layer for AI runtimes.

It captures, structures, and retrieves conversational context across sessions so local AI workflows become continuous instead of disposable.

As local models become more capable, the missing layer is no longer inference - it is memory.

llama-nest explores what persistent, inspectable, developer-owned AI memory should look like.

---

# The Problem

Local AI workflows today are fragmented.

Context disappears between:

* sessions
* models
* prompts
* experiments
* applications

Developers repeatedly rebuild state that already existed moments earlier.

Every runtime handles memory differently.
Most local workflows have no durable continuity layer at all.

This creates:

* poor context portability
* weak long-running workflows
* duplicated prompting
* inconsistent retrieval
* limited inspectability
* brittle agent behavior

Inference became local.

Memory did not.

---

# What llama-nest Does

llama-nest sits between AI runtimes and applications to provide:

* persistent local memory
* semantic retrieval
* inspectable context storage
* cross-session continuity
* model-agnostic memory workflows

The goal is to make local AI systems stateful, inspectable, and durable.

---

# Core Principles

## Local-first

All memory remains under local ownership.

No cloud dependency is required.

---

## Inspectable

Memory should be queryable, replayable, and understandable.

AI systems should not behave like opaque black boxes.

---

## Model-agnostic

Memory infrastructure should survive model switching.

The memory layer should outlive the inference layer.

---

## Lightweight

The system should remain simple enough to run locally without requiring distributed infrastructure.

---

# Current Features

## Local Runtime Proxy

llama-nest runs as a lightweight proxy runtime:

```text id="s3odkp"
localhost:11435
```

allowing local AI traffic to be intercepted and structured automatically.

---

## Persistent Conversation Storage

Capture and persist:

* prompts
* responses
* sessions
* historical context

All stored locally.

---

## Semantic Search

Search historical AI conversations locally.

```bash id="fznlf4"
llama-nest search "authentication architecture"
```

---

## Catch-up Briefs

Generate summarized historical context from prior sessions.

```bash id="bd5h3t"
llama-nest catch-up
```

---

## Inspectable UI

View:

* sessions
* prompts
* responses
* semantic retrieval
* generated summaries
* local context history

through a lightweight local UI.

---

# Architecture

Current architecture:

```text id="wrzbh9"
Application
    ↓
llama-nest proxy
    ↓
AI runtime
    ↓
local memory storage
    ↓
semantic indexing + retrieval
```

---

# Installation

## Prerequisites

* macOS or Linux
* Go 1.23+
* Node.js 22+
* Ollama

---

## Install Ollama

```bash id="b0lb9c"
brew install ollama
brew services start ollama
```

Pull a model:

```bash id="vuksp0"
ollama pull llama3.2:3b
```

---

# Running llama-nest

Clone the repository:

```bash id="jlwm0k"
git clone https://github.com/llama-nest/llama-nest.git
cd llama-nest
```

Start the backend:

```bash id="0gd0z0"
go run ./cmd/llama-nest init
go run ./cmd/llama-nest start
```

Start the UI:

```bash id="vkgjlwm"
cd ui
npm install
npm run dev
```

---

# Example Workflow

Send traffic through llama-nest:

```bash id="rkjj3k"
curl http://localhost:11435/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:3b",
    "messages": [
      {
        "role": "user",
        "content": "I am vegetarian, allergic to peanuts, and traveling to Tokyo next month."
      }
    ],
    "stream": false
  }'
```

Generate a catch-up summary:

```bash id="b4ihz8"
llama-nest catch-up
```

Search historical context:

```bash id="v1wh4t"
llama-nest search "Tokyo"
```

---

# Roadmap

## Near-term

* vector indexing
* semantic ranking
* improved retrieval
* better UI workflows
* memory export/import
* timeline replay
* embeddings abstraction

## Long-term

* graph-based memory relationships
* multi-model continuity
* encrypted local memory
* portable memory profiles
* agent memory orchestration
* long-running semantic state systems

---

# Current Status

Early experimental prototype.

The current implementation validates:

* persistent local memory
* semantic retrieval workflows
* inspectable context storage
* lightweight local-first infrastructure patterns

Architecture and workflows will evolve rapidly.

---

# Contributing

Contributions are welcome.

This project is intended for:

* local AI developers
* systems engineers
* agent framework builders
* OSS contributors
* infrastructure researchers

Please open issues, discussions, or pull requests.

---

# License

Apache-2.0
