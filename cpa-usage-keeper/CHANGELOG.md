# Changelog

## 0.2.16

- Let admins schedule a one-time Codex quota reset time by starting the shortest quota window with a warm-up request. Automatic warm-ups resume after the scheduled attempt or a missed target.
- Move warm-up and auto-reset settings into compact credential footer icons with status tooltips.

## 0.2.15

- Add optional quota warm-up per Codex credential. Keeper sends a short request when the shortest reported quota window is idle and tracks the next check across restarts. Requires CLIProxyAPI add-on 0.1.35 or later.
- Let admins release each routing minimum a configurable number of minutes before its window resets.

## 0.2.14

- Move Auto-reset once to the left side of each Codex credential card’s bottom bar.

## 0.2.13

- Arm a single automatic reset per Codex account in Credentials when its weekly quota reaches 0%. The activation switches off after the attempt or when no reset is available.

## 0.2.12

- Give Ultrafast requested its own series in Response speed, including retained request history.
- Select any combination of Normal, Fast requested, Ultrafast requested and Mode not captured in the checkbox picker. Workload matching uses the selected modes.

## 0.2.11

- Update to Keeper 2.1.0 with the upstream Argon Ultra Lite quota and live-event capacity fixes.
- Retain native Models/pricing navigation and live Request Events alongside existing reporting roles, history, time ranges and analytics.
- Verify and mask email identities before each live-event frame; close streams when privacy policy cannot be verified. Keep live events and model administration outside the public viewer gateway.

## 0.2.10

- Add Weeks (1–52) and Months (1–12) to the shared time-range slider and retain the saved Overview/Analysis selection across reloads.
- Use seven-day weeks and thirty-day months including today, backed by daily summaries. Keep Request Events within its 90-day window (up to 12 weeks or 3 months).

## 0.2.9

- Preserve the browser's reset request ID through the API handler so Codex and Claude quota resets reach the shared CPA reset service.
- Show app, CPA, upstream-provider or unconfirmed error sources for account actions, quota refreshes and reset lookups, with safe explanations and HTTP status.
- Treat refused and uncertain Codex reset results as warnings; refresh only after confirmed success and retain safe same-attempt retries.

## 0.2.8

- Make Active traffic span the full Live routing page, move Age beside Session/client, and give Activity more room for multiline prompt text.
- Expand a traffic row to inspect prompt previews, observed activity, current work and routing candidates below all columns, with responsive details and accessible controls.

## 0.2.7

- Show observed request activity and first/current user prompt previews in the admin Live routing inspector.
- Add lazy expandable, full-width prompt details to admin Request Events. Enforce admin access on the server and exclude previews from all shared reports and exports.
- Limit previews to 240 characters each and discard them when events leave hot storage.

## 0.2.6

- Remove the always-visible quota refresh icon and age. Show the last update in seconds only in a tooltip on the remaining percentage, with keyboard and touch access.

## 0.2.5

- Enforce CPAMC email privacy on all Keeper data APIs, live routing, history, details and CSV exports. Display the first six characters followed by **@provider; preserve private filename actions without exposing original names. Block raw request logs while an email is hidden, retain historical protection across deletion/restarts, and fail closed when policy verification is unavailable.

## 0.2.4

- Add an administrator Live routing dashboard combining active traffic, account distribution, routing reasons, candidate eligibility and rebalance progress.
- Inspect individual connections, queued/generating requests and pending tool outputs, with pool/state/search filters and pause/resume controls.
- Distinguish cached affinity from active sessions; retain the latest snapshot on errors and support narrow layouts and light/dark themes.

## 0.2.3

- Add separate **Save priority** and **Save & rebalance sessions** actions with explicit existing-session behavior.
- Add compact independent affinity/reconnect controls; keep WebSocket reconnection opt-in for quota policies and priority saves.
- Remove explanatory paragraphs from quota and priority editors, and show live pool progress for saves, exclusions and eligibility recovery.
- Keep rebalance failures distinct from successful priority persistence and retain administrator-only access.

