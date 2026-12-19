# AGENTS.md

`truetime-studio-production`: Red5 TrueTime Studio for Production, a
browser application that previews a Red5 TrueTime MultiView stream and
switches the live output between streams, clips and ads. Plain ES modules,
served as is or built with Vite. See `README.md` for usage and query params.

## Layout

- `index.html` — the only page
- `script/` — controllers and services (mixer, clips, ads, interstitial)
- `style/main.css` — styles
- `lib/red5pro/` — vendored Red5 WebRTC SDK (minified, do not edit)
- `server/clips.jsp` — server-side clip listing for a Red5 server
- `build/copy_assets.sh` — `postbuild` step, copies `lib/` and assets to `dist/`
- `.github/workflows/` — CI (`ci-build`, `ci-yaml`, `ci-actionlint`) and
  SAST (`sast-trivy`, `sast-gitleaks`)

## Commands

```bash
npm ci --ignore-scripts
npm run dev      # Vite dev server
npm run build    # vite build + build/copy_assets.sh into dist/
```

## Branches

- `main` is the release branch. Branch from it (`feature/<TICKET>`) and
  open a PR back into it.
- `main` is protected: PR with an approval and green required checks.

## Commit & Pull Request Guidelines

- Commit messages and PR titles start with the ticket key, then a short
  imperative summary: `DEV-123: Add …`. Do not put the key at the end or in
  brackets, and do not use `fix:`/`feat:` prefixes.
- Keep commits focused on one logical change.
- Do not stage generated output: `node_modules/`, `dist/`, logs.
- PR descriptions use the sections of `.github/pull_request_template.md`
  (Summary, Testing, Checks). The repository is public: no internal links,
  customer names or environment details in code, docs or PR text.

## Security

- Never commit secrets: tokens, credentials, `.env` / `*.local` files, real
  server hostnames in examples. Examples in `README.md` use placeholders.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret
  was committed, tell the team so it is rotated — removing it in a later
  commit does not remove it from history.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a
  `statement` explaining why it is accepted.
