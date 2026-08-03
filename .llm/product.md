# Product — Exercise Chat Agent

## Problem
Copper+Cloves members book yoga/meditation/movement classes, hold packages, generate activity/streak data — already tracked in RDS Postgres. No chat surface today — members check progress/upcoming classes via portal UI only. Want LLM chatbot embedded in portal so member ask "what's my streak", "what classes do I have this week", "suggest something for me" in natural language.

## V1 scope — exercise agent only
- Answer questions about member's own upcoming bookings/class schedule.
- Answer questions about member's own progress: streak, total classes attended, badges, active package/credits remaining.
- Suggest classes/exercises based on member's history + stated preference (e.g. "low impact", "morning slot", "haven't done X in a while").
- Read-only. No booking/cancel/payment actions from chat in v1 (future phase, needs write-tool safety review + confirmation UX).
- Single member scope only — agent answers about authenticated user, never another member's data. No admin/instructor chat surface in v1.

## Explicit non-goals (v1)
- Meal agent, mental-wellbeing agent — architecture must allow bolt-on later (`agent_type` on chat thread), but no meal/wellbeing prompts or tools built now.
- No medical/nutrition diagnosis. Agent gives general fitness suggestions only, with standing disclaimer; flagged as compliance item, not afterthought.
- No voice interface.
- No write-path (booking class via chat) in v1.

## Why this shape
- Data already lives in production RDS (`copper-cloves`, ap-south-1) via Prisma — no new source of truth, agent read layer over existing models (Booking, ClassSchedule, UserStats, UserStreak, UserPackage, UserBadge).
- Auth already solved: Better-Auth + customSession gives `profile_id` on every request — chat must reuse this, not invent own identity layer.
- Company already standardized on Bedrock as LLM provider — v1 uses Bedrock-hosted Claude, not direct Anthropic API key.