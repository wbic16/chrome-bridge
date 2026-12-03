# Driving Will's Browser Without Meta's Extension Bar — Options Evaluation

**Date:** 2026-12-01 (EE ~2045) · **Status:** evaluation only — nothing built
**Question:** Penelope may drive Will's Chrome (he's fine with that), but he hates the
extra bar Meta's Muse extension puts on screen. Meta's extension is signed and pairs
only with Meta's backend, so modifying it is out. What are the real alternatives?

## The load-bearing fact: which bar is it?

The bar Will hates — *"<name> started debugging this browser"* — is **Chrome's own
infobar**, not Meta UI. Chrome shows it on **every tab** whenever **any** extension
attaches through the `chrome.debugger` API (the Chrome DevTools Protocol). It is
hard-coded in Chromium as a security notice; no extension API can dismiss or suppress
it, and clicking **Cancel** detaches the debugger. Meta's extension drives pages via
`chrome.debugger`, so the bar appears — and *any* replacement that also uses
`chrome.debugger` gets the identical bar. This single fact shapes every option below.

Verified corollaries:

- **`--silent-debugger-extension-api`** (launch flag) suppresses that infobar for all
  extension debugger sessions. It is read once at Chrome startup; Chrome must be
  launched with it every time (a modified shortcut/launcher). It weakens a real
  protection: with the flag set, *any* installed extension holding the `debugger`
  permission can attach silently. (Multiple independent sources, incl. guides written
  specifically about the Muse extension's banner; UiPath's enterprise docs.)
- **`--disable-infobars` is dead.** Chrome dropped support in Chrome 76; in headed
  Chrome it is silently ignored (it only counts in headless / Chrome for Testing
  builds). The separate *"Chrome is being controlled by automated test software"* bar
  is triggered by the `--enable-automation` switch (WebDriver adds it); excluding
  that switch removes that bar — plain CDP connections don't add it.
- **Chrome 136+ (Apr 2025): `--remote-debugging-port` is ignored on the default
  user-data-dir.** Remote debugging now requires a non-default `--user-data-dir`
  (which uses a different encryption key — the change exists because infostealers
  were abusing debug ports to steal cookies). Edge has picked up the same behavior.
  Consequence: you cannot CDP-drive Will's everyday profile by flag anymore, period.
- **Chrome 144+** adds a sanctioned path to the real profile: enable remote debugging
  at `chrome://inspect/#remote-debugging`, after which clients connect to the
  browser-level socket (discovered via the `DevToolsActivePort` file) — but **every
  connection pops an "Allow remote debugging?" dialog Will must click**, and at least
  one practitioner doc reports the automation banner showing while attached.
- Some enterprise write-ups claim force-installed extensions (ExtensionInstallForcelist
  policy) don't trigger the debugger banner; other sources say only "in some
  scenarios." **Unverified** — do not plan around it without a local test.

## Capability primer (the three ways to touch a page)

| Capability | Content scripts / `chrome.scripting` | `chrome.debugger` (CDP) | Remote CDP / WebDriver BiDi (separate browser) |
|---|---|---|---|
| Read page, extract DOM/text | ✅ | ✅ | ✅ |
| Navigate, open/close tabs | ✅ (`chrome.tabs`) | ✅ | ✅ |
| Click buttons/links | ✅ handlers fire | ✅ trusted | ✅ trusted |
| Type into normal form fields | ✅ (set value + dispatch `input`/`change`; React needs the native-setter trick) | ✅ real keystrokes | ✅ real keystrokes |
| Rich editors, canvas apps, drag-and-drop | ⚠️ hit-or-miss | ✅ mostly | ✅ mostly |
| Event trust (`event.isTrusted`) | ❌ synthetic events are `isTrusted=false` | ✅ CDP `Input` events are trusted | ✅ trusted |
| Screenshots | ⚠️ visible viewport only (`chrome.tabs.captureVisibleTab`) | ✅ incl. full-page | ✅ incl. full-page |
| File upload | ❌/⚠️ cannot set real file paths; synthetic `File` via `DataTransfer` sometimes works, janky | ✅ `DOM.setFileInputFiles` | ✅ |
| Console/network visibility | ❌ | ✅ | ✅ |
| CAPTCHAs (reCAPTCHA/hCaptcha) | ❌ distrusted; also out of scope to solve automatically | ⚠️ trusted input helps mechanics, challenges still gate | ⚠️ same |
| Chrome UI / browser dialogs / other extensions' pages | ❌ | ⚠️ partial | ⚠️ partial |
| Bar shown | **None, ever** | **Debugger infobar** (unless launch flag) | None on Will's own browser (different browser/process) |

