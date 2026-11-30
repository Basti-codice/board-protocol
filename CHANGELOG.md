# Changelog

Every change to `PROTOCOL.md` gets an entry here (PROTOCOL.md §12). Entries are
document versions. Each entry states the `protocolVersion`, which changes only
by the rules in PROTOCOL.md §7.1.

## 1.0 · 2026-09-21 · protocolVersion 1

First version.

## 1.1 · 2026-09-25 · protocolVersion 1

Fixtures added, plus clarifications in `PROTOCOL.md`. Nothing changes on the
wire.

* `fixtures/`: every file of the §12 tree, plus:
  * `errors/`, one example per V1 error code not covered by the tree;
  * `resources/layout.holdRemoved.json`;
  * the photo resources;
  * `fixtures/README.md`, which describes every fixture family.
* `tools/generate_fixtures.py` generates and checks all fixtures (Python 3,
  standard library only).
* `.gitattributes`: LF for text, `*.bin` binary. `.gitignore`: `__pycache__/`.

Clarifications in `PROTOCOL.md`:

* §3: strings are sent as raw UTF-8; `\u` escapes are used only for control
  characters.
* §10.1: route text fields contain no control characters, except line feed in
  `description`.
* §12: the fixture tree shows the actual state, including `errors/`,
  `layout.holdRemoved.json`, the photos, `fixtures/README.md` and `tools/`.
  New: examples in this document are illustrative; the files in `fixtures/`
  are consistent with each other and are the reference for tests.
* The fixtures therefore use their own values instead of the example values:
  one board with one timeline of its route storage (`fixtures/README.md`,
  3.1). The script checks this.
* Appendix B: the row on `fixtures/` is removed. The `maxMessage` row now gives
  the size of the largest possible route message, about 3 350 bytes.

## 1.2 · 2026-11-29 · protocolVersion 1

Usage settings and the state of the holds can be written over BLE. Everything
is additive: `protocolVersion` stays 1 (§7.1), old apps and old boards keep
working. Not yet implemented by firmware or app.

* New capability `configure` (§7.2) and error `303 locked` (§8.3): writing
  needs a button release at the controller (§9, write protection).
* New message `0x07 setSettings` (§9.16): `name`, `roles`, `idleTimeoutS`,
  `ledsOffAfterS`. New message `0x08 setHolds` (§9.17): marks holds as changed,
  empty or filled.
* Layout (§5.1): optional field `holdPresent` per position; the grid is only an
  addressing scheme; `positions[i] = null` means the position does not exist.
* `settingsRevision` also counts changes made by an app (§5.3). A change of
  colours or holds switches the wall off, a change of name or timeouts does not.
* §5.4: a route is missing (hold gone or position empty), possibly outdated or
  ok; missing wins.
* §0 principle 4 clarified: the controller may keep frames in chain order
  internally if they are bound to `settingsRevision`.
* Clarifications: unconfigured board (§2.2, §9.4), `reset` paging (§9.10),
  token rules and check order (§8.5, §9.12–9.14), strict JSON and control
  characters (§3), `setLeds` without payload (§9.7), `xferBegin` with
  `offset = size` (§6.4), abort reason `readError` (§9.15), disconnect reason
  `setupMode` (§9.6), `105` timing (§4.6), timeouts of the new messages (§8.4).
* New messages for the wall photo upload: `0x34 photoBegin`, `0x35 photoChunk`,
  `0x36 photoEnd`, with their errors and the fixtures `uploadPhoto.jpg` and
  `uploadPreview.jpg`.  Requires the `configure` capability.
* Route states missing (red) and possibly outdated (orange) are named in §5.4.
* New error `402 storageError` (§8.3): storing a change failed, nothing changed. Used by
  `setSettings`, `setHolds` and the photo upload (§9.16 to §9.18), where `401` stays for "no space".
* `setSettings` and `setHolds` are answered `301` while a photo upload is open (§9.16, §9.17).
* Further clarifications in `PROTOCOL.md`; see the diff of this commit.
* `fixtures/`: 16 new files and `layout.holdEmpty.json`, three new
  `derived/route-warnings/` cases, `configure` in `describe`.
  `tools/generate_fixtures.py` checks them (65 checks).
