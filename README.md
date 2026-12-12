# FleetPerch Scoop bucket

[![Tests](https://github.com/MohammadNaimDahee/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/MohammadNaimDahee/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/MohammadNaimDahee/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/MohammadNaimDahee/scoop-bucket/actions/workflows/excavator.yml)

FleetPerch: open-source, local-first real-time monitor and dashboard for AI coding agents: Claude Code, Codex, OpenCode, GitHub Copilot.

```pwsh
scoop bucket add fleetperch https://github.com/MohammadNaimDahee/scoop-bucket
scoop install fleetperch/fleetperch
fleetperch init      # connect your agents
fleetperch start     # http://127.0.0.1:7420
```

Upgrade with `scoop update fleetperch`, then `fleetperch restart`. New releases are picked up automatically by the Excavator workflow.

Project and docs: https://github.com/MohammadNaimDahee/realtime-agent-monitor
