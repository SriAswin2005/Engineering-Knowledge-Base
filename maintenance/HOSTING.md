# Hosting and scheduled jobs · 2026-12-13

Source evidence identifies candidates. Only an account dashboard can confirm current deployment and usage.

| Project | Evidence | Operational status |
| --- | --- | --- |
| Zamp PS-1 | Azure App Service and a Static Web App per deployment notes | GitHub cron removed and verified. Check hosted service separately. |
| FINN | Vercel, Cloudflare finn-push-dispatcher with a 15-minute cron, finn-durable-storage and historic Neon usage | Check scheduler first. Preserve Durable Object records and any database backups. |
| CampusFest | Cloudflare Worker and Durable Object | Verify requests and storage separately. |
| Haq | Azure Container Apps instructions and alternative Render configuration | Confirm which deployment actually exists. |
| Finternship | Render API in frontend config and alternative Railway configuration | Collaborative fork. Establish service ownership before changes. |
| Ledger | Supabase placeholders in update-checker | No live resource established. |
| Shorts triage | GitHub Actions scheduled capture every twelve hours | Personal automation left intact. |

Pause compute only where the provider offers a reversible control. Preserve project data, databases, domain mappings and shared resources. Record restoration steps for every change.
