# Checklist: fs-sound

Idea: sound = a program description (zero code: Forms + manifest + texts + sample data) over fs-module-sound. Slice S1 = list and one sound work, read only.

These are the open items for this repo.

- [ ] MB-7: fs-module-sound has a body (kind `SoundWork`, medium sound, Opus/FLAC, catalog with `sound.list`/`sound.get` and the forms `rows` and `single-record`): until then the blueprint names PLANNED keys and nothing runs; confirm or fix the keys and the contract range in `scaffold.toml` and `forms/S1-library.toml` against its catalog, then pin its tag
- [ ] Sample data: open-media sources with their licences, defined once in the module sound; then replace the `[sample]` block by a `[[sample.set]]` pointing to it (research notes: `.scratch/c6/area-sound.md`)
- [ ] Playing: a player component of the media chain (not built, no rev); this program shows works but plays nothing until it exists (owner: components)
- [ ] Check the forms against the real block catalog (blocks `list`, `detail-page`, `empty-state`, `partial-notice`) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] fs-blueprint catalog knows the module `sound` and the capability `sound` (owner: c1)
- [ ] The program opens as the command `fs-sound`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [x] licence files like the sibling repos (2026-12-15)

Prepared with the help of an AI assistant (Claude).
- [ ] The `[[message]]` rows at the end of forms/S1-library.toml copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (owner: forms)
- [ ] The window opens on the real host with the list as `grid`, a generated sample (lorem ipsum) and the scope `urn:fs-sample:single-record@1.3.0:1` for the detail page. Take the module's own sample scope and rows once fs-module-sound ships a sample; the side column is narrow for the grid (a layout card for the frame, owner: components)
- [ ] No package yet (16.12.2026): the module repo fs-module-sound holds only README and CHECKLIST (no code, no tag), and the tool's blueprint catalog (fs-tool-release crates/fs-blueprint/catalog/fs.toml) has no module `sound`. First steps: (1) build the module (a library crate on the sound standard, then a service crate like fs-table-service), tag it with its release caller and metainfo.xml (as fs-module-table v0.0.3); (2) add the module `sound` to the catalog (repo, crate) and take its tag; (3) then here: `[contract]` and `[ci]` blocks (a file id and the tool sha of the callers), `starter_min` 0.7.0, a `release.yml` caller (copy fs-data's, `actions: read`), version bump, CHANGELOG, the dry run `fs-blueprint check --repo .` and `package rpm scaffold.toml` at the pinned tool sha (owner: c7)
- [ ] The capability `sound` is in interfaces 0.7.4 and in the tool catalog (branch catalog-sound); the program scaffold uses it already
- [ ] The empty view says why and offers its first step as an action: today text only; no create command fits yet (whiteboard: placing needs a card to place; marketplace and sound: the module is missing).
- [ ] 21.12. Base sound library fs-sound-base (formerly fs-sounds, renamed 30.11.): match loudness, move the check script to Rust, no tag or release yet (all sounds ship as RPM; data repo name may change, question 79)
- [ ] 21.12. Check sound forms against block catalog · Check the forms against the real block catalog and run the starter with sample data
- [ ] 21.12. Contract and CI blocks in the sound manifest · Add the contract and CI blocks once the module contract has an id and the CI pin is chosen
- [ ] 21.12. Empty view offers first step as action · The empty view says why it is empty, but its first step is text only; no create command fits yet
- [ ] 21.12. Message rows for sound texts · The message rows at the end of the forms file copy the text files so the window shows words; delete them when the host reads text objects (started)
- [ ] 21.12. No tag before catalog · the sound program gets no tag before the catalog entry for its module
- [ ] 21.12. Own sound names: the naming spec uses x-<binary>-<name>, so our names become x-freesynergy-<name>, listed as "no standard" in the events file; differs from ADR 0074 section 7, so an addendum and a proposal to upstream for missing names are needed
- [ ] 21.12. Sound base follow-ups: an unreadable theme index file silently hides the theme; directory names are not checked; empty or relative XDG variables; and the core index reader must not pull the UI library
- [ ] 21.12. Sound base second review items: chain and lookup do not check names for unsafe paths, example with own path search, production theme source keeps origin, events file name constant
- [ ] 21.12. Sound capability in interfaces 0.7.4 · The sound capability is in the interfaces 0.7.4 and the program scaffold uses it; the tool catalog entry is on branch catalog-sound (started)
- [ ] 21.12. Sound capability in the tool catalog and release caller · the sound capability is served with interfaces 0.7.4; the tool catalog line, the contract, the caller and the release workflow are open (started)
- [ ] 21.12. Sound playback proof: a run with a real audio device is possible only locally; the report must say "selection checked in CI, sound heard locally by <name>"
- [ ] 21.12. Sound port · Sound port later, after the motion port
- [ ] 21.12. Sound program description and module · first description (S1, b07dade0) landed; the sound module has no catalog yet and no tag until the module has a catalog (started)
- [ ] 21.12. Sound program exit code three not examined · The sound program reads ok but exits with code three; not looked at
- [ ] 21.12. Sound program not built · The sound program needs real building; queued
- [ ] 21.12. Sound runner milestone 1 in pure Rust (cpal, symphonia, mousiki, flacenc, ebur128) plus the meters form; picture shows the level and a recording into files · First working sound milestone.
- [ ] 21.12. Sound window with real sample · The window opens on the real host with the list as grid and a generated sample; take the module's own sample once it ships one
- [ ] 21.12. Windows smoke test for sound · Confirm the release caller builds the x86_64 installer and the smoke test starts it on Windows
- [ ] 21.12. Choose Opus or AV1 by numbers · Compare opus-rs, opus-decoder and craft-audio; decision 1 of the sound design is still open.
- [ ] 21.12. Make main the default branch · The default-branch change of the sound base to main is an admin setting.
- [ ] 21.12. Return the sound base to Opus · fs-sound-base was changed from Opus to Vorbis only because the decoder was missing; it returns to Opus after the decoder step.
