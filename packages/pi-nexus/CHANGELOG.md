# @ramtinj95/pi-nexus

## 0.14.0

### Minor Changes

- [#6](https://github.com/ramtinJ95/ramtin-pi-stuff/pull/6) [`3dba772`](https://github.com/ramtinJ95/ramtin-pi-stuff/commit/3dba77292237f7f374905fcf3d1c9765947cb7f3) Thanks [@ramtinJ95](https://github.com/ramtinJ95)! - Read Nexus 0.102.0's worker names: `worker` in `nexus show --json` where it was `claudeWorker`, `kind: "worker"` in `nexus conversation --json` where it was `"claude"`, and `{ worker: ... }` in what `nexus send --json` answers where it was `{ claude: ... }`. Needs a Nexus control plane and CLI at 0.102.0 or later; with an older CLI and control plane, a thread's worker is not seen and a message to one fails as a contract error.
