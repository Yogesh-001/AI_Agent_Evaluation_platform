# AI Agent Evaluation Platform

A lightweight evaluation and observability framework for multi-agent LLM workflows.

## Overview

This project focuses on evaluating the reliability and performance of agent-based AI systems. It provides automated evaluation pipelines for monitoring hallucinations, response quality, latency, and workflow failures across multi-agent executions.

The goal is to simulate production-style evaluation systems used for enterprise AI applications.

---

## Features

- Multi-agent workflow evaluation
- Prompt regression testing
- Hallucination detection
- Latency tracking
- Structured execution tracing
- Agent reliability monitoring
- Evaluation metric collection

---

## Tech Stack

- Python
- LangGraph
- LangChain
- MLflow
- FastAPI
- Redis
- PostgreSQL

---

## Example Workflow

```text
User Query
   ↓
Planner Agent
   ↓
Retriever / Tool Agents
   ↓
Verifier Agent
   ↓
Evaluation Pipeline
   ↓
Metrics + Traces
