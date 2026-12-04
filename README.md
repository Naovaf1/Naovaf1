# Naovaf Langwiseth

### Electrical Engineer — Control & Instrumentation Systems · AI & Multi-Agent Automation

I am an electrical engineer from **King Mongkut's University of Technology Thonburi (KMUTT), Bang Mod** — bachelor's in Electrical Engineering (Power, Electronics & Energy, Second Class Honours) and master's in Electrical Engineering on the **Control and Instrumentation** track as a **Petchra Pra Jom Klao** scholar. My foundation is the physical side of electrical engineering — circuits, machines, power electronics, power systems, measurement and control — built on with advanced AI and multi-agent automation.

I build systems where software has to survive contact with real hardware and real work. If it cannot be verified from a real run, it is not done.

---

## Why I built this

I did not start as a note-taker. For most of my studies I worked on paper — whatever I needed to remember went into a notebook, and whatever I needed to do stayed in my head. The change began with **Obsidian on my phone** and a keyboard app I rebuilt for myself: the stock Android dictation cost 79 baht, so I built my own and wired it to Google's free live-transcription API. From then on I could speak an idea into the daily note while walking, attach a photo of the whiteboard, and keep moving.

But notes alone do not finish work. Real work needs a real computer: agents, builds, tests, and files live on the PC, not the phone. So the phone became the input surface and the PC became the workbench, joined by **Simple Brain** — my own sync layer. I chose to build it instead of paying for Obsidian Sync or stretching a shared 15 GB Google Drive that syncs on a roughly one-minute cycle. The result is a phone-first loop where a thought recorded in seconds is already on the machine that can act on it.

The next piece was the planner. I hand the synced daily note to a strong reasoning model — Gemini, or the free government **AiPASS** endpoint — and ask it to turn the mess of the day into concrete tasks. That planner does not touch code. It writes the task, and my PC subscription (**OpenCode Go**, 10 USD/month) dispatches a builder model to do the work and return evidence. The bridge between them is **AI-Bridge Coordinator**: it filters secrets, keeps each task inside an isolated write scope, and only reports a task as done when a real run proves it.

That split is deliberate. The expensive model is used only for the part that needs judgement — reading the problem and deciding what to do. The volume work goes to a cheap builder (DeepSeek-class), which is more than enough for code, file edits, and test runs. The whole stack costs about 10 USD a month, and the planner can be swapped whenever a better free or cheap model appears. Nothing is tied to one AI vendor: AiPASS was simply the planner I had at the time, not the product.

I am not selling a workflow. I am documenting what I actually run every day: a phone for capture, a PC for execution, a strong model for planning, a cheap model for labour, and a real run as the only definition of done.

---

## Flagship projects

<table>
<tr>
<td width="50%" valign="top">

### 🌉 AI-Bridge Coordinator
A bridge between Obsidian notes and a planning model that turns them into verified work on a real PC — secret filtering, isolated write scopes, and a planner-to-builder handoff, with a demo recorded on a real tablet.

**Stack:** Python (stdlib) · planner/builder handoff · isolated write scopes

[**Repository →**](https://github.com/Naovaf1/ai-bridge-coordinator)

</td>
<td width="50%" valign="top">

### 🧠 Simple Brain
A sovereign, local-first second brain and AI workflow for Obsidian with Windows and Android sync, task notebooks, and a quota-aware multi-provider router.

**Stack:** Obsidian · Python · local RAG · multi-provider routing

[**Repository →**](https://github.com/Naovaf1/simple-brain)

</td>
</tr>
<tr>
<td width="100%" valign="top">

### 📱 Mobile-First Personal AI Ecosystem
A blueprint of a phone-first automation stack: a Windows PC runs dozens of scheduled jobs (voice-keyboard input, Obsidian as single source of truth, SQLite hybrid search at ~0.08 s, three orchestrators dispatching to 4 parallel builders with automatic free-quota model switching, a complete Shopee shopping loop, and a portfolio loop that watches New York live and places broker orders for approved entries) while a single Android phone is the only screen — Telegram topics, Syncthing notes, and MacroDroid wake alarms.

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

`Control & Instrumentation` · `AI & Multi-Agent Automation` · `Power Electronics & Energy` · `Embedded Systems` · `Instrumentation`

<sub>Bangkok, Thailand · Open to roles where physical systems and intelligent automation meet.</sub>
