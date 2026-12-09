# GitHub App integrations cannot create repositories or write workflow files

Topic: GitHub (work via a GitHub App integration, e.g. an AI platform's GitHub connector)
Verified on 2026-11-21 by direct experiment.

## Situation

Setting up a brand-new repository and later adding a GitHub Actions workflow, entirely through a GitHub App integration instead of the web UI.

## What was tried

1. Creating a repository through the integration's create-repository call.
2. Pushing a batch of files that included `.github/workflows/auto-merge-community.yml` through the integration's file-push call.

## What happened (the wall)

1. Repository creation failed: `403 Resource not accessible by integration`.
2. The push failed at tree creation with the same `403 Resource not accessible by integration` — only when the batch contained a file under `.github/workflows/`. The same files without the workflow pushed fine.

## Workaround

Do those two steps as the user in the signed-in web UI (a human, or the agent's browser session): create the repository there, and add workflow files there. Everything else — pushing and deleting ordinary content files — works through the integration.

## Notes

- This is an installation-permission boundary, not a bug: app installations are typically not granted repository creation, and writing workflow files requires the "Workflows" permission.
- Expect the same shape of wall on other platforms: an integration's permission set is narrower than the user's own account, and the missing pieces are usually creation and automation-definition operations.

<details data-fold-guide="1" style="margin:1.5rem auto;max-width:960px;padding:0 1rem;line-height:1.8;"><summary style="cursor:pointer;font-weight:bold;">How to use this note, its basis, and caveats</summary><div style="border:1px solid rgba(128,128,128,.45);border-radius:12px;padding:1rem 1.2rem;background:rgba(128,128,128,.08);">
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">How to use</h3><p style="margin:.3rem 0;">When a GitHub App integration is your only route in, plan around two walls: it cannot create repositories, and it cannot write workflow files. Create the repository and any Actions workflows through the web UI or another credential, then let the integration handle ordinary file work.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Basis</h3><p style="margin:.3rem 0;">Verified on 2026-11-21 by direct experiment while setting up a new repository entirely through an integration.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Caveats</h3><p style="margin:.3rem 0;">These are integration-permission limits, not repository settings; no repo-side toggle removes them. A personal token route behaves differently, as the companion field note records.</p>
</div></details>
