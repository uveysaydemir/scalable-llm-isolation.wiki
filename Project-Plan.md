# Project Plan

## 1. Objectives

During this term, we aim to:

Implement multi-edge LLM inference infrastructure

Integrate Mem0 as a memory middleware

Implement long-term and short-term memory separation

Develop mobility-aware edge handover mechanism

Develop simulation environment for testing

Build frontend dashboard for observability

Conduct systematic performance evaluation

---

## 2. Implementation Phases

### Milestone 1 – Infrastructure Setup (Weeks 1–4)

Deliverables:

- Repository structure finalized

- Docker-based multi-edge local deployment

- Base LLM inference server running on at least two simulated edges

- Self-hosted Mem0 instance connected to global database

- Basic inference API endpoint

### Milestone 2 – Memory Integration (Weeks 4–6)

Deliverables:

- Long-term memory retrieval via Mem0

- Edge-level LTM caching mechanism

- Short-term session memory storage per edge

- Non-blocking memory update pipeline

- Authorization checks for memory access

### Milestone 3 – Mobility and Handover (Weeks 7–9)

Deliverables:

- Timestamp-based handover decision rule

- Neighbor-edge STM retrieval protocol

- Global snapshot fallback mechanism

- Cache invalidation and TTL logic

### Milestone 4 – Simulation Environment (Weeks 10–12)

Deliverables:

- Multi-edge simulator

- Configurable latency injection

- Client mobility simulation

- Failure injection (edge crash, DB unavailability)

- Logging infrastructure for metrics

- Milestone: M4 – Simulation Environment Ready

### Milestone 5 – Dashboard and Observability (Weeks 10–13)

Deliverables:

- Web-based visualization dashboard

- Client-to-edge assignment visualization

- STM and LTM cache state monitoring

- Mem0 operation tracing

- Handover path visualization

- Latency metrics display

### Milestone 6 – Evaluation and Optimization (Weeks 13–15)

Deliverables:

- TTFT measurement (warm and cold)

- Mem0 retrieval latency measurement

- Cache hit rate measurement

- Handover penalty measurement

- Recall@5 evaluations

- Performance tuning and analysis

- Final documentation and report preparation