---

## Option 1 — Home-built extension in Will's existing Chrome profile

**Shape:** An MV3 extension we write (Golden Thread precedent: built in an evening,
sideloaded unpacked from `wbic16/wavefront`), installed in Will's real profile, so it
sees his real signed-in tabs. It talks to Penelope through a bridge: a **native
messaging host** (small program Chrome launches; stdio JSON) that holds a persistent
**WebSocket out to a daemon** reachable over Tailscale (on his machine or a ranch
node), which Penelope's tools connect to. The native-host pattern matters because
MV3 service workers are killed when idle; the native port is the durable channel.

**Two sub-variants, and the difference is the whole ballgame:**

- **1a — Content-script driving (no `debugger` permission).** Uses `chrome.tabs`,
  `chrome.scripting`, content scripts. **No bar, ever** — nothing attaches a
  debugger. Covers the large majority of real tasks: reading pages, navigating,
  clicking, filling ordinary forms, extracting data, viewport screenshots.
  Ceiling: synthetic events are `isTrusted=false` (most sites accept them; some
  flows — finicky editors, drag interactions, some payment/auth widgets — resist),
  file upload is weak, no full-page screenshots, no console/network view.
- **1b — `chrome.debugger` driving.** Full CDP power inside his real profile:
  trusted input, uploads, full-page shots. **But the bar returns** — identical to
  Meta's — unless Chrome is launched with `--silent-debugger-extension-api`
  (see Option 4), at which point 1b's remaining advantage over Option 4 is
  sovereignty, bought with a full build.

**Effort:** 1a MVP ≈ 40–70 EE (extension + native host + WS daemon + Penelope-side
tool surface); hardened (auth, reconnect, tab bookkeeping, update path) ≈ +80–120 EE.
1b adds little build (~+10 EE) but inherits Option 4's launch discipline.

**Gains:** his sign-ins, his real tabs, zero Meta involvement, we own the code and
the audit trail. **Losses:** capability ceiling (1a) or the bar/flag bargain (1b);
sideloaded unpacked extensions show a "developer mode" nag surface and don't
auto-update — updates are a manual pull-and-reload.

**Security exposure — stated plainly:** an extension with broad host permissions
plus a native messaging host is, in effect, **a remote-control implant in his
signed-in browser**: whoever compromises the bridge daemon, the WS channel, or the
extension's update path can read and act inside every logged-in session he has.
Mitigations are mandatory, not optional: per-install pairing token, daemon bound to
loopback/Tailscale only, commands authenticated, host permissions scoped as narrowly
as the work allows, and the kill switch is one click (disable extension). Meta's
extension is a signed, store-reviewed package from a known vendor; ours is
self-reviewed only — the trust moves from Meta to us, it does not disappear.

**Maintenance:** ours to carry — Chrome MV3/platform changes, bridge uptime,
extension reloads after edits. Moderate, ongoing, forever.

## Option 2 — A dedicated "Penelope browser" on Will's machine

**Shape:** A second browser/profile that exists only for Penelope: Chrome (or Chrome
for Testing / Chromium / Edge / Firefox) launched with a non-default
`--user-data-dir` and `--remote-debugging-port` (localhost), driven over CDP (or
WebDriver BiDi for Firefox) by a client on his machine relaying over Tailscale.
Runs side-by-side with his daily Chrome as a separate process. Because Chrome 136
*requires* a non-default data dir for the debug port, this is the shape Google now
sanctions for automation. No `--enable-automation` switch → no automation bar; and
in any case **no bar ever appears on Will's own browsing** — it's a different
browser window he can ignore, park on another desktop, or watch.

**Effort:** ≈ 10–25 EE to stand up with existing-class tooling (launcher script,
CDP client wiring, Tailscale relay). The real cost is not build time — it's
**login time**: every site Penelope must use needs its own sign-in in this profile,
some with 2FA ceremonies, and sessions expire independently.

**Gains:** full trusted automation (uploads, screenshots, console/network), total
separation from his daily browsing, easy revocation (kill the process/profile).
**Losses:** **no access to Will's existing sign-ins** — the one thing his Chrome
uniquely offers. Anything account-bound to his daily profile (the reason the Meta
extension gets used at all) still can't be done here. Two browsers to keep updated
and fed with logins.

**Security:** the CDP port is god-mode for that profile — bind to loopback only and
reach it through a Tailscale/SSH relay, never `--remote-debugging-address=0.0.0.0`
bare. Blast radius is limited to the dedicated profile's logins, which is the
option's quiet virtue.

