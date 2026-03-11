# voice-koch-control-skill

OpenClaw skill wrapper for:

- microphone recording
- local ASR
- LLM intent understanding
- Koch robot execution

## Run

```bash
bash run_voice_control.sh --local-only
```

## Dry Run

```bash
bash run_voice_control.sh --local-only --dry-run
```

## Notes

- The wrapper uses `/home/legao/openclaw_workspace/qwen_asr_stt`
- Environment variables are loaded from `qwen_asr_stt/.env` when present
- Free-form custom actions return to `home` and power down after execution
