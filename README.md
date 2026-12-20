<p align="center"><img src="assets/banner.png" alt="Naovaf Langwiset — AI-Bridge &amp; Simple Brain · Electrical Engineering (Control &amp; Instrumentation) · Multi-Agent AI" width="100%"></p>

# Naovaf Langwiset

### M.Eng. in Electrical Engineering (Control & Instrumentation) · AI & Multi-Agent Automation

M.Eng. in Electrical Engineering (Control & Instrumentation, **Petchra Pra Jom Klao Scholar**) at **King Mongkut's University of Technology Thonburi (KMUTT), Bang Mod** — a **two-time KMUTT scholarship recipient (M.Eng. & B.Eng.)** — holding a **B.Eng. in Electrical Engineering (Power System, Power Electronics and Energy, Second Class Honours, GPAX 3.52, Petro Camp to Petroleum Champion Scholar, PTT–KMUTT)**. My foundation is the physical side of electrical engineering, built on with advanced AI and multi-agent automation.

I build systems where software has to survive contact with real hardware and real work. If it cannot be verified from a real run, it is not done.

I am passionate about **AI and automation** — specifically **AI optimization**: making a small budget do the work of a large one.

---

## Flagship projects

<table>
<tr>
<td width="50%" valign="top">

### 🌉 AI-Bridge Coordinator
A bridge between Obsidian notes and a planning model that turns them into verified work on a real PC — secret filtering, isolated write scopes, a planner-to-builder handoff, an Auto-Stream Tab Guard, and automatic Visual Proof, with a demo recorded on a real tablet.

**Stack:** Python (stdlib) · planner/builder handoff · isolated write scopes · Auto-Stream Tab Guard · Visual Proof · **95+ GitHub stars · 25+ forks**

[**Repository →**](https://github.com/Naovaf1/aipass-bridge-coordinator)

</td>
<td width="50%" valign="top">

### 🧠 Simple Brain
A sovereign, local-first second brain and AI workflow for Obsidian with Windows and Android sync, task notebooks, and a quota-aware multi-provider router.

**Stack:** Obsidian · Python · local RAG · multi-provider routing

[**Repository →**](https://github.com/Naovaf1/simple-brain)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📱 Mobile-First Personal AI Ecosystem
A blueprint of a phone-first automation stack: a Windows PC runs dozens of scheduled jobs (voice-keyboard input, Obsidian as single source of truth, SQLite hybrid search at ~0.08 s, three orchestrators dispatching to up to 15 parallel builder lanes through an Auto-Stream Tab Guard, with automatic Visual Proof and automatic free-quota model switching, a complete Shopee shopping loop, and a portfolio loop that watches New York live and places broker orders for approved entries) while a single Android phone is the only screen — Telegram topics, Syncthing notes, and MacroDroid wake alarms.

**Stack:** Obsidian · SQLite FTS5 · Python · Windows Task Scheduler · Telegram · Playwright

[**Repository →**](https://github.com/Naovaf1/mobile-ai-life-blueprint)

</td>
</tr>
</table>

---

## Open-Source Contribution

### Dictate Keyboard — Issue #488 bug analysis

I use the open-source **Dictate** Android voice keyboard daily. When live dictation with `gemini-3.5-transcribe-live` started repeating earlier text after every pause, I produced a reproducible report, on-device captures, an environment matrix, and the stream-vs-app argument that isolated the cause to a change in Gemini's cumulative `inputTranscription` payloads. The maintainer confirmed the analysis and shipped the fix upstream.

- **Issue:** [DevEmperor/DictateKeyboard #488](https://github.com/DevEmperor/DictateKeyboard/issues/488)
- **Evidence & analysis:** [Naovaf1/dictate-evidence](https://github.com/Naovaf1/dictate-evidence)
- **Role:** bug analysis, reproduction, and evidence — *not* the application author.

---

## Focus

`Electrical Engineering (Control & Instrumentation)` · `AI & Multi-Agent Automation` · `Power Electronics & Energy` · `Embedded Systems` · `Instrumentation`

---

<details>
<summary>📖 Why I built this</summary>

I did not start as a note-taker. For most of my studies I worked on paper — whatever I needed to remember went into a notebook, and whatever I needed to do stayed in my head. The change began with **Obsidian on my phone** and a keyboard app I rebuilt for myself: the stock Android dictation cost 79 baht, so I built my own and wired it to Google's free live-transcription API. From then on I could speak an idea into the daily note while walking, attach a photo of the whiteboard, and keep moving.

But notes alone do not finish work. Real work needs a real computer: agents, builds, tests, and files live on the PC, not the phone. So the phone became the input surface and the PC became the workbench, joined by **Simple Brain** — my own sync layer. I chose to build it instead of paying for Obsidian Sync or stretching a shared 15 GB Google Drive that syncs on a roughly one-minute cycle. The result is a phone-first loop where a thought recorded in seconds is already on the machine that can act on it.

The next piece was the planner. I hand the synced daily note to a strong reasoning model — Gemini, or the free government **AiPASS** endpoint — and ask it to turn the mess of the day into concrete tasks. That planner does not touch code. It writes the task, and my PC subscription (**OpenCode Go**, 10 USD/month) dispatches a builder model to do the work and return evidence. The bridge between them is **AI-Bridge Coordinator**: it filters secrets, keeps each task inside an isolated write scope, and only reports a task as done when a real run proves it.

That split is deliberate. The expensive model is used only for the part that needs judgement — reading the problem and deciding what to do. The volume work goes to a cheap builder (DeepSeek-class), which is more than enough for code, file edits, and test runs. The whole stack costs about 10 USD a month, and the planner can be swapped whenever a better free or cheap model appears. Nothing is tied to one AI vendor: AiPASS was simply the planner I had at the time, not the product.

I am not selling a workflow. I am documenting what I actually run every day: a phone for capture, a PC for execution, a strong model for planning, a cheap model for labour, and a real run as the only definition of done.

</details>

<details>
<summary>⚙️ AI Optimization — a working stack on $10/month</summary>

AI optimization, for me, is not prompt tricks. It is an end-to-end system tuned so that one person can run heavy, real software work every day on a **~10 USD/month** budget instead of the **~100 USD** packaged plans.

The chain I actually run, end to end:

1. **Voice capture — Dictate.** I rebuilt an Android dictation keyboard so I can speak an idea straight into Obsidian while walking — no manual typing, no lost thought.
2. **Sync — Simple Brain.** Phone and PC stay in step through my own local-first sync layer, instead of a paid sync service or a shared 15 GB Drive that lags.
3. **Planning on the cloud — AiPASS (swappable).** A strong reasoning model turns the day's notes into concrete, scoped tasks. The planner is not tied to one vendor: AiPASS is just the endpoint I had at the time, and Gemini or another model can take its place.
4. **Execution — AI-Bridge → OpenCode Go.** The bridge filters secrets, gives each task an isolated write scope, and dispatches a builder (OpenCode Go routing to a DeepSeek-class model) to edit files and run real tests on the PC.
5. **Verification — a real run.** A task is done only when real command output proves it, not when a model claims it.

The economics are the point. The expensive model does the part that needs judgement; the cheap builder does the token-heavy labour. That split lets the daily volume reach on the order of **200 million tokens** of real builder work inside the same 10 USD/month envelope — load that packaged AI plans price at about 100 USD. Model choice is part of the optimization too: quotas are tracked per provider and the route switches when one runs dry, so nothing is locked to a single vendor and no budget is wasted on an idle model.

</details>

<sub>Bangkok, Thailand · Open to roles where physical systems and intelligent automation meet.</sub>
