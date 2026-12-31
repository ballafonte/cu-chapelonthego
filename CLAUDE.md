# cu-chapelonthego

Source for **chapelonthego.org**, a static marketing site for Chapel on the Go™ (a ministry of
Champions Unleashed).

## Stack

- Plain static HTML: the whole site is one self-contained `index.html` (inline CSS, inline JS,
  images inlined as base64 `data:` URIs). No framework, no build step, no `package.json`.
- External requests: Google Fonts only (Bebas Neue, Cormorant Garamond, Poppins). Keep it that way.
- Multi-page feel comes from hash routing: each `<main data-page="…">` is a page and the script
  shows the one that matches `location.hash` (`#home`, `#mission`, `#how-it-works`,
  `#players`, `#coaches`, `#partners`, `#talks`, `#plans`, `#request`).
- Pages and form results are toggled with the `hidden` attribute, so the
  `[hidden]{display:none!important}` rule at the top of the stylesheet is load-bearing.
- The `:root` safe-area padding and `viewport-fit=cover` work together with the sticky nav's
  `top:env(safe-area-inset-top)` to keep the nav clear of the iPhone notch. Change them together.

## Contact

- The site's contact address is **edn@championsunleashed.org** (Champions Unleashed). There is no
  email address on the chapelonthego.org domain; don't invent one.
- Forms don't post anywhere. They build a `mailto:` link to that address plus a copyable text
  block. There is no backend and no file upload.

## Referral links from Champions Unleashed

- `?referrer=<url or host>` shows a floating "← Back to Champions Unleashed" button (`#back-cu`,
  bottom-left) that links to that URL. Example:
  `https://chapelonthego.org/?referrer=https%3A%2F%2Fchampionsunleashed.org%2Fministries#players`.
- Only `championsunleashed.org` and `www.championsunleashed.org` are accepted (always rewritten
  to https). Anything else is ignored so the button can't become an open redirect.
- `&refer_back=false` suppresses the button.
- The query string must come before the `#hash`. It survives hash navigation, so the button stays
  up while the visitor browses.

## Deploy

- GitHub Pages serves `main` from the repo root. `CNAME` → `chapelonthego.org`; don't remove it.
- Pushing to `main` is deploying. Don't push without explicit approval.

## Local preview

```
python3 -m http.server 8000   # then open http://localhost:8000/
```

Check every hash page, both forms, and desktop and phone widths. Make sure there are no console
errors.
