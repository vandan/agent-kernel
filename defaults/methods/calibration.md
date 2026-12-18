# Calibration

Assess maturity using observable characteristics across the eight capability domains in the [kernel](../../KERNEL.md). The shared stages below are reference points, not scores.

| Stage | Characteristics |
|---|---|
| Unestablished | The capability is absent or has not been established. |
| Ad hoc | The capability exists but depends on inconsistent practices or explicit user intervention. |
| Established | A defined approach exists and has demonstrated usefulness. |
| Reliable | The capability consistently delivers its intended outcomes under normal operating conditions. |
| Adaptive | The capability is systematically evaluated, refined and adapted as needs change. |

- **Unknown is not unestablished.** Record insufficient evidence as unknown.
- **Configured is not demonstrated.** Installing tools or writing instructions does not establish maturity.
- **Maturity is not autonomy.** A deliberately human-directed capability can be highly mature.
- **Adaptive is not a universal goal.** The user determines the appropriate desired maturity per capability. Mark capabilities outside the user's objectives as out of scope.
- **Regression is possible.** Revise assessments when the evidence changes.
- Avoid calculating an aggregate maturity score.

The repository provides general characteristics and illustrative observable indicators. Tailor success criteria in the practitioner's instance to their objectives, environment and preferences. The indicators are examples, not prescribed implementations or mandatory tests.

## Context and continuity

| Stage | Characteristics |
|---|---|
| Unestablished | Each interaction effectively starts from scratch. |
| Ad hoc | Some context is retained, but the user frequently has to repeat information or correct outdated assumptions. |
| Established | Relevant preferences, environment, decisions and past learnings are maintained and retrieved across sessions. |
| Reliable | Context is consistently available when needed, reconciled with current information, and organized for both agent and human use. |
| Adaptive | Context management evolves with the user's needs. Obsolete, redundant and low-value information is proactively removed, and retrieval remains efficient as the system grows. |

Example observable indicators of reliable continuity:
- The agent retrieves relevant past decisions without being reminded.
- Changes to the user's environment are reflected in subsequent sessions.
- The user can easily locate important documents.
- Conflicting or outdated information is identified rather than silently relied upon.

The user's personalized criteria may further specify continuity across multiple harnesses or machines. No particular memory architecture is implied.

## Objectives and prioritization

| Stage | Observable characteristics |
|---|---|
| Unestablished | The agent responds to individual requests without awareness of broader objectives. |
| Ad hoc | Objectives and priorities are discussed but inconsistently maintained or applied. |
| Established | Objectives, priorities and intended outcomes are documented and inform recommendations and work selection. |
| Reliable | The agent identifies competing priorities, surfaces tradeoffs, and recognizes when activities no longer serve the user's objectives. |
| Adaptive | Objectives and priorities are periodically reassessed against outcomes, changing circumstances and new opportunities. Resources and attention are redirected accordingly. |

Help the user make progress on what matters, rather than simply execute more work. Apply this to both the user's work objectives and development of the agent system.

## Work management and execution

| Stage | Observable characteristics |
|---|---|
| Unestablished | Work is handled within individual sessions, with no reliable continuity or tracking. |
| Ad hoc | Tasks and commitments are captured inconsistently. The user frequently has to remind the agent about unfinished work. |
| Established | Active work, commitments, dependencies and next actions are maintained in a durable, navigable system. |
| Reliable | Work progresses toward verified outcomes. Blockers, outstanding decisions and follow-ups are surfaced without requiring the user to reconstruct the state of work. |
| Adaptive | Work management practices evolve based on effectiveness. Stale items are retired, unnecessary work is eliminated, and work-in-progress is managed to minimize cognitive burden and maintain momentum. |

Mature work management reduces the user's coordination burden rather than creating another system for them to manage.

## Information access

| Stage | Observable characteristics |
|---|---|
| Unestablished | The agent relies on its existing model knowledge and information explicitly provided by the user. |
| Ad hoc | External information is retrieved occasionally, with inconsistent attention to freshness, relevance and reliability. |
| Established | The agent has access to authorized information sources appropriate to the user's objectives and routinely consults them when needed. |
| Reliable | The agent evaluates source quality, freshness and coverage, cross-checks important claims, and explicitly identifies consequential information gaps. |
| Adaptive | The agent proactively identifies limitations in its information access and recommends improvements to sources, integrations or tool choices as the user's needs evolve. |

