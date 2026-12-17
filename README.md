# Video studio setup

The hosted setup page for the video studio: https://yashodharpalkuru.github.io/studio-setup/

1. It shows one command to run in Terminal (`start.sh`): pick a workspace folder; Node.js and the platform go inside its `.studio/`, at user level (no admin password), and the studio's background service starts on http://localhost:4330. `install.sh` (the older Homebrew-based route) stays for existing links.
2. It waits for this computer, then shows what the studio still needs (with Install buttons), lets you pick or add a workspace, and starts the studio.

The page talks to the studio's launcher on `localhost` from your browser; the launcher answers only this page's address and only on the same computer. This repo is public on purpose and holds no platform code, so the command keeps working while the platform repo is private.
