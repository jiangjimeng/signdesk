# SignDesk — Accessible Service Desk

**Sign in ASL. Get understood. Get your ticket.**

Clinics, pharmacies and service counters rarely have an interpreter on site. A Deaf
visitor is left typing on a phone or passing notes. SignDesk is a two-sided desk
kiosk built on the Sign-Speak API (IRIS 5):

- **Visitor side** — sign to the camera or upload a short ASL clip. IRIS 5 turns it
  into English, shown back in large type so the visitor can confirm it. SignDesk
  classifies the request (appointment, pharmacy, billing, directions, forms,
  interpreter, emergency) and flags urgency, then issues a queue ticket.
- **Staff side** — each signed request arrives as a readable card with the exact
  transcript, intent and priority (urgent tickets jump the queue). Staff reply with
  one tap or free text; the reply appears on the visitor screen in large type and
  can be read aloud.

## Try it

Open `index.html` in any modern browser (or the live link in the submission).

- **Demo mode (no key):** press “Try the sample clip”. The sample is a Sign-Speak
  avatar signing a check-in request, generated with the Sign-Speak API itself, and
  the transcript shown is the recorded IRIS 5 result for that clip.
- **Live mode:** paste your own Sign-Speak API key in the staff panel
  (“Connection settings”). The key is stored only in your browser's localStorage
  and sent only to Sign-Speak. Then camera recording and uploads are translated
  live.

## How Sign-Speak is integrated

- Recognition: `POST /sign/translations` with model `iris.5.glance`, polled until
  the job completes; segment text is joined into the transcript.
- The sample clip was produced with `POST /sign/generations` (text → signing
  avatar), so no real person is recorded anywhere in the demo.
- Intent/urgency classification is a small explainable rule layer on top of the
  transcript — staff can always see the visitor's exact words next to the tag.

## Privacy

No visitor video is stored by SignDesk. A clip goes from the browser to Sign-Speak
for translation and nowhere else. API keys never leave the visitor's/staff browser
except as the Authorization header to Sign-Speak.

## License

MIT — see `LICENSE`.