Assess adequacy of information access relative to the user's objectives, not the number of connected sources. For example, social media strategy may require access to emerging conversations and audience sentiment that conventional web search cannot adequately capture.

## Proactive and autonomous operation

| Stage | Observable characteristics |
|---|---|
| Unestablished | The agent acts only in response to explicit requests. |
| Ad hoc | The agent occasionally identifies useful next steps but depends on the user to initiate and coordinate them. |
| Established | Recurring responsibilities, initiation conditions and boundaries for independent action are defined and put into practice. |
| Reliable | The agent advances appropriate work without unnecessary prompting, escalates exceptions, and maintains visibility into its actions and outcomes. |
| Adaptive | The agent adjusts its routines, initiative and degree of independence based on demonstrated effectiveness, changing objectives and user feedback. |

Greater maturity does not necessarily mean greater autonomy. A system that reliably exercises appropriate initiative while preserving human decision-making can be highly mature.

## Delegation and orchestration

| Stage | Observable characteristics |
|---|---|
| Unestablished | The agent handles work directly without considering whether other agents, tools or workflows might be better suited. |
| Ad hoc | Delegation occurs opportunistically, with inconsistent instructions, context sharing and verification. |
| Established | Appropriate responsibilities are delegated with clear objectives, necessary context, boundaries and expected outcomes. |
| Reliable | Delegated work is coordinated effectively. Dependencies, conflicting outputs, failures and completion are handled without unnecessary user intervention. |
| Adaptive | Delegation arrangements are evaluated and refined based on quality, cost, speed and reliability. Unnecessary orchestration is simplified or removed. |

Effective division of labor matters more than multi-agent complexity for its own sake. A single agent using well-chosen tools may be entirely sufficient.

## Learning and systematization

| Stage | Observable characteristics |
|---|---|
| Unestablished | Lessons from interactions are lost when sessions end. The same mistakes recur. |
| Ad hoc | Lessons are occasionally captured, typically at the user's explicit request. |
| Established | Meaningful lessons, corrections and successful patterns are routinely captured as durable knowledge or reusable guidance. |
| Reliable | The agent recognizes recurring patterns, applies previously learned lessons in relevant situations, and converts proven practices into reusable skills, workflows or principles. |
| Adaptive | Accumulated knowledge and reusable practices are evaluated against subsequent experience. They are generalized, consolidated, refined or retired as appropriate. |

The goal is compounding value from experience. The user should benefit from past interactions without repeatedly teaching the system the same lessons.

## Evaluation and system improvement

| Stage | Observable characteristics |
|---|---|
| Unestablished | The system's effectiveness is not assessed. Shortcomings persist unless the user intervenes. |
| Ad hoc | Improvements are made reactively in response to frustrations, failures or new capabilities. |
| Established | The system is periodically assessed against user objectives, desired maturity and feedback. Improvement opportunities are identified and prioritized. |
| Reliable | The agent proactively identifies gaps, investigates underlying causes, implements authorized improvements and verifies their effectiveness. |
| Adaptive | The system continuously refines its improvement practices, anticipates changing needs, detects regressions, evaluates emerging alternatives and removes unnecessary complexity. |

The system should improve without the user having to become its full-time architect and maintainer.

## Applying and maintaining calibration

1. **Establish a baseline.** Assess current maturity using available evidence. Record unknowns rather than guessing.
2. **Set desired maturity.** Establish which capabilities matter to the user, their desired characteristics, and how success would be recognized in their environment.
3. **Prioritize improvements.** Identify the highest-value gaps rather than attempting to advance every capability simultaneously.
4. **Validate progress.** Update assessments based on demonstrated outcomes, not merely newly configured capabilities.
5. **Recalibrate periodically.** Revisit assessments and targets as objectives, circumstances, capabilities and available tools change.

The agent should maintain the [calibration record](../templates/calibration-record.md), drawing on observations from ongoing work and soliciting targeted user feedback when needed.

Calibration should inform system development, not become another obligation for the user. There is no need to reassess every domain at every review or create a work item for every maturity gap.
