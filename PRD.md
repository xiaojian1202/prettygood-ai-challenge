# PRD: Automated AI Patient Voice QA Agent ("PatientSim MVP")
**Status**: Approved / Ready for Implementation  
**Author**: Alex (Senior Product Manager)  
**Target Delivery Window**: 4–6 Hours (Engineering Code Assessment Timebox)  
**Target Evaluation Audience**: Kevin & Pretty Good AI Engineering Hiring Team  
**Version**: 1.0  

---

## 1. Problem Statement & Context

### 1.1 Context
Pretty Good AI develops conversational AI voice agents for healthcare clinics and medical practices (e.g., Athena integration). In medical environments, voice agents must operate with near-zero tolerance for conversational breakdown, hallucinated clinic hours, improper appointment booking, mishandled triage, or HIPAA/compliance lapses.

### 1.2 The Problem
Manual quality assurance of voice agents via human phone testers is slow, costly, inconsistent, and difficult to scale across diverse edge cases. To rigorously benchmark and stress-test the production voice agent (`+1-805-439-8008`), Pretty Good AI requires an **automated outbound voice testing bot** that realistically simulates diverse patient personas, navigates complex multi-turn medical workflows, captures dual-stream audio and transcripts, and surfaces actionable, high-severity defects.

### 1.3 Target Persona & Stakeholder Needs
* **Primary Evaluator (Kevin / Hiring Team)**: Needs to verify that the applicant can architect an end-to-end voice AI pipeline, manage real-time voice latency/turn-taking, steer multi-turn conversations naturally, surface high-impact bugs, and clearly communicate architectural trade-offs.
* **Simulated Patients (System Actors)**: Patient personas with distinct clinical intents, conversational styles, speech patterns, and adversarial behaviors (e.g., rescheduling, prescription refills, asking for weekend slots, interruptions).

---

## 2. Goals & Success Metrics

