# Infrastructure Debt: Decision Framework

A folder-based system for ranking farm or homestead infrastructure projects by leverage, not by urgency.

## Why This Exists

You have more projects than time. Left to gut feel, you prioritize by whatever pain is loudest, not by what actually moves the operation forward, so the projects that matter stall because they're never the emergency. This folder makes the call based on the whole system instead of the loudest problem. (Full problem statement: `brief.md`.)

## How to Use It

### Step 1: List your projects

Copy `reference/project-template.md` once per project you're weighing. Answer every prompt: current state, what it does, revenue, what it enables, hard deadline, pain reduced.

### Step 2: Assign a tier

Use the hierarchy in `rules.md`:
- **Tier 1:** Revenue generation
- **Tier 2:** Enablement with a hard deadline
- **Tier 3:** Pain reduction (operational QoL)
- **Tier 4:** Nice-to-have

### Step 3: Check for a deadline override

Before you lock the order, ask of each project: is its deadline external and fixed, and is missing it irreversible (a lost season, animals exposed, the opportunity gone)? If yes, it jumps ahead of higher tiers until its window closes. This is the one case where tier order bends. See `rules.md`.

### Step 4: Rank and record

Fill in `reference/decision-matrix.md`: tier order first, override applied, then urgency within tier. That's your work sequence.

### Step 5: Ship, then update

Mark a project done when it ships, and the next one in line moves up. Re-check the overrides each season, since deadlines move.

## The Rule

Default order: revenue, then enablement, then pain reduction, then nice-to-have. The one exception: a hard external deadline with irreversible cost jumps the queue until its window closes. Ship in that order.

## Real Example

See `examples.md` for the framework applied to a real farm: brooder, barn (with the milking-parlour deadline), handling equipment, and the rest.

## Files in This Folder

- **brief.md**: The problem this solves.
- **identity.md**: Who this is for and why.
- **rules.md**: The decision framework (Tier 1-4).
- **examples.md**: Real projects ranked by the framework.
- **reference/project-template.md**: Template for assessing a new project.
- **reference/decision-matrix.md**: Spreadsheet-style ranking tool.
