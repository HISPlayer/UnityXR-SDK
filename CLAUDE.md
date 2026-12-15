# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Documentation for the **HISPlayer Unity XR SDK** (Unity 6 / Meta Quest, PICO, Android XR). It contains no SDK source code, build system, linter or tests. It is a [Docsify](https://docsify.js.org) site: Markdown files rendered in the browser by `index.html`, published through GitHub Pages at `https://hisplayer.github.io/UnityXR-SDK/`. There is no build step.

To preview locally, serve the folder statically (for example `npx docsify-cli serve .` or `python3 -m http.server`). Note that `index.html` sets `basePath` to the published GitHub Pages URL, so a local preview may still load pages from the live site rather than your edits. Temporarily change `basePath` to see local changes, and do not commit that change.

## Structure

- `index.html`: Docsify config (homepage `introduction.md`, sidebar `sidebar.md`, search, theme). `theme-simple.css` is a vendored theme; `assets/` holds images.
- `sidebar.md`: the navigation. **Every new page must be added here**, or it will not be reachable. Paths are root-relative (`/page.md`).
- One Markdown file per topic at the repo root (setup guide, render modes, DRM, stereoscopic, local files, downloads, audio, ambisonics, ABR, HTTP headers, logs, update, releases).
- Images are referenced from the root (`image*.png`) and from `assets/`.

## API reference pages (two exist)

- `hisplayer-api.md`: the legacy API reference, linked from the sidebar. It is a bulleted list in the form `**public ...**: description`.
- `hisplayer-api-new.md`: a restructured replacement (quick start, summary by task, events, errors, types and enums, `HISPlayerDownloadManager`). It is **not yet in `sidebar.md`**.

When an API changes, update both files until the old one is retired. Keep API names, signatures and parameter types consistent with the other topic pages that mention them (`download_content.md`, `audio-retrieval.md`, `controlling-abr.md`, `rendermodes.md` and others).

## Content conventions

- Release notes in `releases.md` are newest first, in the form `### Version X.Y.Z`, then an `#####` date line, then bullets tagged `[**Added**]`, `[**Improvement**]` or `[**Fixed**]`. API names go in bold or backticks.
- Docs track a specific SDK version (currently 6.3.0-xr). When the SDK version changes, update the version text in `introduction.md`, `setup-guide.md`, `update-the-sdk.md`, `ai-skills.md` and `releases.md`.
- `ai-skills.md` (untracked, not yet in the sidebar) documents the AI skills shipped inside the SDK package (`Packages/com.hisplayer.hisplayersdk/AI/`). It tells users never to put their license key in a prompt or have an assistant write it to a file; keep that guidance when editing.
- Docsify is configured with `noEmoji: true`, `maxLevel: 3` and `subMaxLevel: 3`. Heading depth beyond 3 does not appear in the sidebar table of contents.

## Git workflow

Release work happens on `releases/X.Y.Z` branches, merged into `main` through pull requests (see the history of `releases/6.3.0`).
