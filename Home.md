
# Context-Privacy Aware Edge LLM Services with Distributed Memory
## Project Overview

This project implements a memory-centric edge LLM architecture designed to provide low-latency, personalized responses while preserving controlled and authorized memory access under user mobility.

Inference is performed on distributed edge servers. Long-term user memory is stored in a global database and accessed via Mem0 as a memory middleware. Short-term session context is maintained locally at the serving edge.


<img width="1021" height="733" alt="image" src="https://github.com/user-attachments/assets/c7c4947a-8f8d-45e2-ac34-11966c9482ec" />


### Core Components

- Base LLM deployed on multiple simulated edge servers

- Mem0 memory middleware

- Global long-term memory database

- Edge-level short-term memory cache

- Mobility-aware handover mechanism

- Simulator-based multi-edge deployment

- Web dashboard for observability and data flow visualization

Objectives

- Implementing distributed edge inference system

- Integrating Mem0 for user-scoped memory management

- Implementing STM/LTM separation

- Implementing timestamp-based handover logic

- Demonstrating mobility and failure scenarios on simulated environment

- Build visualization dashboard

- Evaluation of performance metrics