## 0.2.2

- Add administrator quota minimum editors to account cards and details, with independent optional windows and clear exclusion reasons.
- Synchronize policy state through existing SSE and protect drafts and concurrent edits.
- Use CPA policy persistence and admission checks; no new provider probes or viewer permissions.

## 0.2.1

- Use browser locale, hour cycle and time zone for date/time displays across Keeper, including reset expiry, history, charts, events, pricing and provider statistics.
- Route reset options and redemption through CLIProxyAPI shared reset endpoints; preserve request IDs and selected grants on ambiguous retries.

- Add Provider stats in the Credentials toolbar: combined all-account request totals, success/cache rates, tokens, stored API-equivalent value, daily activity and pooled response-speed distributions with workload filters. Include retained history and show missing prices explicitly.

- Replace credential health dots with taller stacked request-volume graphs, green successes and red failures, exact bucket counts and smooth height transitions.

- Add authenticated SSE updates across overview, realtime, analysis, request events, credentials and account details. Preserve chart state with animated in-place updates; cache-only quota/reset-credit and request/failure stats follow backend changes.

## 0.2.0

- Integrate upstream Keeper v2.0.3 and main through `7b2b670`, including staged startup, persisted request costs, pricing branches, OIDC, execution traces and plugin identities.
- Preserve the restricted viewer, persistent read-only sessions, shared key names, local ranking, captured outgoing tiers, weekly value, remaining history and matched response performance.
- Carry image-generation pricing and unknown-price diagnostics into the v2 pricing model.
- Back up the legacy database before v2 migration, backfill stored costs and rebuild aggregates. Rollback requires restoring the pre-upgrade database; an older Keeper must not open the migrated database.
- Preserve outgoing-tier price rules during hot/archive migration and verify aggregates by tier. Keep the restricted viewer usable during staged startup through its read-only status route.


## 0.1.36

- Add weekly remaining-quota history below Recent health in account Overview, with 1/7/30-day periods and seven days selected by default. Plot actual detected changes and interval API value on separate axes.
- Allow API value to be hidden from the legend while keeping both values in tooltips, including reset intervals and incomplete-price indicators.

## 0.1.35

- Compact weekly cycle values into one column: API value per 1%, total delivered value and last observed window usage. Show observed percentage, intervals and requests together; move explanations into coverage.
- Format weekly report dates, chart labels and detailed observation times using browser locale preferences independently of the dashboard language.

## 0.1.34

- Recognize CPA's `POST /v1/images/generations` endpoint format when pricing text-to-image requests, including historical weekly values. Keep edits and unsupported methods unpriced.

## 0.1.33

- Add text-to-image generation pricing using text input and image output rates. Keep image edits, unknown endpoints and unsupported cache usage unpriced when modality details are missing.
- Preserve endpoint separation in reports and archived weekly values so unsupported image requests cannot be priced as text-only generations.

## 0.1.32

- Keep priced weekly API value and value per percentage point visible as explicit lower bounds when other usage lacks pricing, and identify affected models.
- Preserve missing-price diagnostics when unused reset updates are combined; keep entirely unpriced values unavailable and allowance estimates restricted to fully priced samples.

## 0.1.31

- Default Response speed and Subscription value charts to the two most-used models, with a Top 2 shortcut in the model picker. Other models remain selectable.

## 0.1.30

- Add a 14-day reporting period to Response speed, alongside 7, 30 and 90 days.

## 0.1.29

- Move response speed into its own tab before Weekly value, with total-time TPS, approximate streaming TPS, first-token time and completion time in one dropdown.
- Add model multi-select dropdowns, defaulting to the five most-used models in the selected reporting period. Recalculate workload matching for the selected models.
- Put charts before detailed tables, collapse methodology, and show remaining quota before cycle usage and value.

## 0.1.28

- Add Speed measurement immediately after Mode in weekly graphs: Total request time (default) or Streaming phase (approx.).
- Calculate phase TPS from stored streaming requests and recorded first-token timings, including archived history; preserve gaps for missing or insufficient samples.
- Keep value graphs and first-token measurements independent, and explain that phase TPS includes reasoning tokens and is not exact visible-text decode throughput.

