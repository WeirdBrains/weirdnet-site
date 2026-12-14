# Handoff

Running log for [weirdnet-site](https://github.com/WeirdBrains/weirdnet-site) ([net.weirdbrains.com](https://net.weirdbrains.com)), newest first. Shared rules: the collective `AGENTS.md` and this repo's [AGENTS.md](AGENTS.md).

## 2026-12-14: exchange 0.3.0 page deploy verified

- What changed: nothing in the site; [2c06fb1](https://github.com/WeirdBrains/weirdnet-site/commit/2c06fb1) deployed (Pages run 49383636741, build and deploy passed) and the live page https://net.weirdbrains.com/crates/exchange/ shows 0.3.0.
- Checks run: fetched the live exchange page after the deploy.
- Not tested: every page in a browser.
- What's left and next: nothing for the weirdnet-net 0.9 releases.

## 2026-12-14: weirdnet-exchange 0.3.0 page

- What changed: the exchange page lists 0.3.0 (weirdnet-service 0.2 and weirdnet-vault 0.2). Commit: the one that adds this entry.
- Checks run: dart pub get, dart analyze (clean), tool/check_crates.py --strict, jaspr build, tool/check_links.py (51 pages, 0 errors, 0 warnings).
- Not tested: the live page after this push (checked after deploy).
- What's left and next: verify the deploy.

## 2026-12-14: dependents' 0.9 pages deploy verified

- What changed: nothing in the site; [4a00798](https://github.com/WeirdBrains/weirdnet-site/commit/4a00798) deployed (Pages run 49380731012, build and deploy passed) and the live crate pages show the new versions: sync 0.9.0, device-link 0.5.0, relay 0.8.0, backends 0.5.0, vault 0.2.0, songnotes 0.12.0, agent 0.6.0, model 0.6.0 and storage 0.2.0 were checked.
- Checks run: fetched the live pages on https://net.weirdbrains.com/crates/ after the deploy.
- Not tested: every page in a browser.
- What's left and next: the exchange 0.3.0 page.

## 2026-12-14: crate pages for the weirdnet-net 0.9 releases

- What changed: versions on the crate pages for the releases that move to weirdnet-net 0.9: sync 0.9.0, device-link 0.5.0, streaming 0.2.0, service 0.2.0, agent 0.6.0, contacts 0.2.0, presence 0.2.0, accounts 0.3.0, model 0.6.0, storage 0.2.0, collab 0.4.0, relay 0.8.0, songnotes 0.12.0, vault 0.2.0 and backends 0.5.0, each with a note on what moved; the service and relay lines and the service guide name weirdnet-net 0.9 and weirdnet-sync 0.9. Commit: the one that adds this entry.
- Checks run: dart pub get, dart analyze (clean), tool/check_crates.py --strict, jaspr build, tool/check_links.py (51 pages, 0 errors, 0 warnings).
- Not tested: the live site after this push (checked after deploy).
- What's left and next: weirdnet-exchange 0.3.0 and its page; verify the deploy.

## 2026-12-14: weirdnet-net 0.9.0 (content at scale)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry), from the crate's README and CHANGELOG:

- [weirdnet-net](https://net.weirdbrains.com/crates/net) shows 0.9.0 ([crates.io](https://crates.io/crates/weirdnet-net/0.9.0), [docs.rs](https://docs.rs/weirdnet-net/0.9.0), tag [v0.9.0](https://github.com/WeirdBrains/weirdnet-net/releases/tag/v0.9.0)): a `content` part (tree index, `FileRef`, `Fetch`, `ServePolicy`, delegated manifests) and the 0.9.0 version note (breaking for the content API only). The guide's Content item describes 0.9.
- The usage examples don't use the content API and keep their pinned versions.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py --strict` (clean), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings).

What's left and next: verify the deploy; dependents' 0.9-compatible versions follow.

## 2026-12-14: weirdnet-net 0.8.5 deploy verified

What changed: nothing in the site. The Pages run for [`bbdda76`](https://github.com/WeirdBrains/weirdnet-site/commit/bbdda76) succeeded, and the live [weirdnet-net page](https://net.weirdbrains.com/crates/net) shows 0.8.5, the new part and the "DHT mode, relay addresses and placed chunks (0.8.5)" guide item.

Checks run: the Pages workflow result and a fetch of the live page. Not tested: nothing else. What's left and next: nothing for 0.8.5.

## 2026-12-14: weirdnet-net 0.8.5 (DHT mode, relay addresses, placed chunks)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry), from the crate's README and CHANGELOG:

- [weirdnet-net](https://net.weirdbrains.com/crates/net) shows 0.8.5 ([crates.io](https://crates.io/crates/weirdnet-net/0.8.5), [docs.rs](https://docs.rs/weirdnet-net/0.8.5), tag [v0.8.5](https://github.com/WeirdBrains/weirdnet-net/releases/tag/v0.8.5)): a part for `Node::set_dht_mode`, `DhtMode`, `Status::relay_advertising`, `Event::RelayNotAdvertising` and the placed `ChunkStore` methods, and the 0.8.5 version note (additive, roots unchanged). The net guide gains a "DHT mode, relay addresses and placed chunks (0.8.5)" item.
- No usage example uses these, so none changed.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py --strict` (clean), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings).

What's left and next: verify the deploy.

## 2026-12-14: weirdnet-net 0.8.4 deploy verified

What changed: nothing in the site. The Pages run for [`e0846c0`](https://github.com/WeirdBrains/weirdnet-site/commit/e0846c0) succeeded, and the live [weirdnet-net page](https://net.weirdbrains.com/crates/net) shows 0.8.4 and the providing-many-keys section.

Checks run: the Pages workflow result and a fetch of the live page. Not tested: nothing else. What's left and next: nothing for 0.8.4.

## 2026-12-14: weirdnet-net 0.8.4 (providing many keys)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry), from the crate's README and CHANGELOG:

- [weirdnet-net](https://net.weirdbrains.com/crates/net) shows 0.8.4 ([crates.io](https://crates.io/crates/weirdnet-net/0.8.4), [docs.rs](https://docs.rs/weirdnet-net/0.8.4), tag [v0.8.4](https://github.com/WeirdBrains/weirdnet-net/releases/tag/v0.8.4)): a `provide` part (`Node::provide_many`, `set_provide_limits`, `provide_status`, `ProvideLimits`, `ProvideStatus`) and the 0.8.4 version note (additive). The net guide gains a "Providing many keys (0.8.4)" item under app calls, streams and content.
- No usage example uses providers, so none changed.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py --strict` (46 of 46), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings).

What's left and next: verify the deploy.

## 2026-12-06: deploy verified for weirdnet-sync 0.8.7

Content commit [`ef79d60`](https://github.com/WeirdBrains/weirdnet-site/commit/ef79d609dd1612fd7f2e29e133bb31e8c5b295be), Pages run [47679340482](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47679340482) green (build and deploy); later deploys ([47679431358](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47679431358), [47679944631](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47679944631)) carry it. The live [sync page](https://net.weirdbrains.com/crates/sync) shows 0.8.7 and the "Pruning the log (0.8.7)" section; docs.rs built 0.8.7.

What's left and next: nothing for this release.

## 2026-12-06: weirdnet-storage 0.1.3 (secure_delete and WAL truncate checkpoint)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/examples.toml`, `lib/content/examples.dart`; the commit that adds this entry), from the crate's README and CHANGELOG:

- [weirdnet-storage](https://net.weirdbrains.com/crates/storage) shows 0.1.3 ([crates.io](https://crates.io/crates/weirdnet-storage/0.1.3), [docs.rs](https://docs.rs/weirdnet-storage/0.1.3), tag [v0.1.3](https://github.com/WeirdBrains/weirdnet-storage/releases/tag/v0.1.3)): a part for `open_with`, `migrate_with`, `DbOptions` (`secure_delete`) and `checkpoint_truncate`, and the notes say 0.1.3 is additive. The guide gains a "Deleting for good" item under how it works.
- The storage usage example now pins 0.1.3 (its code is unchanged); it was built and run against the published crate in a separate harness.
- The description on crates.io did not change.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py --strict` (46 of 46), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings).

Deployed: content commit [`dc3bb73`](https://github.com/WeirdBrains/weirdnet-site/commit/dc3bb73), Pages run [47679431358](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47679431358) green (build and deploy); the live [storage page](https://net.weirdbrains.com/crates/storage) shows 0.1.3 and the new guide item. `check_links.py --external`: 0 errors on 51 pages (252 external links).

What's left and next: nothing for this release.
## 2026-12-06: weirdnet-sync 0.8.7 (log pruning)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry), from the crate's README and CHANGELOG:

- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) shows 0.8.7 ([crates.io](https://crates.io/crates/weirdnet-sync/0.8.7), [docs.rs](https://docs.rs/weirdnet-sync/0.8.7), tag [v0.8.7](https://github.com/WeirdBrains/weirdnet-sync/releases/tag/v0.8.7)): "an op log with pruning" in the tagline, a pruning part (`OpLog::prune_superseded`, `prune_tombstones`, `PrunePolicy`, `PruneReport`, `Compaction`, `LogEntry::is_stub`), the 0.8.7 version note (additive, wire-compatible) and a "Pruning the log (0.8.7)" section in the guide.
- The sync usage example (`tool/examples/sync.rs`, clocks and merge only) still pins 0.8.2; nothing it uses changed.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py` (46 of 46 listed; `--strict` flags only weirdnet-storage, 0.1.2 here and 0.1.3 on crates.io, which another job is releasing and updating), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings).

What's left and next: confirm the Pages deploy and the live sync page.

## 2026-12-06: stored voices (weirdnet-agent 0.5.14, weirdnet-openai 0.2.6, weirdnet-backends 0.4.16)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry), from the crates' CHANGELOGs:

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.14 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.14), [docs.rs](https://docs.rs/weirdnet-agent/0.5.14), tag [v0.5.14](https://github.com/WeirdBrains/weirdnet-agent/releases/tag/v0.5.14)): a "Stored voices (0.5.14)" part and the version notes (additive: `Voice::Stored { reference }`, `Voice::stored`, `SpeakRequest::stored`; `Voice` is `#[non_exhaustive]`). The agent guide's speech request paragraph names the new voice.
- [weirdnet-openai](https://net.weirdbrains.com/crates/openai) shows 0.2.6 ([crates.io](https://crates.io/crates/weirdnet-openai/0.2.6), [docs.rs](https://docs.rs/weirdnet-openai/0.2.6), tag [v0.2.6](https://github.com/WeirdBrains/weirdnet-openai/releases/tag/v0.2.6)): a "Stored voices (0.2.6)" part, the version notes and a paragraph in the bridge guide's Speech section (`voice: {"stored": "<id-or-name>"}`, the 400s).
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.16 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.16), [docs.rs](https://docs.rs/weirdnet-backends/0.4.16), tag [v0.4.16](https://github.com/WeirdBrains/weirdnet-backends/releases/tag/v0.4.16)): a "Stored voices (0.4.16)" part, the version notes and a sentence in the backends guide (an unresolved stored voice is refused, not spoken in the default voice).
- Descriptions on crates.io did not change for any of the three.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py --strict` (46 of 46), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings) and `--external` (the only error was the docs.rs page of weirdnet-backends 0.4.16, which docs.rs had not built yet; the rest were docs.rs 429 rate limits).

Deployed: content commit [`2a0a26b`](https://github.com/WeirdBrains/weirdnet-site/commit/2a0a26b7d71b0c4fc61b3aa276c4128f43fdf7cd), Pages run [47666302741](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47666302741) green (build and deploy); the live [agent](https://net.weirdbrains.com/crates/agent), [openai](https://net.weirdbrains.com/crates/openai) and [backends](https://net.weirdbrains.com/crates/backends) pages show the "Stored voices" parts and the new versions. After docs.rs built weirdnet-backends 0.4.16, `check_links.py --external` was clean (252 external, 0 errors, 0 warnings).

What's left and next: nothing for these releases.

## 2026-12-04: weirdnet-media 0.2.0 and weirdnet-relay 0.7.0

What changed (the commit that adds this entry), from the crates' published READMEs and CHANGELOGs:

- `weirdnet-media` 0.1.0 → 0.2.0: the `waveform` module (`Waveform`, fades from weirdnet-dsp, normalise, ceiling, pan, `mix`, `from_wav`/`to_wav`) in the crate entry and an "Editing and mixing" section in the guide; Cargo line `"0.2"`, crates.io/docs.rs links, the weirdnet-dsp dependency (`dependsOn: ['dsp']`). The usage example (`tool/examples/media.rs`) now pins 0.2.0 and builds and runs against it unchanged.
- `weirdnet-relay` 0.6.1 → 0.7.0: the `[presence]` directory (weirdnet-presence on `/weirdnet/presence/1`) and the `ban-identity`, `unban-identity`, `banned-identities` commands in the crate entry, guide and commands list; the info document's `presence` field; the Run a relay callout and sample `software` string say 0.7. weirdnet-presence lists weirdnet-relay as a user. The WeirdBrains relay itself still reports `weirdnet-relay/0.6.0`, so the guide's statement about what it runs is unchanged.
- Descriptions on crates.io did not change for either crate.
- Checked: `check_crates.py --strict` clean (46 on crates.io, 46 on the site), `dart analyze` clean, `jaspr build`, `check_links.py` (0 errors).

## 2026-12-04: deploy verified for weirdnet-streaming and the SongNotes crates

Content commit [`dc57933`](https://github.com/WeirdBrains/weirdnet-site/commit/dc57933), Pages run [47370536374](https://github.com/WeirdBrains/weirdnet-site/actions/runs/47370536374) green (build and deploy); the live [weirdnet-streaming page](https://net.weirdbrains.com/crates/streaming) shows v0.1.0 and the other ten new pages answer. Screenshots (headless Chromium in a virtual X display, nothing on the live desktop) of the crates index and the streaming page are in `~/icon-shots/site/` on the build machine.

## 2026-12-04: weirdnet-streaming and the other SongNotes crates

What changed (`lib/content/crates.dart`, `lib/pages/crates.dart`; the commit that adds this entry):

- New entry [weirdnet-streaming](https://net.weirdbrains.com/crates/streaming) 0.1.0 ([crates.io](https://crates.io/crates/weirdnet-streaming/0.1.0), [docs.rs](https://docs.rs/weirdnet-streaming/0.1.0), [repository](https://github.com/WeirdBrains/weirdnet-streaming)): streams, clocks and remote routing from audio-stream, plus the follow-transport protocol and the loop-positioned streams for record-along.
- Entries for the other published SongNotes crates that had none: [weirdnet-audio-stream](https://net.weirdbrains.com/crates/audio-stream) 0.3.2 (the deprecation shim that re-exports weirdnet-streaming), [audio-route](https://net.weirdbrains.com/crates/audio-route) 0.1.0, [audio-engine](https://net.weirdbrains.com/crates/audio-engine) 0.5.0, [dsp](https://net.weirdbrains.com/crates/dsp) 0.3.0, [audio-plugin](https://net.weirdbrains.com/crates/audio-plugin) 0.3.0, [audio-record](https://net.weirdbrains.com/crates/audio-record) 0.3.0, [collab](https://net.weirdbrains.com/crates/collab) 0.3.0, [songnotes](https://net.weirdbrains.com/crates/songnotes) 0.11.0, [contacts](https://net.weirdbrains.com/crates/contacts) 0.1.0 and [presence](https://net.weirdbrains.com/crates/presence) 0.1.1. Each is written from the crate's own README.
- Two new groups on the crates page, Collaboration and Audio, placed before Extensions and plugins.

Checks run: `dart pub get`, `dart analyze` (clean), `python3 tool/check_crates.py` (46 of 46 crates on the site; two warnings, below), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok, 51 pages) and `python3 tool/check_links.py` (51 pages, 0 errors, 0 warnings; the external links were not fetched).

Not done: weirdnet-media (the site says 0.1.0, crates.io has 0.2.0) and weirdnet-relay (the site says 0.6.1, 0.7.0 is out) show older versions; `check_crates.py --strict` fails on them. They are not new crates and were left as they are. No usage example was added to the new entries.

What's left and next: the two stale versions above.

## 2026-12-02: weirdnet-model 0.5.7 catalog entries (Inkling 2 Mini, Qwen3-VL 8B, Qwen3.8 27B NVFP4)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) shows 0.5.7 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.7), [docs.rs](https://docs.rs/weirdnet-model/0.5.7), tag [v0.5.7](https://github.com/WeirdBrains/weirdnet-model/releases/tag/v0.5.7)): the tagline, a new part ("Inkling 2 Mini and vLLM chat checkpoints (0.5.7)") and the version notes (additive: `inkling-2-mini`, `qwen3-vl-8b`, `qwen3.8-27b-nvfp4` and their constants; `hw::plan` proposes GGUF models only; the Caveling KV figure is eight layer caches, not four).
- The model guide's catalog paragraph names the new entries, and the guide gains an "Inkling 2 Mini and vLLM chat checkpoints (0.5.7)" section.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build --sitemap-domain https://net.weirdbrains.com` (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (196 external, 0 errors, 0 warnings).

Not tested: no example uses the new entries, so none was rebuilt.

Deployed: content commit [`e3d493a`](https://github.com/WeirdBrains/weirdnet-site/commit/e3d493a), Pages run [46882095883](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46882095883) green (build and deploy); the live [model page](https://net.weirdbrains.com/crates/model) shows 0.5.7 with the new part.

What's left and next: nothing for this release.

## 2026-12-02: weirdnet-backends 0.4.15 transcribe fallback and per-model environment

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.15 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.15), [docs.rs](https://docs.rs/weirdnet-backends/0.4.15), tag [v0.4.15](https://github.com/WeirdBrains/weirdnet-backends/releases/tag/v0.4.15)): the tagline and two new parts (per-model environment; the transcription fallback), and the version notes (additive: `ModelLaunch::with_env`, `with_envs`, `env`, `check_env`, and the plain-`json` retry). The `weirdnet-model` requirement stays 0.5.5, and the [model page](https://net.weirdbrains.com/crates/model) stays on 0.5.6.
- The backends guide's transcription section describes the retry and gains a "Per-model environment (0.4.15)" section with a `with_env` example.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build --sitemap-domain https://net.weirdbrains.com` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (190 external, 0 errors, 0 warnings; the first two runs hit GitHub 503s on `blob/main` pages, which cleared on their own).

Not tested: no example uses this API, so none was rebuilt.

Deployed: content commit [`dd1ff93`](https://github.com/WeirdBrains/weirdnet-site/commit/dd1ff93), Pages run [46879031995](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46879031995) green (build and deploy); the live [backends page](https://net.weirdbrains.com/crates/backends) shows 0.4.15 with the new parts.

What's left and next: nothing for this release.

## 2026-12-02: weirdnet-model 0.5.6 catalog entries

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) shows 0.5.6 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.6), [docs.rs](https://docs.rs/weirdnet-model/0.5.6), tag [v0.5.6](https://github.com/WeirdBrains/weirdnet-model/releases/tag/v0.5.6)): the tagline mentions sharded checkpoints and per-entry engine arguments; two new parts (the vLLM transcribers and Caveling 2 Mini; sharded entries and engine arguments); the version notes list the additive API (`CatalogEntry::files`, `is_sharded`, `weights_bytes`, `engine_args`, `launch_context`, `launch_gpu_layers`, `revision`, `gated`, `hw::gated`) and the behaviour changes (gated downloads need a token, `hw::transcriber` keeps to GGUF entries, drafters and importance matrices are not models).
- The model guide's catalog paragraph lists the new entries, and it gains "vLLM transcribers, sharded checkpoints and engine arguments (0.5.6)" and "Caveling 2 Mini (0.5.6)" sections with the `files()` and `engine_args()` usage.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build --sitemap-domain https://net.weirdbrains.com` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (190 external, 0 errors, 0 warnings; the first three runs hit GitHub 503s on `blob/main` pages, which cleared on their own).

Not tested: the examples were not rebuilt (the model example's `"0.5"` requirement already takes 0.5.6).

Deployed: content commit [`efe8a99`](https://github.com/WeirdBrains/weirdnet-site/commit/efe8a99), Pages run [46873287136](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46873287136) green; the live [model page](https://net.weirdbrains.com/crates/model) shows 0.5.6 with the new parts.

What's left and next: nothing for this release.

## 2026-12-01: weirdnet-sync 0.8.6 lease term fix

What changed (`lib/content/crates.dart`; the commit that adds this entry):

- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) shows 0.8.6 ([crates.io](https://crates.io/crates/weirdnet-sync/0.8.6), [docs.rs](https://docs.rs/weirdnet-sync/0.8.6), tag [v0.8.6](https://github.com/WeirdBrains/weirdnet-sync/releases/tag/v0.8.6)): the version notes say a candidate that got only some voters' grants asks for the same term again, so a standby retrying while a holder lives no longer raises the lease term by one per try; voter rules and the wire are unchanged. No API change, so the guide is unchanged.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (186 external, 0 errors, 0 warnings).

Not tested: the examples were not rebuilt (the sync example's `"0.8.2"` requirement already takes 0.8.6).

Deployed: content commit [`7c87de8`](https://github.com/WeirdBrains/weirdnet-site/commit/7c87de8), Pages run [46703026156](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46703026156) green; the live [sync page](https://net.weirdbrains.com/crates/sync) shows 0.8.6.

What's left and next: nothing for this release.

## 2026-12-01: weirdnet-exchange 0.2.0 4-hour candles

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-exchange](https://net.weirdbrains.com/crates/exchange) shows 0.2.0 ([crates.io](https://crates.io/crates/weirdnet-exchange/0.2.0), [docs.rs](https://docs.rs/weirdnet-exchange/0.2.0), tag [v0.2.0](https://github.com/WeirdBrains/weirdnet-exchange/releases/tag/v0.2.0)): a new part listing the candle widths with `Granularity::FourHours`; the version notes describe the breaking points (`Granularity` is `#[non_exhaustive]`, `Granularity::ALL` is a `&'static [Granularity]` slice, the implicit discriminants of `SixHours` and `OneDay` move up by one; serialized names unchanged).
- The exchange guide lists the candle widths and gains an "Upgrading from 0.1" item.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (186 external, 0 errors, 0 warnings).

Deployed: content commit [`56d9729`](https://github.com/WeirdBrains/weirdnet-site/commit/56d9729), Pages run [46657581023](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46657581023) green; the live [exchange page](https://net.weirdbrains.com/crates/exchange) shows 0.2.0 with `FourHours` and the upgrade notes.

Not tested: the examples were not rebuilt (no change to them).

What's left and next: nothing for this release.

## 2026-12-01: weirdnet-agent 0.5.13 and weirdnet-backends 0.4.14

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry). `tool/check_crates.py --strict` found these two pages behind crates.io; the other 33 crates were current.

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.13 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.13), [docs.rs](https://docs.rs/weirdnet-agent/0.5.13), [release](https://github.com/WeirdBrains/weirdnet-agent/releases/tag/v0.5.13)): the tagline mentions catalogs that name models served by several machines together; new "Pooled models (0.5.13)" part (`CatalogModel::pooled`, `Pooled { served_by, members, backend, up }`, `with_pooled`, `is_pooled`) and "Cold speakers (0.5.12)" part (`Catalog::route_speak` leaves a named speaker with no profile yet to its node; `CatalogModel::speech_unknown`); the version notes cover 0.5.12 and 0.5.13. The agent guide gains "Pooled models (0.5.13)" and "Cold speakers (0.5.12)" sections.
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.14 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.14), [docs.rs](https://docs.rs/weirdnet-backends/0.4.14), [release](https://github.com/WeirdBrains/weirdnet-backends/releases/tag/v0.4.14)): the tagline mentions the keep-warm countdown and lost-group reports; new parts "Lost groups (0.4.14)" (`NodeService::group_lost`), "Keep-warm countdown (0.4.13)" (`ModelStatus::keep_warm_secs`, `unload_in_secs`) and "Video models take images, Qwen-VL image cost (0.4.12)" (`Capabilities::vision` for vLLM video models; `image_patch` and `image_tokens` from `preprocessor_config.json`); the native video part notes that such models take images since 0.4.12; the version notes cover 0.4.11 to 0.4.14. The backends guide gains sections for 0.4.12, 0.4.13 and 0.4.14.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35, no stale versions), `jaspr build` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings) and `--external` (185 external, 0 errors, 0 warnings on the rerun; docs.rs answered 429 for 28 links on the first run).

Deployed: content commit [`3e993a9`](https://github.com/WeirdBrains/weirdnet-site/commit/3e993a9), Pages run [46644474311](https://github.com/WeirdBrains/weirdnet-site/actions/runs/46644474311) green (build and deploy); the live [agent](https://net.weirdbrains.com/crates/agent) and [backends](https://net.weirdbrains.com/crates/backends) pages show 0.5.13 and 0.4.14 with the new sections.

Not tested: the examples were not rebuilt (no change to them).

What's left and next: nothing for these releases.

## 2026-11-28: weirdnet-backends 0.4.11 placement-lease fencing

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; branch `backends-0.4.11`, merged with `--no-ff` in the commit that adds this entry):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.11 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.11), [docs.rs](https://docs.rs/weirdnet-backends/0.4.11), [release](https://github.com/WeirdBrains/weirdnet-backends/releases/tag/v0.4.11)): the tagline mentions placement-lease fencing on load and unload, and a new "Placement-lease fencing (0.4.11)" part (`LoadFenced`/`UnloadFenced`, `Fence`, `FenceGuard`, `with_fence_file`, `with_fence_required`, `FenceRefusal::from_error`, `Capability::fencing`).
- The backends guide gains a "Placement-lease fencing (0.4.11)" section.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` with jaspr_cli 0.24.0-beta.1 as in CI (ok), `python3 tool/check_links.py` (40 pages, 0 errors, 0 warnings).

Not tested: `--external` link fetching; the examples were not rebuilt (no change to them).

What's left and next: nothing for this release.

## 2026-11-27: weirdnet-backends 0.4.10 native video and speech out

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.10 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.10), [docs.rs](https://docs.rs/weirdnet-backends/0.4.10), release commit [`73499f5`](https://github.com/WeirdBrains/weirdnet-backends/commit/73499f5f16cdc4c2c2699ec5667b341a43ebc6cb)): tagline mentions vLLM-Omni, text-to-speech models and native video; new "Native video (0.4.10)" and "Speech out (0.4.10)" parts (`ModelLaunch::with_video`, `Capabilities::video`, `VIDEO_FALLBACK`; `EngineKind::VllmOmni`, `ModelLaunch::with_speak` and `with_speech`, `Capabilities::speak`, `ModelStatus::speech` merged with `SpeechProfile::or` into `LimitsRecord::speech`, `Supervisor::speak` over `/v1/audio/speech`, infer/2 `Speak` through `ModelHost`); the engine and `ModelHost` parts mention vLLM-Omni and speech; new version notes (additive; needs weirdnet-agent 0.5.11 and weirdnet-model 0.5.5; older nodes don't know the `vllm-omni` engine name).
- The backends guide gains "Native video (0.4.10)" and "Speech out (0.4.10)" sections.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors) and `--external` (182 external, 0 errors, 0 warnings on the recheck after deploy; GitHub file pages answered 503 for four unchanged links on the first run while the files themselves were reachable). The deployed [backends page](https://net.weirdbrains.com/crates/backends) shows 0.4.10.

Not tested: the examples were not rebuilt (no change to them).

What's left and next: nothing for this release.

## 2026-11-27: weirdnet-model 0.5.5 text to speech

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) shows 0.5.5 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.5), [docs.rs](https://docs.rs/weirdnet-model/0.5.5)): tagline mentions text-to-speech models and speech profiles; a new "Text to speech (0.5.5)" part (`Purpose::Speak`, the eight cited entries, `hw::speaker`, the Fish Audio Community License gate on Drama 3, `speech::from_gguf` and `LimitsRecord::speech`, conversion to weirdnet-agent's `SpeechProfile`); the limits part mentions video frames per minute and the video fields in `MediaLimits`; new version notes (additive; the `agent` feature needs weirdnet-agent 0.5.11).
- The model guide gains a "Text to speech (0.5.5)" section and mentions the speech entries in the catalog and the new video limit.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors) and `--external` (182 external, 0 errors, 0 warnings; rerun after deploy, because GitHub's file pages briefly answered 503 for every file during the first run).

Not tested: the examples were not rebuilt (no change to them).

What's left and next: the weirdnet-backends 0.4.10 page when it ships speech.

## 2026-11-27: weirdnet-semcache 0.2.3 pool mode

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-semcache](https://net.weirdbrains.com/crates/semcache) shows 0.2.3 ([crates.io](https://crates.io/crates/weirdnet-semcache/0.2.3), [docs.rs](https://docs.rs/weirdnet-semcache/0.2.3)): new API lines (`ShardRing` / `ShardPlan`, the `SharedCacheReq` / `SharedCacheResp` protocol and `SharedCacheHost`, and the `pool` feature's `PooledSemanticCache`, `DialerTransport` and `serve`), a pool-mode example, and new notes (additive; no new dependencies in the default build). Guide: a "Pool mode (0.2.3)" section (rendezvous sharding to a home and one replica, the protocol, failover, timeouts and misses on outage, read repair, transport and authorization).

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors) and `--external` (0 errors, 0 warnings).

Not tested: the examples were not rebuilt (no change to them).

What's left and next: nothing for this release.

## 2026-11-27: weirdnet-openai 0.2.5 speech, transcription and video

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-openai](https://net.weirdbrains.com/crates/openai) shows 0.2.5 ([crates.io](https://crates.io/crates/weirdnet-openai/0.2.5), [docs.rs](https://docs.rs/weirdnet-openai/0.2.5)): new parts for `POST /v1/audio/speech` (OpenAI body plus `weirdnet` extensions, catalog check so `alloy` is a 400 with the presets, real `Content-Type` and `x-audio-sample-rate`, streaming with `stream_format: "audio"`), `POST /v1/audio/transcriptions` (multipart; `json`, `verbose_json`, `text`, `srt`, `vtt`) and `video_url` chat parts; `/v1/models` gains `video`, `inputs` and `speech`; tagline, about and the version notes updated.
- The openai guide gains Speech and Transcription sections and mentions video parts and the shared request limit.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35 on the site; its only error is weirdnet-semcache, which crates.io has at 0.2.3 while the site says 0.2.2, from a sibling release not covered here), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors) and `--external` (177 external, 0 errors, 0 warnings).

Not tested: the examples were not rebuilt (no weirdnet-openai example exists).

What's left and next: the weirdnet-semcache 0.2.3 page; the pages for weirdnet-backends 0.4.10 and weirdnet-model 0.5.5 when they ship speech.

## 2026-11-27: weirdnet-agent 0.5.11 speech out

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.11 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.11), [docs.rs](https://docs.rs/weirdnet-agent/0.5.11)): a new API line (speech out: `Purpose::Speak`, the `speech` module with `SpeechProfile`, `SpeechNeeds`, `AudioFormat` and `CloneMode`, `Catalog::route_speak`, infer/2 `Speak` with `SpeechStart` and `Audio` frames, `SpeakBackend`, `InferHost::open_speak`, `Pool::speak` and `speak_stream`) and new notes (additive; older peers never see `speak` entries; failover only before the audio starts). Guide: a "Speech out (0.5.11)" section, and the shared-pool guest scope now lists speech out.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors) and `--external` (177 external, 0 errors, 0 warnings).

Not tested: the examples were not rebuilt (no change to them).

What's left and next: the pages for weirdnet-backends 0.4.10, weirdnet-openai 0.2.5 and weirdnet-model 0.5.5 when they ship speech.

## 2026-11-27: weirdnet-media 0.1.0 (new crate)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/media.rs`, `tool/examples/examples.toml`, `lib/content/examples.dart`; the commit that adds this entry):

- New page [weirdnet-media](https://net.weirdbrains.com/crates/media) for 0.1.0 ([crates.io](https://crates.io/crates/weirdnet-media/0.1.0), [docs.rs](https://docs.rs/weirdnet-media/0.1.0), [repository](https://github.com/WeirdBrains/weirdnet-media)), marked new: audio (probe, PCM, resampling, silence cuts, transcription plans and re-alignment, `TextPlan`, SRT/WebVTT, normalize/extract/encode), video (`FrameSource`, frame planning, frames, thumbnails, soundtrack, clips) and the hardened ffmpeg runner with its fake. Guide: limits from the model, long-audio transcription, long-text speech, video, the hardened runner. A runnable example (text plan, stitching, transcription plan, SRT).

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (35 of 35), `jaspr build` (ok), `python3 tool/check_links.py` (40 pages, 0 errors), the example harness for `media` (built and ran against weirdnet-media 0.1.0 from crates.io). `--external` had only GitHub 5xx responses (GitHub was answering 504 at the time) and docs.rs 404s for weirdnet-media while docs.rs was still building 0.1.0.

Not tested: the other examples were not rebuilt (no change to them).

What's left and next: re-run `check_links.py --external` once docs.rs has built weirdnet-media 0.1.0.

## 2026-11-27: weirdnet-agent 0.5.10 native video

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.10 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.10), [docs.rs](https://docs.rs/weirdnet-agent/0.5.10)): a new API line (native video: `ContentPart::video` / `video_bytes`, the `video_url` part, `Modalities::VIDEO`, catalog `inputs.video`, routing with `catalog::VIDEO_FALLBACK`, `MediaLimits` video fields and helpers) and new notes (peers before 0.5.10 can't read a video part; routing keeps clips away from them). Guide: a "Native video (0.5.10)" section.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (172 external URLs, 0 errors once docs.rs had built 0.5.10; the run before that build had its one 404).

Not tested: the examples were not rebuilt (the agent example takes weirdnet-agent `"0.5.2"`, which 0.5.10 meets).

What's left and next: nothing for this release.

## 2026-11-27: weirdnet-agent 0.5.9 pool sharing

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.9 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.9), [docs.rs](https://docs.rs/weirdnet-agent/0.5.9)): a new API line (pool sharing: `PoolShare` links, guest credentials, `GuestAuth`, `SharedPoolAuth`, `CatalogFeed::rechecking`, `pool::connect_shared`) and new notes (hosts that don't opt in refuse guests as before). Guide: a "Sharing a pool with another identity (0.5.9)" section.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (172 external URLs, 0 errors on the second run; the first had one GitHub 503 on a `blob/main` page in another repo, which exists per the GitHub API).

Not tested: the examples were not rebuilt (the agent example takes weirdnet-agent `"0.5.2"`, which 0.5.9 meets).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-backends 0.4.9 measured limits and transcription

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.9 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.9), [docs.rs](https://docs.rs/weirdnet-backends/0.4.9)): the tagline, two new API lines (measured limits: `Supervisor::measured_limits`, `set_limits_store`, `ModelStatus::context_tokens`; transcription: `ModelLaunch::with_transcribe`, `Capabilities::transcribe`, `purpose`, `ModelStatus::catalog_model`, `Supervisor::transcribe`, `InferHost::open_transcribe` on `ModelHost`), the `ModelHost` line and new notes. Guide: "Measured limits (0.4.9)" and "Transcription (0.4.9)" sections.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (172 external URLs; the only errors were GitHub 503s on a few `blob/main` pages in other repos that changed between runs, and those files exist per the GitHub API).

Not tested: the examples were not rebuilt (the backends example takes `"0.4"`, which 0.4.9 meets).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-agent 0.5.8 transcription

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.8 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.8), [docs.rs](https://docs.rs/weirdnet-agent/0.5.8)): a new API line (transcription: `Purpose::Transcribe`, `Catalog::route_transcribe`, infer/2 `TranscribeRequest` / `Transcript` / `Working`, `InferHost::open_transcribe`, `TranscribeBackend`, `Pool::transcribe`) and new notes, including that catalogs leave transcription models out for older askers. Guide: a "Speech to text (0.5.8)" section.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` and `--external` (39 pages, 172 external URLs, 0 errors).

Not tested: the examples were not rebuilt (the agent example takes weirdnet-agent `"0.5.2"`, which 0.5.8 meets).

What's left and next: weirdnet-backends with a transcription backend.

## 2026-11-26: weirdnet-model 0.5.4 speech to text and model limits

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) shows 0.5.4 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.4), [docs.rs](https://docs.rs/weirdnet-model/0.5.4)): the tagline, two new API lines (speech to text: `Purpose::Transcribe` and the Voxtral Mini 3B entry with its projector; `limits`: `ModelLimits`, `measure`, `LimitsRecord` and the store calls) and new notes. Guide: "Speech to text (0.5.4)" and "Model limits (0.5.4)" sections, Voxtral in the catalog sentence, and the `agent` feature line (weirdnet-agent `"0.5.7"` since 0.5.4).

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` and `--external` (39 pages, 172 external URLs, 0 errors).

Not tested: the examples were not rebuilt (no example depends on weirdnet-model).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-mcp 0.6.2 image and audio tool results for clients

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-mcp](https://net.weirdbrains.com/crates/mcp) shows 0.6.2 ([crates.io](https://crates.io/crates/weirdnet-mcp/0.6.2), [docs.rs](https://docs.rs/weirdnet-mcp/0.6.2)): an about line, the `CallToolResult` / `Content` API line gains `from_json`, `decoded_bytes`, `mime_type`, `is_image`, `is_audio`, `as_text` and `CallToolResult::text`, the client line gains `call_tool_content` / `call_tool_content_until`, and new notes. Guide: a "Images and audio (0.6.2)" client step with the wire JSON, a "Moving to 0.6.2" section, and an intro line.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` and `--external` (39 pages, 171 external URLs, 0 errors).

Not tested: the examples were not rebuilt (the mcp example's `"0.6.1"` requirement already takes 0.6.2).

What's left and next: nothing for this release.

## 2026-11-26: media and request limits (weirdnet-agent 0.5.7, weirdnet-backends 0.4.8, weirdnet-openai 0.2.4)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.7 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.7), [docs.rs](https://docs.rs/weirdnet-agent/0.5.7)): an API line for `MediaLimits` and `CatalogModel::limits`, new notes, and a "Media limits (0.5.7)" guide section.
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.8 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.8), [docs.rs](https://docs.rs/weirdnet-backends/0.4.8)): an API line for `Capabilities::limits`, `ModelLaunch::with_limits` and `apply_to`, new notes, and a guide paragraph.
- [weirdnet-openai](https://net.weirdbrains.com/crates/openai) shows 0.2.4 ([crates.io](https://crates.io/crates/weirdnet-openai/0.2.4), [docs.rs](https://docs.rs/weirdnet-openai/0.2.4)): an API line for `Bridge::with_max_request_bytes` and the 413, new notes, and a guide paragraph replacing the fixed 32 MiB sentence.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` and `--external` (39 pages, 171 external URLs, 0 errors).

Not tested: the examples were not rebuilt (their `"0.5"`, `"0.4"` and `"0.2"` requirements already take the new versions).

What's left and next: nothing for these releases.

## 2026-11-26: weirdnet-sync 0.8.5 several types in one session

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) shows 0.8.5 ([crates.io](https://crates.io/crates/weirdnet-sync/0.8.5), [docs.rs](https://docs.rs/weirdnet-sync/0.8.5)): an API line for `pull_types`, `pull_types_shared` and `PullTypesOutcome`, 0.8.5 notes, and a guide section "Several types in one session (0.8.5)": one hello for all types, each type under its own key, per-type outcomes and refusals, `type-mismatch`, and that older peers serve it unchanged.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` and `--external` (39 pages, 169 external URLs, 0 errors).

Not tested: the examples were not rebuilt (the sync example's `"0.8.2"` requirement already takes 0.8.5).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-semcache 0.2.2 similarity lookup by embedding

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-semcache](https://net.weirdbrains.com/crates/semcache) shows 0.2.2 ([crates.io](https://crates.io/crates/weirdnet-semcache/0.2.2), [docs.rs](https://docs.rs/weirdnet-semcache/0.2.2)): new tagline, API lines for `SemanticCache` and `scope_key` / `cosine_similarity` / `normalize`, a similarity-lookup example and 0.2.2 notes. New guide section "Similarity lookup (0.2.2)": scopes, threshold, validation, eviction, TTL, stats and snapshots.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors).

Not tested: the inline example on the crate page is not compiled (there is no `tool/examples` entry for semcache); external links were not fetched.

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-sync 0.8.4 sealed records on service devices

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) shows 0.8.4 ([crates.io](https://crates.io/crates/weirdnet-sync/0.8.4), [docs.rs](https://docs.rs/weirdnet-sync/0.8.4)); the version field had stayed at 0.8.2 through the 0.8.3 update and is fixed. New API line and notes for 0.8.4, and a guide section "Sealed records on service devices (0.8.4)": which key seals (`SyncState::seals_scoped`), `reseal_stale` after a grant, revocation. The 0.8.3 bullet that said service devices can't use sealed types now points to it.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (169 external URLs, 0 errors).

Not tested: the examples were not rebuilt (the sync example's `"0.8.2"` requirement already takes 0.8.4).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-sync 0.8.3 type-scoped keys for service devices

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) shows 0.8.3 ([crates.io](https://crates.io/crates/weirdnet-sync/0.8.3), [docs.rs](https://docs.rs/weirdnet-sync/0.8.3)): service devices hold type-scoped keys for their granted types only, leases come automatically with any sync type, and devices refuse a service peer's requests outside its grant. New guide section "Type-scoped keys for service devices (0.8.3)", a new parts line, and the service-link wording in the device-link guide.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (170 external URLs, 0 errors).

Not tested: the examples were not rebuilt (the sync example's `"0.8.2"` requirement already takes 0.8.3).

What's left and next: nothing for this release.

## 2026-11-26: weirdnet-backends 0.4.7 and weirdnet-net 0.8.3

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`; the commit that adds this entry):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.7 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.7), [docs.rs](https://docs.rs/weirdnet-backends/0.4.7)): the uploads switch (`WritePolicy::with_uploads`, refused as `not-allowed` while pulls and removals keep working) and `StoredEntry` constructors and `StoredEntry::list`, in the notes, features and guide.
- [weirdnet-net](https://net.weirdbrains.com/crates/net) shows 0.8.3 ([crates.io](https://crates.io/crates/weirdnet-net/0.8.3), [docs.rs](https://docs.rs/weirdnet-net/0.8.3)): ended streams stop counting against `Limits::max_streams` right away; noted in the notes and the streams guide. The examples keep `"0.8.2"`, which takes 0.8.3.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (169 external URLs, 0 errors).

The first Pages run for [`656e3df`](https://github.com/WeirdBrains/weirdnet-site/commit/656e3dfc30d252032c0cd37fe5d5079cd7600e3e) failed at the crates.io page check on the runner while the same check passes locally (34 of 34), so the commit that adds this note runs the deploy again.

Not tested: the examples were not rebuilt (unchanged).

What's left and next: nothing for these releases.

## 2026-11-26: weirdnet-agent 0.5.6 jobs guide; weirdnet-sync 0.8.1 and 0.8.2

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `lib/content/examples.dart`, `tool/examples/examples.toml`; the commit that adds this entry):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.6 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.6), [docs.rs](https://docs.rs/weirdnet-agent/0.5.6)) with a "Synced jobs" guide section (open and post, voters, claim, checkpoints and fencing, finish, fail and pause, policy defaults) and the `jobs` feature in the feature list.
- [weirdnet-sync](https://net.weirdbrains.com/crates/sync) guide covers job rules, pausing and notes (0.8.1) and the 0.8.2 owner-pause fix, with notes on moving to 0.8.1; its example uses 0.8.2.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (168 external URLs), the sync example built and run against the published 0.8.2.

Not tested: the jobs guide has no runnable example; it is prose from the crate's docs and tests.

What's left and next: nothing for this release.

## 2026-11-25: weirdnet-storage 0.1.2 page, guide and example

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/storage.rs`, `tool/examples/examples.toml`, `lib/content/examples.dart`, [`6823bdb`](https://github.com/WeirdBrains/weirdnet-site/commit/6823bdb), merged into main with `git merge --no-ff`):

- The [weirdnet-storage](https://net.weirdbrains.com/crates/storage) page is at 0.1.2 ([crates.io](https://crates.io/crates/weirdnet-storage/0.1.2), [docs.rs](https://docs.rs/weirdnet-storage/0.1.2), tag [v0.1.2](https://github.com/WeirdBrains/weirdnet-storage/releases/tag/v0.1.2)) and lists the `replicate`, `replicate::service` and `retention` parts with a note on asynchronous replication and what retention can and can't stop.
- The guide adds "Replication and failover" (log, hot standby, fencing, failover with `Manual` or a weirdnet-sync lease, fail-back, standbys over weirdnet-service and weirdnet-net) and "Retention" (policies, seals, purge and archive, guard), and the four new features.
- The example now keeps a hot standby current and protects invoices for seven years, with `replication` and `retention` enabled.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (166 external URLs, 0 errors). The example was built and run from the generated harness against weirdnet-storage 0.1.2 from crates.io.

Not tested: the other examples in the harness were not rebuilt (unchanged).

What's left and next: nothing for this release.

## 2026-11-25: weirdnet-chart 0.1.0 guide

What changed (`lib/content/guides.dart`, `lib/content/crates.dart`, [`c95a327`](https://github.com/WeirdBrains/weirdnet-site/commit/c95a3279d7d2177a26923cebdd1b1d3670e0ade6), merged into main with `git merge --no-ff`):

- The [weirdnet-chart](https://net.weirdbrains.com/crates/chart) guide for 0.1.0 ([crates.io](https://crates.io/crates/weirdnet-chart/0.1.0), [docs.rs](https://docs.rs/weirdnet-chart/0.1.0), tag [v0.1.0](https://github.com/WeirdBrains/weirdnet-chart/releases/tag/v0.1.0)) now covers the `Series` ring buffer and `apply_trade` candles, panes and marks (`Line`, `Area`, `Bars`, `Candles`, `Ohlc`, `Volume`), the `Viewport` and following the newest data, `Chart::layout` to a `Scene`, `FrameThrottle`, the `ratatui` feature (braille `ChartWidget`, ratatui 0.30) and the `gpui` feature (`ChartView`, gpui 0.2.2 from crates.io, the `libc` 0.2.189 pin). The page lists the marks and links the tag.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (166 external URLs, 0 errors).

Not tested: the page has no example yet; the guide is prose only.

What's left and next: nothing for this release.

## 2026-11-25: weirdnet-accounts 0.2.0 page; weirdnet-chart and weirdnet-exchange pages

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`ae06556`](https://github.com/WeirdBrains/weirdnet-site/commit/ae065563efc10e265e6aa9a245ea7252a0d04b48), merged into main with `git merge --no-ff`):

- [weirdnet-accounts](https://net.weirdbrains.com/crates/accounts) shows 0.2.0 ([crates.io](https://crates.io/crates/weirdnet-accounts/0.2.0), [docs.rs](https://docs.rs/weirdnet-accounts/0.2.0), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-accounts/blob/main/CHANGELOG.md)), with a new guide: accounts, the role catalog, the `Authorizer`, the `Accounts` directory, invitations, API keys, storage, signed memberships and `ServiceAuth`, the 0.1 primitives, and the `sqlite`, `vendored-openssl`, `net` and `service` features.
- New [weirdnet-chart](https://net.weirdbrains.com/crates/chart) and [weirdnet-exchange](https://net.weirdbrains.com/crates/exchange) pages with 0.1.0 and guides from their READMEs. Both were published while this update was in progress, and without entries `tool/check_crates.py` would have failed the Pages build.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (34 of 34), `jaspr build` (ok), `python3 tool/check_links.py` (39 pages, 0 errors) and `--external` (165 external URLs, 0 errors).

Not tested: none of the three pages has an example yet; the guides are prose only.

What's left and next: nothing for these releases.

## 2026-11-25: weirdnet-backends 0.4.6, weirdnet-service 0.1.0 page; Pages deploy fixed

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`9f7380b`](https://github.com/WeirdBrains/weirdnet-site/commit/9f7380b34df18c3c6c273dcb5e49ae31888717ee)):

- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.6 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.6), [docs.rs](https://docs.rs/weirdnet-backends/0.4.6), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-backends/blob/main/CHANGELOG.md)): the `node` feature accepts weirdnet-sync 0.8 and needs weirdnet-agent 0.5.5; no API change. The backends and agent guides say weirdnet-sync 0.8 is supported.
- New [weirdnet-service](https://net.weirdbrains.com/crates/service) page in "Network" with 0.1.0 ([crates.io](https://crates.io/crates/weirdnet-service/0.1.0), [docs.rs](https://docs.rs/weirdnet-service/0.1.0)) and a guide from its README. It was published while the vault page was going out, and without an entry `tool/check_crates.py` failed the Pages build for the previous push (`32bdf50`), so that push didn't deploy.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (32 of 32), `jaspr build` (ok), `python3 tool/check_links.py` (37 pages, 0 errors) and `--external` (151 external URLs, 0 errors).

Not tested: weirdnet-service has no example on its page yet; the guide is prose only.

What's left and next: nothing for these releases.

## 2026-11-25: weirdnet-vault 0.1.0 page, weirdnet-agent 0.5.5

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/vault.rs`, `tool/examples/examples.toml`, `lib/content/examples.dart`, [`e6b50c7`](https://github.com/WeirdBrains/weirdnet-site/commit/e6b50c7), merged into main with `git merge --no-ff`):

- New [weirdnet-vault](https://net.weirdbrains.com/crates/vault) page in "Keys and storage" with 0.1.0 ([crates.io](https://crates.io/crates/weirdnet-vault/0.1.0), [docs.rs](https://docs.rs/weirdnet-vault/0.1.0), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-vault/blob/main/CHANGELOG.md)), a guide (keys and sealing, the checks on every call, using and retrieving, rotation, the audit log, backups, features) and an example: a bot uses a credential without seeing it, a dry-run caller and an unapproved identity are refused, an approved operator retrieves it, and the audit log is verified.
- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.5 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.5), [docs.rs](https://docs.rs/weirdnet-agent/0.5.5)): the `pool` and `serve` features accept weirdnet-sync 0.8; no API change.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (31 of 31), `jaspr build` (ok), `python3 tool/check_links.py` (36 pages, 0 errors) and `--external` (146 external URLs, 0 errors). The vault example was built and run from the `tool/gen_examples.py` harness, outside the repository, against weirdnet-vault 0.1.0 from crates.io.

Not tested: the other examples weren't rebuilt.

What's left and next: nothing for these releases.

## 2026-11-25: weirdnet-agent 0.5.4, weirdnet-backends 0.4.5, weirdnet-openai 0.2.3 pages

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`98ba0e1`](https://github.com/WeirdBrains/weirdnet-site/commit/98ba0e1c063e90fe99e3cd53f57f71ebcfb1cd8c), merged into main with `git merge --no-ff`):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.4 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.4), [docs.rs](https://docs.rs/weirdnet-agent/0.5.4), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-agent/blob/main/CHANGELOG.md)): 0.5.3's `remote::pool_model::PoolModel` (a pool as one `ModelBackend`, with resume, rerouting and a local fallback), `PoolWatch`, `PoolStatus`, `CatalogNodes`, `ModelError::PoolUnreachable` and `ModelNotice`, and 0.5.4's `CatalogModel::origin` and `license` with the `ORIGIN_*` names. New guide sections "A pool as one model (0.5.3)" and "Origin and license (0.5.4)".
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.5 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.5), [docs.rs](https://docs.rs/weirdnet-backends/0.4.5), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-backends/blob/main/CHANGELOG.md)): `ModelsService::on_placed`, `Placed`, `PlacedVia`, `with_node_info`, `ModelEntry::origin` and `license` and `NodeService::set_model_origin`, with a "Placement hooks, origin and license (0.4.5)" guide section.
- [weirdnet-openai](https://net.weirdbrains.com/crates/openai) shows 0.2.3 ([crates.io](https://crates.io/crates/weirdnet-openai/0.2.3), [docs.rs](https://docs.rs/weirdnet-openai/0.2.3), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-openai/blob/main/CHANGELOG.md)): `weirdnet.origin` and `weirdnet.license` in `/v1/models`.
- No other weirdnet crate on crates.io was ahead of the site.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (30 of 30), `jaspr build` (ok), `python3 tool/check_links.py` (35 pages, 0 errors) and `--external` (142 external URLs, 0 errors).

Not tested: no example was rebuilt; the new guide text is prose only.

What's left and next: nothing for these releases.

## 2026-11-24: weirdnet-model 0.5.3 and weirdnet-backends 0.4.4 pages

What changed ([`6a679d2`](https://github.com/WeirdBrains/weirdnet-site/commit/6a679d24d84f8ae6f5d9e22dadc0b9bbbb43f476), merged into main with `git merge --no-ff`):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) shows 0.5.3 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.3), [docs.rs](https://docs.rs/weirdnet-model/0.5.3), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-model/blob/main/CHANGELOG.md)): `artifact::inspect` and `Artifact`, `Provenance`, `ModelStore::import` and its variants with the safetensors, MLX and projector layouts, `GgufKind::Projector`, `free_bytes`, `disk_space` and `bytes_by_origin`, with an "Import local files (0.5.3)" guide section.
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) shows 0.4.4 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.4), [docs.rs](https://docs.rs/weirdnet-backends/0.4.4), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-backends/blob/main/CHANGELOG.md)): models/1 uploads in resumable 48 KiB chunks, `Fetch`, `Pull::from_peer` and `ModelsClient::replicate`, `WritePolicy` (write authorizer, `max_upload`, `quota`, `KeepFree`), the `Disk` report, provenance in `List`, stable refusal reasons, `ModelLaunch::with_mmproj` and `Supervisor::set_projector_live`, with "Uploads and copies (0.4.4)" and "Projectors (0.4.4)" guide sections.
- The agent example depends on weirdnet-agent 0.5.2 instead of 0.5.0.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (30 of 30), `jaspr build` (ok), `python3 tool/check_links.py` (35 pages, 0 errors) and `--external` (141 external URLs, 0 errors). The agent example was built and run from the `tool/gen_examples.py` harness, outside the repository, against weirdnet-agent 0.5.2.

Not tested: the other examples weren't rebuilt; the model and backends snippets are prose only.

What's left and next: nothing for these releases.

## 2026-11-24: agent 0.5.2, alerts 0.2.2, device-link 0.4.2, openai 0.2.2 pages; link check in CI

What changed ([`0376b80`](https://github.com/WeirdBrains/weirdnet-site/commit/0376b807bf5fe203121587e3778b1e9d90d39f18), merged into main with `git merge --no-ff`):

- [weirdnet-agent](https://net.weirdbrains.com/crates/agent) shows 0.5.2 ([crates.io](https://crates.io/crates/weirdnet-agent/0.5.2), [docs.rs](https://docs.rs/weirdnet-agent/0.5.2), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-agent/blob/main/CHANGELOG.md)): `Request::adapter_scale` / `with_adapter_scale` and `CatalogModel::base` / `with_base` / `is_adapter`, with a "LoRA adapters (0.5.2)" guide section.
- [weirdnet-alerts](https://net.weirdbrains.com/crates/alerts) shows 0.2.2 ([crates.io](https://crates.io/crates/weirdnet-alerts/0.2.2), [docs.rs](https://docs.rs/weirdnet-alerts/0.2.2), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-alerts/blob/main/CHANGELOG.md)): the `backends` feature takes weirdnet-backends 0.2 to 0.4. The notes said 0.2.0 while the page showed 0.2.1; they now cover 0.2.1 and 0.2.2.
- [weirdnet-device-link](https://net.weirdbrains.com/crates/device-link) shows 0.4.2 ([crates.io](https://crates.io/crates/weirdnet-device-link/0.4.2), [docs.rs](https://docs.rs/weirdnet-device-link/0.4.2), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-device-link/blob/main/CHANGELOG.md)): the 0.3.3 additions on the 0.4 line. The example uses the documentation address `192.0.2.5` instead of a private one and depends on 0.4.2.
- [weirdnet-openai](https://net.weirdbrains.com/crates/openai) shows 0.2.2 ([crates.io](https://crates.io/crates/weirdnet-openai/0.2.2), [docs.rs](https://docs.rs/weirdnet-openai/0.2.2), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-openai/blob/main/CHANGELOG.md)): `"adapter_scale"` and `weirdnet.base` in `/v1/models`.
- The [weirdnet-backends](https://net.weirdbrains.com/crates/backends) notes link their weirdnet-agent 0.5.2 mentions to the agent page.
- New [`tool/check_links.py`](tool/check_links.py): internal links and fragments resolve, no bare-text URLs, every page links to [weirdbrains.com](https://weirdbrains.com); `--external` fetches external URLs with a browser-like User-Agent. The [Pages workflow](.github/workflows/pages.yml) runs it after the build; [README.md](README.md) and [AGENTS.md](AGENTS.md) document it.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py --strict` (30 of 30, no mismatches), `jaspr build` (ok), `python3 tool/check_links.py` (35 pages, 0 errors) and `--external` (141 external URLs, 0 errors, 0 warnings). The checker was also run on a copy of the build with a broken link, a missing fragment, a bare URL and a missing footer link, and it reported all four. The device-link example was built and run from the `tool/gen_examples.py` harness, outside the repository, against weirdnet-device-link 0.4.2.

Not tested: the other examples weren't rebuilt.

What's left and next: nothing for these releases.

## 2026-11-24: weirdnet-model 0.5.2 and weirdnet-backends 0.4.3 pages

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`9d7d3bb`](https://github.com/WeirdBrains/weirdnet-site/commit/9d7d3bbfecee54238c2838eb8edf71491c568f9a), merged into main with `git merge --no-ff`): the [weirdnet-model](https://net.weirdbrains.com/crates/model) page shows 0.5.2 ([crates.io](https://crates.io/crates/weirdnet-model/0.5.2), [docs.rs](https://docs.rs/weirdnet-model/0.5.2)) with LoRA adapter files (`gguf::read_header`, `GgufKind`, `Hub::adapters`, `download_adapter`, `StoredAdapter`) and a "LoRA adapters (0.5.2)" guide section. The [weirdnet-backends](https://net.weirdbrains.com/crates/backends) page shows 0.4.3 ([crates.io](https://crates.io/crates/weirdnet-backends/0.4.3), [docs.rs](https://docs.rs/weirdnet-backends/0.4.3)) with notes for 0.4.0 to 0.4.3, including the 0.4.0 breaking changes, and guide sections for LoRA adapters (`LoraAdapter`, `openai::Target`, `Supervisor::add_adapter`, `AdapterChange`, `ModelStatus::base`), live adapters and per-request scale (0.4.1), engine readiness (0.4.2) and node reservations (0.4.3). Its example depends on `"0.4"` and adds an adapter.

Checks run: `dart analyze` (clean), `python3 tool/check_crates.py` (30 of 30; `--strict` fails only on weirdnet-agent, weirdnet-alerts, weirdnet-device-link and weirdnet-openai, whose newer releases aren't on the site yet), `jaspr build` (ok), and a link check of the built site: no broken internal links, every page links to [weirdbrains.com](https://weirdbrains.com), and the crates.io and docs.rs links for these versions answer.

Not tested: no example was rebuilt; the guide's snippets are prose only.

What's left and next: pages for weirdnet-agent 0.5.2, weirdnet-alerts 0.2.2, weirdnet-device-link 0.4.2 and weirdnet-openai 0.2.2.

## 2026-11-22: per-request answer cache pages merged

What changed: merged `cache-mode` into main ([`d19eb0e`](https://github.com/WeirdBrains/weirdnet-site/commit/d19eb0ea87b0918a84df990cff3aa5db789cb798)) after [weirdnet-agent 0.5.1](https://crates.io/crates/weirdnet-agent/0.5.1), [weirdnet-semcache 0.2.1](https://crates.io/crates/weirdnet-semcache/0.2.1) and [weirdnet-openai 0.2.1](https://crates.io/crates/weirdnet-openai/0.2.1) were published and built on docs.rs ([agent](https://docs.rs/weirdnet-agent/0.5.1), [semcache](https://docs.rs/weirdnet-semcache/0.2.1), [openai](https://docs.rs/weirdnet-openai/0.2.1)).

Checks run: `python3 tool/check_crates.py --strict` (30 of 30), `dart analyze` (clean), `jaspr build` (ok).

Not tested: no example was rebuilt; the guide's snippets are prose only.

What's left and next: confirm the Pages deploy and the live pages; nothing else for these releases.

## 2026-11-22: per-request answer cache (branch `cache-mode`, not merged)

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`3fcf007`](https://github.com/WeirdBrains/weirdnet-site/commit/3fcf007678bf131c2c328f1d4cdac3f46c9edbc9)): the [weirdnet-agent](https://net.weirdbrains.com/crates/agent) page shows 0.5.1 with `CacheMode`, `Request::cache`, `Request::with_cache` and `Request::with_wait_for_model`, and its guide has an "Answer cache per request (0.5.1)" section. The [weirdnet-semcache](https://net.weirdbrains.com/crates/semcache) page shows 0.2.1 (`may_read`, `may_store`, `get_rev` / `put_rev`, `exact_key_rev`; the example uses the revision methods) with a "Bypass, refresh and revisions (0.2.1)" guide section. The [weirdnet-openai](https://net.weirdbrains.com/crates/openai) page shows 0.2.1 with the `cache` parameter and the `x-weirdnet-cache` request header.

Checks run: `dart analyze` (clean), `jaspr build` (ok), `python3 tool/check_crates.py` (30 of 30). `--strict` fails only because the three versions aren't on crates.io yet.

Not tested: no example was rebuilt; the guide's snippets are prose only.

What's left and next: merge to main only after weirdnet-agent 0.5.1, weirdnet-semcache 0.2.1 and weirdnet-openai 0.2.1 are on crates.io and docs.rs, then re-run `check_crates.py --strict` and check the live pages.

## 2026-11-22: weirdnet-device-link 0.3.3 additions

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, [`4ae6b7c`](https://github.com/WeirdBrains/weirdnet-site/commit/4ae6b7c9e9c437825ee33aee4c8ec0608fe54c41)): the [weirdnet-device-link](https://net.weirdbrains.com/crates/device-link) page lists the 0.3.3 additions and its guide has a "0.3.3" section ([docs.rs](https://docs.rs/weirdnet-device-link/0.3.3)): `offer_scheme`, `is_offer`, `known_relays`, `parse_relays`, `relays_from_env` and `link_node_config`. The page version stays 0.4.1, the newest release.

Checks run: `python3 tool/check_crates.py --strict` (30 of 30).

Not tested: no example was rebuilt; the guide's snippets are prose only.

Deployed: merged to main in `c5e79be` after weirdnet-device-link 0.3.3 was on [crates.io](https://crates.io/crates/weirdnet-device-link/0.3.3) and [docs.rs](https://docs.rs/weirdnet-device-link/0.3.3); the live page shows the 0.3.3 section and the home page still lists 30 crates.

What's left and next: nothing for this release.

## 2026-11-22: weirdnet-themes 0.2.0, weirdnet-mcp 0.6.1

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/themes.rs`, `tool/examples/mcp.rs`, `tool/examples/examples.toml`, `lib/content/examples.dart`): the [weirdnet-themes](https://net.weirdbrains.com/crates/themes) page shows 0.2.0 ([docs.rs](https://docs.rs/weirdnet-themes/0.2.0), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-themes/blob/main/CHANGELOG.md)): the Bragi built-in, optional roles and their derived colours, NO_COLOR and `ColorDepth::None`, the terminal's own background in 16 colours, `UserDir` and the editor/switcher helpers, opt-in light/dark probes, and a "Moving to 0.2.0" section. The [weirdnet-mcp](https://net.weirdbrains.com/crates/mcp) page shows 0.6.1 ([docs.rs](https://docs.rs/weirdnet-mcp/0.6.1), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-mcp/blob/main/CHANGELOG.md)) with prompts and a "Moving to 0.6.1" section. Both examples were rewritten for the new APIs.

Checks run: `python3 tool/check_crates.py --strict`, `dart analyze`, `jaspr build`; the themes and mcp examples were built and run against the published crates.

Not tested: the other examples were not rebuilt.

What's left and next: nothing for these releases.

## 2026-11-21: weirdnet-mcp 0.6.0

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`, `tool/examples/mcp.rs`, `tool/examples/examples.toml`, `lib/content/examples.dart`): the [weirdnet-mcp](https://net.weirdbrains.com/crates/mcp) page shows 0.6.0 ([docs.rs](https://docs.rs/weirdnet-mcp/0.6.0), [CHANGELOG](https://github.com/WeirdBrains/weirdnet-mcp/blob/main/CHANGELOG.md)) with [MCP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) support alongside the older protocol versions: `Tools::call_async`, object, enum, array and anyOf parameter schemas, resources, image and audio tool results, the `stdio-server` serve loop, and the `http-server`/`axum` route helper with bearer auth and Host/Origin checks. The guide has a "Serving it (0.6.0)" section and a "Moving to 0.6.0" migration section (`ParamType` is `#[non_exhaustive]`; `match` arms need a wildcard). The notes say 0.1.0 and 0.2.0 to 0.5.1 are yanked; 0.1.1 is live. The weirdnet-agent page no longer pins a weirdnet-mcp version in prose. The example now uses an enum parameter and a `call_async` image tool.

Checks run: `python3 tool/check_crates.py --strict` (30 of 30), `dart analyze`, `jaspr build`; the mcp example was built and run against weirdnet-mcp 0.6.0 from crates.io.

Not tested: the other examples were not rebuilt; the stdio and HTTP serving snippets in the guide are not compiled by the example harness.

What's left and next: nothing for this release.

## 2026-11-21: weirdnet-plugin 0.1.1, weirdnet-code-spaces 0.1.2

What changed (`lib/content/crates.dart`, `tool/examples/examples.toml`, `lib/content/examples.dart`): the [weirdnet-plugin](https://net.weirdbrains.com/crates/plugin) page shows 0.1.1 (SDK version 0.1.1) and the [weirdnet-code-spaces](https://net.weirdbrains.com/crates/code-spaces) page shows 0.1.2, which bundles that SDK. weirdnet-plugin 0.1.0 is yanked.

Checks run: `python3 tool/check_crates.py --strict`, `dart analyze`, `jaspr build`.

Not tested: the two examples were not rebuilt.

What's left and next: nothing for these releases.

## 2026-11-21: republished crate versions

What changed (`lib/content/crates.dart`, `tool/examples/examples.toml`, `lib/content/examples.dart`): every crate page shows the newest version on [crates.io](https://crates.io/search?q=weirdnet) after the public-content patch releases: weirdnet-net 0.8.2, weirdnet-relay 0.6.1, weirdnet-keys 0.1.2, weirdnet-storage 0.1.1, weirdnet-update 0.2.2, weirdnet-accounts 0.1.1, weirdnet-alerts 0.2.1, weirdnet-code-spaces 0.1.1, weirdnet-pipelines 0.1.1, weirdnet-rules 0.1.1, weirdnet-render 0.1.1, weirdnet-themes 0.1.1, weirdnet-text 0.1.1, weirdnet-push 0.1.1, weirdnet-device-link 0.4.1, weirdnet-access 0.1.2, weirdnet-schemes 0.1.1, weirdnetctl 0.1.1 and weirdnet-ext, weirdnet-ext-proto and weirdnet-ext-sdk 0.1.1. These releases change package metadata and docs only, so no guide text changed. Earlier versions are yanked.

Checks run: `python3 tool/check_crates.py --strict`, `dart analyze`, `jaspr build`; the weirdnet-keys example was built against 0.1.2.

Not tested: the other examples were not rebuilt; the new versions change package metadata and docs only.

What's left and next: nothing for these releases.

## 2026-11-21: weirdnet-model 0.5.1, weirdnet-alerts 0.2.0, weirdnet-backends 0.3.0

What changed (`lib/content/crates.dart`, `lib/content/guides.dart`):

- [weirdnet-model](https://net.weirdbrains.com/crates/model) 0.5.1: Hub search and split GGUFs (`hf::Hub`), `fit`, `HfToken`, `download_parts`, listing and removing models; a "Find a model that fits (0.5.1)" guide section; the example takes `"0.5"`; the `agent` feature line lists every weirdnet-agent requirement.
- [weirdnet-backends](https://net.weirdbrains.com/crates/backends) 0.3.0: `/weirdnet-backends/models/1` and `Supervisor::add_model`/`remove_model`; the breaking change (weirdnet-model 0.5.1 required, 0.4 dropped) in the notes; a "Managing models (0.3.0)" guide section; the example takes `"0.3"`.
- [weirdnet-alerts](https://net.weirdbrains.com/crates/alerts) 0.2.0: the `backends` feature takes weirdnet-backends 0.2 or 0.3 (breaking for that feature), `engine.removed`; the example takes `"0.2"`. Dropped a not-yet-supported note (public pages list no gaps).

Content comes from each crate's README, CHANGELOG and source at its release tag.

Checks run: `dart analyze` (no issues); `python3 tool/check_crates.py --strict` (30 crates on crates.io, 30 on the site, no stale versions); `jaspr build --sitemap-domain https://net.weirdbrains.com`; the built pages link crates.io and docs.rs for the new versions.

Not tested: `tool/examples/examples.toml` has no entries for these three crates, so their examples are not compiled by the site.

What's left and next: nothing for these releases.
