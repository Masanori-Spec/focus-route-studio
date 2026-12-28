# FocusRoute Studio — browser-verified

[Download verified ZIP](FocusRouteStudio-v0.1.0-dev.zip) · [SHA-256 sidecar](FocusRouteStudio-v0.1.0-dev.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Design and verify keyboard routes down to the receiving focus control.** A local synthetic UI design desk for independent creative and game-development teams. Nested dialogs and an opener disappearing after an action can make closure leave focus without a valid destination. FocusRoute explores explicitly declared finite scopes, visibility flags and button actions, returns representative shortest counterexample key paths and required activation paths, compares revisions and provides reproducible reviewed design evidence. An independently written native HTML dialog rehearsal interpreter consumes reviewed scenarios. This is not actual website auditing, general WCAG compliance, or a guarantee of assistive-technology usability.

**Verified deliverable.** [Official real Chromium acceptance passed](https://github.com/Masanori-Spec/focus-route-studio/actions/runs/52306142141) ([job](https://github.com/Masanori-Spec/focus-route-studio/actions/runs/52306142141/job/161764860317), commit a9945a9f6b4372ba5f43287736ae560cbbc08909). Chromium 151.0.7922.34 passed 11 checkpoints, native HTML dialog 104 modeled edges/28 states/768 actual focus-state comparisons, 56 route/language/viewport checks and 14 accessible-name views, actual IndexedDB restoration/conflict and independently verified downloads, zero external attempts/sends/page errors. Manual screenshot inspection, physical phones, other browsers, real screen readers and general WCAG conformity remain unverified.

The distribution remains the exact successful archive (filename and embedded version remain v0.1.0-dev), unchanged: 92,786 bytes, SHA-256 7c32980ab1599955730eab3ca064d6dffa84112861cc1821f4572e8f92a49dd7, 51 manifest entries. Embedded preview-era documentation/evidence is preserved as historical; the actual CI pass is documented here and in the linked run. No rename, rebuild or distinct version is claimed.

## Start

Python 3.10+ and a browser, Node 20+ for tests. No runtime packages, external assets, live services, accounts or API keys.

    python3 tools/serve.py

Open http://127.0.0.1:8770/. Local HTTP; file:// unsupported, Japanese default/English switch. Storage is profile/origin-specific.

## Complete synthetic tile editor scenario

1. Overview → acknowledge replacing model → Load broken demo. Three scopes: main → editor → details-dialog, two visibility flags, nine activation goals. Both editor and detail openers can disappear during the active dialog.
2. Graph BLOCKED: 16 states, 62 inspected transitions, ten rejected, four distinct issues (two missing restoration targets and two unreachable activations). One shortest witness: Enter → Shift+Tab → Enter → Escape. The logical opener disappeared with no parent fallback. Replay both witnesses in transient model rehearsal. Diagnostics may be downloaded even while blocked.
3. Pin baseline. Scopes & restoration → editor fallback summary, details-dialog fallback close-editor. If opener is still visible, restore it; use fallback only if absent. Complete model becomes MODEL_SAFE: 28 states, 104 key edges, all nine goals. Baseline diff shows two scope changes. In Controls remove the recover button's post-set focus edit and see a post-action missing focus; restore it. Dynamic initial visibility can be checked similarly.
4. Structured edit scope labels, initial focus, Tab wrap, Escape, fallback, flag initial values, button label/visibility/action noop/open/close/set and activation goals. Add/remove scopes/flags/controls in bounded complete JSON editor (duplicate keys/broken references held). Inspect state by index, graph edges and required activation paths; transient manual model rehearsal.
5. Review scope, complete graph limitations, and prototype handoff with three reasons. Reviewed proof/scenario export requires complete MODEL_SAFE and all current binding hashes. Diagnostic, reviewed packet and scenario are independently reconstructed. Reviews are model intent, not certification of real deployed implementation.
6. **prototype.html** via native rehearsal link. Choose downloaded scenario JSON, Validate → Start. Actual native dialog/buttons and independent DOM visibility/focus operations. Tab/Shift+Tab, Enter/Space, Escape. Visible observation of actual focus ID and logical stack/flags. F2 resets, Escape at root exits rehearsal. The actual CI replayed all 104 modeled edges across 28 states using keys, 768 actual focus/state comparisons and dialog accessible label assertions.
7. Settings backup, isolated restoration, previous verified snapshot, competing-tab unsaved work. Model changes stale review bindings; exact old world restoration can rebind matching reviews.

## Engineering and explicit limitations

- One root main and directed parent tree of modal scopes up to depth three, bounded controls/flags. Every control is a native button in the prototype. Visibility is always or one bool flag equality. Focus order is declared order of visible controls. Root is isolated rehearsal harness; root Escape exits test outside modeled graph.
- State = stack of scope and logical opener IDs, all flag values, current focus control ID. Tab/Shift+Tab traverses visible controls and wraps only when declared. Enter activates declared action. Escape closes modal if enabled. Open moves to visible initial; close prefers visible invoking control, else explicit valid parent fallback. Set updates a known flag and preserves focus or moves to explicit post-focus if still visible. Otherwise concrete error.
- Modeled issues: missing focus on start/open/action/close, boundary leaving scope, disabled modal Escape, no visible modal close, unreachable required activation. Visible close is a strict design contract inspired by APG recommendation, not a general WCAG rule. BFS deduplicates logical states, records all valid edges and representative shortest issue paths per code/scope/control (up to 80 displayed), goal paths and rejection counts. State/edge cap sets complete=false; known issues still BLOCKED, otherwise INCONCLUSIVE. Required goal unreachability asserted only after complete graph. A finite model needs complete declarations; no proof about omitted states or real applications.
- Independent Python tuple-state BFS reconstructs all nodes/edges/shortest paths/goals/issue evidence, baseline and review bindings, exact scenario content. Coherent graph-and-digest modifications are rejected by recompile. Hashes are consistency, not signature/authentication/encryption or correctness of authored assumptions.
- Native rehearsal loader recompiles a scenario and only accepts complete MODEL_SAFE. Its event interpreter uses native showModal/close and real visible DOM button lists, focus()/activeElement, keydown and cancel, not the modeled transition function. Model state and actual observations are compared in browser. Not a generic dialog library or scanner for real websites.
- IndexedDB readwrite atomic current+previous SHA snapshots, optimistic prior-hash collision guard, unsaved backup and reload, memory fallback if persistence fails. One pinned complete baseline, before/after hashes in bounded audit; not full historical VCS. Local data may disappear if profiles/storage cleared.

## Verified non-browser evidence

- Node17 tests: shortest opener-loss witnesses, safe graph, initial/post-action focus defects, Tab/Escape/close requirements, caps, strict refs, stale reviews, coherent scenario tamper, backup conflict and seven bilingual virtual-DOM routes/control labels.
- Independent Python: 52 synthetic packets (21 MODEL_SAFE/31 BLOCKED, 43 diagnostic/9 reviewed), 1,707 states, 6,072 checked edges, 5,845 valid edges, 138 representative issue records exactly matched. Coherent changed graph refused. Fixed-timestamp examples regenerate byte-identically.
- Six independent flags: 64 valuations × (seven root controls + two child controls) = 576 states; 64 × (7×3 + 2×4) = 1,856 modeled edges, all 14 activation goals. Independent Python parity; observed Node 23ms analysis/86ms packet, 224,702 bytes, input/device dependent.
- HTTP19 exact files plus strict CSP/referrer/DNS/content-type. Actual Chromium passed all 11 checkpoints: blocked model/shortest witness, both fallback fixes, dynamic initial-focus/disappearing-control defects and fixes, strict declaration/draft, all reviews and actual downloaded proofs plus independent Python and coherent hash rewrite refusal, actual independent native prototype coverage of all 104 edges/28 states with 768 focus/state comparisons and accessible labels, Space and root exit, tampered scenario refusal, stale rebind, actual IndexedDB recovery and conflict, 56 responsive checks (320/390/768/1440×7×2; root overflow visible and content width matches), 14 accessible-name views and keyboard-accessible table region, 576-state/1856-edge/14-goal browser packet independently checked. Browser measured 10ms analysis/28ms packet, 224,702 bytes on this synthetic fixture, no speed guarantee. Zero external attempts, sends or page errors.

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked-packet.json examples/safe-unreviewed.json examples/reviewed-packet.json
    python3 tools/check_http.py

Actual official Chromium already installed:

    FOCUSROUTE_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/focusroute-browser

[Prepared official standard free CI](.github/workflows/browser-ci.yml): public repository only, Ubuntu24.04, contents:read, 20-min timeout, no caches/artifact uploads/paid runner. Exact development ZIP SHA, source manifest and outer/embedded workflow verified before test. Full actual browser acceptance passed in the linked run.

## Scope

Synthetic, nonconfidential/nonpersonal symbolic UI only. Up to 6 scopes, depth3, 6 flags, 30 controls, 30 goals, 4,000 states/20,000 checked edges, 80 representative issues, 2,000 audit records, 128 KiB declaration JSON, 4 MiB backup, 12 MiB packet. No arbitrary HTML/CSS/JS execution/import, production sites, actual customer data, browser chrome, arbitrary keyboard shortcuts, forms, mouse/touch behavior, full screen-reader behavior, contrast, reading order, all WCAG or legal compliance. The model omits asynchronous races, non-button widgets, dynamic DOM order, custom keyboard behavior and other actual implementation details. Separate real human-centered accessibility testing is necessary. No business demand, WTP or universal standards claim.

Primary sources and differences (ZIP: FocusRouteStudio/docs/PRIMARY-SOURCES.md) · Architecture (ZIP: FocusRouteStudio/docs/ARCHITECTURE.md) · Browser acceptance methodology (ZIP: FocusRouteStudio/docs/CI-BROWSER-GATE.md) · Blocked example (ZIP: FocusRouteStudio/examples/blocked-packet.json) · Model-safe scenario (ZIP: FocusRouteStudio/examples/scenario.json)
