# Sofra

A seat and a meal that fit your break. Sofra is a campus cafeteria prototype that we made in one day at the CIU Inter-University Hackathon 2026 (Team 15, track: Sustainable Food Systems).

The student enters the break, the budget and the next class. Sofra suggests the cheapest meal that fits, and the student chooses a seat. The kitchen plans cooking for the time the student sits down. Before cooking, Sofra asks "Are you coming?" Without an answer, the meal is not cooked.

| Suggestion | Choose a seat | Confirm | Walk in |
|---|---|---|---|
| ![Suggested meal for a 10-minute break](docs/suggestion.png) | ![Seat map](docs/seat.png) | ![Are you coming?](docs/confirm.png) | ![Meals for walk-ins](docs/walk-in.png) |

## How to run

Download the repository and open `index.html` in a browser. No installation or internet is needed.

- [Presentation.mp4](Presentation.mp4): 84-second video
- [Sofra_Powerpoint.pptx](Sofra_Powerpoint.pptx): slides

## Demo

1. Choose the demo account "Ayşe, student". No password is needed.
2. Compare A (15-minute break) and B (10-minute break). Both have 100 TL. A suggests lentil soup (12 minutes), B suggests the halloumi wrap (10 minutes).
3. In B, press **Reserve**. Keep the suggested seat or choose another, then press **Place order**.
4. Log out and choose "Elif, staff". In Kitchen, press **No answer, skip to 11:56**. The meal is marked "Not confirmed, so not cooked".
5. Open **Impact** to compare a day with and without reservations.

For walk-ins, choose "Mehmet, student", open **Walk in** and press **Demo: I scanned the code**. Take a meal and a free seat.

To use your own account, press **Create account**. Staff accounts need the demo code `KITCHEN`. Please don't use a real password. **Reset demo** on the staff Manage page undoes your changes.

## Simulated results

These are estimates from 200 simulated days with about 240 students a day, not measurements.

| | Without Sofra | With Sofra |
|---|---|---|
| Average wait at the counter | 2.8 min | 0.8 min |
| Food wasted per day | 4.0 kg | 2.8 kg |

We assume that 60% of students reserve, 5% of them do not come, and the confirmation finds half of those. The Impact page lists all assumptions.

## Limitations

- Above about 18% no-shows, waste is higher than without Sofra.
- Menus, prices, times, seats and student numbers are simulated.
- There is no server. Accounts and published menus stay in one browser, reservations are lost when the page is refreshed, and seats are not updated between phones.
- The app does not know if someone sits down without scanning the code.
- The sign-in shows the idea but is not secure enough for real use.
- "Ask Sofra", the AI feature, and the QR code need a private online version. They do not work from this repository. The form works as normal without them.

## Team and AI use

Egemen and Melek developed the idea and the rules together with Claude Code, and made the decisions shown on slide 15. Claude, through Claude Code, did the technical work.

Claude (Anthropic) helped with ideas, code, testing, drawings, interface text, the slides and the video (script, animation and music). Kokoro (kokoro-onnx), an open-source AI voice, reads the video text.

## Open-source tools

- Figtree font, SIL Open Font License ([Figtree_LICENSE.txt](Figtree_LICENSE.txt))
- segno (Python), used once to make the QR code
- No framework: plain HTML, CSS and JavaScript
