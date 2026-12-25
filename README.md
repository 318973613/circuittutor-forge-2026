# CircuitTutor AI — Adaptive Embedded Tutor

ForgeHacks December 2026 entry. Track: AI + Education.

## Problem
Embedded-systems students drill random quiz questions and never learn which topic is actually weak — CAN arbitration, RTOS priority inversion, PID tuning, or edge-AI quantization.

## How AI is used
A Bayesian Knowledge Tracing (BKT) model maintains a probability that the student knows each topic. Every answer updates that probability with guess/slip parameters and a learning transition; the question policy always serves the weakest topic next, and the mastery map recommends what to study. The AI runs entirely in the browser — no API key, fully offline, explainable math instead of a black box.

## What it does
Adaptive quiz (8-question bank across 4 topics, extensible), instant explanations, live mastery map, next-topic recommendation.

## How to run
Open `index.html` in any browser. No build, no dependencies.

## Built during the hackathon
All code written during ForgeHacks December 2026 (building from 2026-12-20). AI coding tools assisted; the project itself demonstrates AI via BKT. Author can explain the model.

## Demo video
See `VIDEO_SCRIPT.md` (≤3 minutes, public link required).
