# Third-party notices

Licenses were checked against each upstream repository's `LICENSE` file on 2026-12-21. Modules adapted from an upstream project keep that project's copyright and license. The full text of each license is at the upstream link.

## Included

| Component | Upstream | License | Copyright |
| :-- | :-- | :-- | :-- |
| `skills/superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | MIT | Jesse Vincent |
| `skills/ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT | DietrichGebert |
| `skills/caveman` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Apache-2.0 | See upstream |
| `skills/anti-hallucinate` | [instantx-research/anthropic-anti-hallucinate-skills](https://github.com/instantx-research/anthropic-anti-hallucinate-skills) | MIT | InstantX Team |
| `sop/modules/planning-with-files` | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | MIT | Ahmad Adi |
| `sop/modules/saas-growth`, `launch-strategy` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | Corey Haines |
| `sop/modules/idea-refine`, `spec-driven-development`, `documentation-and-adrs` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | Addy Osmani |
| `sop/modules/internal-comms` | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 (`LICENSE.txt` kept in the folder) | Anthropic |
| `sop/modules/humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | MIT (`LICENSE` kept in the folder) | See file |
| `sop/modules/omml-latex` | [handpeng/word-formula-omml](https://github.com/handpeng/word-formula-omml) | MIT (`LICENSE` kept in the folder) | See file |
| `sop/modules/gravitas`, `gravitas-highstakes` | Declared `license: MIT` in the skill front matter | MIT | See skill |
| `skills/thinking-skills` | [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) | MIT | See upstream |
| `skills/plannotator` | [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | Apache-2.0 (text in `LICENSES/Apache-2.0.txt`) | See upstream |
| `skills/mcp-builder` | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 (`LICENSE.txt` kept in the folder) | Anthropic |
| `skills/security/modules/agent-skill-antivirus` and its alias `malware-trojan-antivirus` | [claude-world/claude-skill-antivirus](https://github.com/claude-world/claude-skill-antivirus) | MIT | See upstream |
| `skills/security/modules/appsec-guardrails`, `threat-modeling` | Bundled `LICENSE.txt` in each folder | Apache-2.0 | See files |
| `skills/security/modules/cli-security-guardian`, `skills/repo-ops/modules/pr-triage`, `repo-recap` | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | Apache-2.0 (text in `LICENSES/Apache-2.0.txt`) | See upstream |
| `skills/testing/modules/gh-fix-ci` | Bundled `LICENSE.txt` | Apache-2.0 | See file |
| `skills/testing` (3 modules adapted from addyosmani/agent-skills) | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | Addy Osmani |

The skills `migration`, `maintenance`, `student-app-builder`, `replica`, `reverse-engineer-anything`, `version-control`, `project-kt`, `multi-agent-basic`, `karpathy` and the `repo-ops` modules `issue-triage` and `pr-review` have no recorded upstream and are published as original work under the root MIT license.

Where a module was modified, it is marked as adapted in its `PROVENANCE.md`.

## Left out

These were in the original skill set but are not redistributed because a license could not be confirmed or is not permissive.

| Component | Upstream | Reason |
| :-- | :-- | :-- |
| `context-mode` | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Elastic License 2.0 (source-available, not open source) |
| `sop/modules/design-doc-mermaid` | [spillwavesolutions/design-doc-mermaid](https://github.com/spillwavesolutions/design-doc-mermaid) | No LICENSE file upstream |
| `sop/modules/threejs-parallax` | JudyZZ/threejs-parallax | Upstream repository not found, license unverifiable |
| `sop/modules/doc-coauthoring` | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring) | No license file in the skill folder |
| `sop/modules/code-simplifier` | Origin not recorded | License unverifiable |
| `security/modules/clawsec` | [prompt-security/clawsec](https://github.com/prompt-security/clawsec) | AGPL-3.0, a strong copyleft license that would apply to the whole repo |
| `security/modules/better-auth` | better-auth skills | No license found upstream |
| `security/modules/semgrep-rules` | Based on [trailofbits/skills](https://github.com/trailofbits/skills) | CC-BY-SA-4.0 (share-alike), not compatible with this repo's MIT license |
| `testing/modules/property-based-testing` | Based on [trailofbits/skills](https://github.com/trailofbits/skills) | CC-BY-SA-4.0 (share-alike), same reason |

Install the upstream versions directly if you want them.
