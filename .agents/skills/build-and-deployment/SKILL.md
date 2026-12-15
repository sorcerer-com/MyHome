---
name: build-and-deployment
description: >-
  Use this skill when building, running, containerizing, configuring, or
  deploying MyHome (dotnet CLI, Docker, Start.py, systemd, backup.sh, NLog).
---

# Build, Runtime Environment & Deployment

## Building & Running Locally

- **Target framework**: `.NET 9.0` ([MyHome.csproj](file:///home/hristo/dev/MyHome/MyHome.csproj)).
- **Build**: `dotnet build MyHome.csproj`
- **Run profiles** ([Properties/launchSettings.json](file:///home/hristo/dev/MyHome/Properties/launchSettings.json)):
  - `MyHome`: `ASPNETCORE_ENVIRONMENT=Production`, listens on `http://*:5000`.
  - `MyHome - Debug`: `ASPNETCORE_ENVIRONMENT=Development`, listens on `https://localhost:5001;http://localhost:5000`.
  - Command: `dotnet run -c Release -launch-profile "MyHome"`

## Critical Runtime Dependencies & Working Directory

Run MyHome from the **repository root** (`/home/hristo/dev/MyHome` or `/MyHome` in Docker):
- **Git repo**: `MyHome()` and `CheckForUpgrade()` / `Upgrade()` use `LibGit2Sharp.Repository(".")` (requires `.git/` in CWD and native `External/git2-106a5f2.so`).
- **Python subprocesses**:
  - `Camera` spawns `python3 ../External/cameraCapture.py` from `bin/` (requires `python3`, `cv2`/`python3-opencv`, `numpy`).
  - `AssistantSystem` spawns `python3 ../External/assistantHelper.py` from `bin/` (requires `faster_whisper`, `piper`, `onnxruntime`, `numpy`, and models under `bin/models/`).
- **UI & Persistence**:
  - `Program.cs` serves static files from `<ContentRoot>/UI`.
  - `Config` reads/writes `bin/data.json` (plus `.bak`/`.bak2`), `bin/CameraRecords`, `bin/Songs`, and `bin/log.log` (NLog writes `../../log.log` relative to `bin/<Config>/net9.0/`).

## Deployment Options

- **Docker via [start.sh](file:///home/hristo/dev/MyHome/start.sh)**: Runs `mcr.microsoft.com/dotnet/sdk:9.0` mounting `~/MyHome:/MyHome:rw`, exposing port `5000`, installing `python3` + `python3-opencv`, healthchecking `http://localhost:5000/api/status`, and executing `dotnet run -c Release -launch-profile "MyHome"`.
- **Dockerfile**: [Dockerfile](file:///home/hristo/dev/MyHome/Dockerfile) defines a multi-stage `aspnet:9.0` / `sdk:9.0` publish image exposing `80`/`443` with `ENTRYPOINT ["dotnet", "MyHome.dll"]` (note: does not install `python3`/`opencv` unless extended).
- **Watchdog & Systemd**:
  - [Start.py](file:///home/hristo/dev/MyHome/Start.py) supervises the `dotnet` process, polls `http://localhost:5000/api/status`, and logs to `bin/starter.log`.
  - [External/myhome.service](file:///home/hristo/dev/MyHome/External/myhome.service) runs `Start.py` via systemd (`DOTNET_ROOT`, `DISPLAY=:0`).
- **Backups**: [backup.sh](file:///home/hristo/dev/MyHome/backup.sh) performs interactive `rsync` dry-run + mirror backups of `UI/` and `Utils/` into `backups/`.

## Verification

- Verify build succeeds cleanly: `dotnet build MyHome.csproj`
- Verify health endpoint once running: `curl -f http://localhost:5000/api/status`