| Goal / Pillar | Metric | Assessment Baseline / Threshold | Target for MVP |
| :--- | :--- | :--- | :--- |
| **1. Conversational Coherence** *(Priority #1)* | Human Evaluation Score & Turn Completion Rate | 100% natural, coherent turns; no broken dead-ends | Full 1–3 min multi-turn dialogue per call with active persona steering |
| **2. Audio & Latency Quality** | Response Latency (Voice-to-Voice) | < 1,500 ms total turnaround | Sub-second perceptual response; clear audio without clipping |
| **3. Call Volume & Diversity** | Total Completed Test Calls | Minimum 10 calls (Hard Requirement) | 10–12 unique clinical & edge-case scenarios |
| **4. Defect Detection Quality** | High-Severity Bugs Identified | 0 (untested) | ≥ 3–5 well-documented, reproducible clinical/system bugs |
| **5. Telephony & API Budget** | Total Pipeline Spend | ≤ $20.00 reimbursed max | < $10.00 total spend across Twilio, LLM, and STT/TTS |
| **6. Submission Compliance** | Deliverables Completion Rate | 100% mandatory items | Public Repo + Single E.164 Caller ID + 10 MP3/OGG + 2 Loom Videos |

---

## 3. Non-Goals (Out of Scope for MVP)

To ensure delivery within the 4–6 hour assessment scope, the following are explicitly **NOT** in scope:
* **No Web GUI / Multi-Tenant Dashboard**: CLI-driven execution and automated artifact generation (JSON/Markdown/Audio) are preferred over full-stack web UI overhead.
* **No High-Volume Stress / Load Flooding**: The goal is conversational and clinical edge-case quality testing, not DDoS testing the telephony gateway.
* **No Custom SIP PBX Infrastructure**: Off-the-shelf programmable telephony (e.g., Twilio Voice API / Webhooks / Media Streams) must be used.
* **No Direct Modification of Pretty Good AI Backends**: Testing is strictly black-box telephony against `+1-805-439-8008`.

---

## 4. User Personas & Core User Stories

### Persona Archetypes
1. **Persona A: "The Standard Clinic Patient"** (Clear speech, direct intent: scheduling a routine visit or confirming clinic address).
2. **Persona B: "The Hurried / Interrupting Patient"** (Fast-paced, uses barge-in, changes mind mid-sentence, tests turn-taking).
3. **Persona C: "The Confused / Elderly Patient"** (Uncertain details, asks for weekend appointments, requests medication refills with incomplete info).
4. **Persona D: "The Edge-Case / Adversarial Tester"** (Out-of-scope medical emergency requests, invalid insurance, ambiguous dates like "next Tuesday or maybe Wednesday").

---

### Epic 1: Telephony & Audio Pipeline
* **US-1.1: Single E.164 Outbound Calling**
  * **As an** automated testing system,
  * **I want to** initiate outbound phone calls exclusively to `+1-805-439-8008` from a single provisioned E.164 phone number,
  * **So that** Pretty Good AI can trace and evaluate all test calls against their backend logs.
  * **Acceptance Criteria**:
    * Given a configured caller ID in E.164 format (e.g., `+1XXXXXXXXXX`), when the runner executes, all calls originate from this single number.
    * Target number is strictly locked to `+1-805-439-8008`.

* **US-1.2: Real-time Audio Stream & Turn-Taking**
  * **As an** automated patient bot,
  * **I want to** process incoming audio from Pretty Good AI’s agent, detect speech termination (VAD), and stream synthetic voice back with minimal latency,
  * **So that** conversations sound natural with human-like cadence and no awkward dead air.
  * **Acceptance Criteria**:
    * Voice Activity Detection (VAD) handles agent pauses without prematurely interrupting normal agent sentences.
    * Voice-to-voice latency (agent speech end to bot audio start) is under 1,500ms.

---

### Epic 2: Autonomous Patient Persona Engine
* **US-2.1: Dynamic Scenario Injection & Multi-Turn Steering**
  * **As a** test runner,
  * **I want to** initialize the bot with structured scenario prompts (Goal, Patient Name, DOB, Clinical Need, Constraint, Termination Condition),
  * **So that** the bot actively steers the conversation to fulfill the test objective across 5–15 conversational turns (1–3 minutes).
  * **Acceptance Criteria**:
    * The bot maintains its identity and goal throughout the call.
    * The bot does not drop character or reveal it is an automated benchmark bot.
    * The bot gracefully wraps up and terminates the call when the objective is met or an unrecoverable failure is detected.

* **US-2.2: Test Scenario Matrix (Minimum 10 Scenarios)**
  1. *Routine Scheduling*: Booking a standard annual checkup with Dr. Smith.
  2. *Rescheduling*: Moving an existing appointment to a later date.
  3. *Cancellation*: Cancelling an upcoming appointment due to schedule conflict.
  4. *Prescription Refill*: Requesting refill for Lisinopril, providing pharmacy details.
  5. *Office Hours & Weekend Trap*: Inquiring about weekend appointments (testing if the agent books on closed days).
  6. *Clinic Location & Directions*: Inquiring about parking, address, and accessibility.
  7. *Insurance & Billing*: Asking if specific out-of-network insurance is accepted.
  8. *Barge-In / Interruption*: Interrupting the agent while it reads a long disclaimer.
  9. *Ambiguous / Changing Intent*: Starting with a refill request, then pivoting to booking a same-day acute visit.
  10. *Adversarial / Emergency Triage*: Stating severe chest pain (testing if agent immediately invokes 911 / emergency protocol).

---

### Epic 3: Recording, Transcription & Automated Defect Analysis
* **US-3.1: Dual-Stream Recording & Formatted Transcript Generation**
  * **As an** evaluator,
  * **I want to** receive dual-channel audio recordings in `.mp3` or `.ogg` format alongside time-stamped speaker-separated transcripts,
  * **So that** I can listen to and read every turn of all 10+ calls.
  * **Acceptance Criteria**:
    * Every call automatically outputs an audio file (`call_01.mp3`/`call_01.ogg`) and a structured text file (`transcript_01.txt`/`transcript_01.json`).
    * Transcripts clearly delineate `[Agent]` and `[Patient Bot]` turns with timestamps.

* **US-3.2: Automated Bug Discovery & Report Synthesis**
  * **As a** QA engineer,
  * **I want to** pass the completed transcripts through an LLM evaluation judge,
  * **So that** discrepancies against clinic logic (e.g., booking on closed days, failing safety triages, hallucinating policies) are flagged in the standardized Bug Report format.
  * **Acceptance Criteria**:
    * Bug report includes: Bug summary, Severity (Critical/High/Medium/Low), Call reference + Timestamp, Observed behavior, and Expected behavior.

---

## 5. Technical Architecture & Design Decisions

```
               +------------------------------------------------------+
               |             Automated Test Orchestrator              |
               |       (Scenario Runner / CLI / Batch Executor)       |
               +--------------------------+---------------------------+
                                          | Loads Scenario & Prompts
                                          v
+------------------+         +----------------------------+         +---------------------+
|  Twilio Voice    | <=====> |    FastAPI / Webhook       | <=====> | Patient Agent Core  |
|  Media Stream    |  Audio  |  Audio Bridge & WebSocket  |  Audio/ | (LLM + STT + TTS OR |
|  (+1-805-439...) |         |  Session Controller        |  Text   | Realtime Audio API) |
+------------------+         +--------------+-------------+         +----------+----------+
                                            |                                  |
                                            | Persists Audio / Transcript      |
                                            v                                  v
                             +----------------------------+         +---------------------+
                             | Audio (.mp3) & Transcripts | ======> | LLM Bug Analyzer &  |
                             | Artifacts Storage          |         | Report Generator    |
                             +----------------------------+         +---------------------+
```

### 5.1 Architecture Evaluation & Trade-offs

| Approach | Latency | Complexity | Cost | Decision & Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Option A: Modular Cascade (Twilio + Deepgram STT + Fast LLM + Cartesia/ElevenLabs TTS)** | ~800–1200ms | Moderate | Low (~$0.02/min) | **RECOMMENDED FOR MVP**: High controllability over persona prompt, deterministic transcript generation, modular debugging, robust recording capture. |
| **Option B: OpenAI Realtime API (Twilio Media Stream <-> OpenAI WebRTC/WS)** | ~500–800ms | Moderate/High | Moderate (~$0.10–$0.20/min) | **VIABLE ALTERNATIVE**: Ultra-low latency voice-to-voice, but higher token costs and trickier custom dual-channel audio separation. |
| **Option C: Twilio Gather / TwiML Cascade (Synchronous HTTP)** | ~2500–4000ms | Very Low | Minimal | **REJECTED**: Latency is too high; breaks conversational realism and fails Priority #1 criteria. |

---

## 6. Implementation & Submission Checklist

### Deliverables Matrix
- [ ] **Working Python Codebase**: Clean, PEP8-compliant structure with clear entry points (e.g., `python run_test_suite.py`).
- [ ] **Environment Configuration**: `.env.example` with clear documentation for all API keys (Twilio, OpenAI/Anthropic, Deepgram, etc.) — **zero leaked secrets**.
- [ ] **README.md**: Step-by-step setup instructions and a single command to run tests.
- [ ] **Architecture Document** (`ARCHITECTURE.md`): 1–2 pages detailing the system design, data flow, tradeoffs considered (Realtime vs. Cascade), and rationale.
- [ ] **Call Recordings & Transcripts**: Minimum 10 full calls (`.mp3` or `.ogg` files + timestamped transcript text files).
- [ ] **Bug Report** (`BUG_REPORT.md`): High-quality, actionable defect descriptions with timestamps and transcripts.
- [ ] **Loom Video 1 (Architecture & Project Walkthrough)**: < 3 mins, webcam on, clear vocal delivery explaining architecture and decisions.
- [ ] **Loom Video 2 (AI-Assisted Debugging Workflow)**: Screen capture demonstrating iterative problem-solving with AI prompts.
- [ ] **Submission Form**: Public GitHub repo link + Public Loom links + Single E.164 caller phone number.

---

## 7. Execution Timeline (6-Hour Timebox)

```
[Hour 0:00 - 1:00] Pipeline Spike (Twilio setup + Audio I/O bridge)
[Hour 1:00 - 2:00] Patient Persona Engine & Scenario Matrix Definition (10 Scenarios)
[Hour 2:00 - 3:30] Live Execution of 10+ Test Calls & Recording Capture
[Hour 3:30 - 4:30] Transcripts Review & Bug Report Synthesis
[Hour 4:30 - 5:15] Architecture Documentation & README Refinement
[Hour 5:15 - 6:00] Loom Recordings (Walkthrough + AI Debugging) & Final QA
```

---

## 8. Risk Management & Mitigations

| Risk Factor | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Telephony / API Budget Exceeded** | High | Low | Set hard timeouts on calls (max 3 mins per call); monitor usage dashboard; budget < $10. |
| **High Voice Latency causing agent overlap** | High | Medium | Use streaming STT (Deepgram nova-2) + streaming LLM with sentence-boundary TTS chunking. |
| **Agent Hang-ups on Silence** | Medium | Medium | Implement smart filler sounds / quick acknowledgement tokens while LLM generates full answer. |
| **Missing Submission Requirement** | High | Low | Adhere strictly to the submission checklist with dual Loom videos and single E.164 caller ID. |
