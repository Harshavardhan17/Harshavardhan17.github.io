# harshavardhan17.github.io

Source for my blog: **cartographer**, a build-along series on AI agents, one concept a day.
Mirrored at https://harshavardhan17.github.io/. The originals live at https://harshakatkam.dev,
and every page here points search engines there (`CANONICAL_BASE` in `src/consts.ts`). The code the series builds is
[Harshavardhan17/cartographer](https://github.com/Harshavardhan17/cartographer).

Built with [Astro](https://astro.build) from its blog starter, deployed to GitHub Pages by
`.github/workflows/deploy.yml` on every push to `main`.

    npm install
    npm run dev      # local preview at http://localhost:4321
    npm run build    # static site into dist/

Each post is `src/content/blog/<slug>/index.md`, with its cover and images beside it, served at
`/<slug>/`.
