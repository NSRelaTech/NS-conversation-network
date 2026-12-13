# Comhairle — Reference for NS Conversation Network

**Date:** 2026-03-19
**Source:** https://github.com/crownshy/comhairle
**Repository:** [crownshy/comhairle](https://github.com/crownshy/comhairle)

## Why This Matters for NS Conversation Network

Comhairle is a participatory democracy platform (Rust + SvelteKit, AGPL-3.0) that solves many of the same problems as NS Conversation Network — enabling structured citizen deliberation at scale. Key parallels:

### Directly Relevant Patterns

**1. Unified "Grammar of Participation" data model**
They formalized a schema for deliberation data with these primitives:
- **Statements** — contributions with rhetorical roles (Question, Belief, Fact, Evidence, Refutation, Summary)
- **Reactions** — SimpleVote, Score, or QuadraticVote on any entity
- **Groups** — manual or algorithmic clustering of participants or statements
- **Generators** — who created something (Participant, Host, or Algorithm) with full traceability

This is a candidate data model for NS Conversation Network's backend. Their schema is at `data_model/schema.json` in the repo.

**2. Multi-tool workflow orchestration**
Conversations are multi-step flows where each step uses a different tool (survey → opinion mapping → AI Q&A → discussion). Their adaptor pattern makes tools pluggable. NS Conversation Network could adopt a similar architecture — especially if integrating Harmonica sessions as one step in a broader community deliberation flow.

**3. Anonymous participation with token-based return**
Citizens get a token stored in localStorage for returning to continue participation. Similar to what NS Conversation Network needs for neighborhood-level participation where full accounts create friction.

**4. Planner vs. Citizen role split**
"Conversation Builders" design flows, citizens participate. Maps directly to NS Conversation Network's community organizer vs. resident model.

**5. Polis integration**
They have a working Polis adaptor for opinion clustering. Polis is directly relevant to neighborhood-scale opinion mapping.

### Key Differences

| Aspect | Comhairle | NS Conversation Network |
|--------|-----------|------------------------|
| Scale target | National policy (Scottish Gov) | Neighborhood/city (Novi Sad) |
| Primary method | Multi-tool workflows | Conversation networks (social graph) |
| AI role | External LLM services, RAGflow tutor bot | Harmonica-facilitated deliberation |
| Tech stack | Rust + SvelteKit + K8s | TypeScript + Prisma + simpler infra |
| Maturity | 945 commits, staging + prod environments | Frontend MVP stage |

### What to Borrow

1. **Data model primitives** — their Statement/Reaction/Group schema is well-designed and could inform NS Conversation Network's data layer
2. **Statement role classification** — tagging contributions as Question/Belief/Fact/Evidence/Refutation/Summary improves analysis
3. **Adaptor pattern** — if NS Conversation Network will integrate multiple tools (Harmonica, polls, surveys), this pattern is proven
4. **Quadratic voting** — for community prioritization of neighborhood issues

### What NOT to Borrow

- K8s/Helm infrastructure complexity — overkill for NS Conversation Network's stage
- Rust backend — NS Conversation Network is TypeScript, keep it consistent
- HeyForm integration — simpler form solutions exist for the NS context
