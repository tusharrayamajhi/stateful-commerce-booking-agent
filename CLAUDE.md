# Multi-Turn Stateful Commerce & Booking Agent

> Role: Agentic AI / Applied AI Engineer · Project 4
> Build order: 30 of 40 · Status: not started

## Goal
Use LangGraph with a PostgreSQL checkpointer to manage multi-day customer conversations across channels, handling cart state, inventory locks, dynamic quotes, and human handoffs.

## Stack
LangGraph with PostgresSaver checkpointer, PostgreSQL, FastAPI, Redis (optional lock), Python

## Build plan
1. Cart and booking state model with PostgreSQL tables
2. LangGraph checkpointing so conversations resume across days and channels
3. Inventory lock with expiry (SELECT ... FOR UPDATE or Redis lock) during quote holds
4. Human handoff node that pauses the graph and resumes on operator reply

## Definition of done
Conversation resumes after simulated 2-day gap; no double-booking under concurrent tests; handoff round-trip works.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
