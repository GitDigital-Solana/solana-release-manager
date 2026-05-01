# solana-release-manager
The repository for the github app solana-release-manager.

---

1. Repository overview

Name: solana-release-manager  
Role: GitHub App that automates releases for Solana programs: tagging, changelog generation, GitHub Releases, and optional on-chain deployment hooks.

---

2. Folder structure

`text
solana-release-manager/
  .github/
    workflows/
      ci.yml
      release-on-tag.yml
  src/
    index.ts
    config.ts
    github/
      client.ts
      release-service.ts
      changelog-service.ts
    solana/
      deployment-service.ts
      build-service.ts
    webhooks/
      router.ts
      handlers/
        push.ts
        pull_request.ts
        release.ts
  docs/
    architecture.md
    flows.md
    config-examples.md
  test/
    release-service.test.ts
    changelog-service.test.ts
  app.yml
  package.json
  tsconfig.json
  README.md
  .eslintrc.cjs
  .gitignore
`

---

3. README.md

`markdown

Solana Release Manager

Solana Release Manager is a GitHub App that automates the release lifecycle for Solana programs:
- Creates and updates Git tags
- Generates changelogs from merged pull requests
- Publishes GitHub Releases
- Optionally triggers Solana build and deployment workflows

Features

- Automated semantic versioning (configurable)
- Changelog generation from PR titles and labels
- Release creation on tag push or merged PRs
- Hooks for Solana build and deployment pipelines
- Per-repository configuration via .solana-release-manager.yml

How it works

1. You install the GitHub App on selected repositories.
2. On pull_request merged or push to main, the app:
   - Computes the next version (e.g. v1.2.0)
   - Creates a Git tag if needed
   - Builds a changelog from merged PRs
   - Creates or updates a GitHub Release
3. Optionally, it triggers a Solana deployment workflow via:
   - GitHub Actions dispatch
   - Or a custom webhook to your infra

Configuration

Create .solana-release-manager.yml in the root of your repo:

`yaml
versioning:
  strategy: semver
  default_bump: patch
  labels:
    major: ["breaking", "major"]
    minor: ["feature", "enhancement"]
    patch: ["fix", "bugfix"]

changelog:
  include_labels: ["feature", "fix", "chore"]
  exclude_labels: ["internal"]

release:
  creategithubrelease: true
  draft: false
  prerelease: false

deployment:
  enabled: false
  githubworkflowdispatch:
    workflow_file: ".github/workflows/deploy-solana.yml"
    ref: "main"
`

Events

The app listens to:

- pull_request (closed, merged)
- push (to default branch)
- release (for synchronization)

Local development

`bash
pnpm install
pnpm dev
`

You’ll need:

- A GitHub App with webhooks configured
- APPID, PRIVATEKEY, WEBHOOK_SECRET in your environment

License

MIT
`

---

4. app.yml (GitHub App manifest)

`yaml
name: Solana Release Manager
url: https://github.com/apps/solana-release-manager
hook_attributes:
  url: https://your-domain.com/webhooks/github
redirect_url: https://your-domain.com/app/callback
callback_urls:
  - https://your-domain.com/app/callback
public: false
default_permissions:
  contents: write
  metadata: read
  pull_requests: read
  issues: read
  actions: write
default_events:
  - pull_request
  - push
  - release
`

(You’ll later paste this into the GitHub App settings or use it as a reference.)

---

5. GitHub Actions: ci.yml

`yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install
        run: pnpm install

      - name: Lint
        run: pnpm lint

      - name: Test
        run: pnpm test
`

---

6. GitHub Actions: release-on-tag.yml

`yaml
name: Release on tag

on:
  push:
    tags:
      - "v..*"

jobs:
  publish-release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          generatereleasenotes: true
        env:
          GITHUBTOKEN: ${{ secrets.GITHUBTOKEN }}
`

---

7. package.json

`json
{
  "name": "solana-release-manager",
  "version": "0.1.0",
  "main": "dist/index.js",
  "scripts": {
    "dev": "ts-node-dev src/index.ts",
    "build": "tsc",
    "lint": "eslint src --ext .ts",
    "test": "vitest"
  },
  "dependencies": {
    "@octokit/webhooks": "^12.0.0",
    "@octokit/app": "^14.0.0",
    "@octokit/core": "^6.0.0",
    "js-yaml": "^4.1.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "ts-node-dev": "^2.0.0",
    "eslint": "^9.0.0",
    "vitest": "^2.0.0"
  }
}
`

---

8. src/index.ts (entrypoint)

`ts
import { createNodeMiddleware, Webhooks } from "@octokit/webhooks";
import { App } from "@octokit/app";
import { createServer } from "http";
import { router } from "./webhooks/router";

const appId = process.env.APP_ID!;
const privateKey = process.env.PRIVATE_KEY!;
const webhookSecret = process.env.WEBHOOK_SECRET!;

const app = new App({ appId, privateKey });
const webhooks = new Webhooks({ secret: webhookSecret });

router(webhooks, app);

const middleware = createNodeMiddleware(webhooks);

const port = process.env.PORT || 3000;
createServer(middleware).listen(port, () => {
  console.log(Solana Release Manager listening on :${port});
});
`

---

9. src/webhooks/router.ts

`ts
import type { Webhooks } from "@octokit/webhooks";
import type { App } from "@octokit/app";
import { handlePullRequest } from "./handlers/pull_request";
import { handlePush } from "./handlers/push";
import { handleRelease } from "./handlers/release";

export function router(webhooks: Webhooks, app: App) {
  webhooks.on("pull_request.closed", async (event) => {
    if (!event.payload.pull_request.merged) return;
    await handlePullRequest(event, app);
  });

  webhooks.on("push", async (event) => {
    await handlePush(event, app);
  });

  webhooks.on("release", async (event) => {
    await handleRelease(event, app);
  });
}
`

---

10. Example handler: src/webhooks/handlers/pull_request.ts

`ts
import type { WebhookEvent } from "@octokit/webhooks-types";
import type { App } from "@octokit/app";
import { ReleaseService } from "../../github/release-service";

export async function handlePullRequest(
  event: WebhookEvent<"pull_request.closed">,
  app: App
) {
  const installationId = event.payload.installation?.id;
  if (!installationId) return;

  const octokit = await app.getInstallationOctokit(installationId);
  const service = new ReleaseService(octokit);

  await service.handleMergedPullRequest(event);
}
`

---
