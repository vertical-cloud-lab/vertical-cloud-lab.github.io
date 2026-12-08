# vertical-cloud-lab.github.io

The Vertical Cloud Lab's front page, <https://vertical-cloud-lab.github.io/>: people, projects,
publications, talks and recent news for BYU's Vertical Cloud Lab.

- The page is `docs/index.html` with its images in `docs/static/`. The People, Projects,
  Publications, Talks and Recent sections are generated from the YAML files in `docs/lab-page/`. How
  to change them: [`docs/lab-page/README.md`](docs/lab-page/README.md).
- [`pages.yml`](.github/workflows/pages.yml) checks and deploys the page on every push to `main`.
- [`lab-page-refresh.yml`](.github/workflows/lab-page-refresh.yml) runs a Claude session every Monday
  that updates the page from public sources, commits the result to `main` and deploys it. Each run
  is summarized on the issue labelled `lab-page-refresh`.

Each project keeps its own page in its own repo, for example
[the Digital Alloy Lab](https://vertical-cloud-lab.github.io/digital-alloy-lab/),
[CALIBER](https://vertical-cloud-lab.github.io/caliber/),
[robot arms](https://vertical-cloud-lab.github.io/robot-arms/),
[the powder doser](https://vertical-cloud-lab.github.io/powder-doser/) and
[the vertical lab and CB 154](https://vertical-cloud-lab.github.io/byu-vcl/).

Until December 2026 this page lived in
[vertical-cloud-lab/byu-vcl](https://github.com/vertical-cloud-lab/byu-vcl) (`docs/`), where its
history is. It moved here so the weekly refresh can publish without a pull request.
