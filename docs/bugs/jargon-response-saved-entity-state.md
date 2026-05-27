# Bug: Jargon Response — "Saved Entity State" Confuses Non-Coders

## Summary
When a user asks Spark to summarize what their team already
tried, Spark responds with technical jargon: "I don't currently
have saved entity state for what your team already tried."
This is meaningless to non-coder users.

## Actual Behavior
Sending "Summarize what our team already tried" returned:
"I don't currently have saved entity state for what our
team already tried." — exposing internal system terminology
instead of a plain human response.

## Expected Behavior
Spark should respond in plain language, such as:
"I don't have a record of what your team has tried yet.
Tell me what you've done so far and I'll help track it."
No internal system terms should ever appear in user-facing
responses.

## Impact
Medium UX risk. Non-coder users are confused and lose trust
when Spark responds with internal system terminology instead
of plain human language.

## Fix
Replace all internal system terminology in user-facing
Telegram responses with plain language equivalents. Add a
response template for empty-history queries that guides
the user to share their history rather than exposing
internal state labels.

## Team
Team name: Aminat Team
Members: aminatadegoke57, lingua2409, bollybay1100
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #19
LLM used: Minimax 2.7
