# AI Incident Copilot

**Status: product / architecture spec.** This repository documents the design and intended
behavior; the implementation code is not published here yet. It is presented as a design
exercise, not as a deployed product.

An AI-powered incident analysis system that helps engineers quickly understand logs,
determine severity, and take action — while maintaining human-in-the-loop safety.

## Problem

During an incident, engineers spend the first critical minutes reading raw logs. Logs also
contain secrets that must never be sent to an LLM. This design masks sensitive data first,
then uses an LLM to produce a structured incident summary a human approves before any
action is taken.

## Overview

The design simulates a real-world SRE workflow:

- Accepts raw system logs
- Masks sensitive data (passwords, API keys) **before** any AI processing
- Uses an LLM to analyze incidents
- Extracts structured insights (severity, root cause, suggested fix)
- Applies backend logic for alerting
- Enforces human approval before action

## Architecture

```
Frontend (HTML UI)
      ↓
FastAPI Backend
      ↓
AI Agent (LangChain + OpenAI)
      ↓
Structured Output + Decision Logic
```

## Features (design)

- Secret masking before AI processing
- AI-powered log analysis
- Severity classification (Critical / Warning / Info)
- Alert triggering for critical incidents
- Human-in-the-loop approval system
- Simple web UI for interaction

## Example Use Case

Input logs:

```
12:04 Database connection failed
12:05 Retry failed
12:06 System outage detected
```

Output:

- Severity: Critical
- Alert triggered: true
- Suggested fix: check DB connectivity, credentials, retry logic
- Requires approval: true

## Tech Stack (design)

- Python (FastAPI)
- LangChain
- OpenAI API
- HTML / JavaScript (frontend)

## Roadmap

- [ ] Publish the FastAPI service and masking layer
- [ ] Evaluation set of labeled incident logs
- [ ] Approval queue UI

## Author

Dhiah Saadi — AI Evaluation Engineer at Handshake AI; B.S. Information Technology
Management, Western Governors University (expected Dec 2027).
[LinkedIn](https://www.linkedin.com/in/dhiah-saadi-556b67226)
