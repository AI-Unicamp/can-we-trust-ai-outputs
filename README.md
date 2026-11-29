# Can we trust AI outputs?

### Learning what deterministic verifiers can, and cannot, guarantee

### Teaching materials, NeurIPS 2026 Education Track

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22314288.svg)](https://doi.org/10.5281/zenodo.22314288)

The permanent, citable archive is https://doi.org/10.5281/zenodo.22314288, the concept DOI, which always resolves to the newest version. The live development repo is https://github.com/AI-Unicamp/can-we-trust-ai-outputs.

## Motivation

The lesson builds a verifier, a piece of code that inspects a model's output and returns a verdict with a reason, and then tests how far that verdict reaches. The worked case is the de-identification of synthetic patient records. Identifiers must not survive and clinical facts must, and both can be read off the record already in hand, so a program can settle each one without asking a second model. A property like that is **checkable from the input**. The one-shot prompt becomes a loop where the model writes, the verifier checks, its reason goes back to the model, and the model retries. A program, not a judge, holds the gate. This is what *verifiable reward* means, and the mechanism under RLVR (reinforcement learning from verifiable rewards), the recipe behind DeepSeek-R1 and Tülu 3.

A PASS supports the claim that the output does not contain a leak of a form checked by the verifier. The learner meets that limit case by case. The first verifier fails REC-001 (a name resurfaces) and REC-002 (a fact goes missing). Then REC-003 passes while the patient is still obvious from the initials `T.L.`, a **quiet failure**, and REC-004 is rejected because the model wrote `18,400` where the record has `18400`, a **loud failure**. Widening the rule will fix both. Each is a **string gap**: the evidence is in the text and the rule misses its form. Then comes *"the only patient on the ward being treated for cystic fibrosis"*, with no name, initials or MRN. Pointing at one person depends on who is on the ward, which is not in the input, so no rule closes this **world gap**. A ward diagnosis log closes this one instance by moving the fact inside. Only a formally closed property, such as the IBAN checksum that opens the lesson, makes PASS a full guarantee, and then only for the property as stated. The learner then trains a small policy with REINFORCE against the frozen verifier and watches **reward misspecification** (a leaking and a clean output score the same) turn into **reward hacking** (the optimizer moves toward the leak). Section 8 carries both gaps to unit-tested code and math answers.

The previous version was tested with 9 readers. It took about 60 minutes for its core and about 20 for the optional exercise (now Appendix A), which six of the nine reached. The readers worked alone and self-paced on a near-final draft, not in a classroom, and reported their own times. This version incorporates their feedback and adds Sections 7.2, 7.3 and 8 and a quiz (three questions before, and the same three again after, with the answers), which no reader has tried yet. Times for this version: about 60 minutes for the no-coding core (measured on the previous version, same sections), and 20 to 30 more for the appendix and linked papers.
See `facilitator_guide.md` before running a session.

## Running it

You only need one of the two formats. Both carry the same sections in the same order, the same records, recorded attempts and verifier code. The page's code cells are generated from the notebook's, and the code a cell shows is the code it runs. The web page adds interaction the notebook does not have. Every code cell outside Appendix A is read-only, and each cell runs from its own Run button. Appendix A stays collapsed behind a "Challenge yourself" button. A rail on the right changes color at each of the four stages, and each cell stays dimmed until the step above it is complete. Verifier output is colored and also carries the text markers `[caught]` and `[missed]`. A TO DO pick stays on screen and can be changed; changing it clears the cells that depend on it. A status indicator at the bottom right shows whether Python has loaded. Section 0 opens with an animated walkthrough of the IBAN check.

**Option A, the self-running web page (recommended).** Open `can_we_trust_ai_outputs.html` in a current desktop browser (Chrome, Firefox, Safari or Edge). Python (Pyodide 0.26.4, Python 3.12.1) runs inside the page and is bundled into the file, so nothing is downloaded or installed. Python loads after the page opens. A status indicator at the bottom right pulses amber while it loads and turns green when it is ready. Hovering over it shows "Loading Python in your browser…" or "Python ready: you can run the cells". The Run buttons stay inactive until then. Read top to bottom, answer each decision widget, press Run on each code cell. The widgets are keyboard-navigable and every figure carries a text alternative, and looping animations stop when the operating system asks for reduced motion. These were checked by the authors, not by users who rely on them.

**Option B, the Jupyter notebook.** Any Jupyter environment with `ipywidgets` works, such as VS Code, JupyterLab or classic Jupyter. Reader-tested on Python 3.9.6 with ipywidgets 8.1; this version was also run end to end on Python 3.13 but nothing older than 3.9 has been tried.

```bash
python3 -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install jupyter ipywidgets
jupyter lab can_we_trust_ai_outputs.ipynb
```

Run the cells in order, from the top, and pick an option in each TO DO widget before running the cell that follows it. The rule you pick in a widget is the rule the verifier runs for the rest of the notebook, including a wrong one. The cell runs, and every verdict computed with a rule other than the intended one is marked `[ran with your TO DO n pick, not the intended rule]`, so you can see what the rule does and switch. A cell that needs a pick you have not made stops with a message saying so. Re-running a widget cell clears its pick, so run each widget cell once. "Run All" from a fresh kernel therefore stops at the first such cell by design.

No API key, account, cost, or GPU is needed. Every "model attempt" is a recording, shipped inside the notebook, so nothing calls a live model (see the AI-use note below). The training run in Section 7 is a REINFORCE update over five fixed rewrites, with a fixed seed, and finishes in seconds on a CPU.

## Contents

| File | What it is |
|---|---|
| `README.md` | This file. Start here. |
| `can_we_trust_ai_outputs.ipynb` | The lesson as a Jupyter notebook with 58 cells, 26 of them code, five decision widgets (four TO DO rules and one gap question), five inline figures (SVGs and one HTML table; one figure is drawn by code from the training run), and a quiz asked before (three questions) and after (the same three, with answers). Self-contained: the records, the recorded attempts and every function live in its cells. |
| `can_we_trust_ai_outputs.html` | The same lesson as a single web page that runs the Python in the browser. Its self contained, so there's no need to install anything. It includes one extra figure (Figure 0), an interactive IBAN walkthrough, so Figures 1 to 5 carry the same numbers in both formats; read-only code cells with a Run button, a progress rail, text markers next to the colored output and a Python status indicator. |
| `facilitator_guide.md` | For instructors only, with three tracks and per-section time estimates, where to make learners commit to a prediction, where the nine readers of the previous version stalled and where others are likely to, what the reader testing did and did not cover. |
| `deck.pdf` | A short slide deck that presents the lesson (the idea, the worked case, the two gaps, the RLVR run and the take-away), for presenting it or for a first overview. |
| `Can we trust AI outputs? Learning what deterministic verifiers can, and cannot, guarantee.pdf` | The two-page paper submitted to the NeurIPS 2026 Education Track. |
| `LICENSE-CODE` | Apache License 2.0, for the code. |
| `LICENSE-CONTENT` | CC BY 4.0 license, for the prose, figures and records. |

The lesson needs no supporting modules. The notebook's first code cells define the four patient records, their ground truth, and the recorded attempts; everything after that is built in front of the learner. Both formats end with a References section, grouped by role, and every defined term in the text links to its source.

## Section by section

| Section | What happens |
|---|---|
| 0 | An IBAN checksum, "What a computer can check", the six learning objectives, "checkable from the input", and three questions to answer before starting. |
| 1 | The "task": identifiers must not survive, clinical facts must. Who can check an output (the model itself, an LLM judge, a reward model, a human, or a rule) and what each gives and misses. The idea in one line. |
| 2 | TO DO 1 and TO DO 2: pick the rule for identifier leaks and for lost facts. They become `verify`. It fails REC-001 (a name resurfaces) and REC-002 (a fact goes missing). |
| 3 | Closes the loop with a capped repair loop that prints each attempt, its verdict and the reason fed back. |
| 4 | REC-003 passes three times. One attempt says `T.L.`. REC-004 fails on clean work because of `18,400`. TO DO 3 and TO DO 4 fix both and become `verify_v2`. |
| 5 | Shows the fix has its own blind spots. `ICU` collides with a patient's initials, `Parkinson` the diagnosis collides with `Parkinson` the patient. An eight-line audit checklist for any string-matching rule. Then the attempt no rule reaches, and a widget asking which sentence would still identify someone. |
| 6 | A ward diagnosis log closes that one gap by moving the fact inside. What a PASS is entitled to claim, in three cases: string gap, world gap, formally closed property (with the autoformalization caveat). |
| 7 | A small RLVR run. 7.1. A reward table where a leaking attempt and a clean one score the same, reward misspecification. 7.2. REINFORCE against the frozen `verify_v2`; the reward rises and the leak rate does not fall (run A), a small detail bonus makes it rise (run B), the ward log brings it near zero (run C). 7.3. Misspecification vs hacking, Goodhart's law, RLVR. |
| 8 | A short reading, with no cells to run. The same two gaps in code and math (memorized tests; an untested requirement; `0.5` vs `1/2`; a wrong reference answer), a summary table, and a note on scope. Semantic, stochastic and multi-signal verifiers are outside the worked examples, and the questions that still apply to them. |
| 9 | Back to the reader's own outputs, showing what is checkable from what you hold, and who reads the rest. The same three questions as the start, with answers. |
| A (optional) | "Design the coverage yourself". Writes a two-layer verifier (schema check, then value check) for JSON extracted from an expense line, then the same shape on the reader's own material. The only place the reader writes Python. Answers sit behind "Show me the answer" disclosures. On the web page the appendix stays collapsed until the "Challenge yourself" button is pressed. |

## Learning objectives

By the end, a learner can:

1. **Remember** what a deterministic verifier returns and how that differs from the model checking itself, an external LLM judge, a learned reward model, and a human reviewer.
2. **Understand** that PASS certifies only the cases a verifier covers.
3. **Apply** rules that make a property checkable from the input, and run them in a generate-verify-feedback-retry loop.
4. **Analyze** a missed leak and a false alarm, and classify what remains.
5. **Evaluate**, in a small RLVR run, reward misspecification (the verifier scores a leaking and a clean output the same) against reward hacking (the optimizer moves toward the leaking output), and connect both to Goodhart's law.
6. **Create** by carrying the method to a new task. Close a world gap and design a two-layer check for unit-tested code, a math answer, or your own outputs.

## Level and prerequisites

For late undergraduates, early graduate students, and practitioners who build or evaluate LLM pipelines. It assumes you can read basic Python; no machine-learning background is needed. The lesson also assumes the learner has used an LLM. It does not assume reinforcement learning, formal verification, statistics, or prior contact with verifiable rewards, reward hacking, k-anonymity or proof assistants; each is introduced where it is needed. Sections 0 to 9 ask for no code to be written. The learner reads, predicts and presses Run, and every rule is picked from three options with immediate feedback. Appendix A asks for three short Python conditions (one in A.1, two in A.2), with the answer available on demand.

## Accessibility and reproducibility

On the web page, the decision widgets are radiogroups that work from the keyboard, and every figure has a text alternative. Verifier output carries the text markers `[caught]` and `[missed]` next to the color. PASS and FAIL are written as words. Looping animations stop when the operating system asks for reduced motion, and the IBAN animation plays only after the reader presses play. The Python notebook has none of these adjustments. Its caught and missed spans differ by color alone, so an instructor should say aloud which is which.

Every model attempt is a recording shipped inside the notebook, so a run does not depend on a live model, an API or the network. The REINFORCE training uses a fixed seed and gives the same run every time. The page bundles Python 3.12.1 (Pyodide 0.26.4) and runs offline. Readers tested the notebook on Python 3.9.6 with ipywidgets 8.1, and this version was run end to end on Python 3.13 without a browser, with the widgets stubbed.

## Notes and limitations

- AI use. The four synthetic patient records, their ground truth (the identifier and clinical-fact lists) and the recorded de-identification attempts were generated with Gemini 3.7 Flash and curated by the authors. The quiz, some cuts in this revision and the code were drafted with an AI assistant (Grok 4.7 and Gemini 3.7 Flash) and then edited by the authors. The rest of the text was written by the authors.
- The recordings are curated to show both what the verifier catches and what it misses. Nothing here is a benchmark result.
- Everything within the notebook and html is synthetic. The four records, the names, the MRNs and the ward diagnosis log are invented for this lesson. No real person, patient or incident is represented.
- The verifier is illustrative and not production-grade. It exists only to teach the pattern. A deployed de-identification gate would need far more than a handful of string checks, and the notebook's audit checklist and known gaps say exactly where this one falls short on purpose.

## License

Created for the NeurIPS 2026 Education Track by Davi Pincinato and Paula Dornhofer Paro Costa (UNICAMP, Campinas, Brazil). Code is Apache-2.0 (`LICENSE-CODE`). Prose, figures, the synthetic records and the recorded attempts are CC BY 4.0 (`LICENSE-CONTENT`). Reuse and adaptation by educators is explicitly welcome under those terms; attribution is all that is asked.

**How to cite.** Pincinato, D. and Costa, P. D. P. (2026). *Can we trust AI outputs? Learning what deterministic verifiers can, and cannot, guarantee*, NeurIPS 2026. https://doi.org/10.5281/zenodo.22314288
