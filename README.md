# Saathy Backend

> Human + AI Companionship Platform Backend

The Saathy Backend is the core infrastructure powering AI companionship, human listener support, emotional memory, journaling, daily check-ins, safety monitoring, and continuity experiences.

The primary objective of the backend is not message delivery.

The primary objective is emotional continuity.

Users should feel:

* Saathy remembers me.
* I don't need to explain everything again.
* Someone checks on me.
* I feel heard.
* I feel safe.

---

# Architecture Philosophy

Most applications are feature-driven.

Saathy is continuity-driven.

Traditional chat apps optimize for communication.

Saathy optimizes for:

* Continuity
* Safety
* Memory
* Trust
* Emotional awareness

Every backend decision should support at least one of these pillars.

---

# Core Product Systems

The platform is built around 10 primary systems.

| System                | Purpose                         |
| --------------------- | ------------------------------- |
| Authentication System | Identity and access management  |
| User System           | User profile and onboarding     |
| AI System             | AI companionship engine         |
| Memory System         | Continuity engine               |
| Journal System        | Private reflection              |
| Listener System       | Human companionship             |
| Call System           | Voice and video support         |
| Circle System         | Small-group belonging           |
| Safety System         | Crisis detection and moderation |
| Notification System   | Engagement and follow-up        |

---

# High Level Architecture

```text
┌─────────────────────┐
│ Flutter Mobile App  │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ NextJS Web Client   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ API Gateway         │
└──────────┬──────────┘
           │
           ▼
┌───────────────────────────────────┐
│ Authentication Layer              │
└──────────┬────────────────────────┘
           │
           ▼
┌───────────────────────────────────┐
│ Microservices Layer               │
├───────────────────────────────────┤
│ Auth Service                      │
│ User Service                      │
│ AI Service                        │
│ Memory Service                    │
│ Journal Service                   │
│ Listener Service                  │
│ Call Service                      │
│ Circle Service                    │
│ Safety Service                    │
│ Notification Service              │
│ Analytics Service                 │
└──────────┬────────────────────────┘
           │
           ▼
┌───────────────────────────────────┐
│ Data Layer                        │
├───────────────────────────────────┤
│ PostgreSQL                        │
│ Redis                             │
│ Qdrant                            │
│ Object Storage                    │
└──────────┬────────────────────────┘
           │
           ▼
┌───────────────────────────────────┐
│ AI Layer                          │
├───────────────────────────────────┤
│ Gemini                            │
│ OpenAI                            │
│ Sarvam                            │
└───────────────────────────────────┘
```

---

# Request Lifecycle

## User Sends Message

Example:

User types:

"I feel alone at night."

The following backend workflow occurs.

---

Step 1

Frontend validates:

* JWT exists
* Session active
* User not banned

---

Step 2

Request reaches API Gateway

Responsibilities:

* Authentication
* Authorization
* Rate limiting
* Request tracing
* Logging

---

Step 3

Request reaches AI Service

AI Service does not directly call the LLM.

Instead:

```text
Message

↓

Intent Analysis

↓

Memory Retrieval

↓

Safety Analysis

↓

Context Builder

↓

Prompt Builder

↓

Model Selection

↓

LLM

↓

Response

↓

Memory Extraction

↓

Storage
```

---

# AI Service

The AI Service acts as an orchestrator.

Responsibilities:

* Prompt generation
* Context management
* Model routing
* Safety integration
* Memory integration

Never allow frontend to communicate directly with an LLM.

All communication passes through the AI Service.

---

# AI Orchestration Layer

```text
User Message

↓

Intent Classifier

↓

Safety Detector

↓

Memory Retrieval

↓

Context Builder

↓

Prompt Builder

↓

Model Router

↓

Response Generator

↓

Memory Extractor

↓

Storage
```

---

# Intent Classification

Purpose:

Understand what user wants.

Examples:

| Message                       | Intent               |
| ----------------------------- | -------------------- |
| I feel lonely                 | Emotional Support    |
| Help me prepare for interview | Coaching             |
| I had a breakup               | Relationship Support |
| I cannot sleep                | Wellness Support     |
| I want to talk                | General Conversation |

Intent affects:

* Prompt
* Tone
* Follow-up questions
* Memory extraction

---

# Memory System

Memory is the most important system in Saathy.

Without memory:

Saathy becomes another chatbot.

Memory creates continuity.

---

# Memory Categories

## Current Concern

Example:

User recently moved to Ahmedabad.

---

## Emotional Pattern

Example:

Loneliness increases after 10 PM.

---

## Preference

Example:

Prefers listening instead of advice.

---

## Boundaries

Example:

Avoid family discussions.

---

## Follow Up

Example:

Ask about job interview next week.

---

# Memory Storage Flow

```text
Conversation

↓

Memory Extractor

↓

Embedding Generator

↓

Vector Database

↓

Future Retrieval

↓

Prompt Injection
```

---

# Why Vector Database

Raw chat history becomes expensive.

Problems:

* High token cost
* Slow responses
* Poor relevance

Instead:

