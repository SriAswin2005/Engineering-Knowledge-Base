# Hosting inventory · 2026-12-13

The owner selected Zamp, FINN, CampusFest, YMS and Outcome Extractor for reversible hosting cleanup. No application repositories, Workers, databases, stored objects or hosting projects were deleted. Service availability and storage allocation are separate.

| Project | Observed result | Restore or verify |
| --- | --- | --- |
| [Zamp PS-1](../projects/zamp-invoice-processor/README.md) | Azure App Service zamp-invoice-ps1 reported Running before Stop and Stopped afterward. Its Free F1 plan remains. The separate free zamp-invoice-link Static Web App offered no Stop command and remains in place. | Use Start in the web app overview. Check the landing page after the backend is ready. |
| [Zamp helper](../projects/zamp-ps1-keepwarm/README.md) | The public helper previously ran every ten minutes. Its automatic schedule was removed before the hosting-only clarification. Manual dispatch remains. | Starting Azure does not reinstate the schedule. |
| [FINN](../projects/finn/README.md) | Vercel already displayed Deployments Paused. Removed the Cloudflare finn-push-dispatcher cron. No cron, public URL, preview URL or custom routes remained on the dispatcher. Disabled the production URL on finn-durable-storage. Preview was off and no custom routes were present. | Restore the storage Worker URL first, then Vercel if needed. Restore the dispatcher trigger only when ready for background work. Previous expression was `*/15 * * * *`. |
| [CampusFest](../projects/campusfest-growth-center/README.md) | Disabled the production URL for campusfest-growth-center. Preview was off. No custom routes or cron were present. Durable Object storage was preserved. | Enable the production Worker URL in Domains. |
| [YMS](../projects/yms-financial-assignment/README.md) and [Outcome Extractor](../projects/outcome-extractor/README.md) | No matching deployment identified in the checked dashboards. YMS has a local grader. Outcome Extractor documents local Compose. | Confirm account and project alias before acting on any future match. |

## Boundaries

The checked Neon workspace displayed no projects. The inspected Render project contained Finternship, outside scope. The Azure resource listing, Vercel project view and Cloudflare account were checked for matching names. Other accounts or aliases may exist. No measured quota savings are claimed. Cloudflare deployment configuration still declares routes or cron settings, so recheck after a future deployment. The owner requested no further project edits.
