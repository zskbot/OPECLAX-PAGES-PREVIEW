# OPECLAX × OKK — Ecosystem Rules

> Canonical rule: OPECLAX and OKK are parts of one connected developer ecosystem. They are not competing products or unrelated project silos.

Read this file before changing architecture, product naming, repository boundaries, documentation, deployment, or integrations. If a task conflicts with these rules, stop and reconcile the conflict before implementing.

## 1. Ecosystem identity

- **OPECLAX** is the shared ecosystem and central Control Plane. It coordinates projects, repositories, integrations, policy, deployment workflows, and verification evidence.
- **OKK** is the developer platform/product within that ecosystem. It provides the developer-facing portal, API documentation, identity/API-key workflows, usage surfaces, and related platform capabilities.
- **OPECLAX-PAGES-PREVIEW** is a static GitHub Pages review surface, not a second control plane or a replacement for the OPECLAX application runtime.
- **docs-developer-toôls** is a supporting documentation and developer-tools repository. Its content must align with the same ecosystem vocabulary, architecture, and release policy.

Use names consistently:
- Ecosystem / Control Plane: **OPECLAX**
- Managed developer platform: **OKK**
- Static review site: **OPECLAX Pages Preview**

Do not rename OKK into OPECLAX, describe them as unrelated platforms, or invent a different parent/child relationship without an explicit architecture decision.

## 2. Repository responsibilities

| Repository | Responsibility | Must not become |
| --- | --- | --- |
| [zskbot/OPECLAX](https://github.com/zskbot/OPECLAX) | Main Control Plane source, orchestration, managed-project registry, integration governance, operational evidence | A copy of the static Pages site |
| [zskbot/okk.ai](https://github.com/zskbot/okk.ai) | OKK developer platform source, API/docs/product capabilities and its runtime contracts | A competing ecosystem or unrelated OPECLAX control plane |
| [zskbot/OPECLAX-PAGES-PREVIEW](https://github.com/zskbot/OPECLAX-PAGES-PREVIEW) | Static, safe-to-publish preview of ecosystem information and UI concepts | A backend, secret store, auth server, or source of product logic |
| [zskbot/docs-developer-toôls](https://github.com/zskbot/docs-developer-to%C3%B4ls) | Shared/supporting developer documentation and tools | A divergent copy with conflicting names or architecture |

Repository boundaries are implementation boundaries, not product silos. Cross-repository changes must preserve the shared ecosystem model and link to the owning repository for canonical implementation.

## 3. Source-of-truth rules

1. Product/runtime implementation belongs in its owning repository.
2. OPECLAX owns ecosystem-level orchestration and managed-project governance.
3. OKK owns its developer-platform implementation and API contracts.
4. The Pages Preview repo may contain static HTML, CSS, JavaScript, diagrams, and sanitized public information only.
5. Documentation may explain an implementation, but must not claim a feature is live merely because a source file or configuration exists.
6. When a fact is unknown, label it **Pending verification**. Never manufacture deployment, CI, security, integration, or health status.
7. Keep links to canonical repositories, branches, documentation, and API contracts wherever practical.

## 4. Architecture and naming guardrails

- Treat the four repositories as one connected ecosystem with explicit ownership boundaries.
- OPECLAX coordinates; OKK delivers the developer-facing platform; Pages presents a static review surface; the docs/tools repo supports developers.
- Keep integration adapters and credentials isolated behind the owning runtime. Do not copy credentials or privileged server code into Pages.
- Do not duplicate business logic in the static preview. Link to the source implementation instead.
- Do not introduce a second login/identity system or a new auth domain without an explicit architecture decision.
- Use consistent terms for Preview, staging, Production, managed project, integration, adapter, provider, and verification evidence.
- Preserve existing public API contracts unless a versioned change is deliberately reviewed.

## 5. Deployment and change-control policy

- **Preview/staging first.** No Production deployment as part of routine implementation.
- No Production deploy, release promotion, or production credential use without explicit approval for that exact action.
- No DNS, nameserver, custom-domain, or routing changes without explicit approval.
- No database migration, schema change, destructive data operation, or secret rotation outside the specifically approved scope.
- No merge to main or closing/merging a pull request without explicit approval.
- Prefer isolated feature branches and small, reviewable commits.
- Keep auto-deploy disabled unless explicitly requested.
- A successful source build is not a deployment. A registered Preview URL is not proof that a bundle was deployed.
- A deployment is verified only after checking the provider's deployment/build result and making a real HTTP request to the expected URL and route.
- If a provider quota, permission, billing, or runner failure blocks work, report the exact blocker and use an approved alternative. Do not create repeated failing pipelines.

## 6. GitHub Pages rules

- Publish only static, browser-safe files from this repository.
- Use the isolated preview/pages-foundation branch as the initial Pages source candidate; do not use the OPECLAX application production branch.
- Pages must not require a server runtime, Next.js server routes, API routes, database access, or secrets.
- Use repository-base-aware relative paths so the site works under the repository path.
- Never place API tokens, OAuth secrets, session cookies, private keys, database credentials, or personal data in HTML, JavaScript, build output, or Git history.
- The static site must clearly state that it is a review surface and backend capabilities are not implemented there.
- Do not change repository visibility or plan/billing settings to enable Pages without explicit approval.
- Do not claim the site is live until GitHub Pages reports a successful deployment and the public URL returns the expected content.

## 7. Security and privacy

- Apply least privilege and deny-by-default for privileged operations.
- Keep secrets in the owning platform's encrypted secret store; never expose them to client-side code.
- Do not copy production credentials into Preview.
- Redact tokens, cookies, personal data, and sensitive identifiers from logs, screenshots, issues, and documentation.
- Do not weaken Cloudflare Access or make protected services public to work around a Preview issue.
- Static Pages must contain no privileged actions and no sensitive runtime configuration.

## 8. Documentation quality

Distinguish these states:
- **Implemented** — code exists in the owning branch.
- **Build verified** — required checks completed successfully.
- **Preview deployed** — the provider confirms deployment of the intended artifact.
- **Runtime verified** — HTTP/smoke tests confirm intended routes and behavior.
- **Production** — only when separately approved and independently verified.

Use explicit status labels and dates when relevant. Avoid words such as “done”, “connected”, “online”, or “deployed” without evidence.

When changing architecture, update the owning repository first, then align cross-repository documentation and links. Do not silently fork architecture across READMEs.

## 9. Required pre-change checklist

- [ ] Identify which repository owns the code or contract being changed.
- [ ] Read this file and the target repository's current README/docs.
- [ ] Confirm target branch and working tree; avoid unrelated changes.
- [ ] Preserve the OPECLAX + OKK single-ecosystem model.
- [ ] Check whether the change affects API contracts, auth, data, secrets, DNS, Access, or Production.
- [ ] Keep work in Preview/staging and obtain approval for restricted actions.
- [ ] Run available checks and record actual outcomes.
- [ ] Verify a real Preview URL/HTTP response before reporting deployment success.
- [ ] Update documentation in the owning repository and keep cross-repo links consistent.

## 10. Conflict resolution

If repositories contain conflicting names, architecture, status, or instructions:
1. Do not guess or silently overwrite.
2. Identify the owning repository and the most recent verified implementation.
3. Preserve security and deployment guardrails above convenience.
4. Record the discrepancy and propose a minimal reconciliation.
5. Make the change only in the appropriate branch/repository.

---

**This file is a persistent project guardrail, not a deployment credential or authorization.** It does not grant permission to deploy Production, change DNS, expose protected services, migrate data, or merge branches.
