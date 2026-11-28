# Validation record: publishing PEPE RUN as `peperun`

Worker-side record from 2026-11-28. These are the worker's own results and have not been
independently certified.

## 1. Scope and assumptions

- **Task:** publish an existing, already reviewed build without changing it. Source:
  `https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe` at
  commit `0e222f40d058f0462c1ec6418e987211950998fc`. The full tree at that commit is committed here
  unchanged. Files added by this delivery: `DESIGN.md`, `package-lock.json` (empty dependency
  graph, since the project has no npm dependencies), `publish/` (this record, `preview.mjs`,
  `play-check.mjs`), and a "Publishing" section appended to `README.md`. None of these is a
  build input; the rebuild after adding them reproduced the same `SHA256SUMS`.
- **Export:** `dist/`, produced by `node tools/build-site.mjs` with no arguments. It holds 71
  public files plus `SHA256SUMS`, 1,712,595 bytes in all. The entry pages are `dist/index.html`
  and `dist/web/index.html`. All URLs are relative, and the CSP is self-only.
- **Hosting:** the IMD plane pins and names the committed `dist/` after the job. This worker
  has no publishing step and did not run one. So the **post-publication checks were not run**
  (section 4).
- **Design authority:** the brief forbids redesigning, restyling, rewriting, bundling or minifying,
  and requires every built file to be unchanged. Under the guide's scope rule, design findings below
  are therefore **recorded but not fixed**. A fix would change the reviewed bytes and the
  `SHA256SUMS` hash that the publication is pinned to.

## 2. Build and integrity

| Step | Command | Result |
| --- | --- | --- |
| Fetch | `git fetch --depth 1 origin 0e222f40…` + checkout | HEAD = `0e222f40d058f0462c1ec6418e987211950998fc` |
| Build | `node tools/build-site.mjs` (Node v24.21.0, ≥22.13) | `PASS site: 71 public files, 1712595 bytes`, exit 0 |
| Verify | `cd dist && sha256sum -c SHA256SUMS` | all 71 OK |
| Hash | `sha256sum dist/SHA256SUMS` | `f30483fd0b9bfea8c13695f71b351200766b8cb1be7f1987438dfbbf2b6e531a` (matches the brief) |
| Byte count | sum of all file sizes in `dist/` | 1,712,595 |
| Rebuild in this repo after docs were added | `node tools/build-site.mjs` then `sha256sum -c` | identical hash, all 71 OK |
| Paid play closed | inspect `dist/deployments/chain-1.json` and both pages' meta tags | roles and `deployed` entries are all `null`. `peperun-api` and `peperun-swap-policy` are `""` in both pages |

**Typecheck:** the project is plain JavaScript ES modules. It has no TypeScript and no
typecheck script. As the closest equivalent, `node --check` was run on every `.mjs` file in `dist/`:
0 failures.

**Project test suites** (part of the source, run unchanged):

| Command | Result |
| --- | --- |
| `node web/tests/app/check.mjs` | 13 passed, 0 failed |
| `node web/tests/panels/check.mjs` | 18 passed, 0 failed |
| `node web/tests/session/check.mjs` | 17 passed, 0 failed |
| `node web/tests/render/check.mjs` | render check passed (14 groups) |
| `node web/tests/native/check.mjs` | PASS offline regressions ("Physical devices were not tested") |
| `node tools/test-game.mjs` | 38 tests, 38 pass, 0 fail |

`npm run check` (the whole project, including Forge/Solidity) was not run. It covers the
contracts and services, not the static site this delivery publishes.

## 3. Browser play check (pre-publication, built files served unchanged)

- **Browser:** Chromium 159.0.8154.6 (Playwright 1.x `chromium-headless-shell`), headless, Linux.
- **How:** `node publish/play-check.mjs <playwright/index.mjs> dist <outdir>`. The script serves
  `dist/` byte-for-byte from a local HTTP server inside the same command, then runs two
  profiles: **desktop 1440×900**, and **phone 390×844** (DPR 3, `isMobile`, `hasTouch`). Before the page
  loads, it injects a stub `window.ethereum` and an EIP-6963 responder that record every request.
