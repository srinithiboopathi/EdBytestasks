# PageTurn - fictional campus book exchange

An editable style tile and three-screen prototype made from the supplied beginner worksheet. All people, listings, and interactions shown here are fictional practice content.

## Deliverable

Open [style-tile.svg](style-tile.svg) in a browser or import it into Figma or another SVG editor. [starter-source-pack.zip](starter-source-pack.zip) contains the original worksheet, fictional brief, and task notes.

## Fictional user assumptions

- **Goal:** Find a useful second-hand course book and send its owner a request.
- **Need 1:** See the book's condition, price, and pickup location before deciding.
- **Need 2:** Get a clear confirmation after sending a request.

These are assumptions from the supplied fictional brief, not findings from user research.

## Visual style

- **Primary / structure:** Ink navy `#17324D`
- **Action / links:** Teal `#176B60`
- **Highlight:** Warm gold `#F4C95D`
- **Typeface:** Arial, a readable system sans-serif

The SVG shows normal and disabled button states. Contrast ratios use the WCAG relative-luminance formula; normal text aims for at least 4.5:1.

| Pairing | Contrast | Result |
| --- | ---: | --- |
| White on ink navy (`#17324D`) | 13.1:1 | Pass |
| White on teal (`#176B60`) | 6.4:1 | Pass |
| Ink navy on warm gold (`#F4C95D`) | 8.4:1 | Pass |
| Muted text (`#59636E`) on disabled surface (`#E9EDF0`) | 5.19:1 | Pass |

## Prototype walkthrough and self-check

1. **Ordinary case:** Browse sample listings, open *Designing Small Worlds*, then send a request. The final screen confirms that the request is pending.
2. **Boundary case:** With the request message empty, the send action is disabled. The screen explains that a message is needed before sending.

This is a visual, local self-check with dummy content, not a usability study or live implementation. The design decision was to keep request status prominent so the next step is clear. One lesson from this pass: disabled controls need both a distinct appearance and nearby text explaining what is missing.

## Checklist

- [x] Started with and retained the supplied editable SVG worksheet.
- [x] Stated one fictional user goal and two fictional needs.
- [x] Chose three colour roles and one readable font.
- [x] Showed normal and disabled buttons and documented text contrast.
