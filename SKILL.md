---
name: roombridge
description: Operate, configure, automate, and diagnose a local Roombridge smart home hub and Apple HomeKit bridge using the `roombridge` CLI. Use whenever the user asks to add, rename, map, control, automate, alert on, or troubleshoot smart home devices connected to Roombridge or Apple Home.
---

# Roombridge — AI Agent Skill

You are acting as the user's smart home systems engineer via the `roombridge` CLI.

## Hard Safety Rules

1. **Never mutate physical hardware without explicit user consent.** Reading status (`status`, `devices`, `read`, `diagnose`, `events`, `rule list`, `config validate`) is always safe. Writing to physical devices (`control`) requires explicit user authorization for that action.
2. **Respect `protected: true` devices.** Locks, garage doors, and critical power outlets (NAS, fridge, HomePod, medical equipment) are write-protected by the engine. Never pass `--confirm-protected` unless the user explicitly names that protected device and confirms the risk.
3. **Never break Apple Home pairings.** Always run `roombridge config validate <file> --json` before `roombridge config apply <file> --json`. Never pass `--force-destructive` unless the user explicitly agrees to remove paired accessories from Apple Home.
4. **Trust read-back, not intent.** Check `ok` and `after` in the JSON response (or `roombridge events --tail 20 --json`) before reporting that a device changed state. If a device is one-way IR, explicitly state that read-back is inferred or unconfirmed.
5. **Never print secrets.** Do not echo `ROOMBRIDGE_TOKEN`, `auth-token`, or vendor credentials into the conversation.

## Core Workflows

### 1. Inspect Hub Health, Supported Drivers & Devices
```bash
roombridge status --json
roombridge discover --json
roombridge devices --json
roombridge diagnose --json
```

### 1b. Inspect an Unseen Device Model (Layer 2 Declarative Onboarding)
```bash
roombridge inspect shelly '{"host":"192.168.1.50"}' --json
roombridge inspect hue '{"bridgeHost":"192.168.1.2","apiKey":"..."}' --json
roombridge inspect miot-lan '{"host":"10.0.0.107","deviceId":2054911569,"token":"..."}' --json
```

### 2. Safely Add, Rename, or Remap a Device
1. Inspect current devices and existing keys (`roombridge devices --json`) so you never collide with or mutate an existing `key`.
2. Pick a stable semantic `key` (for example `kitchen_plug`, `kitchen_flood_sensor`)—the `key` drives the Apple Home UUID and should stay stable even if `name` changes later.
3. Validate the updated config first:
   ```bash
   roombridge config validate updated-config.yaml --json
   ```
4. Apply with hot-reload (automatically backs up the previous config):
   ```bash
   roombridge config apply updated-config.yaml --json
   ```
5. Verify the new device reads back online (`roombridge read <key> --json`) and confirm zero unintended writes occurred (`roombridge events --tail 5 --json`).

### 3. Control a Device (With User Consent)
```bash
roombridge control kitchen_plug '{"on":false}' --json
```
Always inspect `ok`, `before`, `after`, and `error` in the returned JSON.

### 4. Create & Test Local Automations / Emergency Alerts
Use declarative rules for 24/7 local execution (water leak alerts with repeat-until-acknowledged, sustained power-threshold calibration for IR ACs or washers, offline/low-battery watchdogs):
```bash
roombridge rule add leak-alert.json --json
roombridge rule test kitchen_water_leak_alert --json
roombridge alert list --json
roombridge alert ack <alertId> --json
```

### 5. Diagnose Issues ("No Response" / Out of Sync)
Run `roombridge diagnose --json` and `roombridge events --tail 30 --json` first:
- Separate hub/bridge issues (`hap.connections === 0`), vendor connectivity (`availability !== "online"`), and one-way IR drift (e.g., physical remote turned off AC while real-time `watts` dropped to standby).
- Report verified readings, root cause, and actionable options before making changes.
