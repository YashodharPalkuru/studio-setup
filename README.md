# Video studio setup

The hosted setup page for the video studio: https://yashodharpalkuru.github.io/studio-setup/

1. It shows one command to run in Terminal (`install.sh`): Homebrew, Node.js, git, the GitHub CLI and a GitHub sign-in, then the platform and the studio's background service on http://localhost:4330.
2. It waits for this computer, then shows what the studio still needs (with Install buttons), lets you pick or add a workspace and get channel repos from GitHub, and starts the studio.

The page talks to the studio's launcher on `localhost` from your browser; the launcher answers only this page's address and only on the same computer. This repo is public on purpose and holds no platform code, so the command keeps working while the platform repo is private.
