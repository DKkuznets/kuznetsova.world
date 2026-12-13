# Daria Kuznetsova — personal site

Jekyll site, migrated from Tilda. GitHub Pages builds it automatically — no Actions needed.

## Where to edit what

| What | File |
|---|---|
| Email, Telegram, LinkedIn, Calendly, CV and document links | `_data/contacts.yml` |
| Home page texts (about, services, approach) | `_data/home.yml` |
| Case studies (one file per case, incl. its card on the home page) | `_cases/*.md` |
| Research pages — shared blocks (rationale, supervision, feedback) | `_data/research.yml` |
| Research page for businesses (`research.html`) | `_data/research_business.yml` |
| Research page for charities (`ngo.html`) | `_data/research_ngo.yml` |
| Menu on home and case pages, default call-to-action text | `_config.yml` |
| Header, contacts block, footer | `_includes/header.html`, `_includes/cta-contacts.html`, `_layouts/default.html` |
| Styles (colors at the top) | `css/style.css` |
| Images | `img/` |

Texts in `_data/*.yml` and `_cases/*.md` are Markdown: `**bold**`, `*italic*`, `[link](https://…)`, lists with `- `.

### Add a case study

Copy any file in `_cases/`, rename it (the file name becomes the URL: `case-new.md` → `/case-new.html`),
edit the front matter (`title`, `lead`, `image`, `order`, `card`) and the text below it.
The card on the home page appears automatically, sorted by `order`.

## Local preview

Needs Ruby (`brew install ruby`).

```bash
bundle install          # once
bundle exec jekyll serve --livereload   # then open http://localhost:4000
```

## Publish on GitHub Pages

1. Create a repository on GitHub and push the contents of this folder to it.
2. Repository → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repo>/` within a minute or two after each push.

### Custom domain

1. Create a file `CNAME` in this folder containing just the domain, e.g. `example.com`.
2. At the domain registrar, point DNS to GitHub Pages:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www`: `<username>.github.io`
3. Settings → Pages → Custom domain → enter the domain, enable "Enforce HTTPS".

Old Tilda URLs like `/case-bap` and `/ngo` keep working: GitHub Pages serves `case-bap.html` for them.

## Favicon

| File | Used by | Image |
|---|---|---|
| `favicon.ico` (16/32/48) | old browsers, services that fetch `/favicon.ico` | Evergreen tree from [Noto Emoji](https://github.com/googlefonts/noto-emoji), © Google, Apache License 2.0 |
| `icons/icon.svg` | modern browsers | just the 🌲 character — each visitor's system draws its own emoji |
| `icons/apple-touch-icon.png` (180) | iPhone/iPad home screen | Evergreen tree from [OpenMoji](https://openmoji.org), CC BY-SA 4.0 |
| `icons/icon-192.png`, `icons/icon-512.png` | Android home screen, via `icons/manifest.webmanifest` | same OpenMoji tree |

The OpenMoji-based PNGs are adaptations and are themselves licensed CC BY-SA 4.0.
