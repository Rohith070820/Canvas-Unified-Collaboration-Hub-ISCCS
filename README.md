# Canvas Unified Collaboration Hub (ISCCS)

A product proposal and clickable prototype for turning Canvas from a place where students submit work into a place where they coordinate it: group messaging, a unified academic calendar, and an AI coordination engine.

**[Live prototype](https://canvas-isccs.netlify.app/)** · **[Product proposal (PDF, 12 pages)](docs/Canvas-ISCCS-Product-Proposal.pdf)**

> Independent student concept for a product management case study. Not affiliated with or endorsed by Instructure. The prototype is a static mock; all activity, deadlines and engagement figures in it are invented sample data.

![AI Coordination Engine screen](docs/screenshots/04-ai-coordination-engine.png)

## The problem

> "Canvas tells me what to do, but not how to coordinate doing it."

Students finish a single piece of coursework across several tools: Canvas for the assignment, WhatsApp or Discord for the group chat, Google Calendar or Notion for deadlines, Zoom or Meet for calls. The proposal frames this as a structural gap, not a preference:

- Group project coordination happens outside Canvas, so it sits outside the institution's data governance (a FERPA exposure).
- Announcements have no delivery confirmation, so instructors cannot tell who has seen them.
- Canvas usage follows submission deadlines instead of becoming a daily habit.

## The proposal

ISCCS stands for Integrated Student Communication and Calendar System. It has three layers.

| Layer | What it adds |
|---|---|
| Group messaging | Course-scoped group chat created for every course and instructor-defined group, with typing indicators, presence and per-message read receipts |
| Unified calendar | Deadlines, class times, group meetings and office hours across all enrolled courses in one view |
| AI coordination engine | Five capabilities that actively coordinate student work (below) |

Messaging and calendar are table stakes. The differentiator is the AI coordination engine:

1. **Smart deadline aggregation.** Ranks upcoming work by time remaining, estimated workload and the student's own engagement history, then surfaces one actionable statement instead of a list.
2. **Auto group scheduling.** Reads group members' calendar availability and proposes a meeting time.
3. **Context-aware messaging.** Links a chat message to the assignment, module or deadline it is about.
4. **Missed activity detection.** Sends specific nudges when a student has not opened something that is due soon.
5. **Instructor visibility layer.** Shows participation, announcement read receipts and at-risk signals at course level.

The positioning shift is from Learning Management System to Learning Execution Platform: passive (tells students what to do) to active (coordinates how they do it).

## Prototype walkthrough

The prototype is one HTML file. Use the left navigation to move between screens.

| Screen | What to look at | Screenshot |
|---|---|---|
| Dashboard | AI deadline digest banner above the course cards | [view](docs/screenshots/01-dashboard.png) |
| Group Chat | Auto-scheduling suggestion, messages linked to assignments, read receipts, announcement acknowledgement | [view](docs/screenshots/02-group-chat.png) |
| Calendar | Cross-course calendar with deadlines, meetings and AI-scheduled events | [view](docs/screenshots/03-calendar.png) |
| AI Coordinator | Priority queue, missed-activity nudges, instructor visibility dashboard | [view](docs/screenshots/04-ai-coordination-engine.png) |
| Announcements | Acknowledgement-required announcements with read counts | [view](docs/screenshots/05-announcements.png) |

## Success metrics

**North Star: Weekly Active Collaborative Users (WACU).** Unique users who send at least one message, open the unified calendar, or acknowledge an announcement inside Canvas within a 7-day period. It measures habitual engagement instead of deadline-driven spikes.

Supporting metrics and 12-month targets, as set out in the proposal:

| Metric | Baseline in the proposal | Target (12 months) |
|---|---|---|
| DAU to MAU ratio | 0.18 (deadline-driven) | 0.40 or higher |
| Students using in-platform messaging | 0% (no feature) | 60% of enrolled students |
| External tool usage per student | 3 to 5 apps daily | Fewer than 2 apps daily |
| Assignment submission timeliness | Baseline at pilot schools | +15% on-time rate |
| Announcement read rate | Unknown (no tracking) | 80% read within 24 hours |
| Group project completion rate | Baseline at pilot schools | +20% successful completion |
| Student NPS | Baseline survey at launch | +12 points |
| Institution NRR at renewal | Current baseline | +3 percentage points |

## Roadmap

| Phase 1: Foundation MVP | Phase 2: Engagement layer | Phase 3: AI coordination engine |
|---|---|---|
| Course-scoped group messaging | Announcements with required acknowledgement | Smart deadline prioritization digest |
| Direct messaging (student to instructor) | File sharing inside group chat | Auto group scheduling suggestions |
| Unified cross-course calendar | Google Calendar and iCal two-way sync | Missed activity detection and nudges |
| Announcement read receipts | Mobile apps (iOS and Android) | At-risk student signals for instructors |
| Pilot with 3 partner institutions | Admin analytics dashboard for instructors | LTI extensibility for partner integrations |
| FERPA legal review | Context-linked messaging to assignments | General availability across all tiers |

Phase 1 is scoped at 12 weeks with 3 backend engineers, 1 frontend engineer, 1 senior designer, 1 QA engineer and a shared product manager.

## Key risks

| Risk | Mitigation |
|---|---|
| Institution IT blocks new real-time features | Opt-in at institution level, admin control panel from day one |
| Students stay on WhatsApp out of habit | Instructor-led adoption: students follow where coordination is directed |
| Real-time messaging cost exceeds LMS margins | Async-first architecture with near-real-time polling in Phase 1 |
| Notification overload | Nudges capped at two per day per student |

The full risk table, competitive context and business case are in the [proposal](docs/Canvas-ISCCS-Product-Proposal.pdf).

## What's in this repo

```
.
├── README.md
├── index.html                                 Interactive prototype (single file)
└── docs/
    ├── Canvas-ISCCS-Product-Proposal.pdf      Full product proposal
    └── screenshots/                           One image per prototype screen
```

## Run it locally

Download `index.html` and open it in a browser. There is no build step and nothing to install: it is plain HTML, CSS and JavaScript, with the Lato font loaded from Google Fonts.

## Credits

Product proposal and prototype by Rohith Kannambadi Mahendra ([LinkedIn](https://www.linkedin.com/in/rohith-k-m/) · [portfolio](https://rohith-kannambadi-mahendra.netlify.app/)).

The ISCCS concept comes from a BUS 286 (Project Management) course project at San José State University. _[Add teammates here if the research or prototype was shared work.]_

"Canvas" is a trademark of Instructure, Inc.
