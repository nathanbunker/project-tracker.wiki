# Project Tracker — Daily and Weekly Workflow

This page explains **how Project Tracker is actually used in practice**.  
Rather than describing database structure or UI elements in isolation, this document focuses on:

- The real daily workflow
- The weekly rhythm of planning and reporting
- The primary functional capabilities of the application

This operational view is essential groundwork for future **API design** and **AI interaction**.

---

# Core Mental Model

Project Tracker is built around a simple execution loop:

1. Identify the **next concrete action**
2. Allocate **realistic time**
3. Execute and **record actual effort**
4. Decide the **next action**
5. Repeat daily and review weekly

The system is intentionally optimized for **short-horizon execution**, not long-range planning.

---

# Primary Interface: The Actions Page

The **Actions page** is the operational center of the application and is typically left open all day.

It is organized into **three columns**:

## Left Column — Project Context

Displays the currently selected project, including:

- Project name and human-readable description  
- Goals associated with the project  
- Planned work for today and the future  
- Recently completed actions  

This provides **situational awareness**, though it is referenced less frequently during active execution.

---

## Middle Column — Current Action

Represents the **single action currently in progress**.

Key capabilities:

- View and optionally edit the action description  
- Add **notes** without changing the action itself  
- Record a **completion summary** when finished  
- Mark the action as:
  - **Completed**, or  
  - **Deleted** (no longer relevant)  

### Creating the Next Action

Upon completion, a new action can be scheduled by entering:

- Target **project**
- Action **verb/intent** (e.g., “I will…”, “I have committed…”)  
- Human-language description  
- Optional **date** (defaults to today)  
- Optional **time estimate**  

The system parses natural language scheduling and creates the next actionable item.

Time estimation is **critical** and heavily used for daily planning accuracy.

---

## Right Column — Time, Commitments, and Schedule

Provides real-time operational visibility.

### Time Tracking Summary

Displays:

- **Time worked today**
- **Total rounded time for the week**

Weekly totals are rounded to the **nearest half hour per project** to produce realistic reporting.

---

### Daily Commitment Analysis

Breaks the day into:

- Completed work  
- Meetings  
- Committed tasks  
- Planned tasks  
- Optional (“might do”) tasks  

If scheduled work exceeds **8 hours**, the system flags **over-commitment**.  
This enforces honest planning and often triggers renegotiation of commitments.

---

### Action List and Scheduling View

Shows:

1. **Overdue actions**
2. **Today’s scheduled actions**
3. **Meetings**
4. **Future planned work**

An optional planning view reveals the **next four working days**, determined dynamically by whether work is scheduled on a day.

This supports short-term workload balancing.

---

# Editing and Managing Actions

Detailed edit view allows:

- Changing scheduled date  
- Adjusting verb/intent  
- Updating description and notes  
- Setting **time estimate**  
- Adding **deadline** distinct from planned date  
- Storing **reference links**  
- Marking **template actions**  
- Assigning **priority ordering** for daily routines  

Templates enable recurring operational hygiene such as:

- Clearing email  
- Planning the day  
- Writing weekly updates  
- End-of-day shutdown  

---

# Project Management Functions

The **Projects page** provides:

- Active vs inactive project filtering  
- Project creation and editing  
- Human-readable descriptions  
- Adjustable naming aligned to personal mental models  

## Project Review Mechanism

Projects can be configured for **periodic review** (weekly, monthly, etc.).

If no activity occurs within the interval, the project is surfaced for review.

This supports long-term awareness, though it is currently underused.

---

## Scheduling from Templates

At the end of each week:

- Template actions are displayed in a grid
- Specific days of the upcoming week are selected
- Recurring hygiene and reporting tasks are scheduled in minutes

This is the **primary weekly planning mechanism**.

---

## Goal Review

Goals represent **long-horizon intentions** (monthly or yearly).

The system can display progress toward these goals, though this feature is not heavily used yet.

---

# Time Tracking Model

## Clock Behavior

- Manual start/stop via UI indicator  
- Visible in the browser title for passive awareness  
- Tracks real working time across actions  

---

## Weekly Rounding Rules

Per project:

- **< 7 minutes → 0 minutes reported**
- **≥ 7 minutes → rounded to nearest 30 minutes**

This captures real effort without noisy precision and produces readable reports.

---

## Weekly Reporting

End-of-week report includes:

- Time spent per project  
- Actions completed  
- Chronological activity  

Used to generate a **status update for leadership** and ensure accountability.

---

# Daily Operating Rhythm

## Morning

1. Start the clock  
2. **Clear email to zero**
   - Immediate responses or new actions created  
3. **Plan the day**
   - Ensure ≤ 8 hours scheduled  
   - Reschedule or renegotiate as needed  

---

## During the Day

- Select next action based on:
  - Commitments
  - Available time before meetings
  - Task size vs remaining time block  

- Execute with timer running  
- Pause timer when away  

---

## End of Day

1. Clear email again (capture, not respond)  
2. Plan tomorrow realistically  
3. Leave with **no unresolved mental load**

This enables complete disengagement from work after hours.

---

# Weekly Rhythm

At week’s end:

- Generate time and action reports  
- Produce leadership update  
- Schedule next week from templates  
- Optionally review dormant projects and long-term goals  

---

# Operational Reality

The system is **not followed perfectly** every day.

However:

- The workflow is always recoverable  
- Re-engaging the process quickly restores order  
- Consistency over time produces clarity, accountability, and reduced stress  

---

# Functional Summary

Project Tracker fundamentally provides:

- Next-action execution management  
- Honest daily capacity planning  
- Continuous time accountability  
- Short-term scheduling visibility  
- Weekly reporting structure  
- Recoverable productivity discipline  

These behaviors define the **true system contract** that any future:

- API surface  
- Automation  
- AI agent integration  

must preserve.