- **Result:** 30 of 30 checks passed (15 per profile), on the final export.

| Check | Desktop | Phone |
| --- | --- | --- |
| Loads with no console error (errors and page exceptions; no warnings either) | passed | passed |
| No failed request (no request failures, no HTTP ≥400) | passed | passed |
| Only own-origin requests (no third-party host contacted) | passed | passed |
| Loading opens no wallet prompt: stub provider got 0 `request()` calls on load and after reload (the page only sends the passive EIP-6963 discovery event) | passed | passed |
| Paid play closed: empty settings; `buy-entry`, `buy-royal`, `swap-quote`, `swap-exec` disabled | passed | passed |
| Play practice and the stage on the first screen (button bottom 382 / 267px in a 900 / 844px viewport) | passed | passed |
| No horizontal overflow | passed | passed |
| Sound plays after the first press: pressing **Sound** gives `AudioContext.state = "running"` and `menu.ogg` playing (`currentTime` advancing) | passed | passed |
| Play practice starts a run (`data-phase="running"`) | passed (click) | passed (tap) |
| Jump answers input: engine `jumps` counter goes up | passed (Space) | passed (touch tap on ▲ JUMP) |
| Duck answers input: engine `ducking` true and the UI reflects it | passed (held ↓) | passed (CDP touch hold on ▼ DUCK) |
| Sound effects start during play (`AudioBufferSourceNode.start` calls) | passed | passed |
| A collision ends the run with a score: phase `dead`, overlay "30 m", "New personal best! Practice rank #1.", ranking row added | passed | passed |
| Personal best survives a reload: Best "30 m" and ranking kept from `localStorage` (`peperun.practice.v1`) | passed | passed |

Additional keyboard and entry checks (Chromium, same build):

- On load, focus is on **Play practice**. Enter starts a run. P pauses (`paused`) and focus
  returns to the primary button. Tab order: skip link → Sound → Play practice → DUCK → JUMP →
  Reset → Share → Equip Classic → Check swap status. Every control has a 3px solid
  `:focus-visible` outline.
- The second entry page `/web/` boots to `ready` and all images load.
- Hosting note: the module scripts include `.js` files (`web/js/chain/vendor/noble-hashes-1.8.0/*.js`).
  A host must serve both `.mjs` and `.js` as JavaScript. During testing, a misconfigured test server
  that served `.js` as text/plain stopped the game from booting. That was a fault in the test server,
  not the site; any standard static host serves `.js` correctly.

## 4. Post-publication checks: NOT RUN

The worker cannot publish (the plane pins and names `dist/` after this job) and cannot reach
`https://peperun.imd.site` before that happens. These checks were **not run**:
fetching the published site over HTTPS, comparing the published `SHA256SUMS` and every listed file
with the built bytes, and repeating the play check on the published URL. To run them later:

```sh
# compare published bytes with the build
base=https://peperun.imd.site
curl -fsS $base/SHA256SUMS | sha256sum        # expect f30483fd…6e531a
mkdir -p /tmp/pub && cd /tmp/pub && curl -fsS $base/SHA256SUMS -o SHA256SUMS &&
  awk '{print $2}' SHA256SUMS | while read f; do mkdir -p "$(dirname "$f")"; curl -fsS "$base/$f" -o "$f"; done &&
  sha256sum -c SHA256SUMS
# repeat the play check against the URL
node publish/play-check.mjs /path/to/playwright/index.mjs https://peperun.imd.site/ /tmp/pub-play
```

## 5. Design review (Better Interface, six domains) and design probe

**Design probe** `node .imd/reads/skills/design-critic/scripts/taste.mjs --out test/scratch/taste`
(ran with Playwright Chromium, measured at 320, 390 and 1440):
render PASS, targets PASS, contrast PASS (8 text boxes over the canvas not measured),
tracking PASS, slogans PASS, repetition PASS, copy-budget PASS, chrome PASS, motion PASS.
These failed: layout (overlap), casing, eyebrows, type-sizes, type-faces, glyphs, share. The
first screen at 390 was confirmed on the screenshot: logo, title, slogan, HUD, stage with **Play
practice**, and the DUCK/JUMP pad are all visible.

