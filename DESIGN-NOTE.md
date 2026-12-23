# Talking with Margaret — Design Note

*GEMINI Education AI Agent Development assignment · Sulaimaan Shaikh*

## Design choices

**Voice first, text as fallback.** The skill being trained is spoken
communication, so the student talks and Margaret answers aloud (Web Speech API
recognition + synthesis, slower rate for an older voice). Typing is kept as an
accessibility fallback and for noisy rooms.

**Tone is the mechanic.** Each Gemini turn returns strict JSON — Margaret's
reply, the student's tone (patient / neutral / rushed / forceful), a trust
delta, and a distress flag. The system prompt hard-codes the pedagogy: patient,
consent-seeking behaviour softens Margaret and can earn a conditional "yes"
(warm room, closed door, stop any time); rushed or forceful behaviour makes her
anxious and *more* resistant. Force is never rewarded with agreement — that is
the lesson. A visible trust meter makes the consequence of tone legible without
gamifying her into a score to "win".

**Memory with mild memory loss.** Full conversation history is sent each turn,
so Margaret remembers the student's name and offers and refers back to them —
while the persona prompt has her occasionally repeat herself or lose the thread,
then recover. She is a person with preferences (privacy, warmth, fear of
falling, a past rushed carer), not a refusal machine.

**Distress safeguard before role-play.** If the student sounds genuinely
distressed or says they can't cope, the model must step out of character, pause
the exercise, and direct them to their trainer. This was tested explicitly
(patient / forceful / distressed turns) before submission.

**Feedback quotes the transcript.** End-of-session feedback is generated from
the actual conversation under Communication / Consent / Dignity / One thing to
try next time, so it comments on what the student really said.

**Always runs.** With a Gemini key (browser-only storage, sent only to Google)
Margaret is the full AI; without one, a scripted demo Margaret with the same
tone/trust/distress rules answers, so the prototype never dead-ends in a
classroom or demo.

## Limitations

- Voice recognition quality varies with accent, noise, and browser (Chromium
  only for input); misheard words can unfairly read as "rushed".
- Tone judgement is the model's reading of wording — it cannot hear volume,
  pace, or body language, which matter enormously in real care.
- Margaret is one persona and one scenario; real residents vary widely, and a
  single scripted reluctance risks teaching a stereotype if not expanded.
- The distress safeguard depends on the student signalling distress in words;
  it is a prompt-level guardrail, not a clinical safety system, and a trainer
  should still supervise use.
- Trust meter is a simplification; real consent is not a number.

## Cost per session

Gemini 2.5 Flash-Lite list price: $0.10 per 1M input tokens, $0.40 per 1M
output tokens (Google pricing, Dec 2026). A typical 15-turn session sends
~16k input tokens (persona + growing history) and receives ~1.4k output
tokens, plus one feedback call: roughly **$0.002 per session — about a fifth
of a US cent**. Speech recognition/synthesis are the browser's, free. A class
of 30 students practising weekly costs well under $1/month in API fees; the
free tier covers prototyping entirely.

## Next steps

1. More residents and scenarios (medication refusal, sundowning, family
   visits), co-designed with care trainers to avoid stereotypes.
2. Trainer dashboard: transcripts, tone timeline, and flagged distress events.
3. Better voice: streaming speech, interruption handling, and pace/volume cues
   in tone judgement.
4. Server-side key handling and accounts for classroom deployment, with
   safeguarding review before any real student use.
