# Roombridge Agent Skills & Community Mappings

Connect your AI Agent (Claude Code, Codex, OpenClaw, Cursor, Antigravity) to your **Roombridge** local smart home hub.

## Quick Install

Once Roombridge is installed on your Mac or NAS:

```bash
roombridge skill install --target all
```

Or copy [`SKILL.md`](SKILL.md) into your Agent's skills directory (for example `~/.claude/skills/roombridge/SKILL.md` or `~/.agents/skills/roombridge/SKILL.md`).

## What Your Agent Can Do

- Discover smart home devices across Matter, Hue, Shelly, Aqara, SwitchBot, Xiaomi/MIoT, Tuya, Haier, LG webOS, and BroadLink IR.
- Map devices cleanly into Apple Home without touching YAML by hand or risking paired bridge UUIDs.
- Author and test local 24/7 automations and Critical Alert notifications (water leak alarms, sustained power-threshold rules, offline/low-battery watchdogs).
- Diagnose "No Response" or out-of-sync devices using structured `events.jsonl` audit records.

## Contributing Device Mappings

See [`mappings/README.md`](mappings/README.md) to submit tested declarative device mapping templates for unseen models.
