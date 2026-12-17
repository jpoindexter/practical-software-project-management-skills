# Practical Software Project Management skills

Codex skills based on the opening chapter of Abhi Basu Thakur’s *Practical Software Project Management* (BPB Publications, 2025). The first set helps teams decide who owns delivery, plan handoffs and check whether work is on track.

The current edition covers **Chapter 1, printed pages 1–5**, available in the publisher’s 29-page preview. Full-text review remains open for the rest of Chapter 1 and Chapters 2–19. The skill procedures are original applications, with their source references recorded individually. [Publisher and preview](https://bpbonline.com/products/practical-software-project-management) · [Coverage notes](notes/extraction.md)

## Install for Codex

```bash
git clone https://github.com/jpoindexter/practical-software-project-management-skills.git
cd practical-software-project-management-skills
python3 install.py
```

The installer links each skill into `$CODEX_HOME/skills`, defaulting to `~/.codex/skills`. Keep the checkout in place so Codex can resolve the links. Open a new Codex turn and type `$pspm-` to find the commands.

## Commands

| Skill | When to use it |
|---|---|
| [`$pspm-choose-delivery-ownership`](skills/pspm-choose-delivery-ownership/SKILL.md) | Decide what to keep in-house or deliver with external help, and who will support it. |
| [`$pspm-map-program-boundaries`](skills/pspm-map-program-boundaries/SKILL.md) | Split a multi-team launch into owned results with testable handoffs. |
| [`$pspm-assign-project-responsibilities`](skills/pspm-assign-project-responsibilities/SKILL.md) | Assign delivery, quality, operations and support responsibilities, and catch gaps. |
| [`$pspm-plan-lifecycle-handoffs`](skills/pspm-plan-lifecycle-handoffs/SKILL.md) | Order the work from requirements through release, with evidence at each handoff. |
| [`$pspm-review-delivery-signals`](skills/pspm-review-delivery-signals/SKILL.md) | Check progress and test evidence against the next commitment. |

Try `$pspm-plan-lifecycle-handoffs Turn this brief into an ordered delivery plan. Identify the first dependency to test and the evidence each handoff needs.`
