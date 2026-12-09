# Installation and Use Across AI Tools

## Compatibility

This pack uses Markdown, JSON, CSV and CSS. It has no runtime dependency. Each AI/coding environment has its own documented skill or instruction directory; there is no universal installation command.

## Installation

1. Extract the complete consultancy-website-design ZIP.
2. Preserve the folder structure and filenames.
3. Place the folder in the AI tool's supported skills/reference directory or inside the current project at skills/consultancy-website-design/.
4. Configure the native rule/agent file to read SKILL.md first.
5. Keep CLIENT_BRIEF.md and approved assets available to the AI.
6. Verify that all files listed in MANIFEST.md exist and are readable.

Do not copy only SKILL.md: it routes the agent to the detailed guides.

## Activation instructions

Tell the AI: “Use this Consultancy Website Design skill pack as the default standard for this project. Read SKILL.md and the relevant guides before acting. Follow the current client brief. By default, do not create a Contact page or any enquiry forms; use contextual WhatsApp click-to-chat actions, and remember the visitor must press Send. Keep services and university CTAs item-specific, list universities by country with verified official links, add Stories/Reviews only when requested and consented, and publish company documents only on the separate Company Documents page after approval. Follow SEO_AEO_GEO.md and ask for Search Console/GA4 setup information. Verify all work and report PASS, FAIL and NOT RUN honestly.”

## Environment-specific adaptation

- Folder-based coding agent: install the complete folder in its documented project/user skill location.
- IDE with a single instruction file: create a short adapter pointing to SKILL.md and require relevant supporting guides to be read.
- Chat workspace: upload the ZIP or extracted files as persistent project knowledge if supported.
- Tool without persistent memory/context: attach the complete pack at the start of each project.

Do not claim a global or persistent installation unless the platform confirms it. Do not invent tool-specific commands.

## Updating

When requirements change, update SKILL.md and the relevant guide, update MANIFEST.md and CHANGELOG.md, validate templates, rebuild the ZIP and verify the complete package before delivery.

## Limitations

The pack does not grant GitHub, browser, hosting, Search Console, Analytics, design-tool or deployment access. Use only actual connected permissions and tools. Never ask for passwords or secrets in chat. The skill does not replace legal review, official admissions/government sources, client approval or real QA.
