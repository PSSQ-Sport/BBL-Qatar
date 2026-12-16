# BBL Qatar – Basketball Tournament Schedule

A single-page tournament schedule for the BBL Qatar basketball league: fixtures, scores and a live standings table, all in one self-contained `index.html` (no build step).

## Live site

Once GitHub Pages is on, the schedule is at https://pssq-sport.github.io/BBL-Qatar/

## How it works

- The schedule is edited in the Claude version of the page: https://claude.ai/artifact/YFgDjRtu1jTycfkEak6Q7p
- This repository holds a view-only copy for fans. On GitHub Pages the "Edit schedule" button is hidden (edits can't be saved there), and "Download Excel" saves the file straight from the browser.
- After updating scores or fixtures in Claude, copy the latest page into `index.html` here to update the public site.

## Home-screen icon

`apple-touch-icon.png`, `favicon.png`, `icon-*.png` and `manifest.webmanifest` give the GitHub Pages site the BBL logo as its icon when saved to a phone's home screen. They are linked from the `<head>` of `index.html` (just under `<title>`), so keep those link tags if you paste a fresh copy of the page in.