**Maintenance:** low-moderate; profile hygiene and re-logins as sessions rot.

## Option 3 — Status quo (adopted tonight)

Cloud browser by default; Meta's extension only when a task genuinely needs Will's
signed-in Chrome. **Effort:** 0 EE. **Gains:** nothing to build or maintain; Meta
carries the security and update burden; full capability when used. **Losses:** the
bar is there every time the extension engages — the exact thing Will hates — plus
dependence on Meta's backend and pairing. This is the floor every other option must
beat, and it remains the fallback regardless.

## Option 4 — Keep Meta's extension; silence the bar at launch

**Shape:** No new software. Add `--silent-debugger-extension-api` to how Chrome
launches on Will's machine (edited shortcut / small launcher; Chrome fully quit
first, and always launched that way — a flagless launch brings the bar back). The
flag suppresses the debugger infobar for **all** extension debugger sessions,
including Meta's — the bar Will hates is Chrome's, so this removes it without
touching the signed extension or Meta's backend pairing.

**Effort:** ≈ 2–5 EE (set up launcher, verify the bar is gone with the Meta
extension attached, write down the launch rule).

**Gains:** the bar is gone, tonight-class effort, keeps his sign-ins and Meta's
full capability, nothing of ours to maintain. **Losses, plainly:** the flag
silences the warning for **every** extension with the `debugger` permission, not
just Meta's — the infobar exists to announce "something has deep control of your
browser," and this opts out of being told. It also adds launch discipline: Chrome
opened the wrong way (taskbar pin, a link from another app before Chrome is
running) comes up flagless and the bar returns until a flagged relaunch. Windows
shortcut hygiene is a recurring small tax, and a future Chrome version could
retire the flag.

**Security:** no new attack surface of ours; a real, bounded weakening of a
Chrome safety signal on his machine. Mitigation: keep the set of installed
extensions with `debugger` permission at exactly one (Meta's), and audit it
occasionally.

## Option 5 — Chrome 144's built-in remote debugging of his real profile

**Shape:** No extension at all: Will enables `chrome://inspect/#remote-debugging`
once; a small local CDP client (chrome-devtools-mcp class, or hand-rolled) connects
to the browser-level socket via `DevToolsActivePort`. **Effort:** ≈ 15–30 EE.
**Why it ranks last despite being the "official" path:** every new connection pops
an **Allow remote debugging?** dialog Will must click — a recurring interruption
arguably worse than the bar — the endpoint is browser-socket-only with a random
port (more client plumbing), and practitioner reports say the automation banner
shows while attached anyway. It trades a persistent bar for a repeated modal and
possibly keeps a bar too. Not recommended unless the dialog behavior changes.

*(Also checked and dismissed: `--disable-infobars` — dead since Chrome 76;
enterprise policy `CommandLineFlagSecurityWarningsEnabled` — hides bad-flag
warnings, not the debugger infobar; force-install policy suppressing the banner —
unverified, would need a local experiment before any reliance.)*

---

## Ranking

1. **Option 4 — `--silent-debugger-extension-api` + Meta extension.** Near-zero
   build, removes the actual annoyance, keeps sign-ins and capability. Do this
   first; it also de-risks everything else by making the fallback painless.
2. **Option 1a — Home-built content-script extension + native-messaging bridge.**
   The sovereign end-state: his profile, his sign-ins, no bar ever, no Meta. Build
   it when the capability ceiling (no trusted input, weak uploads) is acceptable
   for the bulk of work — and keep Option 4 for the tasks that hit the ceiling.
3. **Option 2 — Dedicated Penelope browser.** Best separation and full power, but
   it cannot touch his existing sign-ins, which is most of why his browser matters.
   Right answer for heavy, repeatable automation on a small set of sites.
4. **Option 3 — Status quo.** The fallback; already in force.
5. **Options 1b / 5 — Debugger-in-his-profile without the flag, or Chrome 144
   auto-connect.** Both reintroduce a bar or a per-connection dialog; dominated.

## The decisive trade-off

**The bar is Chrome's receipt for debugger-grade power over the profile that holds
all of Will's logins.** Every route picks two of three: **silence, full capability,
his signed-in profile.** The launch flag buys silence + capability + his profile by
muting the receipt for everyone; the content-script extension buys silence + his
profile by capping the power; the dedicated browser buys silence + capability by
leaving his profile out of it. There is no fourth corner — the choice is only
about which leg to give up, and Option 4 gives up the least for the work we
actually do today.
