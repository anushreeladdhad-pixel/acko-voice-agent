# Acko motor claim voice agent

An inbound claim line in English and Hindi, built on Bolna. It verifies the policy holder, then registers a new claim or reads the status of an existing one.

Anushree Laddhad, Section A, Mesa School of Business. Mock API and mock data for a case study. Not affiliated with or endorsed by Acko.

**Try it:** https://anushreeladdhad-pixel.github.io/acko-claim-call/

## How it works
```mermaid
flowchart LR
  C[Caller] --> STT[Speech to text<br>Deepgram nova-3<br>English and Hindi]
  STT --> LLM[gemma-4-26B-A4B-it on Bolna<br>system prompt]
  LLM --> TTS[ElevenLabs Turbo v2.5<br>voice Tripti]
  TTS --> C
  LLM --> V[verify_policy]
  LLM --> S[get_claim_status]
  LLM --> F[file_claim]
  V --> API[Mesa sandbox API]
  S --> API
  F --> API
  LLM -. not yet connected .-> H[Human agent]
```

## Rules the agent follows
Verify first. File only after a clear yes. Read IDs one character at a time. Say only what the API returns. No amounts or approvals. Only the caller's own claim.

## Files
| File | What it is |
|---|---|
| `agent/prompt.md` | System prompt |
| `agent/tools/` | Tool JSON. `${SANDBOX_KEY}` stands for the class key |
| `tests/eval-set.md` | 25 test cases |
| `tests/test-log.md` | Results from real calls |
| `ONE-PAGER.md` | Latency, cost per call, business case |

## Call settings
Interrupt after 1 word, endpointing 200 ms, linear delay 300 ms, silence hang-up 30 s, call limit 300 s.

## Set up
1. Create a Bolna agent with English (default) and Hindi.
2. Paste `agent/prompt.md`.
3. In Tools, choose Write manually and add each JSON file, replacing `${SANDBOX_KEY}`.

## Known limits
Live transfer and backup providers are not set up.
