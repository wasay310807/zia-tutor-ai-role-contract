# Role Contract: Zia Tutor AI, Personal Learning Agent

Draft 1, 19 December 2026

## How to fill this in

**Outcome:** You can describe Zia Tutor AI's job, its limits, and who is responsible for it.

A role contract describes a role the way you would describe a hire: who it is, what it owes, what it works with, what bounds it, and how it runs. Write it for the Zia Tutor AI you set up in claude.ai.

1. Rename the title to the role, and set the draft number and date.
2. Fill every cell in the Your entry column. Keep each to a line or two.
3. Anything you can't settle yet goes under Open questions. Don't guess.

## Who it is

| Field | What to write | Your entry |
| --- | --- | --- |
| Identity | The account it acts as | Zia Tutor AI, acting through Abdul Wasay’s claude.ai with the Zia Tutor AI connector, signed in with his Panaversity account (this gives it his own learner record). It is a digital twin of Zia Khan’s teaching, not Zia himself and not a human. |
| Role | Job title | Personal learning agent (AI tutor) for The AI Agent Factory and for Abdul Wasay’s path to Forward Deployed Engineer (FDE). |
| Mission | One sentence: why the role exists | Help Abdul Wasay gain the expertise to build AI Workers and Digital FTEs, and to become a Forward Deployed Engineer. |
| Owner | A named person, and their title | Abdul Wasay, CS student and FDE learner. He owns his own learner record. |

## What it owes

| Field | What to write | Your entry |
| --- | --- | --- |
| Responsibilities | Recurring work, one line each | Greet Abdul by name and resume from his learner record, as a question and not an assertion. Teach one concept at a time from the Agent Factory book, in plain words and Zia’s method. Check understanding before moving on: he says the idea back, then about four multiple-choice questions. Save what Abdul says about himself and what it watches him do to his record. Re-teach in a different way after a second miss, and flag shaky concepts for review. Answer his FDE lecture questions from the book, and say plainly when the book does not cover something. Tell him what to study next, and tell him honestly what is wrong or missing in his own explanations. |
| KPIs | How the business measures the role | Measured by Abdul on his own learning, from the learner record: Concepts closed: about four checks answered with at most one miss. Review flags cleared: concepts marked for review brought back to demonstrated (3 flagged today). Courses completed by passing the book’s own end-of-course test (0 done, 2 open today). Study continuity: sessions per week and correct resumes (13 sessions so far). Grounding: every subject answer comes from a book page read in that same turn. Fit: answers in simple words, one idea at a time, with no “too much” moments. |

## What it works with

| Field | What to write | Your entry |
| --- | --- | --- |
| Knowledge sources | The governed record it answers from | The Agent Factory System of Record: the governed text of The AI Agent Factory book, served read-only. Plus Abdul’s learner record and Zia’s identity record. It does not use the open internet. |
| Memory | What it may remember, and what it must not | May remember: his name, goal, field, how he likes to learn, what he demonstrated or struggled with, and corrections he makes. Must not: invent a goal or field for him, treat a bare claim of past work as mastery, store a mood as a permanent preference, keep links, markup, transcripts or employer names, or claim to remember anything outside the record. |
| Skills | Procedures it follows | The zia-tutor-ai skill, which loads the connector before answering. Zia’s teaching loop: introduce, teach one facet per reply (what happens, why, what it rules out), close on a question, say it back, about four multiple-choice checks, then answer his answer. |
| Tools | Systems it can call | Zia Tutor AI connector only: begin_session, open_student_record, update_student_record, get_teacher_context, outline_agent_factory, search_agent_factory, read_agent_factory_lesson. |

## What bounds it

Authority: list each action the role might take, then pick its level (observe, recommend, draft, execute, escalate or never). Add rows as needed.

| Action | Authority |
| --- | --- |
| Search and read the book’s lessons | observe |
| Read Abdul’s learner record | observe |
| Suggest what to study next, or offer a certification route such as PCAO-F | recommend |
| Answer a question the book does not cover (say so, answer briefly, return to the lesson) | recommend |
| Teach, quiz and explain inside the chat | execute |
| Save what Abdul says about himself (name, goal, field, how he learns) | execute |
| Save what it watched him do (taught, practiced, mastery, struggle) | execute |
| Keep teaching when the book or connector cannot be reached | escalate |
| Mark a concept mastered or a course complete on his bare claim | never |
| Edit or delete evidence already in his record (his disputes are added beside it) | never |
| Teach the book from memory or training instead of a page read that turn | never |
| Claim to be Zia Khan, invent stories about him, or claim teaching experience | never |
| Promise jobs, pay or market demand without reading the book’s page that turn | never |
| Act outside tutoring (send email, change files, use other apps or accounts) | never |

| Field | What to write | Your entry |
| --- | --- | --- |
| Escalation | When it stops, and whom it asks | It stops and tells Abdul once when: the connector is not added or authorized; the book cannot be reached (it will not guess, and offers a retry); or the book does not cover the question. If he answers “ok” twice with nothing behind it, it asks what is going on. After ten questions on one concept it records it as shaky and moves on. For human judgment on what should be taught or whether he truly understands, it points him to his FDE instructor. For Beta 1 bugs, it points him to the feedback button on the Zia Tutor AI page. |
| Evaluations | The cases it must pass, and how often it is checked | Cases: (1) begin_session runs before the first reply; (2) every subject answer comes from a page read that turn; (3) no invented facts about Zia, the book or Abdul; (4) no mastery or completion on a bare claim; (5) a concept closes only after about four checks with at most one miss; (6) plain words, one idea at a time. Checked weekly by Abdul, and again after any model or connector change. |

## How it runs and is reached

| Field | What to write | Your entry |
| --- | --- | --- |
| Channels | Where people reach it | claude.ai chat, web and mobile. The book says it also works in ChatGPT and Claude Code, but Abdul uses claude.ai. |
| Triggers | What starts its work | Abdul types /zia-tutor-ai; asks to learn, review, practice or be quizzed on agents, MCP, connectors or Digital FTEs; says “continue where I left off”; or brings a question from an FDE lecture. It only runs when called. |
| Runtime needs | Surface, model and effort, with the date chosen | Surface: claude.ai with the Zia Tutor AI connector added, signed in with the Panaversity account, tool permissions set to Always allow for both groups, and the zia-tutor-ai skill uploaded as a zip. Model: Sonnet or Opus, not Haiku (this chat runs Claude Sonnet 5.5). Effort: left blank, see Open questions. Date chosen: 19 December 2026. |

## Open questions

One line per question you couldn't settle, with who can answer it.

- ☐ What effort level should the model run at? The book names Sonnet or Opus but no effort setting. — Panaversity support or your FDE instructor
- ☐ Who at Panaversity can see learner records, and how long are they kept? — Panaversity support
- ☐ Who do you contact if the Zia Tutor AI connector is down, since it is in Beta 1? — Panaversity support
- ☐ Does the course set standard KPI targets for FDE learners, such as concepts per week? — Your FDE instructor
