# The lab page

<https://vertical-cloud-lab.github.io/> is one hand-written page, `docs/index.html`, plus its
images and clips in `docs/static/`. There's no build step, no CDN and no web fonts. Five sections of
the page are generated from the YAML files in this folder:

| Section | File | Who edits it |
| --- | --- | --- |
| People | [`members.yml`](members.yml) | Sterling. The weekly refresh may add draft entries (`listed: false`) |
| Projects | [`projects.yml`](projects.yml) | the weekly refresh, or anyone in a PR |
| Publications | [`publications.yml`](publications.yml) | the weekly refresh, or anyone in a PR |
| Talks and videos | [`talks.yml`](talks.yml) | the weekly refresh, or anyone in a PR |
| Recent | [`recent.yml`](recent.yml) | the weekly refresh, or anyone in a PR |

The rest of `index.html` (what the lab does, the research thrusts, the footer) is edited by hand.

This repo is the organization's site, so it serves the root of `vertical-cloud-lab.github.io`. Each
project repo with Pages keeps its own address under it, for example
<https://vertical-cloud-lab.github.io/digital-alloy-lab/> and the vertical lab and CB 154 page at
<https://vertical-cloud-lab.github.io/byu-vcl/>. A project site always takes priority over a folder of
the same name here. Until December 2026 this page lived in vertical-cloud-lab/byu-vcl at `/byu-vcl/`.

## Changing something

1. Edit the YAML. Each file's header says what its fields mean.
2. Run `python3 docs/lab-page/render.py`. It rewrites the blocks between `<!-- BEGIN name -->` and
   `<!-- END name -->` in `index.html`. Don't edit those blocks by hand: the next run overwrites them.
3. Commit both. `pages.yml` checks that `index.html` matches the YAML (`render.py --check`) and that
   every local file the page uses exists, on pull requests and on pushes to `main`. A push to `main`
   deploys.

If you edit `members.yml` in the GitHub web editor, the page won't change until `render.py` runs:
the next weekly refresh does that.

## Listing a student

Students are listed only once they've agreed. In `members.yml`, set both `listed: true` and
`agreed:` (the date they agreed). `render.py` refuses `listed: true` without `agreed:` for students,
postdocs and staff. Add a photo only with the person's OK: put it in `docs/static/images/people/`
and set `photo:` and `photo_ok: true`. No contact details: `render.py` rejects anything that looks
like an e-mail address.

## Public-only rules

The repo and the page are public, and the sessions that edit them can read much more than should
be published. So the page carries only:
- published papers and public preprints with registered DOIs (or an arXiv or similar URL), never
  drafts or manuscripts under review;
- public videos, never unlisted ones, with no thumbnails that show a student;
- people who have agreed to be listed, with no contact details;
- public repos and pages.

[`PROMPT.md`](PROMPT.md) spells this out for the weekly session, and `render.py` enforces what it can.

## The weekly refresh

`lab-page-refresh.yml` runs every Monday at 14:00 UTC (07:00 MST). A Claude session, on a seat from
the same pool as the lab's `claude.yml`, follows [`PROMPT.md`](PROMPT.md): it checks ORCID, Crossref
and arXiv for new papers, the org's repos and project pages, the lab's and Sterling's YouTube
channels, and members' public activity, then edits the YAML and runs `render.py`. A second job, on a
fresh runner without Claude, accepts the patch only if it touches the page's own files, re-checks it
with `main`'s `render.py` and the local link check, **commits it to `main` and deploys the page**.
Then it posts the summary and the commit link on the tracking issue: one open issue labelled
`lab-page-refresh` and assigned to Sterling, which a run creates when none is open.

Why straight to `main`: in byu-vcl the refresh had to go through a pull request, because `main` there
is protected and the org doesn't let Actions open pull requests. The weekly link often sat unopened,
so the page went stale. This repo holds only the page, so its `main` takes the refresh directly.

- **Steering it:** reply on the tracking issue ("don't list X", "that paper isn't mine"). The next run
  reads the tracking issue's comments, and the older byu-vcl issue 541 and refresh pull requests, and
  treats Sterling's replies as decisions. For lasting changes, edit `PROMPT.md`.
- **Undoing a run:** `git revert <commit>` (the commit is linked in its comment) and push. The push
  deploys the reverted page, and the next run reads the revert as a decision.
- **What it can't do:** the session gets the job's read-only `GITHUB_TOKEN` and one Claude seat token,
  nothing else: no tailnet, devices, MQTT or other secrets. It can't push, comment or open anything.
  Only the second job writes: one commit to `main` with only the page's own files, the deployment,
  the `lab-page-refresh` label and tracking issue, and one comment per run.
- **On demand:** Actions, then *Weekly lab page refresh*, then *Run workflow*. Untick *Publish* for a
  dry run; the patch and summary are then only in the run's artifact and summary.

## Files

| File | What |
| --- | --- |
| `render.py` | Rewrites the generated blocks and enforces the rules above. `--check` for CI. Standard library only |
| `check_links.py` | Checks every external link (DOIs at doi.org, YouTube by oEmbed, GitHub through the API), that tags close, and that the visible text has no em or en dashes |
| `PROMPT.md` | The weekly session's instructions |
| `../static/make_media.py` | Rebuilds every image and clip from pinned sources |
| `../static/SOURCES.md` | Where each image and clip came from |
