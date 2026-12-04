# KIOSK Agent

Windows x64 binary for the KIOSK vending machine agent. Machines check
`windows-amd64/latest.json` every 10 minutes and replace `kiosk-agent.exe`
when its SHA-256 changes, while the machine is idle; a failed health trial
rolls back to the previous binary.

- `windows-amd64/kiosk-agent.exe` — current binary
- `windows-amd64/latest.json` — version, file, size, SHA-256
- `windows-amd64/latest.json.sig` — Ed25519 signature of latest.json; machines reject unsigned or mis-signed manifests

Publish with `kiosk-release publish -bin kiosk-agent.exe -version <commit> -key update-signing.key -out kiosk-agent/windows-amd64` (tool in the kiosk repository, `agent/cmd/kiosk-release`), then commit and push.

发布推送说明（中文）：[PUBLISH.md](PUBLISH.md)
