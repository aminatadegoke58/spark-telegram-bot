# Bug: Chinese Characters Leaked Into English Response

## Summary
When a user asks "How do you know that?", Spark responds
with Chinese characters ("追问") mixed into an otherwise
English response, confusing English-speaking users.

## Actual Behavior
Sending "How do you know that?" returned a response
containing the Chinese word "追问" (meaning "follow-up
questioning") mixed into English text:
"A few recent claims I made that you might be 追问:"
This is a language bleed from the MiniMax M2.7 model
leaking Chinese into an English conversation.

## Expected Behavior
Spark should respond entirely in the language the user
is using. Chinese characters or any non-English text
should never appear in responses to English-speaking users
unless explicitly requested.

## Impact
High UX risk. English-speaking users are confused and
alarmed by unexpected Chinese characters. Damages trust
and makes Spark appear broken or unsafe.

## Fix
Add a language consistency check to ensure all Telegram
responses are rendered in the user's conversation language.
Sanitize or translate any non-English tokens from the
underlying model before delivering the response.

## Team
Team name: Aminat Team
Members: aminatadegoke57, lingua2409, bollybay1100
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #28
LLM used: Minimax 2.7
