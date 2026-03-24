---
description: Checkout a branch and pull latest from origin
model: github-copilot/claude-sonnet-4.6
---

Run `git checkout $1` and then `git pull origin $1`. If no argument is provided, default to `develop`. If the user passes `main` and a local `main` branch does not exist, use `master` instead.
