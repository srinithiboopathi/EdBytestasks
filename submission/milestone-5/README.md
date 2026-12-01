# EdBytes Milestone 5 - PageTurn prototype

## Deliverable

- `index.html` is a self-contained, editable two-screen clickable prototype. Open it in a browser or host the folder with a static web host.

## Required checks

- **Starting screen:** Browse loads first, including when opening the published link without a screen fragment.
- **Forward link:** The Browse screen's **View details** action opens Book details.
- **Back link:** **Back to browse** returns to the Browse starting screen. The address fragment also reflects the current screen.
- **Shared link:** The hosted prototype was opened and tested anonymously after publishing.

## Test cases

- **Ordinary case:** Open the fictional “Designing Small Worlds” listing, review its $14 price, condition and pickup location, then return to Browse.
- **Boundary case:** Search for “No such title”; the sample listings disappear and a no-results message appears. Clear the query to restore the listings.

## Design note and learning

The two screens reuse the Milestone 4 ink navy, teal, warm gold and Arial style. Reusing the same sample book makes the Browse-to-Details change easy to follow. I learned that a clear starting screen and a visible Back action make even a short prototype easier to test.

All people and listings are fictional. Search and request interactions run locally in the browser; nothing is sent or saved.
