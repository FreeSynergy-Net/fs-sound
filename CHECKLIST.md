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
