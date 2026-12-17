# LexAI page for the Farman-J portfolio

A single self-contained page built to sit inside the portfolio at
https://farman024.github.io/Farman-J/lexai/

It reuses the portfolio's own `<style>` block, nav, mobile menu, footer, cursor trail
and theme toggle (same `fj-theme` localStorage key), so the chrome around the product
is the site's own. Only the product body is LexAI black and gold.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Inline CSS and JS, same single-file pattern as the portfolio. |
| `assets/lexai-shield.png` | The shield mark, 256px transparent PNG. |
| `assets/lexai-app.jpg` | Live app, desktop crop 900x520. Used in the body and as `og:image`. |
| `assets/lexai-app-phone.jpg` | Live app, phone crop 780x1433. |
| `projects-card.html` | The card to paste into the Projects grid. |

## Deploy (you do this, nothing here is committed)

1. Copy the folder into the repo root as `lexai/`.
2. Paste `projects-card.html` into the `.projects-grid` div in `index.html`.
3. The grid currently holds 3 cards. With a 4th, the empty cells in the second row
   show the grid's seam colour as a grey block. Fix: on line 100 change
   `.projects-grid{...grid-template-columns:repeat(3,1fr)...}` to `repeat(4,1fr)`.
   Optional middle step so tablets get two columns instead of one:
   `@media(min-width:901px) and (max-width:1100px){.projects-grid{grid-template-columns:repeat(2,1fr)}}`
4. Update the README project table: the LexAI row still says "AI contract analyzer
   with Razorpay payments". Suggested: `AI contract analyzer, sold as a self-hosted kit`
   with the link pointing at `lexai/` instead of the gated app.

## If the folder is not named `lexai/`

Nav, mobile menu and footer point back with `../` and `../#about`, `../#family`,
`../#kind`, `../#projects`, `../#interests`. Rename the folder and update those six
hrefs, plus the card's `href="lexai/"`. `og:url` and `og:image` are absolute and
assume the path above.

## Facts on the page

- App: https://trylexai.netlify.app (access-code gated, says so in one line)
- Kit: $30 one-time, Contra listing verified live 17 Dec 2026
- Stack line: Vanilla JS, Netlify function, Groq
- Up to 6,000 characters per pass, PDF or TXT, report exports as PDF

## Open

- The hosted demo asks for an access code. Left visible rather than hidden.
- PDF upload: tested on desktop Chrome, a one-page PDF read in about a second.
  Not tested on his own phone.