## 0.1.27

- Update Keeper to 1.15.11, including streaming indicators, User-Agent copying and the compact usage distribution chart.
- Include upstream quota refresh recovery, Claude reset grants, international Kimi support and shared xAI weekly usage details.
- Preserve newly reported total-only Responses usage and execution/session metadata in hot and archived history; token totals are corrected for new requests only.
- Retain weekly value, reset history, workload-matched performance, outgoing Fast-mode pricing, saved sessions and read-only reporting isolation.
- Keep archived request retention unlimited by default.

## 0.1.26

- Add account Performance comparisons and daily trends for completion time, recorded first token, end-to-end TPS and approximate phase TPS.
- Compare median and slow-tail timings using both actual requests and a shared workload mix across models and outgoing modes.
- Match input/output size, cache share, reasoning effort, streaming and transport; expose coverage, missing samples and timing limitations.
- Include archived requests and preserve admin/read-only account isolation.

## 0.1.25

- Lead weekly cycles with API value per quota percentage point, observed consumption and a separate total API value column.
- Match the rate to costs from observed quota-drop intervals; preserve partial coverage, missing pricing and reset details.

## 0.1.24

- Add daily subscription API-value and response-speed graphs by model and outgoing Normal/Fast requested mode in account Weekly value.
- Track full-week allowance estimates using qualifying samples from the trailing seven UTC days; preserve gaps when data is insufficient.
- Compare output tokens per second and time to first token, including archived traffic and valid-sample counts.

## 0.1.23

- Combine consecutive reset-time updates at 100% quota into one weekly allowance row, preserving recorded costs and request counts.
- Show five recent weekly cycles with an option to expand older history.
- Show the actual window-change boundary for cycles that ended early.

## 0.1.22

- Add weekly account reset history and API-equivalent delivered value to admin and read-only account details.
- Compare value per quota percentage point by model and outgoing Normal/Fast requested mode, with sample eligibility and coverage.
- Include permanently archived requests in quota history and index archive lookups; preserve unknown modes, incomplete pricing and unconfirmed resets.
- Retain detailed weekly charts for administrators; shorter windows are outside the new report.

## 0.1.21

- Count quota observation ages up every second on Auth Files using one shared local clock, preserving captured timestamps and API polling frequency.

## 0.1.20

- Show Fast requested from the captured outgoing tier, preserve raw response metadata in tooltips, and support outgoing-tier pricing across events, exports, archives, caches and overview totals. Historical rows remain uncaptured.

## 0.1.19

- Show a visible sparkline marker when a range contains only one observed bucket, including isolated known cache-rate points.
- Preserve actual samples and missing values without inventing historical chart data.

## 0.1.18

- Give Total Requests and Usage Limits equal widths, preventing the quota table from expanding its card.
- Preserve 234px top cards, compact quota rows, expanded sparkline and narrow-screen stacking across all reporting roles.

## 0.1.17

- Give each account's quota refresh button a translated, account-specific accessible label in all supported languages.

## 0.1.16

- Include the approved compact Overview layout and visible-tab automatic usage refresh control.
- Place a small refresh icon and age after remaining quota; retain keyboard-accessible provenance without a separate badge.
- Keep traffic quota polling alive after startup and cancel it cleanly on shutdown.
- Preserve API-provider cache reporting with account/type revalidation and separate OAuth history handling.
- Harden read-only session migration, report sanitization and CSV exports while preserving existing report filters and historical-key access.


## 0.1.15

- Align each quota window, remaining bar, percentage and info icon on one compact line, with a labeled Window header and a separate reset countdown.
- Include minutes in multi-day resets; show browser-local reset dates and live minutes/seconds since each window was last observed in its tooltip.

## 0.1.14

