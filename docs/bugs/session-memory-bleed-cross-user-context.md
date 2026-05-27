# Bug: Session Memory Bleed — Previous Session Bugs Referenced in New Conversation

## Summary
When a new user asks Spark to help verify a fix, Spark
references bugs and PRs from a completely different previous
session, leaking cross-session context into a fresh conversation.

## Actual Behavior
Asking "Help my non-coder teammate verify a fix" caused Spark
to list bugs from a prior session it had no business knowing
about in this context:
- The /remember mission-lesson memory bug fix
- The /help command not responding bug
These were never mentioned in the current conversation.

## Expected Behavior
Spark should treat each new conversation as a fresh context.
It should ask the user to describe the fix they want verified
rather than referencing bugs or PRs from unrelated prior sessions.

## Impact
Critical privacy and trust risk. Cross-session memory bleed
can expose other users' work, bugs, and activity to unrelated
users in new conversations.

## Fix
Scope session memory strictly to the current conversation.
Do not surface bugs, PRs, or activity from prior sessions
unless the user explicitly references them.

## Team
Team name: Aminat Team
Members: aminatadegoke57, lingua2409, bollybay1100
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #17
LLM used: Minimax 2.7
