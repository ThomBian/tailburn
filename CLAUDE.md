# Tailburn website: working notes for Claude

This repository is the public website of Tailburn, a rocket landing game for iPhone and Android. It is served by GitHub Pages at https://tailburn.app/ from the `main` branch. The old address, https://thombian.github.io/tailburn/, is sent on to it by GitHub, page by page.

The game itself (app, server, designs, backlog) lives in the private repository `ThomBian/tailburn-app`. Its `CLAUDE.md` holds the full working notes; read it first when a task is about more than these pages.

## What is here

- `index.html`: sends visitors to `web/`, keeping any `?…` and `#…` they came with.
- `go/index.html`: where every link sent from the game points (`?c=…`). A phone with the game opens it straight away, anybody else is sent on to `web/`.
- `web/index.html`: the landing page, one file with its styles and script. Pictures (`shot-*.webp`), icons and fonts sit beside it.
- `privacy.html`: the privacy policy. Its address is given to the App Store and the Play Store.
- `support.html`: support. Its address is given to the stores too.
- `terms.html`: the terms of service. Its address is given to Google for sign-in. They say that nothing is bought with real money: change them in the same work as any purchase.
- `CNAME`: the site's own name, tailburn.app (bought at Vercel, which also holds its DNS records). Without this file the site falls back to the old address.
- `.well-known/`: what phones read so that links open the game: `apple-app-site-association` for iPhone, `assetlinks.json` for Android.
- `.nojekyll`: the files are served as they are.

## Rules

- **This repository is public.** No game code, no server code, nothing about players, testers or the owner, no secrets, nothing from the owner's handbook.
- **Addresses must not change.** On tailburn.app and, through GitHub's forwarding, on the old address: `/tailburn/`, `/tailburn/go/`, `/tailburn/web/`, `/tailburn/privacy.html`, `/tailburn/support.html` and `/tailburn/terms.html` are printed in store forms, QR codes and inside the app. Do not rename or move these files, and do not rename the repository.
- The privacy policy must stay true to what the app and server do. When they change what is collected or kept, this page changes in the same piece of work.
- Look and feel follow the app: same fonts, colours and names ("starlight", "Bazaar"). Design changes to the landing page are drawn on the design canvas first, as the private repository's notes describe; small fixes asked for directly skip it.
- All changes go to `main`. No pull request unless asked. No model names in commits or code.
- The owner works from a phone: do the work end to end, check the page in a browser (phone width first), and say plainly what was and was not checked.

## Not here

Passkeys need a file at the very top of `thombian.github.io` (not under `/tailburn/`); it lives in the `thombian.github.io` repository, with its copy of record in the private repository's `site-root/`.
