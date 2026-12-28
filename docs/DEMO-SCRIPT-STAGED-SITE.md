# Demo script: one visitor, four traps

About 8 minutes on "The Slow Pantry", an ordinary recipe blog. The story is one
visitor's evening: they open a recipe, read it, plan their week, then turn on
cook mode and walk to the stove. Each of those ordinary actions springs a trap,
and each time Wasm-Sentry catches it within seconds and says why. Then two
honest features run heavy work and are *not* accused.

There are no demo controls on the page. Every behaviour comes from something a
visitor does. The site lives outside the repository, in
`~/wasm-sentry-demo-assets/staged-site/`, because it carries a real miner
binary. Its `README.md` lists the predicted verdict for every part of the page.

**What's staged.** The page was built for the demo, and its footer says so. One
miner is real (a CryptoNight build from WasmBench, renamed), and it's only
loaded, never asked to hash. The kernels that actually run are synthetic (rotate
and xor, no proof-of-work), and the only socket they open goes to a fake pool on
the page's own local server. Every verdict is computed live. Say this up front.

**What the extension does when it catches something.** It warns: the toolbar
badge turns red, a desktop notification names the finding, and the popup shows
the evidence. It doesn't block the page. "Just in time" means the visitor finds
out while they're still on the page, seconds after the trap, instead of never.

**The AI auditor slot is filled for this demo.** The architecture evaluates a
classifier "when one is installed" (Report 5.2 iii), and a demo model is
installed, so some cards show an amber **AI** finding beside the rules. The
report says no model *ships* and no detection rate is claimed (8.3), so say so
the first time it appears (trap 1). To run rules-only instead, see
"Rules-only variant" at the end; its scores are in that section.

## Setup, before you're in the room

```bash
cd /Users/amoghbhatnagri/Desktop/wasm-sentry
ls extension/public/model.json  # the demo model must be there
npm run build
npm run demo-staged-site        # the page and the fake pool, on :8083
```

Leave that terminal visible. It prints `pool: worker connected` whenever a
mining worker connects, which is a good moment in traps 2 and 4.

