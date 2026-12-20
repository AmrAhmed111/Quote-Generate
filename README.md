# Quote generator

A random quote generator: fetch a quote, read it aloud, copy it.

**Demo:** https://amrahmed111.github.io/Quote-Generate/

## Features

- Fetches a random quote and author from the Quotable API
- Read aloud with the browser's `speechSynthesis`
- Copy to clipboard with a short confirmation message
- Loading state on the button while the request runs
- Font Awesome icons

## Stack

HTML, CSS and vanilla JavaScript (`index.html`, `style.css`, `vendor/js/main.js`). No build step.

## Run locally

```bash
git clone https://github.com/AmrAhmed111/Quote-Generate.git
cd Quote-Generate
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Next steps

- Cache the last few quotes so the page still shows something if the API is down.
- Handle the API error case instead of leaving the button in its loading state.
