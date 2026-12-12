# AI entry point for MizeHesab_Deployments

This folder tells an AI agent (and a person) how AI work is set up for this
repository: which rules apply, which groups and agents relate to it, and
where the central configuration lives.

| File | Holds |
|---|---|
| `AGENT_MANIFEST.yaml` | machine-readable links: related groups and agents, rule and knowledge sources, the expected configuration version |
| `PROJECT_RULES.md` | rules for this repository only |
| `GROUPS.md` | the related work groups, in words |
| `CONTEXT.md` | what an agent needs to know about this repository, and where the central configuration lives |
| `SKILLS/`, `KNOWLEDGE/`, `DECISIONS/` | approved repository-local skills, knowledge and decisions |

Changes that the project owners ask for are committed directly. Before a
fundamental change, the owners are asked first.

This repository is public: this folder holds pointers to the global
configuration only, no group names and no private content.