**Coverage**

| Domain | Status | What was checked |
| --- | --- | --- |
| Accessibility | Checked | Native buttons, skip link, `:focus-visible` ring seen on screenshot, keyboard start/jump/duck/pause, live regions, labelled form fields, reduced-motion rules (`practice.css:150`, `app.css:169`), target sizes (probe). **Not performed:** screen-reader session, native 200% zoom, physical devices. |
| Layout | Checked | First screen at 390/1440, 320/390/1440 overflow, desktop 2-column panels, landscape rule read from source only (not rendered). |
| Writing | Checked | Labels ("Play practice", "Sound: off/on"), local/unverified wording on practice records, the closed paid panel's states, and the rules sentence in the build's own words (`web/js/app/catalog.mjs:16`). |
| Typography | Checked | Probe type scale and faces; source sizes. |
| Colors | Checked | Probe contrast on measurable text; tokens in `practice.css:2-12`. Canvas-overlay text pairs not measured. |
| UI | Checked | Component states (pressed pad, disabled paid/ghost, dead overlay), no endless animation, flat surfaces. |

**Findings (recorded, not fixed: the brief requires the reviewed bytes unchanged)**

| # | Severity | Location | Finding | Status |
| --- | --- | --- | --- | --- |
| 1 | MEDIUM | `web/index.html:14-16` | No `og:title` or `og:image`, so shared links unfurl without a card. `media/logo/social-card.png` exists, but no page references it. This fails the acceptance item "index.html has … og:title and og:image" and the probe's `share` check. | Not fixed: adding tags changes `index.html` and the pinned `SHA256SUMS`. It needs a new reviewed build upstream. |
| 2 | MEDIUM | `web/css/practice.css:10` | `"Press Start 2P"`/`"VT323"` are named but not shipped, so visitors get their system monospace and the arcade look depends on the machine. The probe reports monospace prose in 15 notes. | Not fixed (restyle). |
| 3 | MEDIUM | `practice.css:58,86,122,129`; `app.css:157` | Very small text: 9px HUD labels, key hint and footer; 10px notes. This hurts readability on phones. | Not fixed (restyle). |
| 4 | LOW | `practice.css` (sizes 9–30px) | 9 font sizes across widths (bar: ≤6). | Not fixed. |
| 5 | LOW | `practice.css:58` | `.hud dt { text-transform: uppercase }` gives capitals in content (probe `casing`). The `eyebrows` hits are the HUD's `dt` labels above `dd` values, an intended readout rather than a kicker above a heading. | Not fixed. |
| 6 | LOW | `practice.css:48` | Chips are 36px tall, under the 44px comfortable size; 30 controls are under 44px but all meet ≥24px (probe `targets` PASS). | Not fixed. |
| 7 | LOW | `web/index.html:172` | The footer shows "Seed: —" as an em-dash placeholder before the first run. | Not fixed. |
| — | n/a | `#playfield` vs overlay | The probe's `layout` overlap comes from the canvas fallback text ("Your browser cannot draw the playfield.") boxed under the overlay. That text renders only without canvas support. **False positive.** | No action. |

**Completion:** Complete for the stated scope of pre-publication delivery, which covers
build, integrity, browser play check and review. The **publication itself and the
post-publication checks are outside this worker's reach and were not run.** Finding #1 leaves an
acceptance criterion (og tags) unmet by design of the brief.

## 6. Not tested

Firefox, Safari/WebKit and any other browser. Headed (non-headless) Chromium. Physical phones and
tablets; touch was emulated through Chromium/CDP. Listening by a person: audio was verified
only as an AudioContext state, media playback position and cue start calls, with Chromium's
`--mute-audio`. Screen readers. Native browser zoom. Slow or unreliable networks. The published URL.
