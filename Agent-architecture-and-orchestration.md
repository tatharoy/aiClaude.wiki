# The Communication Stack

Understanding how code interacts with Claude:

* Your Code: The application layer (Python/JS).
* Anthropic SDK: Handles the heavy lifting (retries, auth, response parsing).
* Claude API: Routes requests to the model.
* Claude Servers: The engine (the model itself).



## The messages.create() Function
Requires 5 key parameters:

**Model:** (Required) Opus, Sonnet, or Haiku.
**Max Tokens:** (Required) Hard cap to prevent infinite generation or cutoff.
**System:** (Optional) Persistent job instructions. - these are system prompts setting guidelines, roles, guardrails
**Tools:** (Optional) Definitions of available actions.
**Messages:** (Required) The conversation history.

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "system": "You are a helpful assistant.",
  "messages": [
    {"role": "user", "content": "Hi!"},
    {"role": "assistant", "content": "Hello!"},
    {"role": "user", "content": "How are you?"}
  ],
  "temperature": 0.7,
  "stream": True
  "tools": [...],
  "tool_choice": {"type": "auto"}
}
```

**Key fields:**
- `model` — model selection (`claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-5`)
- `max_tokens` — maximum number of tokens in the response
- `system` — the system prompt (defines model behavior)
- `messages` — conversation history (**you must send the full history** to maintain coherence)
- `temperature` — 0.0 to 1.0; the higher the value, the more creative the answer becomes; that means when it goes through the neural network, higher temperature means more probable answers when determining the next set of words
- stream : returns the LLMs response in streams, not at one go
- `tools` — definitions of available tools
- `tool_choice` — tool selection strategy


Tools: Descriptions, Not Code
Crucial distinction: You provide a name, description, and input schema. Claude never sees your internal implementation.
Flow: Claude requests a tool use -> You execute the implementation -> You send the result back as a tool result.

## Stream Response

<img width="857" height="795" alt="image" src="https://github.com/user-attachments/assets/ce9000bf-8375-47c5-bb8c-31e46ff8632f" />


4. The 4-Step Agentic Loop
Repeat until **stop_reason** is **end_turn**:

Send: Call messages.create() with full context.
Check: Inspect stop_reason (Do NOT parse text).
Execute: Run requested tools from the content array.
Append: Add response and results to history, then loop.

5. stop_reason & Control
tool_use: Continue loop; Claude requires a tool result.
end_turn: Loop finished; present final answer.
max_tokens: Response cutoff; handle carefully.

6. Anti-Patterns to Avoid
Text Parsing: Do not look for "Done" or "Finished" in the output.
Fixed Iteration Caps: Don't rely on for i in range(5) as the primary control.
Keyword Detection: Don't trigger tools based on text content; use the tool_use blocks.


## References

[Skills vs MCP](https://www.youtube.com/watch?v=pvxNcQTcIy4)
[The 7 Skills You Need to Build AI Agents](https://www.youtube.com/watch?v=mtiOK2QG9Q0)