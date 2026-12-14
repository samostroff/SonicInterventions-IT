# Backups

Each folder holds copies of every page exactly as it was live before an update, named by page version.
Files end in `.bak` so GitHub Pages serves them as downloads, not as live pages (an old page could otherwise send visits to Google Analytics).

To restore a version: copy the `.bak` file back to the site root without the `.bak` ending, or ask Claude to restore it.
Each version is also tagged in git history as `site-<version>`.
