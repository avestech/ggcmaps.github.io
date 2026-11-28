# Contributing

The application is built with Next.js. Edit React components in `components/`, routes in `app/`, and source data in `data/`. Do not edit generated `out/` files.

## Local workflow

1. Install Node.js and npm.
2. Run `npm ci`.
3. Run `npm run dev` to start the development server.
4. Run `npm run lint`, `npm test`, and `npm run build` before submitting changes.

When editing a floor-map SVG, keep room group IDs aligned with the room lookup conventions. Run `npm run extract-rooms` to refresh `data/rooms.json`. Commit the refreshed index alongside the SVG changes. CI regenerates it and fails if the committed copy differs.

## Pull requests

- Keep generated build output, coverage reports, and local archives out of the PR.
- Describe user-visible changes and note any legacy behavior that is intentionally retired.
- Include tests for changed search, navigation, or SVG interactions.
- For deployment changes, preserve the AvesTech custom domain and verify the static export at the domain root.
- Confirm map and code licensing/attribution with the maintainers when reusing or adapting existing work.

## Publishing with GitHub Pages

Pull requests targeting `feature/react-refactor` or `master` run room-index validation, lint, Jest and a static build. A push to `master` also uploads the exported `out/` directory, including the root `CNAME`, as a Pages artifact. Publication is manual so maintainers can choose when the refactor replaces the live site.

To release, select **GitHub Actions** as the source in **Settings → Pages**. In **Actions → Check and deploy GitHub Pages → Run workflow**, select `master`. That run builds a fresh artifact and deploys it through the `github-pages` environment after validation passes.
