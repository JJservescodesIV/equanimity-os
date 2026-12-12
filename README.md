# EQUANIMITY OS

A browser-based emotional regulation and decision-support toolkit.

## Run locally
Open `index.html` in a modern browser. This is a static single-page app with no build step.

## Modules
- SOS Triage
- Somatic Pacer
- Emotional Granularity
- Cognitive Reframing
- Tactical Scripting
- Scenario Simulator
- Mastery Journal

## GitHub Pages
This repository includes a GitHub Actions workflow for deployment. In **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions** if it is not already selected.

Expected site URL: https://JJservescodesIV.github.io/equanimity-os/

## Data and privacy
Journal entries are stored in the browser's `localStorage`; they remain in that browser profile and are not automatically synchronized across devices. Avoid entering highly sensitive personal information on shared devices.

## Implementation notes
The app is delivered as a single `index.html` file. External CDN resources are used for styling and icons, so an internet connection is needed for those resources.
