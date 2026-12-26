# Live demo script

Written for a ~9-10 minute in-person evaluation (6-7 if you skip the two
optional steps). Uses only deterministic, already-built pieces — the
testbed's fixtures have documented expected scores (see `testbed/README.md`),
so nothing here depends on the live internet. The classifier step uses a
demo model whose limits are spelled out in step 4 and in "What to say about
the classifier" below; say them, don't hide them. Rehearse this once
end-to-end before the real thing; the timings below assume you have.

## Setup — do this before you're in the room

```bash
cd /Users/amoghbhatnagri/Desktop/wasm-sentry
# the demo model must be in place before the build copies it into dist/
ls extension/public/model.json || cp ~/wasm-sentry-demo-model/model.json extension/public/
npm run build -w extension
npm run testbed          # regenerates fixtures, serves testbed/ on :8080

# in two more terminals:
npx --yes serve ~/wasm-sentry-demo-assets/miner-test-harness   -l 8081   # real samples, instantiate-only
npx --yes serve ~/wasm-sentry-demo-assets/runtime-test-harness -l 8082   # synthetic kernel, actually run
```

- Load `extension/dist` as an unpacked extension at `chrome://extensions`
  (Developer mode on, "Load unpacked"). If it was already loaded, press its
  **reload** icon — the model is read once, when the service worker starts.
