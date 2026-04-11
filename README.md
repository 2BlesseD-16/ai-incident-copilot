# AI Incident Copilot

An AI-powered incident analysis system that helps engineers quickly understand logs, determine severity, and take action — while maintaining human-in-the-loop safety.

---

##  Overview

This project simulates a real-world SRE (Site Reliability Engineering) workflow:

- Accepts raw system logs
- Masks sensitive data (passwords, API keys)
- Uses an LLM to analyze incidents
- Extracts structured insights (severity, root cause, fix)
- Applies backend logic for alerting
- Enforces human approval before action

---

##  Architecture

Frontend (HTML UI)  
⬇  
FastAPI Backend  
⬇  
AI Agent (LangChain + OpenAI)  
⬇  
Structured Output + Decision Logic  

---

##  Features

-  Secret masking before AI processing
-  AI-powered log analysis
-  Severity classification (Critical / Warning / Info)
-  Alert triggering for critical incidents
-  Human-in-the-loop approval system
-  Simple web UI for interaction

---

## 🧪 Example Use Case

Input logs:


12:04 Database connection failed
12:05 Retry failed
12:06 System outage detected


Output:

- Severity: Critical  
- Alert Triggered: true  
- Suggested Fix: Check DB connectivity, credentials, retry logic  
- Requires Approval: true  

---

## Tech Stack

- Python (FastAPI)
- LangChain
- OpenAI API
- HTML / JavaScript (Frontend)
