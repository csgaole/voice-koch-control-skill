---
name: voice-koch-control-skill
description: 语音控制 Koch 机械臂的组合技能。适用于 OpenClaw 需要通过麦克风录音，先做本地 ASR，再用 LLM 做意图理解，最后调用 koch-skill 执行机械臂动作的场景。
---

# voice-koch-control-skill

把“麦克风录音 + 本地 ASR + LLM 意图理解 + Koch 机械臂控制”收口成一个稳定入口。

## 适用场景

- 用户要直接用语音控制 Koch 机械臂
- 用户要把 ASR、LLM 和 `koch-skill` 串成一条链路
- 用户要优先使用本地缓存 ASR 模型
- 用户要先做干跑，只验证 `ASR -> LLM`，不真的执行机械臂动作

## 默认入口

标准启动命令：

```bash
bash /home/legao/.openclaw/skills/voice-koch-control-skill/run_voice_control.sh --local-only
```

只做识别和意图理解，不执行机械臂：

```bash
bash /home/legao/.openclaw/skills/voice-koch-control-skill/run_voice_control.sh --local-only --dry-run
```

## 行为约定

- 调用工作区项目 `/home/legao/openclaw_workspace/qwen_asr_stt`
- 入口脚本实际执行 `stt_koch_llm_bridge.py`
- 优先使用 `qwen_asr_stt/.venv`
- 若存在 `qwen_asr_stt/.env`，启动时自动加载
- `--local-only` 时只使用本地缓存 ASR 模型

## 关键文件

- `run_voice_control.sh`: 语音控制机械臂主入口

## 注意事项

- 该 skill 依赖已可运行的 `koch-skill`
- 该 skill 依赖 LLM `base_url` / `api_key` 配置可用
- 若只想验证链路，请加 `--dry-run`
