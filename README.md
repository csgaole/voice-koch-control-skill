# voice-koch-control-skill

OpenClaw skill for voice-driven Koch robot control.

This package wires together:

- microphone recording
- local ASR (`Qwen/Qwen3-ASR-0.6B` with Whisper fallback)
- LLM intent understanding
- `koch-skill` robot execution

## Repository Layout

```text
voice-koch-control-skill/
├── openclaw_skills/
│   └── voice-koch-control-skill/
│       ├── SKILL.md
│       └── run_voice_control.sh
└── qwen_asr_stt/
    ├── README.md
    ├── requirements.txt
    ├── stt_qwen.py
    ├── stt_qwen_mic.py
    ├── stt_koch_bridge.py
    └── stt_koch_llm_bridge.py
```

## Main Capability

The skill supports:

- fixed robot commands such as `home`, `ready`, `dance`
- free-form natural-language actions converted into `custom_sequence` JSON
- safe execution through `koch-skill`
- automatic return-to-home and power-down after free-form actions

## Installation

Install the skill wrapper into OpenClaw:

```bash
cp -r openclaw_skills/voice-koch-control-skill ~/.openclaw/skills/
```

The wrapper expects the working project to live at:

```bash
/home/legao/openclaw_workspace/qwen_asr_stt
```

## Run

```bash
bash ~/.openclaw/skills/voice-koch-control-skill/run_voice_control.sh --local-only
```

Dry-run mode:

```bash
bash ~/.openclaw/skills/voice-koch-control-skill/run_voice_control.sh --local-only --dry-run
```
