# Infrastructure Debt: Decision Framework

A folder-based system for ranking farm/homestead infrastructure projects by leverage, not by urgency.

## Why This Exists

You have more projects than time. Not all projects are equal. Some generate revenue. Some enable other critical projects. Some reduce daily pain. Some are nice-to-have. Without a framework, you prioritize by loudest pain, not actual impact. Projects stall. Revenue gets delayed. Operations suffer.

This folder gives you a decision framework so you can see the full system and know what to work on next.

## How to Use It

### Step 1: List Your Projects

Create a new `project-template.md` file for each infrastructure project you're considering. Answer every question:
- What's the current state?
- What does it do?
- Does it generate revenue?
- Does it enable other projects?
- Is there a hard deadline?
- How much pain does it reduce?

### Step 2: Assess Against the Tiers

Use the decision hierarchy in `rules.md`:
- **Tier 1:** Revenue generation
- **Tier 2:** Enables other projects with hard deadline
- **Tier 3:** Pain reduction / operational QoL
- **Tier 4:** Nice-to-have

### Step 3: Rank Within Your Tier

If you have multiple Tier 1 projects, which has the earliest deadline or biggest revenue impact? That's your next project.

### Step 4: Update Your Decision Matrix

Fill in `reference/decision-matrix.md` with all your projects. Rank them by tier, then by urgency within tier. That's your work sequence.

### Step 5: When You Ship a Project, Update Status

Mark it "Done." The next project in your tier moves up.

## The Rule

Revenue and enablement (with deadline) beat pain reduction. Pain reduction beats nice-to-have. Ship in that order.

## Real Example

See `examples.md` for how this works on a real farm (brooder, barn, equipment, etc.).

## Files in This Folder

- **brief.md** — The problem this solves.
- **identity.md** — Who this is for and why.
- **rules.md** — The decision framework (Tier 1-4).
- **examples.md** — Real projects ranked by the framework.
- **reference/project-template.md** — Template for assessing a new project.
- **reference/decision-matrix.md** — Spreadsheet-style ranking tool.
