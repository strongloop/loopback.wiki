#### tldr

- Code contributions (PRs) should only be using features and language constructs available in v0.10 (check your Node.js version via `node -v` in your terminal)

#### Reasoning

- We are still supporting Node.js v0.10 and don't transpile
- We would like to change this in the near future (either drop support for all versions older than 4/6 or transpile for these versions)
- It's a big change and not easy to put forward