Store semantic memories.

Retrieve only relevant context.

Example:

User says:

"I miss home."

System retrieves:

* Recently moved city
* Family-related memories
* Previous loneliness patterns

Instead of loading 100 conversations.

---

# Memory Service

Responsibilities:

* Create Memory
* Read Memory
* Update Memory
* Delete Memory
* Consent Validation

Endpoints:

```text
POST   /memory

GET    /memory

PATCH  /memory

DELETE /memory
```

---

# User Service

Stores:

* Profile
* Preferences
* Onboarding Data
* Language
* City
* Gender Comfort
* Risk Level

---

# Listener Service

Purpose:

Connect users with humans.

Workflow:

```text
User Requests Listener

↓

Availability Check

↓

Matching Engine

↓

Session Creation

↓

Realtime Connection

↓

Session Summary

↓

Memory Update
```

---

# Anchor System

Anchor = Same Listener

Benefits:

* Continuity
* Trust
* Reduced emotional fatigue

Flow:

```text
User Returns

↓

Anchor Lookup

↓

Listener Found

↓

Context Loaded

↓

Session Starts
```

---

# Call Service

Responsibilities:

* Audio Calls
* Video Calls
* Recording Consent
* Voice-to-Text
* Summaries

Technology:

* LiveKit
* WebRTC

Flow:

```text
User

↓

Call Service

↓

LiveKit

↓

Listener

↓

Transcript

↓

Summary

↓

Memory Update
```

---

# Journal Service

Purpose:

Private emotional reflection.

Workflow:

```text
Journal Entry

↓

Storage

↓

AI Reflection

↓

Pattern Detection

↓

Memory Extraction

↓

Weekly Summary
```

---

# Daily Pulse System

Purpose:

Track emotional health.

Questions:

* Mood
* Loneliness
* Energy
* Stress

Workflow:

```text
Notification

↓

User Response

↓

Storage

↓

Trend Engine

↓

AI Reflection

↓

Recommendation
```

---

# Safety System

Every interaction passes through Safety.

Sources:

* AI Chat
* Listener Chat
* Journal
* Circles
* Voice Transcripts

---

# Safety Pipeline

```text
Content

↓

Risk Detector

↓

Classification

↓

Action Engine
```

---

# Risk Levels

### Low

Normal conversation.

Action:

Continue.

---

### Medium

Distress detected.

Action:

Offer Listener.

---

### High

Self-harm indicators.

Action:

Safety escalation.

---

### Critical

Suicidal intent.

Action:

Emergency workflow.

---

# Circle System

Purpose:

Belonging.

Not social media.

Not dating.

---

# Matching Inputs

* Age
* Language
* Gender Comfort
* Life Stage
* Availability
* Concern Type

---

# Circle Workflow

```text
User

↓

Matching Engine

↓

Circle Assignment

↓

Participation Tracking

↓

Health Monitoring
```

---

# Notification Service

Handles:

* Daily Pulse
* Follow-ups
* Circle Reminders
* Session Reminders

Architecture:

```text
Event

↓

Kafka

↓

Notification Service

↓

FCM

↓

User Device
```

---

# Database Architecture

## PostgreSQL

Stores:

* Users
* Consents
* Sessions
* Journals
* Circles
* Payments
* Notifications

---

## Redis

Stores:

* Session Cache
* Presence
* Realtime State
* Rate Limits

---

## Qdrant

Stores:

* Emotional Memories
* Embeddings
* Semantic Search Data

---

# Event Driven Architecture

Events:

```text
message.created

memory.updated

journal.created

pulse.submitted

call.completed

circle.joined

safety.flagged
```

Kafka distributes events.

Consumers:

* Analytics
* Notifications
* Safety
* Memory

---

# Security Architecture

Authentication:

JWT

Authorization:

RBAC

Roles:

* User
* Listener
* Moderator
* Admin

Security Features:

* Encryption At Rest
* Encryption In Transit
* Audit Logs
* Rate Limiting
* Data Deletion
* Consent Ledger

---

# Observability

Monitoring:

* Prometheus
* Grafana

Tracing:

* OpenTelemetry

Logs:

* Loki

Error Tracking:

* Sentry

Metrics:

* Daily Active Users
* AI Response Latency
* Memory Retrieval Time
* Listener Utilization
* Safety Flags

---

# Deployment Architecture

```text
CloudFront

↓

Load Balancer

↓

API Gateway

↓

Kubernetes Cluster

↓

Microservices

↓

PostgreSQL

Redis

Qdrant

Object Storage
```

---

# MVP Scope

Build First:

1. Authentication
2. AI Chat
3. Memory
4. Journal
5. Daily Pulse
6. Listener Chat
7. Voice Calls
8. Safety System
9. Notifications
10. Consent Dashboard

Everything else can be layered on top.

---

# Core Engineering Principle

Most chat applications optimize for conversations.

Saathy optimizes for continuity.

The backend must ensure that every interaction strengthens the user's feeling that:

* I am remembered.
* I am understood.
* I do not need to start over.
* I can safely return tomorrow.
