# Community Declarative Device Mappings

This directory stores verified Layer 2 declarative mapping templates for devices across MIoT, Tuya DP, Matter, Shelly, and BroadLink IR.

## Template Naming

`<vendor>/<model>.yaml` (for example `examples/xiaomi-flood-oh83w.yaml`).

## Verification Requirements Before Opening a PR

1. `roombridge config validate` passes with exit code `0`.
2. Real hardware read-back verified in `roombridge read <key> --json`.
3. Apple Home rendering verified on an actual iOS/macOS device (no unsupported custom HAP characteristics).
