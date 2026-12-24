# sentyouabird

A little bird delivery. One page, `index.html`, with no build step.

- The bare address opens the send form: two names, a bird and a closing note.
- The form makes a link. Everything the card needs is after the `#` in that link, so there is no login and nothing is stored.
- Names are letters only, 16 characters at most, and checked against a block list (kept in the page as numbers, not words).
- `preview.jpg` is the picture shown when the link is pasted into a chat.

Served by GitHub Pages from `main` at https://sentyouabird.com.
