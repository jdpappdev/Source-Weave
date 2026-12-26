# Repository review routing comparison

## Method

Manual static walkthrough of the baseline and candidate guidance using the same requests. The baseline is commit `6ccc57c` and a file snapshot is kept in the workflow hub's ECC audit folder. This comparison checks instruction coverage, not independent agent behavior or speed.

| Case | Baseline | Candidate | Evidence |
| --- | --- | --- | --- |
| Review ECC for useful ideas without installing it | Checks fit, license, permissions and overlap. | Adds a revision, evidence locator, owning skill and verification step for each proposal. | [ECC](https://github.com/affaan-m/ECC/tree/88e768f5966094ce7ee163d205ce61c0a566ae31) and its [Codex manifest](https://github.com/affaan-m/ECC/blob/88e768f5966094ce7ee163d205ce61c0a566ae31/.codex-plugin/plugin.json) |
| Fresh case: assess Skill Creator for a future workflow, read only | Checks original source and file-level license. | Explicitly routes any proposed implementation to its owner and leaves installation unapproved. | [Skill Creator](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/skill-creator/SKILL.md) and [license](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/skill-creator/LICENSE.txt) |
| Research a video tutorial's claims | Existing research workflow routes caption and frame extraction to Video Digest when available. | Routing remains unchanged. | Research workflow video guidance |
| Evaluate a repository containing an MCP hook | Checks dependencies and data flow. | Explicitly treats commands as evidence and requires a separate installation decision. | Candidate section 6 and ECC's manifest |

## Decision

Keep the addition for clearer handoffs and permission boundaries. The existing guidance remains intact. No upstream code was imported. No live agent comparison, performance measurement or installation was performed.
