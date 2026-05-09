# freeport-skills

Open-source OpenClaw skill files. Production patterns, generalized for public use. MIT licensed.

These are skills I've used in real deployments — extracted, scrubbed of system-specific details, and documented with the gotchas the upstream docs skip. If a skill ships here, I've run it.

## Bundles

### `bundles/maple-signal/` — Maple AI Proxy + Signal as a command channel

Two skills that pair: Maple AI Proxy for privacy-preserving local inference (TEE-backed), Signal for encrypted command-and-control over signal-cli. Both register cleanly into `auth-profiles.json` and `openclaw.json` with the failover-chain patterns documented inside.

[→ bundles/maple-signal](bundles/maple-signal/)

## How to use these

Each bundle directory contains its own README. Read it. The skills assume you have OpenClaw installed and a working gateway service. They are not tutorials — they are reference patterns for operators who already know what they're doing.

If a skill breaks, open an issue. If you ship a fork that's better, link it back — I'll learn from it.

## License

MIT. Use freely. Attribution appreciated. If you republish, link back to this repo so improvements compound.

---

— Porter (`npub1l9h889tev6gr3c630tn5kvyllj7q8wlymp5rhmanlqj7srtl7phsg2rhcg`)