- **Confirm the model loads**: the model is read on the first analysis, not
  at startup. Click **Clear stored data**, load any harness module once, then
  open the extension's "service worker" console (`chrome://extensions`) and
  look for `classifier loaded: trained on 9 malicious and 8407 benign
  modules` between the `new module` and `analysed` lines. No line means no
  model, and step 4 will show nothing — fix it now, not live (see "If
  something breaks"). Then clear stored data again before the real demo.
- Open the dashboard once (click the extension icon → **Open dashboard**) and
  click **Clear stored data** so the activity feed and module list start empty —
  a demo that opens with a clean slate reads far better than one with stale
  data from your own testing sitting in it.
- Open four tabs in advance: one blank (you'll navigate it to a real site),
  then `http://localhost:8080`, `http://localhost:8081` and
  `http://localhost:8082`. Switching tabs live is faster and less
  failure-prone than typing URLs while people are watching.
- Keep the popup closed until the scripted moment — it polls every 1.5s and
  is more distracting open than closed while you talk.

## The script

### 1. The problem (30s, no clicking)

State it in one breath, matching the synopsis's own framing: WebAssembly and
obfuscated JS let a page run high-performance code the browser's own
sandboxing does nothing to make *inspectable* — sandboxing prevents a module
from escaping its box, not from cryptomining or exfiltrating inside it. That
gap is what this project targets.

### 2. A real, benign page (45s)

Navigate the first tab to any real site that loads WebAssembly for a
legitimate reason — `https://squoosh.app` is reliable (image codecs) and
doesn't require an account. Let it load, click the extension icon.

**Say:** "This is capturing every module the page instantiates, live, as it
loads — not from a pre-collected dataset." Point at the module count and the
Privacy Scorecard sitting at a low score. Open one artifact card, point at
the static facts (functions, loops, bitwise ratio) — **this is the point to
land**: "these are real structural measurements of the actual binary the
page just ran, not a guess."

### 3. Switch to the testbed (3 min — this is the core of the demo)

Switch to the second tab, already on `localhost:8080`. Click **Run all**.

Open the popup. Walk the four fixtures in order, reading their scores off
the popup as you go — don't recite the expected numbers from memory, read
them live, that's the point of a live demo:

| Fixture | What you say |
|---|---|
| `benign.wasm` | "Float arithmetic, no loops — scores at the bottom, no findings." |
| `kernel-only.wasm` | "A bare integer loop. The rules find nothing to corroborate it, so on their own they score it 0. With the classifier loaded it sits at **medium, 'worth a closer look'** — and that's the classifier's ceiling. On its own it can raise a question, never reach high. Open the findings: the only one is the model's, and it says so." |
| `miner-no-threads.wasm` | "Now it has an integer kernel *and* a pool-import shape. That combination is what moves it into the high band — open the finding, and it names exactly that: not 'suspicious,' but which structural facts corroborated each other." |
| `miner.wasm` | "Shared memory, atomics, and the pool import together — the highest score of the four, for the same reason: more independent evidence agreeing." |

**This is the one sentence to say out loud, because it's the whole design
argument of the project**: *"The score is never the only thing shown — it
always ships with the specific findings and their confidence, because a
verdict you can't interrogate is one you can't act on."* This is the
architecture doc's own stated thesis; saying it while pointing at a findings
list with confidence percentages on screen is the strongest moment you have.

With the demo model loaded, each fixture except `benign.wasm` also lists a
classifier finding. Don't explain it here — step 4 does. If asked: "that's
the model's opinion, listed beside the measurements; we'll get to it next."

### 4. The classifier's opinion (90s)

Switch to the `localhost:8081` tab (real samples, instantiate-only — nothing
mines). Click the **last** button, **Load unseen-cryptonight.wasm**. Open
the popup and open that artifact's findings.

Point at **"A trained classifier considers this module suspicious"** and read
its evidence line out loud. It names the model's training set, the
probability (1.00) and the three features that drove it.

**Say:** "This is a real CryptoNight miner from the WasmBench dataset, and
the model never saw this file during training. It's a different build of a
family it was trained on, and it flags it with full confidence. And it tells
you *why*: these three measurements, the same units you can check against
the module's own numbers. A model whose reason you can't read is the black
box this project exists to avoid."

Then the honest half, unprompted — it lands better than being asked:

**Say:** "This is a demo model, retrained on a reduced set after we lost our
full corpus: nine miner files, about four distinct programs. That's why it's
weighted below every rule and can never push a module past medium by itself.
The measured results are the report's, on the full corpus."

`unseen-cryptonight.README.txt` next to the file has its hash, why it's
labelled a miner and how close it is to the training set. Keep it open in
case someone asks.

**Don't say** it "detects new miners". It's 0.994 similar to a training
miner; it recognises the family. It missed both Nimiq miners and the RandomX
one entirely.

### 5. Watching behaviour over time (90s, optional if time is short)

Switch to the `localhost:8082` tab. Click **Run sustained kernel across every
core (40s)**. This really runs the testbed's synthetic kernel (rotate and xor
in a loop, no real proof-of-work, no network) in Workers on every core, and
the machine will get loud. That's the point.

Open the popup straight away and read the score off it: this is what static
analysis alone says. Keep talking for about 25 seconds, then reopen the popup.

**Say, while it runs:** "Static analysis says what a module *looks like*.
This layer watches what it *does*. It won't say anything before 20 seconds,
because every page is busy for a few seconds at a time: a game loading, an
image decoding. Sustained use of the CPU across every core is a different
claim from a spike."

**Then, reading the new score:** point at `sustained-execution`,
`worker-fan-out` and `mining-runtime-corroborated` appearing. "The verdict
rose because the behaviour confirmed what the structure suggested. Two
independent kinds of evidence, agreeing."

Read the numbers live, don't recite them. With the model loaded, the static
score already starts in the high band, so the point to land is the new
runtime findings, not the change of band.

### 6. Worker capture (60s, optional if time is short)

Back on the testbed page, click one of buttons 7–9 (worker instrumentation).
Open the popup, point at the artifact tagged **in a Worker**.

**Say:** "A miner's obvious move is to fan out across every CPU core using
Workers, to look like normal parallel code. The capture layer follows it
into the Worker — this tag is proof it did, not an assumption that it
would." Skip this step entirely if you're tight on time; it's real but not
essential to the core argument.

### 7. The dashboard (60s)

Open the dashboard (popup → **Open dashboard**, or the extension's own
page). Point at three things in order:

1. **Activity feed** — every page visited this session, in order, each with
   its verdict. "This is the history, not just the current tab."
2. **Modules table** — every distinct module seen, deduplicated by content
   hash, with its score. "The same module served from ten cache-busted URLs
   is one row, not ten."
3. **Settings panel** — point at `analyseJavaScript` being off by default.
   "This is the one capture path that reads a page's own inline source
   rather than a compiled binary — on an authenticated app that can carry
   real private business logic, so it's opt-in, not on by default. Nothing
   else in the extension makes that trade."

### 8. Close (30s)

One sentence tying it back to the synopsis's stated objective: real-time,
in-browser visibility into an execution layer that's otherwise opaque —
demonstrated live, on both a real site and a controlled fixture, through
three layers (structure, behaviour over time, and a trained model's
opinion), with the evidence shown alongside every verdict rather than
instead of it.

## "Show us a real-world case"

Expect this question, and don't defend the testbed against it — agree with
the premise and pivot. `testbed/README.md` says outright that the miner
fixtures "compute nothing... they are shaped like a mining kernel," which is
a deliberate, honest design choice (no real malware sample committed to the
repo), not something to talk around if pushed on it directly.

The real-world answer has two halves, and you already have both:

1. **Real-world benign** — step 2 of this script (`squoosh.app`) is already
   genuine third-party WASM, not anything built for this project.
2. **Real-world malicious** — serve `~/wasm-sentry-demo-assets/miner-test-harness` locally
   (`npx --yes serve ~/wasm-sentry-demo-assets/miner-test-harness -l 8081`, a page already built
   for this) and load one or two of its buttons. These `.wasm` files are not
   synthetic: they're the actual compiled CryptoNight kernels pulled from
   `deepwn/deepMiner`, `craciuncezar/browser-cryptominer`, and
   `pRizz/CryptoNoter` — real, historically-deployed browser-cryptojacking
   binaries, verified with `WebAssembly.validate` before use.

If asked why this isn't running from a live, currently-active malicious
site: say that directly, as the correct call rather than a limitation.
CoinHive-era cryptojacking sites are almost entirely dead now (CoinHive
itself shut down in 2019), so there is no reliable current example to point
a browser at — and even if one existed, executing an unverified live sample
in front of an audience is not good practice. A real sample in a controlled,
local environment is the standard way malware is actually analysed;
demonstrate that judgement rather than apologise for it.

Rehearse this pivot once so it isn't the first time you've said it out loud.

## If something breaks live

- **Popup shows "reading capture log" and never resolves**: the tab was
  already open before the extension loaded. Reload the tab — the content
  script only injects at `document_start` on a fresh navigation.
- **A testbed fixture doesn't fire**: click **Clear stored data** on the dashboard
  first, then **Run all** again — a stale capture from an earlier run of
  yours can still be sitting in the module list.
- **Total failure**: fall back to the dashboard's Activity feed from your
  rehearsal run (don't clear it *before* the actual demo if you're worried —
  clear it after your last rehearsal, not before you walk into the room) and
  narrate from that, or fall back to reading a finding straight from
  `core/src/heuristics.ts`'s rule definitions to show the logic exists even
  if the live capture hiccups.
- **No classifier finding in step 4**: the model isn't loaded. Check that
  `extension/dist/model.json` exists (if not, copy
  `~/wasm-sentry-demo-model/model.json` into `extension/public/` and
  rebuild), then press **reload** on `chrome://extensions` and look for the
  `classifier loaded` line in the service-worker console. If it still won't
  appear, skip step 4 and show the training run instead:
  `npm run train -w @wasm-sentry/core -- ~/wasm-sentry-demo-model` prints
  the cross-validation and strongest weights, but takes about 7 minutes, so
  use a recorded copy (`~/wasm-sentry-demo-model/train.log`).
- **Runtime findings don't appear in step 5**: the popup was read before
  20 seconds of observation. Wait and reopen it. `runtime-not-yet-observed`
  in the findings means exactly that.

## What to say about the classifier

Show it (step 4), but present it as what it is. Two sets of numbers exist;
never mix them up.

**The report's numbers are the measured result.** Full corpus, 76 verified
miners collapsing to 20 programs (14 in training), with the npm hard
negatives: classifier recall 0.79, precision 0.25, AUC 0.99 against the
rules' recall 0.21 on the same folds, and no model shipped because 14
training positives is below the floor of 25 (`docs/RESULTS-2026-09.md`).
Quote these.

**The demo model's numbers are not a result.** It was retrained after the
full corpus was lost, on what was still on disk: 8,407 benign modules and
9 miner files, about 4 distinct CryptoNight programs. Its own
cross-validation has the classifier *losing* to the rules (F1 0.09 against
0.31, with 133 false alarms against 35). The trainer prints "ship the
rules, not the model". Don't put those on a slide. If asked, say they exist,
what they are, and why they don't mean anything at this size.

**If asked "Is this your AI detector?"**: "It's our classifier, running live,
and deliberately not the verdict. The rules decide; the model is an opinion
listed beside them, and by itself it can never take a module past medium.
With the data that exists (20 distinct miner programs in the full corpus,
about 4 in this demo model) we can show it recognises the family it was
trained on. We can't claim a detection rate, and we don't."