- Put Total Requests and a compact, scrollable Usage Limits table in the top row; show average RPM beside the request count and enlarge its graph.
- Show individual provider accounts, reported remaining quotas, reset countdowns and per-window freshness tooltips; omit reserve quota from Overview.
- Remove Daily Average and the separate RPM card; order the lower cards as TPM, Total Tokens, Cache Rate and Total Cost.
- Move Recent Activity below Usage Distribution in admin, individual-key and read-only overviews.

## 0.1.13

- Keep viewer assets rooted at the configured gateway prefix so reloading nested read-only pages loads the dashboard correctly.

## 0.1.12

- Add a Stay signed in checkbox to browser login forms: seven-day persistent cookies when checked, browser-session cookies otherwise.
- Keep reloads, multiple tabs and hidden tabs signed in without inactivity timers, heartbeat requests or tab coordination.

## 0.1.11

- Preserve read-only logins across restarts and updates until their original seven-day expiry.
- Revoke read-only sessions when the dashboard password changes or the role is disabled; retain logout and individual admin revocation.

## 0.1.10

- Synchronize client-key names from CPA across dashboards, sessions, exports and read-only reports.
- Retain revoked-key names and existing aliases when no shared name exists; archive conflicting aliases.
- Send administrative name edits from Keeper and Local Ranking to CPA; keep viewer access read-only.

## 0.1.9

- Automatically ingest account/window observations from CPA every five seconds, reusing the usage-header cache path.
- Poll cached quota every ten seconds in admin, individual-key and all-key read-only dashboards; pause hidden tabs and prevent overlap.
- Show capture source, timestamp, age and account label on hover/tap, with visible stale status.
- Preserve manual/scheduled fallback queries, independent window timestamps, read-only permissions and the API key selector.

## 0.1.8

- Add Request Events, Auth Files, AI Provider details and Local Ranking to the read-only dashboard.
- Reuse the existing request table and account drill-downs with credential edits, raw logs and administrative actions removed.
- Export sanitized request reporting as CSV or JSON with the selected time, key, model, account and result filters.
- Include historical and revoked keys in reporting filters without restoring authentication access.

## 0.1.6

- Add an API key dropdown to read-only Overview, Realtime and Analysis, defaulting to All API Keys.
- Apply the selected key to all usage reports while retaining shared provider quota and restricted access.

## 0.1.5

- Use the existing key dashboard layout for all-key read-only access: Overview, Realtime, Analysis and Provider quota.
- Include usage comparisons and analysis across client keys, OAuth accounts and API provider accounts, with generic labels.
- Retain server-enforced admin/write denial and individual key-viewer scope.

## 0.1.4

- Clarify that overview login requires the separate read-only password.

## 0.1.3

- Add an optional separate read-only password for usage across all client keys and shared provider quota.
- Show aggregate totals, per-key usage, a timeline and 24-hour/seven-day/30-day reporting periods, without exposing keys or credential identities.
- Enforce a separate server role and restricted gateway routes; block admin APIs and writes even on the LAN.
- Revoke read-only sessions on restart and permit LAN administrators to revoke individual sessions.
- Keep overview access disabled until a distinct read-only password is configured.

## 0.1.2

- Add `viewer_base_path` for a custom public viewer URL prefix, retaining `/keeper` as the default.
- Apply the selected prefix to pages, assets, allowed APIs and session cookies; other prefixes remain closed.
- Reject invalid prefixes and the reserved `/v1` API path.

## 0.1.1

- Add an optional read-only provider quota tab to existing client-token sessions.
- Show separate account/window observations with remaining quota, reset and update times, and explicit stale/unavailable states.
- Add a disabled-by-default viewer-only `/keeper/` gateway on port 8082, with admin login and APIs blocked.
- Optionally forward `/v1/` on that gateway for tunnels with hostname-only routing, retaining WebSockets and SSE.
- Build pinned Keeper 1.15.9 source with a local patch; preserve the existing database and LAN dashboard.

## 0.1.0

- Package CPA Usage Keeper 1.15.9 for aarch64 and amd64.
- Configure authenticated access, persistent SQLite storage, and cold HA backups.
