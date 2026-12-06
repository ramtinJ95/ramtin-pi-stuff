---
"@ramtinj95/pi-nexus": minor
---

Read Nexus 0.102.0's worker names: `worker` in `nexus show --json` where it was `claudeWorker`, `kind: "worker"` in `nexus conversation --json` where it was `"claude"`, and `{ worker: ... }` in what `nexus send --json` answers where it was `{ claude: ... }`. Needs a Nexus control plane and CLI at 0.102.0 or later; with an older CLI and control plane, a thread's worker is not seen and a message to one fails as a contract error.
