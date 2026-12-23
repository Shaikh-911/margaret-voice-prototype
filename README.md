# Talking with Margaret — Care Communication Trainer

Built for the **GEMINI Education AI Agent Development internship assignment**
(Internshala). Brief: a simple web prototype where a student speaks with
"Margaret", a fictional 82-year-old resident with mild memory loss who is
reluctant to have a shower.

## What it does

- **Voice in, voice out** — tap *Talk to Margaret* and speak (Web Speech API);
  Margaret replies aloud (speech synthesis, unhurried voice). Typing also works.
- **Stays in character, remembers the conversation** — Margaret knows your name,
  what you offered, and how you've treated her; she occasionally loses the
  thread, as mild memory loss would suggest.
- **Reacts to how you speak** — patient, consent-seeking students see her trust
  grow (visible trust meter) and she may agree to a shower with conditions;
  rushed or forceful students see her become anxious, withdraw, and refuse more
  strongly. Force is never rewarded with agreement.
- **Distress safeguard** — if the student appears genuinely distressed or says
  they can't cope, Margaret steps out of character, pauses the role-play, and
  directs them to their trainer.
- **End-of-session feedback** — short, specific feedback under Communication /
  Consent / Dignity / One thing to try next time, quoting moments from the
  actual transcript.

No real student or resident data is used; Margaret is fictional.

## Run it

Open `index.html` in Chrome or Edge (voice input needs a Chromium browser), or
serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

**AI engine:** paste a Google Gemini API key under *AI engine settings* to power
Margaret with Gemini (`gemini-2.5-flash-lite`, strict-JSON turns: reply, tone,
trust delta, distress flag). The key is kept only in your browser's
localStorage and sent only to Google. **Without a key**, a built-in scripted
demo Margaret answers instead (tone judged from wording, remembers your name),
so the prototype always runs — including offline and in the demo video.

## Files

```
index.html       # the whole prototype (HTML/CSS/JS, no dependencies)
README.md        # this file
DESIGN-NOTE.md   # one-page note: design choices, limitations, cost, next steps
DEMO-SCRIPT.md   # shot-by-shot script for the 3-minute demo video
```

## Tools used

Google Gemini API (`gemini-2.5-flash-lite`) for the conversation and feedback;
Web Speech API (`SpeechRecognition` + `speechSynthesis`) for voice; plain
HTML/CSS/JavaScript, no framework. Built with an AI coding assistant, as the
brief allows.
