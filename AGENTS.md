# AGENTS

Guide on how lists are made and how automated PR review works.

## Automated CI Pre-Flight & Audit Checklist (MUST PASS)

Every external PR is audited automatically by `dalisoft/awesome-ci-action`. Verify **all** items below before opening or updating a PR so CI passes on the first try:

1. **Allowed files:** Edit only `README.md` (1 entry per PR for fast review).
2. **Markdown formatting (`rumdl`):** Run `rumdl fmt --config .rumdl.toml README.md` and verify `rumdl check --config .rumdl.toml README.md` exits 0.
3. **Signed commits:** Every commit MUST be GPG/SSH-signed (`git commit -S`).
4. **PR title:** Use Conventional Commits format, e.g. `docs(vps): add ExampleHost`.
5. **Branch freshness (preferred):** Keep your branch up to date with `master`.
6. **Author eligibility:** GitHub account must be ≥ 60 days old and must have starred `dalisoft/awesome-hosting`.
7. **Project / domain age (STRICT):** Domain (RDAP) or GitHub repo must be **≥ 45 days old**. Projects **≤ 15 days old** are strictly rejected and auto-closed.
8. **URL hygiene:** Direct canonical HTTPS URL only — no redirects, no UTM/ref/affiliate params, no URL shorteners, no trailing `/`, and pricing links must point to a human-readable web page (never `/api/` or `.json`).
9. **No duplicates:** Case-insensitive `grep` against `README.md` (including redirected canonical domains).
10. **Live site & pricing check:** Site must be live, have an English version, self-serve signup, and a public pricing page whose flat monthly price (`$/m` or `€/m`) matches the table cell. (Aggregators, Resources, GPU Cloud hourly, and Tokens per-1M-token rows follow their section rules below.)

## Refs

REF1: [README](./README.md)

## Rules

- Always read latest :REF1 before any action
- Always run `rumdl fmt --config .rumdl.toml README.md` after any modification on :REF1
- Always fetch actual name, URL, pricing and other fields value of entry before adding, updating or modifying :REF1
- Always use **monthly** plan pricing as reference, never use temporarily discounts, yearly discounts as permanent pricing
- URL last uneless `/` should be striped. No unnecessary `/` on end
- Never assume, always prefer to fetch fresh metadata and check. Always verify before finalize

## Columns

- Name: Provider name with URL provided
  - Do a small typo fixes, if necessary. Example: `[qodi](https://qoddi.com)` -> `[Qoddi](https://qoddi.com)`
- Minimal plan: minimum paid plan name with pricing
- Trial: is provider gives free trial
  - Like how DigitalOcean gives 60-day trial or 14-day trials for other providers
  - Example values: `1-Month` if 1-month free, `$50` credit if provider gives credit on sign-up
  - Do not include `free`, `trial` suffixes to help compact table
  - Only include consumer/self-serve sign-up credits. Do not include enterprise, startup, application-only, sales-assisted, or high-value non-consumer credits
- Free: Free plan name (if exists)
- Open Source: Is provider gives discount or free plan to OSS/FOSS projects

## Entries

