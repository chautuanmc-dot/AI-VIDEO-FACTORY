# AI Video Factory — Claude Skill

A Claude Skill for turning a topic, brief, transcript, or reference video into a production-ready short-form video plan.

## What it produces

- Reference-video style breakdown
- Creative angle and hook options
- Voiceover script with timing
- Shot-by-shot storyboard
- B-roll and asset checklist
- Subtitle and keyword-emphasis plan
- Editing and export brief
- TikTok / Reels / Shorts adaptation notes

## Install in Claude Code

1. Clone or download this repository.
2. Copy the `ai-video-factory` folder (the repository root) into your project's `.claude/skills/` directory. The final path should be:

   `.claude/skills/ai-video-factory/SKILL.md`

3. Start or reopen Claude Code and ask for a short-form video package. Example:

   `Use the ai-video-factory skill to turn this topic into a 60-second Vietnamese Reel. Include a hook, voiceover, storyboard, B-roll, captions, and edit notes.`

## Install in Claude Cowork / Claude

Use the Skills area in Claude to upload the skill as a ZIP if your workspace exposes skill uploads. Upload the ZIP containing `SKILL.md` at its root. Availability and exact UI labels can vary by Claude plan and workspace. If the interface asks for a folder rather than a ZIP, upload the extracted folder.

## Example prompt

> Dùng AI Video Factory. Chủ đề: [chủ đề]. Đối tượng: [đối tượng]. Thời lượng: 45 giây. Nền tảng: Facebook Reels và TikTok. Giọng điệu: gần gũi, dí dỏm nhưng đáng tin. Tạo 3 hook, chọn hook mạnh nhất, viết voiceover, storyboard theo từng cảnh, danh sách B-roll, phụ đề và hướng dẫn dựng.

## Reference format

The skill uses the supplied reference as a format cue: vertical presenter-led video, relevant B-roll, concise emphasized captions, and a clear ending. It does not copy the speaker's identity, wording, or assets.

## Repository structure

```text
ai-video-factory/
├── SKILL.md
├── README.md
├── LICENSE
└── examples/
    └── example-request.md
```
