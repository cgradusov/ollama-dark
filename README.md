# Ollama Dark Theme

A polished, OLED-friendly dark theme for [ollama.com](https://ollama.com). Built as a [Stylus](https://add0n.com/stylus.html) UserStyle — no JavaScript, no tracking, just CSS.

![Homepage preview](screenshots/homepage.png)

## Features

- Pure black (`#000`) background — perfect for OLED screens
- Carefully tuned contrast for long reading sessions
- Custom Tailwind utility overrides — covers the entire site, not just the homepage
- Slim, themed scrollbars
- Inverted Ollama logo and brightness-dampened images (restore on hover)
- Circular framing for model logos (Claude, OpenAI, Hermes, OpenCoder, etc.)
- Forces dark even when the site is set to light mode

## Installation

1. Install the [Stylus](https://add0n.com/stylus.html) browser extension
   - [Chrome / Edge / Brave](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)
   - [Firefox](https://addons.mozilla.org/firefox/addon/styl-us/)
2. Click here to install: **[theme.css](https://raw.githubusercontent.com/cgradusov/ollama-dark/main/theme.css)** — Stylus will detect the UserStyle automatically
3. Open [ollama.com](https://ollama.com)

> **Note on matching:** in Stylus, choose **"URLs starting with"** + `https://ollama.com/` rather than the broad **"Domains"** option — otherwise the style will leak onto `docs.ollama.com` and break it.

## Screenshots

| Homepage | Model page |
|----------|------------|
| ![Homepage](screenshots/homepage.png) | ![Model](screenshots/model.png) |

| Search | Agent logos |
|--------|-------------|
| ![Search](screenshots/search.png) | ![Agent logos](screenshots/agent-logos.png) |

## Supported pages

- Homepage (`/`)
- Model search (`/search`)
- Individual model pages (e.g. `/library/qwen3.5`)
- Blog (`/blog`)
- Pricing (`/pricing`)
- Integrations

> `docs.ollama.com` is intentionally excluded — its layout differs from the main site and the theme would break it.

## Contributing

Pull requests welcome. If you spot a page or component that isn't styled correctly, open an issue with a screenshot and the URL.

## License

[GPLv3](LICENSE)
