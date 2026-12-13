# Tarikul Islam: portfolio

Source for my personal portfolio site, live at [tarikuldev.github.io](https://tarikuldev.github.io).

## Built with

- Static HTML, CSS, and JavaScript, hosted on GitHub Pages
- A Supabase Edge Function that validates, rate-limits, and stores contact form messages

## Structure

| Path | Contents |
|---|---|
| `index.html` | The page |
| `assets/` | Styles, scripts, and images |
| `supabase/` | Contact form backend, with its own [setup guide](supabase/README.md) |

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The contact form needs the extra step in the [setup guide](supabase/README.md) to work locally.
