# zamp-ps1-keepwarm

Zamp PS-1 Azure keep-warm schedule retired. Manual checks only.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/zamp-ps1-keepwarm) · Operations · Implementation present · Static review · 2026-12-13

[main @ 32bdf35cd9](https://github.com/SriAswin2005/zamp-ps1-keepwarm/tree/32bdf35cd93e7784e5d88b23d8da649d37dcc847) · 3 commits · 2026-11-20 to 2026-12-13

Related records include [zamp-invoice-processor](../zamp-invoice-processor/README.md). See the [relationship assessment](../../PROJECT_RELATIONSHIPS.md).

The former ten-minute cron was removed on 2026-12-13. The remaining manual workflow uses curl with a timeout. The named service and /api/health route align with the invoice application. Check the target and Actions run history before relying on it. A manual request tests only the health route. It cannot establish that PDF extraction or storage works. No remote request was triggered.


## Source guide

- [.github/workflows/keepwarm.yml](https://github.com/SriAswin2005/zamp-ps1-keepwarm/blob/32bdf35cd93e7784e5d88b23d8da649d37dcc847/.github/workflows/keepwarm.yml)
- [README.md](https://github.com/SriAswin2005/zamp-ps1-keepwarm/blob/32bdf35cd93e7784e5d88b23d8da649d37dcc847/README.md)

2 of 2 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
