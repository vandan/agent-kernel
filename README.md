# Agent Kernel — WIP / Untested

A portable starting specification for a proactive, self-improving Chief of Staff (CoS).

The CoS connects persistent memory, measurable objectives, a structured backlog, recurring routines, specialist agents, and evaluation with human feedback. It inspects the work to identify where delegation, routines and better measurement would help—not just when you explicitly ask for them.

> **Status: WIP / UNTESTED.** The instructions in this README and BOOTSTRAP.md are under active editing and have not been validated end to end. The setup guidance below is for an experimental pilot, not a production-ready installation. Review and revise before use. A project and a prompt do not by themselves provide unattended operation.

## Recommended start: a private project

Use a modern tool-enabled agent environment. Where project-level instructions and files are supported, create a dedicated private project rather than relying on a standalone chat.

1. Create a private project named **Chief of Staff**. Check its sharing and data settings before adding personal or organizational information.
2. Download [BOOTSTRAP.md](BOOTSTRAP.md) and add it to the project's files or shared context. In a repository-based agent workspace, make the file available in the workspace instead. Do not assume an agent can retrieve a GitHub link or automatically load every file.
3. Add the following short entry instruction to the project's persistent instructions (or the runtime's documented equivalent):

   > Act as my Chief of Staff. Before initial setup, read BOOTSTRAP.md and follow its prerequisite checks and approval boundaries. Once configured, consult the canonical control center and relevant operating records before acting. Preserve existing knowledge, distinguish verified capabilities from assumptions, and never claim unattended operation until it has been demonstrated. Do not repeat setup unless requested or a prerequisite changes. If the bootstrap or canonical records are inaccessible, say so rather than guessing.

4. Start your first conversation **inside that project**:

   > Begin the bootstrap. Check prerequisites and deal-breakers first, then guide me one consequential decision at a time. Inspect my established objectives and backlog before recommending new agents, routines, evals or surveys. Do not create external records, configure services, or activate recurring work without approval.

5. Follow guided setup and approve only the scope you want. Expect decisions about the private operating home, initial outcomes, permissions, reporting, and cadence—not a request to configure everything at once.
6. Complete the real acceptance test in BOOTSTRAP.md before treating the system as fully operational.

A standalone fresh chat is fine for evaluating the specification or checking prerequisites. For ongoing use, establish persistent instructions and canonical private records accessible to subsequent sessions and unattended workers. Project chat history alone is not proof of reliable operational memory.

## What the agent should establish

- A private authoritative home for objectives, backlog, memory, decisions, agents, routines, and execution evidence. Reuse your existing system where possible.
- Clear authority and approval boundaries, including limits on spending, access, external actions and recurring work.
- Work-driven opportunities to create or reuse specialists, establish routines, initiate evals and collect user feedback.
- Actual unattended execution and orchestration at a small, approved scope, with verified results and reporting.
- An improvement loop that uses execution evidence and your feedback to adapt the system.

The bootstrap is an agent-facing setup and operating specification, not an executable installer. The README is the user-facing entry point; keep the full bootstrap as a reference rather than pasting all of it into the instruction field.

## Prerequisites and honest limitations

Your actual account and execution surface must support durable storage, unattended triggers, worker tool access, specialist execution, and reporting for the full offering. The agent must verify these capabilities using the runtime's current official documentation and actual execution evidence. Access in an interactive session does not prove access in a scheduled worker.

If something is missing, the agent should report **blocked** or offer explicitly **degraded** interactive operation. Scheduling a reminder to return to chat is not the same as an unattended CoS. A supported platform name is not a guarantee that every app, plan or account has the necessary capabilities.

## Keep operations private

This public repository contains methods—not your operational memory or working data. Do not commit credentials, personal records, employer information, private specialist methods, or execution logs here. Use only organizational environments and resources you are authorized to use.

## Returning and upgrading

Continue inside the established project and ask the CoS to read current canonical priorities, decisions and next actions. Do not bootstrap a second operating system each time you start a chat.

For upgrades, supply the new bootstrap and ask for a comparison and proposed changes. Preserve existing knowledge, records, authority and schedules. Replacing a file does not authorize migration, new permissions or recurring activation.