- Provider must be checked with `grep` and case-insensitive
- New entry must not exist in :REF1
- All list entries separated by categories (aka topics), see list of [categories](./README.md#contents)
- Some of list entries should contain **status** to mark project as one of [status](./README.md#status)
- If entry **Free plan** exists, the **Minimum plan** should not show $0 or any zero value
- As **Minimum plan** should be shown one step higher than **Free plan** price (if free plan exists) or **Lowest paid plan**
- Allowed currencies are: USD ($) and EUR (€) with their corresponding sign.
  - Any other values should be converted to USD ($) at value of published date.
  - For sorting, compare prices by normalized USD value, not by the printed number.
  - When a row uses EUR (€), fetch the current EUR-to-USD exchange rate and use the converted USD value only for ordering.
  - If two rows show the same numeric price but different currencies, do not treat them as equal; for example, `5 \$/m` sorts before `€ 5/m` when EUR is worth more than USD.
  - Example with USD: (5 \$/m)
  - Example with EUR: (€ 5/m)
- Entries are sorted by normalized **Price** then by **Name**
- Before finalizing an entry change, check adjacent rows in the affected category for currency-conversion ordering errors.

## Per-section providers

### LLM/Inference API

- Tokens includes APIs offering multiple open-weight model families with per-token pricing. Exclude providers offering only their own model family, subscription-only access, or GPU compute without a multi-model token-priced API.
- Model price is for `gpt-oss-120b` where available, including provider variants such as `gpt-oss-120b-fast`
- Token pricing reference models should be released after 01 August 2025
- If `gpt-oss-120b` or its provider variants are unavailable, use verified `GLM-5.3-Flash` pricing as the alternative. If neither model can be verified, leave a pricing link without a forced model price.
- Keep the Tokens description unchanged. Never append model names or `for <model>` suffixes to README pricing cells, including `for gpt-oss-120b-fast`, `for GLM-5.3-Flash`, or `for GLM-5.3-Fast`. Record the reference model and pricing source in the provider's commit body instead.
- Before changing the token reference model or calling a model universal, extract every provider from `README.md` `LLM/Inference API` -> `Tokens` and verify the model provider-by-provider.
- Universal model verification must include all current Tokens providers by name, with evidence/status for each provider; do not skip entries such as `together.ai`, providers with reference-style links, or rows without explicit pricing.
- If any Tokens provider cannot be verified for the exact model, do not call the model universal; document the missing provider(s) and keep the fallback rule.
- Model price schema: `[Pricing](https://groq.com/pricing) (INPUT/OUTPUT \$/1M token)`
- Model price example: `[Pricing](https://groq.com/pricing) (0.15/0.60 \$/1M token)`
- Sort Tokens by input price, then output price, then provider name (case-insensitive). Keep pricing-link-only rows after priced rows, sorted by name.

## Examples

### Adding new VPS provider

Name: Megahost
URL: <https://megahost.kz/vps>
Minimum plan: SSD-mini (3000 ₸ converted into USD; 6.5 \$/m)
Trial: not exists
Free plan: not exists
Open Source: - (empty)

### Default example

```diff
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
+| [Megahost](https://megahost.kz/vps)           | SSD-mini (6.5 \$/m)                                                         | No                 | No                    |                  |
 | [Adaptable](https://adaptable.io)             | Hobby (7 \$/m)                                                              | No                 | Public-repos only     |                  |
 | [rdp.monster][rdp-monster-ref]                | [Basic](https://rdp.monster) (9 €/m)                                        | No                 | No                    |                  |
```

### Lower pricing new VPS provider

```diff
+| [000anon](https://000anon.io)                 | [Pricing](https://000anon.io/?tab=vps) (5 \$/m)                             | No                 | No                    |                  |
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
```

### Higher pricing new VPS provider

```diff
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
+| [BetaHost](https://betahost.io)               | [Pricing](https://betahost.io/?tab=vps) (7 \$/m)                            | No                 | No                    |                  |
```

### Same-pricing new VPS provider

When new entry alphabetically ordered as pricing is same.

#### Sub-example 1

```diff
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
```

#### Sub-example 2

```diff
+| [000anon](https://000anon.io)                 | [Pricing](https://000anon.io/?tab=vps) (6 \$/m)                             | No                 | No                    |                  |
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
```

#### Sub-example 3

```diff
 | [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
+| [BetaHost](https://betahost.io)               | [Pricing](https://betahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
```

#### Sub-example 4

```diff
 | [000anon](https://000anon.io)                 | [Pricing](https://000anon.io/?tab=vps) (6 \$/m)                             | No                 | No                    |                  |
+| [AlfaHost](https://alfahost.io)               | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
 | [BetaHost](https://betahost.io)               | [Pricing](https://betahost.io/?tab=vps) (6 \$/m)                            | No                 | No                    |                  |
```

## Git

### Commits

- Each entry update is one commit. Never mix two or more updates in single commit

## PR

Create a branch then push to remote is mandatory. Create PR with following guidelines, if possible.
Always ask user with tool (Codex: `request_user_input` or similar tool; Claude: `AskUserQuestion`; others use similar tool), with `YES` and `NO` options to push to remote after finalizing the changes and verified.

- When updating a branch that already has an active, unmerged PR, update the PR title/body to include the latest branch changes before finalizing.
- Do not stop after editing and verifying `README.md`. Before final response, commit the finalized changes, push the branch or verify it is already even with remote, update the active PR title/body with the exact latest changed entries, and verify the PR after editing it.
- If no new commit or push is needed because the branch is already clean/even with remote, explicitly verify that state with git commands before finalizing.
- PR body must not contain stale provider data. When entries are added, removed, repriced, relinked, reordered, or moved between priced and pricing-link-only groups, update the PR body tables and validation notes in the same turn.
- After `gh pr edit`, run `gh pr view` and check that the returned title/body include the latest branch changes. Treat a stale PR body as unfinished work.

### PR Branch

Always use `[type]-[category]/[name]` for branch.

For example:

- `add-vps/megahost-kz`
- `remove-gpu/someprovider-xyz`
- `update-vps/vdsina-com`

### PR title / commits

Use semantic versioning like titles.
For example:

Add, remove or modify existing entry:

- docs(vps): add `megahost.kz`
- docs(vps): update `megahost.kz` pricing
- docs(gpu): remove `someprovider.xyz`

Bulk updates (only for PR title):

- docs: **weekly** entries update, 26 April 2026

And commits keep per-entry for PR for easier track, debug, fix and diff.

### PR content

Detailed information with metadata, for example

| Name                                | Minimal plan        | Trial | Free | Open Source |
|-------------------------------------|---------------------|-------|------|-------------|
| [Megahost](https://megahost.kz/vps) | SSD-mini (6.5 \$/m) | No    | No   |             |

### PR commits

Always should be fresh and rebased from `master` branch

- **Status badges:** If an entry has a broken link, is in beta/unmaintained/deprecated/EOL, or commercial (matching the `## Status` legend in `README.md`), append the appropriate status badge right after `[Name](url)` (e.g. `⚠️`, `⛔️`, `❌`, `🛑`, `💲`). Never add `✅` (maintainer-only).
