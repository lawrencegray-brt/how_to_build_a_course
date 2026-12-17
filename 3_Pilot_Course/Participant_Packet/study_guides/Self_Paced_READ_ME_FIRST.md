---
title: "Read Me First"
subtitle: "Taking The Course Master Method from the recordings, on your own"
mainfont: "Palatino"
geometry: margin=1in
fontsize: 11pt
header-includes: |
  \usepackage{newunicodechar}
  \newunicodechar{→}{\ensuremath{\rightarrow}}
---

## What you have

This course was taught live to a small group in October and November 2026, in five sessions. This folder holds the recording of each session and every file the people in the room had. Taking it from the recordings works, with one difference: nobody is waiting for your work. Where the instructor would have given feedback, this page tells you what to do instead.

One thing to know before you start. The written pages were revised after the sessions were recorded, so here and there a video and a page disagree — a time, an instruction, the order of a segment. **Where they differ, follow the page.**

## What is in this folder

| File | What it is |
|------------------|--------------------------------------------|
| `01_Start_Here.pdf` | The whole idea in plain language. Read it first; it takes ten minutes. |
| `02_How_To_Build_A_Course_GUIDE.pdf` | **The Course Guide** — the textbook. Everything said in the videos is in it, in more detail. Each session teaches a few of its sections. |
| `03_Course_Master_IN_CLASS.pdf` | Everything you *read*, in the order it comes up — the syllabus, the pre-class pages, the worked examples, the reference cards, the rubrics. When a video says "in your packet", it means this file. Its contents page is clickable. |
| `04_Course_Master_FILL_IN.docx` | Everything you *write in* — every template and worksheet, in order. When a video says "your fill-in file", it means this. Type straight into it. |
| `05_Videos/` | The five sessions, one file each, named by session number and title. |
| `06_Your_Module_Session3/` | Two zips you need from Session 3 on: the blank module skeleton you copy for your own module, and a finished coffee module to copy from. Leave them zipped until the video tells you to unzip them. |
| `07_Worked_Examples/` | The two example courses — coffee (not code) and Intro-ML (code) — as folders. The videos show their pages; the pages are also inside IN_CLASS. You only need the folders if you want to re-run the two AI demos yourself (see below). |

## How to take one session

1. **Do the pre-class page first.** It is in IN_CLASS: Session 1 on page 7, Session 2 on page 35, Session 3 on page 57, Session 4 on page 60, Session 5 on page 67. Each one is short and says what to read and what to bring. "Bring" means have it open.
2. **Watch the video with IN_CLASS and FILL_IN open beside it.** When the instructor opens a page, open the same page.
3. **When the room goes quiet and writes, pause the video and do the same thing.** Every session has at least one stretch where participants fill in a template; the silence is your timer.
4. **At the end of the video, do the homework it assigns.** The next session's pre-class page lists the same things.
5. **Check your own work before you move on,** using the table below. That check replaces the instructor's feedback.

Give each session a week if you can. The in-room time is one to two hours; the homework is the real work.

## The five sessions

| Session | What you make afterwards | Check it against |
|-----------------|-------------------------------------------|------------------------------|
| **1 — Decide & Write Objectives** (2 h) | Your one-page **Decisions document** and your **course objectives** (templates in FILL_IN) | **Rubric 5.1** (IN_CLASS p. 71), then the AI prompt **AI-2.1** on the Directing AI card (p. 29) |
| **2 — Master Design Document** (2 h) | The **seven-practices audit**, the **decompose worksheet**, then your **design document (the MDD)**; pick the **one module** you will build; put your three files in one folder | **Rubric 5.2** (p. 71); **AI-3.5.1, AI-3.1, AI-3.5.2** on the card; **AI-4.1**, the trace-back, on your folder |
| **3 — Structure the Module** (2 h) | Your **module folder** from the skeleton zip, every file renamed or deleted; the one-page **Skeleton Map** (in FILL_IN) | **AI-5.1** for a vague activity; **AI-8.3** on the map |
| **4 — Produce With GenAI** (1 h 26) | The module built **to the floor** — the complete version, one practice derived from it, a study guide, one teaching-guide segment, a self-check — with the **AI log** (template in FILL_IN) | The **Review Council** and the **accessibility pass**, as the video names them; the Red Flags card (p. 61) |
| **5 — Evaluate & Improve** (52 min) | Your **improve plan**; then a **ten-minute recording** of you teaching one segment from your own guide | **Rubric 5.3** (p. 71) and the page *Recording your teach-back* (p. 68) — see the next section |

## Where the instructor would give feedback, do this instead

**Deliverables A and B — the objectives and the design document.** The rubrics were written as self-checks, and the videos show the AI prompts that go with them. Run the rubric lines on your own pages, then the prompts on the card. If the AI flags something you disagree with, that disagreement is usually the most useful minute of the week; decide it, in writing, in your design document.

**Deliverable C — the module and the recording.** Record the ten minutes anyway. It is the real test of everything you built: *could someone else teach this from your page alone?* Then do what the page on IN_CLASS p. 68 says — watch it back once with your guide open, and every time you hear yourself say something that is in your head and not on the page, add that line to your guide. If your recorder gives you a transcript (Zoom, Teams and Copilot all do), the prompt called **AI-9.5** on that page produces that list for you, with timestamps. Tick the folder rows of Rubric 5.3 yourself. That is the review; nobody else needs to see the recording unless you want them to.

**The in-room exercises with a partner.** Session 1 has a pair activity on broken objectives, and Session 3 has questions answered round the room. Do them alone with the video paused; the worksheet prints the fix for the first five objectives, and AI-2.1 can check your answer to the sixth.

## Things in the videos to ignore

- **The dates.** The syllabus inside IN_CLASS gives the pilot's calendar (October 5 to November 23, 2026) and due dates. A week is whenever you take it.
- **"Send me …" and "I will read your …".** There is no one to send to. The checks above are the substitute.
- **"Your packet was updated — re-download it."** The files in this folder are the final versions.
- **The participants' own courses.** The questions in the room are worth hearing; the subjects are theirs, not yours.
- **Session 5's opening.** It explains a change of plan for that group. For you, the course simply ends with the recording, as described above.

## What you need

- **A GenAI tool** you can paste into — ChatGPT, Claude, or Copilot chat. Every AI prompt in the course is on the Directing AI card (IN_CLASS p. 29), numbered the way the videos say them.
- **Optional: an agent-capable tool** — VS Code with Copilot in agent mode, or Claude Code. Two demos use one: Session 2 runs the trace-back on the coffee course folder, and Session 4 runs the production loop on the Intro-ML notebooks. Both folders are in `07_Worked_Examples/`, with an `AGENT_INSTRUCTIONS.md` file at the top of each; rename that file to whatever your tool expects. Without an agent, the chat versions of the same prompts do the same jobs, one file at a time.

Two small things, so they do not confuse you: the coffee folder in `07_Worked_Examples/` contains the same module that is zipped in `06_Your_Module_Session3/`, and every example page is there twice, as a `.md` file for the agent to read and a `.pdf` for you.