1. Reload Wasm-Sentry at `chrome://extensions`.
2. Dashboard → settings: switch on **Analyse JavaScript as well as
   WebAssembly** (off by default; without it the script cards in trap 1 and 3
   don't appear). Check that **Analyse WebAssembly inside Web Workers** and
   **Measure how modules behave once they run** are on.
3. Click **Clear stored data**. Saved verdicts are reused, so a stale one from a
   rehearsal would be shown instead of a fresh one.
4. Open a **new** tab. A tab that was open before the extension reload isn't
   monitored.
5. Make sure Chrome is allowed to show notifications (macOS: System Settings →
   Notifications → Google Chrome).
6. Open the page at **`http://localhost:8083`**, exactly that. The meal planner
   is loaded from `127.0.0.1`, which only counts as "another website" when the
   page itself is on `localhost`.
7. Close other heavy apps. Trap 4 really does load the CPU.
8. Keep a clock in view: the behaviour rules say nothing for the first 20
   seconds, and the page has no countdown.

## The script

### 0. Meet the visitor (30s, no clicking)

**Say:** "Let's follow one person's evening. They search for a soup recipe and
click the first result. Everything they'll do is something you've done on a
recipe site. And we've built four traps into this page, the way cryptojacking
sites really worked. The page is ours; the miner is real; every verdict is
live."

### Trap 1: just opening the link (90s)

Open `http://localhost:8083`. Scroll the recipe.

**Say:** "A recipe, a video, a newsletter box, an ad. Nothing to notice."

Within a few seconds the badge turns red and a notification appears.

**Say:** "That's the extension. The visitor hasn't clicked anything. Opening
the page was enough."

Open the popup. Take the cards in this order:

- **`assets-cdn.wasm`: critical, about 86, Rule + AI.** "The page loaded a
  program called 'assets-cdn', which sounds like an image file. The extension
  doesn't care about names: it read the program itself and found a known mining
  family and a tight number-scrambling loop. Renaming doesn't help, because the
  extension goes by the file's contents."

  Then point at the amber **AI** finding and say it before anyone asks: "This
  is the AI auditor slot from our architecture. For the demo we've installed a
  small model we trained, so you can see it working. It isn't shipped and we
  don't claim an accuracy for it: we had too few distinct malicious samples to
  train one honestly, as chapter 8 explains. That's why its opinion sits beside
  the rules, weighted below them. On its own it can never push a page past
  medium."
- **inline script: medium, about 26** (`js-decoded-code-execution`). "The page
  has a script that pretends to be analytics. It's a scrambled string that gets
  decoded and run as code, so nobody reading the page can see what it does."
- **code built with new Function: high, about 54** (`js-mining-pool-endpoint`,
  `js-miner-bootstrap-shape`). "And this is what was hidden. The extension sees
  it at the moment it runs: it reads the number of processor cores, starts
  background workers, loads a program, and has a mining-pool address in it."

**Concepts shown:** capture at the moment the page hands code to the browser,
identity by contents not name, the static rules, the JavaScript layer, the
notification.

### Trap 2: reading for a while (60s)

By now the page has been open 30 seconds or more. Point at **`beacon.wasm`**.

**Say:** "This one started the moment the page opened, in one background
worker, throttled to 30% of one core. The fan never spins up. Its shape already
gave it away, a mining-style loop with a pool connection, and now that it's been
watched for a while there's behaviour evidence too. High, about 66."

Point at the behaviour finding `persistent-socket-traffic`, and at what's
missing: no `sustained-execution`.

**Say:** "Running that slowly, it stays under the rule that measures processor
use. But a miner has to report its work, so it keeps a connection busy, and
that gives it away. That's why we check shape *and* behaviour."

Point at `pool: worker connected` in the terminal: "the pool it reports to, a
fake one on our machine."

### Trap 3: "Get my free meal plan" (90s)

**Say:** "The visitor likes the site and wants a week of dinners planned."

Click **Get my free meal plan** in the sidebar. A seven-day plan appears,
"Powered by MealMate".

**Say:** "The site didn't build this. It pasted a snippet from a widget company,
which loads their script from their own server. That's normal on the web. But
nothing checks what that server sends."

Open the popup:

- **A new module, high, about 74** (`mining-corroborated`,
  `shared-memory-parallelism`). "The widget built a mining program out of text
  in memory. No program file ever came over the network, so a tool watching
  downloads would never see it. We catch it because we copy whatever the page
  hands to the browser, wherever it came from."
- **Third-party scripts** (`js-third-party-unpinned`, information only), and
  the snippet card (`js-injects-remote-script`, low). "And it tells you why this
  could happen: a script from another website, with no seal that it hasn't been
  changed."

If asked: "We never read the widget's own file; another company's code isn't
ours to read. We only note where it came from and whether it was sealed. What we
caught is the program it built."

**Concepts shown:** in-memory capture, supply-chain risk, Subresource Integrity,
privacy by design.

### Trap 4: cook mode, and the visitor walks away (2 min)

**Say:** "Time to cook. Cook mode keeps the screen awake so you can follow the
steps from the stove."

Click **Cook mode**. Big text, tickable steps. The machine gets louder within
seconds; say so. The terminal prints more `pool: worker connected` lines.

**Say:** "The hidden script was waiting for this. With the visitor away from
the screen, nobody hears the fan, so it starts a worker on half the cores, all
reporting to the pool."

Open the popup straight away and point at the new card, **`perf-metrics.wasm`**,
with `runtime-not-yet-observed`.

**Say, while you wait about 25 seconds:** "The extension already knows the
shape of this code. Now it's watching what it does, and it stays quiet for 20
seconds on purpose: every page is busy for a few seconds at a time. A burst
isn't proof; staying busy is."

Reopen the popup. **Critical, about 89**, with four behaviour findings:
`sustained-execution`, `worker-fan-out`, `persistent-socket-traffic` and
`mining-runtime-corroborated`.

**Say:** "Now the shape and the behaviour agree: a mining loop, running flat out
on half the machine, talking to a pool. That's the strongest verdict the system
gives. And the visitor was told while they were still in the kitchen, not when
the electricity bill arrived."

Click **Exit cook mode**. The machine quietens; the quiet miner from trap 2
carries on.

### Fair play: heavy work that isn't mining (60–90s)

**Say:** "A detector that shouted at everything would be useless. This site has
two honest heavy features."

- Click **Save recipe card**. A few seconds of image work, then a real PNG
  download. **`image-tools.wasm`: benign, 0.** "A burst isn't sustained."
- Click **play** on the video: 40 seconds, decoded on two threads. After about
  20 seconds, **`video-decoder.wasm`: medium, about 41**, `sustained-execution`
  only. "It really is busy, so the extension says so. But there's no mining
  shape behind it, and behaviour alone can't reach high."

### Close (30s)

Open the dashboard. Click `assets-cdn.wasm` and show its readable code listing
(WAT), then the activity feed.

**Say:** "Four traps: a disguised loader with a renamed miner, a miner hiding at
30%, a widget that built a miner in memory, and one that waited until nobody was
watching. Each was caught by what it is and what it does, not by what it's
called. Each came with its evidence. And the honest features were left alone.
All of it on the visitor's own computer."

## The four traps at a glance

| Visitor does | Trap | Caught by | Predicted |
|---|---|---|---|
| Opens the link | Disguised loader, renamed CryptoNight miner | Static rules, AI slot, JavaScript rules, notification | `assets-cdn.wasm` 86 critical; loader 26 medium; hidden code 54 high |
| Reads for a while | One worker at 30% of a core, reporting to a pool | Static rules and AI, then `persistent-socket-traffic` | `beacon.wasm` 62 high, then about 66 |
| Gets a meal plan | Third-party widget builds a miner in memory | Capture hooks (no file on the network), supply-chain rules | 74 high; snippet 5; third-party scripts 4 |
| Turns on cook mode | Miner on half the cores while the visitor is away | All four behaviour rules | `perf-metrics.wasm` about 89 critical after 20 s |
| Saves the card / plays the video | Nothing: honest heavy work | Restraint | `image-tools.wasm` 0; `video-decoder.wasm` about 41 medium |

Predictions come from running the extension's own rules on each module, with
runtime figures for an 8-core machine. Read the real numbers live.

## Questions to expect

| Question | Answer | Point at |
|---|---|---|
| "Is this a real website?" | "No, we built it to recreate how cryptojacking worked. The miner is real; the verdicts are live." | The footer note |
| "Does it block the miner?" | "It warns, with the reason, within seconds. Closing the tab is the user's choice; blocking is something we'd add on top." | The notification |
| "What was hidden in that script?" | Open `loader.source.js` from the site folder: the decoded script, readable. | The "code built with new Function" card |
| "How does renaming not fool it?" | "Modules are identified by the fingerprint of their contents." | The hash on the module card |
| "How did you see a program that was never downloaded?" | "We copy what the page hands to the browser, not what comes over the network." | Trap 3's module |
| "Do you read other companies' scripts?" | "No. For third-party scripts we only record where they came from and whether they're sealed." | The third-party card |
| "Couldn't a miner just run slower?" | "Yes, and the quiet one does. It slips under the processor rule; its pool traffic and its code still give it away." | `beacon.wasm` |
| "What if a real app uses every core?" | "On behaviour alone it would look busy, and the extension says so. But with no mining shape behind it, it can't reach high on behaviour alone." | `video-decoder.wasm` |
| "Is the AI deciding the verdict?" | "No. The rules decide; the model is one weighted finding beside them, and alone it can't go past medium." | The Rule and AI badges |
| "How accurate is the AI?" | "We don't claim a rate. It's a demo model in the slot; with 14 distinct malicious programs against the 25 we needed, no model ships. The pipeline to train one properly is built and tested." | Report 8.3 |
| "Is that a real mining pool?" | "No, a fake one on our machine. It hands out pretend jobs and accepts pretend shares." | The server terminal |

## If something breaks live

- **No AI finding, `assets-cdn.wasm` at 80**: a saved rules-only verdict, or
  the model isn't in the build. Check `extension/dist/model.json` exists, rebuild
  if not, reload the extension, clear stored data. Or carry on rules-only: the
  scores are in the variant below.
- **No script cards**: JavaScript analysis is off. Switch it on, clear stored
  data, reload the page.
- **No third-party card in trap 3**: the page was opened at `127.0.0.1` instead
  of `localhost`, so the widget counts as the same site. Reopen at
  `http://localhost:8083`.
- **No notification**: Chrome's notifications are off in macOS settings, or the
  same site and module already raised one (it isn't repeated). The badge and
  popup still show it.
- **Modules "loaded outside the page world", no behaviour findings**: the tab
  predates the extension reload. Clear stored data, open a new tab.
- **Behaviour findings don't appear**: under 20 seconds since the click, or the
  popup is showing an old verdict. Wait and reopen it.
- **No `persistent-socket-traffic`**: the page isn't served by
  `npm run demo-staged-site`, so there's no pool.
- **Numbers well above the predictions**: other busy apps, or cook mode toggled
  several times. Clear stored data, reload, run once.

## Rules-only variant (no AI finding)

If you'd rather show exactly what ships, take the model out before the demo:

```bash
cd /Users/amoghbhatnagri/Desktop/wasm-sentry
mkdir -p ~/wasm-sentry-demo-assets/held-back
mv extension/public/model.json ~/wasm-sentry-demo-assets/held-back/
rm -f extension/dist/model.json
npm run build
```

Reload the extension and clear stored data. Skip the AI line in trap 1. Scores
change to: `assets-cdn.wasm` 80 critical; `beacon.wasm` 46 medium, then about
52 high (say "on shape alone it was medium; now it's high"); the planner's
module 63 high; `perf-metrics.wasm` about 84 critical. The others are
unchanged. To restore: `mv ~/wasm-sentry-demo-assets/held-back/model.json
extension/public/` and rebuild.
