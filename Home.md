# Project Tracker — Overview and Rationale

**Project Tracker** is a personal productivity application I built to support how I actually work. It is inspired by David Allen’s *Getting Things Done (GTD)* methodology, but it is not intended as a canonical or complete GTD implementation. Many such tools already exist. This one exists because it fits my thinking and has proven durable under real workload pressure.

The application was originally created while I was working as a consultant in public health, primarily supporting Immunization Information Systems (IIS). At that time, I routinely supported 10–12 clients simultaneously, each with multiple parallel projects, deadlines, and competing demands. I needed a way to:

- Maintain a realistic plan for each day  
- Avoid over-committing  
- Know when I could *not* meet a commitment and communicate that early  
- Keep my own accountability without relying on external management  

Today, I use the same system in my role at the American Immunization Registry Association (AIRA). While I now work for a single organization, my projects span many domains, time horizons, and collaboration models. Project Tracker remains the primary way I plan my days, manage commitments, and track effort.

---

## Design Philosophy

At its core, Project Tracker is built around two concepts:

- **Projects**
- **Actions**

This comes directly from a classic GTD example: cleaning out a garage is not actionable until you identify the *very next concrete step*. Planning every future step is unnecessary and often counterproductive. Progress happens one action at a time.

In Project Tracker:

- Work is represented as a set of projects  
- Each project has one or more *next actions*  
- Only the next action matters right now  
- Planning is shallow by design; typically only a few days ahead  

This avoids speculative planning while still providing structure.

---

## A Typical Day Using Project Tracker

### Morning Setup

Each workday begins with two fixed actions:

1. **Clear email**
   - Inbox is processed to zero  
   - If something can be handled in under ~2 minutes, it is done immediately  
   - Otherwise, a task/action is created  
   - All email is archived; nothing lingers as “unprocessed”  

2. **Plan the day**
   - I plan an 8-hour workday  
   - Each task has an estimated duration  
   - The system enforces a hard cap: no more than 8 hours of scheduled work  
   - If I exceed that limit, I must remove, defer, or renegotiate tasks  
   - This often results in proactively notifying others that something will not be completed that day  

This step is critical. The goal is realism, not optimism.

---

### During the Day

Tasks are grouped and ordered using simple tags and conventions:

- **Commitments**  
  Appear at the top. These are promises or externally visible obligations.

- **Default next task**  
  When motivation is low, I let the system choose what I do next.

- **Flexible tasks**  
  Items I *will do* or *might do*. “Might do” tasks do not count toward the daily time total.

- **Meetings**  
  Listed at the bottom. Their actual sequence is dictated by my calendar, not task order.

I can work tasks in any order, but the default ordering removes decision fatigue. When I have short gaps between meetings, I select small tasks. When focus is available, I tackle larger ones.

Each task runs with a timer. I compare actual time spent against my estimate. Over time, this has made my estimates more accurate. Going over time is acceptable when the work genuinely requires it; the data still matters.

---

### End of Day Shutdown

The day ends with two final actions:

1. **Clear email again**
   - Usually no replies at this point  
   - Action items are captured for the next day  

2. **Plan tomorrow**
   - Ensure the next day is set up realistically  
   - No unresolved mental load is carried overnight  

When this process is followed, work stays at work. I leave knowing tomorrow is already handled.

---

## Time Tracking and Accountability

Project Tracker continuously records time spent by project and action. This serves two purposes:

- **Personal accountability**  
  I can see where my time actually goes, not where I assume it goes.

- **Organizational reporting**  
  I can accurately report how my effort is distributed across projects and responsibilities.

Time tracking is not punitive; it is diagnostic.

---

## Technical Notes (High Level)

- Implemented in Java  
- Uses simple Java Servlets to render HTML  
- Pages are largely static, with targeted JavaScript and backend calls for updates  
- Clean, minimal CSS template  
- Checked into GitHub  
- Documentation is maintained in the GitHub wiki  

---

## Looking Forward

This application now serves a second purpose: **a testbed for exploring how AI can interact with structured plans, tasks, and real work history**. Before introducing new APIs or AI-driven behavior, the system needs to be well-documented and understandable on its own.

This page establishes that foundation.
