# NodeBeacon

NodeBeacon is a lightweight infrastructure observability platform for tracking server health, container performance, and machine-level metrics from a clean web dashboard.

## Core capabilities

- Monitor CPU, memory, disk, network, and service activity
- Organize multiple nodes and environments from one interface
- Keep deployment simple for small teams, VPS fleets, and homelabs

## Technology profile

- Backend services written in `Go`
- Agent-based data collection for remote systems
- Web dashboard for real-time operational visibility
- Container-friendly deployment for self-hosted environments

## Architecture

The platform follows a control-plane and agent model: lightweight collectors run close to the machines being monitored, while a central service receives telemetry, stores state, and serves the management UI.
