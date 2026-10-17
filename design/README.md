# Stillness — habit tracker design

A calm, journal-like habit tracker. This folder holds the design canvas source:
each screen is one self-contained `.dc.html` artboard, laid out by
`project/canvas.json`.

| Artboard | Screen |
| --- | --- |
| `Main.dc.html` | Onboarding · Welcome (entry point) |
| `Promise.dc.html` | Onboarding · A gentle promise |
| `Choose.dc.html` | Onboarding · First habits |
| `Today.dc.html` | Today · morning, with working check-offs |
| `AddHabit.dc.html` | Add a habit — name, icon, colour, rhythm, time of day |
| `Progress.dc.html` | Progress — week and month views |
| `Reflect.dc.html` | Daily reflection — mood and a short note |
| `Evening.dc.html` | Today · evening, everything tended |
| `Empty.dc.html` | Today · empty page |
| `EditHabit.dc.html` | Edit a habit — history, settings, rest or let go |
| `Desktop.dc.html` | Desktop layout of Today |
| `System.dc.html` | Design language — colour, type, components, motion, voice |

## Foundations

- **Type:** Newsreader (serif, for feeling) and Instrument Sans (for interface).
- **Ground and ink:** paper `#F5F1E9`, card `#FBF9F4`, oat `#ECE6DA`,
  line `#E3DCCF`, ink `#2D2B26`, soft ink `#5C574C`, faint ink `#736D60`.
- **Accent:** olive `#5B6845` for primary actions only.
- **Habit colours:** sage, moss, sand, dusk, mist and stone, each with a tint,
  mid and tone.
- **Motion:** settle `cubic-bezier(.22,.61,.36,1)`. Every animation is off
  under `prefers-reduced-motion`.
