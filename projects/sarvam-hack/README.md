# sarvam-hack

Saha combines Telugu and English speech with task, note and mail workflows.

**A · Little or no familiarity** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/sarvam-hack) · Assistant prototype · Implementation present · Static review · 2026-12-13

[main @ 2975682ec6](https://github.com/SriAswin2005/sarvam-hack/tree/2975682ec622842eb8a78e185e6c7fa87f7a0aad) · 6 commits · 2026-10-26 to 2026-10-26

public/app.js and pcm-worklet.js handle browser interaction and audio. server.mjs exposes state, transcription, chat, speech, task and note endpoints. The assistant converts input into a response and locally persisted state. Google token and Gmail helpers are separate from the speech provider. Inspect publicState before adding fields to stored configuration.

Use `npm install` and `npm start`. The first-call script accepts a WAV file. Start with synthetic audio and leave mail disconnected when evaluating transcription. Test code-switched dates and ambiguous deadlines. Speech recognition success does not prove that a task was saved with the intended date.


## Source guide

- [README.md](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/README.md)
- [deployment/build-hosted.mjs](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/deployment/build-hosted.mjs)
- [deployment/test-hosted.mjs](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/deployment/test-hosted.mjs)
- [first-call.mjs](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/first-call.mjs)
- [package.json](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/package.json)
- [public/app.js](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/public/app.js)
- [public/pcm-worklet.js](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/public/pcm-worklet.js)
- [public/voice.mjs](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/public/voice.mjs)
- [server.mjs](https://github.com/SriAswin2005/sarvam-hack/blob/2975682ec622842eb8a78e185e6c7fa87f7a0aad/server.mjs)

10 of 14 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
