# EMMA: End-to-End Multimodal Model for Autonomous Driving

**Full review**: `world-model-end-to-end-driving-lab/docs/paper-reviews/emma.md`

## One-line
Waymo uses Gemini-based LLM to map raw camera images directly to trajectories and perception outputs — no separate module pipeline.

## Key takeaway
Unified model reduces error accumulation between modules, but:
- Camera-only (no LiDAR)
- Open-loop evaluation only
- Very high compute cost

## How I used this
Inspired `src/models/imitation_learning_policy.py` in `world-model-end-to-end-driving-lab`.
CNN backbone + MLP head → trajectory prediction.
Scale is 1000x smaller but validates the architectural idea.

## Open question
How does EMMA handle rare, safety-critical scenarios that are underrepresented in training data?
→ This is not answered in the paper.
→ My experiment with closed-loop collision rate in `world-model-end-to-end-driving-lab/results/failure_cases.md`.
