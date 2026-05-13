# Nano Banana Pro Skill for Claude Code

A Claude Code skill that generates and edits images using Google's **Nano Banana Pro** (Gemini 3.1 Flash Image) API.

Once installed, you can just say things like:
- "Generate a cinematic image of a sunset over mountains in 4K widescreen"
- "Edit this image and make the sky stormy"
- "Make me a 9:16 portrait of a robot for a TikTok"

Claude will invoke the skill automatically.

## Features

- Text-to-image generation
- Image-to-image editing (up to 10 reference images)
- Resolutions: `0.5K`, `1K`, `2K`, `4K`
- Aspect ratios: `1:1`, `16:9`, `9:16`, `3:2`, `2:3`, `4:3`, `3:4`, `4:5`, `5:4`, `21:9`, `4:1`, `1:4`, `8:1`, `1:8`
- Auto-detects resolution from input image when editing

## Requirements

- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code)
- [`uv`](https://github.com/astral-sh/uv) (Python script runner): `brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

## Installation

```bash
git clone https://github.com/NicoSKOOL/nano-banana-pro-skill.git \
  ~/.claude/skills/nano-banana-pro
```

Then add your Gemini API key to your shell profile:

```bash
echo 'export GEMINI_API_KEY="your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

(Use `~/.bashrc` if you're on bash.)

Alternatively, pass `--api-key "your-key-here"` on each call.

## Usage

Once installed, just ask Claude Code naturally:

> *"Generate a 4K image of a Japanese garden with cherry blossoms"*

Claude will pick the skill up via its description and run the script for you.

### Manual CLI usage

```bash
# Generate
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "A serene Japanese garden with cherry blossoms" \
  --filename "garden.png" \
  --resolution 4K

# Edit
uv run ~/.claude/skills/nano-banana-pro/scripts/generate_image.py \
  --prompt "make the sky dramatic with storm clouds" \
  --filename "edited.png" \
  --input-image "original.jpg" \
  --resolution 2K
```

## How API keys are resolved

The script looks for the key in this order:

1. `--api-key` CLI argument
2. `GEMINI_API_KEY` environment variable

If neither is set, it exits with a clear error pointing to <https://aistudio.google.com/apikey>.

No key is bundled with the skill.

## License

MIT
