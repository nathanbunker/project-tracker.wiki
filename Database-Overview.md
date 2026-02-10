# Project Tracker — Database Overview

This page provides a **technical orientation** to the Project Tracker database.  
It is not intended to replicate the full SQL schema. Instead, it offers:

- A quick mental model of how data is organized
- A reference to major tables and their purpose
- Column-level descriptions sufficient for developers and API design

The authoritative definition of the schema remains the SQL source in the repository.

---

## Design Principles

The database reflects several core assumptions:

- **Projects and Actions are the primary units of work**
- **Time tracking is first-class**, not an afterthought
- **Planning is shallow and dynamic**, optimized for daily execution rather than long-range scheduling
- **Data structures favor clarity and manual reasoning** over abstraction or framework conventions

This schema evolved organically through real daily use rather than top-down design.

---

## Entity Relationships (Conceptual)

At a high level:

- A **Project** contains many **Actions**
- An **Action** may produce **Time Entries**
- Supporting tables provide:
  - Status
  - Tags or categories
  - Scheduling or ordering metadata

The goal is to model *real work flow*, not theoretical task management.

---

# Tables

> Each section below summarizes a table’s role and key columns.  
> Column lists are intentionally descriptive rather than exhaustive.

---

## `project`

### Purpose
Represents a unit of meaningful work that can contain one or more next actions.

Projects are durable and provide the primary grouping for time tracking and reporting.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Primary key |
| `name` | varchar | Human-readable project name |
| `description` | text | Optional longer context |
| `status` | varchar / enum | Active, paused, completed, etc. |
| `created_at` | datetime | Creation timestamp |
| `updated_at` | datetime | Last modification timestamp |

---

## `action`

### Purpose
Represents a **concrete next step** within a project.

Actions are the primary driver of daily execution and scheduling.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Primary key |
| `project_id` | integer (FK) | Owning project |
| `title` | varchar | Short actionable description |
| `notes` | text | Optional supporting detail |
| `status` | varchar / enum | Pending, in progress, done, deferred |
| `estimated_minutes` | integer | Planned effort for scheduling |
| `due_date` | date/datetime | Optional scheduling constraint |
| `order_index` | integer | Display or execution ordering |
| `created_at` | datetime | Creation timestamp |
| `updated_at` | datetime | Last modification timestamp |

---

## `time_entry`

### Purpose
Records **actual time spent** working on an action.

Time tracking supports both personal accountability and organizational reporting.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Primary key |
| `action_id` | integer (FK) | Associated action |
| `start_time` | datetime | When work began |
| `end_time` | datetime | When work stopped |
| `duration_minutes` | integer | Calculated or stored duration |
| `notes` | text | Optional description of work performed |

---

## `tag` *(if present)*

### Purpose
Provides lightweight categorization for filtering and prioritization.

Tags support distinctions such as:

- Commitment vs optional work  
- Meeting vs deep work  
- Administrative vs strategic effort  

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `id` | integer | Primary key |
| `name` | varchar | Tag label |
| `description` | text | Optional explanation |

---

## `action_tag` *(junction table, if present)*

### Purpose
Associates actions with zero or more tags.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `action_id` | integer (FK) | Linked action |
| `tag_id` | integer (FK) | Linked tag |

---

## `project_narrative`

### Purpose
Captures short, structured narrative observations recorded during daily execution of project work.

Entries preserve decisions, insights, risks, opportunities, and contextual notes that are not represented by tasks, time tracking, or status fields.  
Data is optimized for chronological review, synthesis, and future AI-assisted analysis rather than transactional workflow behavior.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| `narrative_id` | integer | Primary key |
| `project_id` | integer | Associated project |
| `contact_id` | integer | Related contact context |
| `provider_id` | varchar(30) | Optional external/provider reference |
| `narrative_date` | datetime | Timestamp of capture (defaults to current time) |
| `narrative_verb` | varchar(20) | Constrained narrative category (e.g., NOTE, DECISION, INSIGHT, RISK, OPPORTUNITY) |
| `narrative_text` | text | Unstructured narrative content |

---


# Schema Evolution Notes

This database was shaped by **daily operational use**, not theoretical normalization.  
As a result:

- Some redundancy may exist intentionally for clarity or performance.
- Naming conventions prioritize readability in SQL and Java code.
- Backward compatibility has occasionally taken precedence over purity.

Future refactoring should respect the system’s real-world workflow guarantees.

---

# Relationship to Future API and AI Integration

Understanding the schema is foundational for:

- Building a stable **read/write API**
- Supporting **LLM-driven task interaction**
- Enabling **safe automation** without corrupting planning logic
- Preserving **time-tracking integrity**

Any external interface should treat the database as:

> **Operational truth**, not merely storage.

---

# Next Steps for Documentation

Additional pages should describe:

- Full entity lifecycle rules
- Scheduling and daily planning constraints
- Time tracking semantics
- Concurrency and data integrity assumptions
- Proposed external API surface

These will define how AI and automation interact safely with Project Tracker.
