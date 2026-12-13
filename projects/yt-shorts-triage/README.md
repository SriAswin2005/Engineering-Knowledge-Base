# yt-shorts-triage

Capture short-video links, stage analyses and deliver a digest.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Private repository](https://github.com/SriAswin2005/yt-shorts-triage) · Automation · Implementation present · Static review · 2026-12-13

[main @ e823d80d7f](https://github.com/SriAswin2005/yt-shorts-triage/tree/e823d80d7fdb44468bd69800a746f862b507f4c2) · 12 commits · 2026-12-11 to 2026-12-13

src/run_now.py connects capture, analysis and digest. capture.py extracts links and enqueues messages. extractor.py supplies video evidence. analyzer.py builds discovery and analysis prompts, formats staged content and can ask for clarification. digest.py sends summarized results. Separate Actions workflows support scheduled and on-demand paths.

The interactive bot also has build, fix and execution paths. builder.py can apply workspace edits and runner.py manages processes. Treat transcripts and generated plans as untrusted data. Keep execution isolated from credentials and personal workspaces. A staged summary does not establish that a build ran successfully.

With dependencies installed use `python -m unittest discover -s tests -v` in an isolated copy with mocked services. Inspect configuration and bot permissions before enabling live capture. No Telegram message was sent or workflow triggered.


## Source guide

- [.agent/skills/yt-triage/SKILL.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/.agent/skills/yt-triage/SKILL.md)
- [.github/workflows/capture.yml](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/.github/workflows/capture.yml)
- [.github/workflows/digest.yml](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/.github/workflows/digest.yml)
- [.github/workflows/process.yml](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/.github/workflows/process.yml)
- [.github/workflows/triage_now.yml](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/.github/workflows/triage_now.yml)
- [PROJECT_SUMMARY.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/PROJECT_SUMMARY.md)
- [README.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/README.md)
- [antigravity_build_spec_bot_enhancements.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/antigravity_build_spec_bot_enhancements.md)
- [requirements.txt](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/requirements.txt)
- [src/__init__.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/__init__.py)
- [src/analyzer.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/analyzer.py)
- [src/auditor.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/auditor.py)
- [src/bot.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/bot.py)
- [src/builder.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/builder.py)
- [src/capture.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/capture.py)
- [src/config.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/config.py)
- [src/digest.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/digest.py)
- [src/extractor.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/extractor.py)
- [src/intent.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/intent.py)
- [src/llm.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/llm.py)
- [src/memory.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/memory.py)
- [src/run_now.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/run_now.py)
- [src/runner.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/runner.py)
- [src/skill_cli.py](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/src/skill_cli.py)
- [staged/skills/unslop-ui-skill.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/staged/skills/unslop-ui-skill.md)
- [staged/tools/magnitude.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/staged/tools/magnitude.md)
- [staged/tools/minimind.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/staged/tools/minimind.md)
- [youtube_shorts_ai_triage_pipeline_blueprint.md](https://github.com/SriAswin2005/yt-shorts-triage/blob/e823d80d7fdb44468bd69800a746f862b507f4c2/youtube_shorts_ai_triage_pipeline_blueprint.md)

37 of 47 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
