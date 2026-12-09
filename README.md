# Ruach Ai Edit (Base)

Turn your recordings into edited videos with **Codex or Claude Code**,
HyperFrames, and reusable motion graphics. Curated by Isaias for the Ruach Ai
installation walkthrough.

**Start here:** install the kit, run the eight-second demo, then bring your own
footage. The starter demo needs no paid transcription or generation API key.
Your assistant access and any optional external services use your own accounts.

## Install

Install **Node.js 22+**, **Git**, **FFmpeg with ffprobe**, and **Chrome or Chromium**.
Make sure `node`, `npm`, `git`, `ffmpeg`, and `ffprobe` work in your terminal.
See the [setup guide](docs/SETUP.md) if a tool is missing.

Run these commands in macOS Terminal, PowerShell, or a Linux terminal:

```sh
git clone https://github.com/Dr-Dinero/ruach-ai-edit-base.git
cd ruach-ai-edit-base
npm ci
npm run setup
npm test
```

Setup creates a local `.env` if it does not exist. Leave unused API keys blank.
Never share or commit that file. [Tools and optional services](docs/TOOLS-AND-API-KEYS.md).

## Make your first video

```sh
npm run demo
cd video-projects/demo
npx hyperframes lint
npx hyperframes preview
```

Review the eight-second animation in Studio. Stop the preview with Ctrl+C,
then render your first draft:

```sh
npx hyperframes render --quality draft --output renders/demo.mp4
```

Find the output at `video-projects/demo/renders/demo.mp4`. The starter has no
voiceover. HyperFrames may download font substitutions on its first render.
If you already created `demo`, reuse that folder or create a new project name
with `npm run new-video -- my-first-video` from the repository root.

## Edit your recording

Open the repository folder in Codex or Claude Code and paste:

> Use edit-video to edit my recording at [local path]. Preserve my meaning,
> tighten dead air, and show me proposed mistake cuts before applying them.
> Use my own footage and assets. Build clear motion graphics and prepare a
> draft for review in video-projects/my-first-edit.

For a reel or YouTube Short:

> Use short-form-edit to turn my recording at [local path] into a 9:16 reel.
> Build a truthful hook and payoff, add word-synced captions, and keep the
> speaker readable. Use my footage first and prepare a reviewed draft.

Codex: `$edit-video` or `$short-form-edit`. Claude Code: `/edit-video` or
`/short-form-edit`. Follow the [full editing workflow](docs/WORKFLOW.md),
[short-form guide](docs/SHORT-FORM.md), and [prompt recipes](docs/PROMPTS.md).
Transcription needs an existing word-level transcript or your chosen provider;
read the [service guide](docs/TOOLS-AND-API-KEYS.md) before uploading footage.

## What's included

- 14 workflow skills with matching Codex and Claude Code resources.
- 406 draft motion-graphics cards across two style packs.
- Dark graph paper and left glass popout scene templates.
- Silence removal, reviewed mistake cuts, transcript retiming, and timing checks.
- A synthetic starter composition, synthetic transcript fixtures, and behavior tests.
- Setup guides and automated checks for macOS, Windows, and Linux.

The cards are editable draft assets. Preview selected cards with your own copy.
The legacy `short-form-video` skill is retained as reference; its upstream May
Shorts footage is excluded. Use `short-form-edit` for new recordings.

## Keep your work local

Create projects with `npm run new-video -- my-project`. Put your footage,
transcripts, and renders under that project's folder in `video-projects/`.
Those folders, `.env`, raw media, and render outputs are ignored by Git.
Use your own logos, music, fonts, and footage that you have permission to use.

## Explore the kit

| Resource | Link |
| --- | --- |
| Installation and troubleshooting | [Setup](docs/SETUP.md) |
| Editing workflow | [Recording to finished edit](docs/WORKFLOW.md) |
| Motion-graphics cards | [Library guide](style-library/GUIDE.md) |
| Whole-scene templates | [Template guide](style-templates/README.md) |
| Story planning | [Storytelling workbook](docs/STORYTELLING-WORKBOOK.md) |
| Assistant instructions | [AGENTS.md](AGENTS.md) |
| Validation evidence and limits | [Verification](docs/VERIFICATION.md) |

Star this repository to keep it handy. If installation fails, open an
[issue](https://github.com/Dr-Dinero/ruach-ai-edit-base/issues) with your operating
system and the error message. Remove API keys and personal file paths first.

## Credits and license

This is an independently maintained adaptation of
[Nate Herk's HyperFrames Student Kit](https://github.com/nateherkai/hyperframes-student-kit),
using [HyperFrames by HeyGen](https://github.com/heygen-com/hyperframes).
The original copyright, MIT license, teaching-kit use permission, and relevant
third-party notices are preserved. Ruach Ai is not affiliated with or endorsed
by Nate Herk, AI Automation Society, or HeyGen.

Nate's brand assets, showcase videos, and original footage projects are excluded.
See [upstream provenance and changes](UPSTREAM.md), [LICENSE](LICENSE),
[teaching-kit permission](licenses/PIPELINE-USE-PERMISSION.txt), and
[third-party notices](THIRD_PARTY_NOTICES.md).
