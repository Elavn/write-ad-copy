# Write Ad Copy

An Agent Skill for writing hooks, design headlines, storytelling carousels and ads from an actual buyer decision. It checks the offer against the brief, compares creative approaches, and critiques what a reader could infer from the finished copy. It includes Nigerian audience research and a worked ajo pilot case.

## Install

From the project where you want to write copy, run this command with Node.js and npm installed. A private GitHub repository requires read access in Git.

```sh
npx skills add Elavn/write-ad-copy --skill write-ad-copy --agent codex gemini-cli claude-code --copy -y
```

Keep only the agent names you use. Add `-g` for a user-wide installation. With a local checkout, replace `Elavn/write-ad-copy` with the path to the checkout. Start a fresh agent session and ask it to use `write-ad-copy`.

## Try it

> Use write-ad-copy to write a three-card WhatsApp carousel for a shoe repairer in Jos. Parents can send a photo for an estimate. Collection is in person. The goal is to get enquiries before parents replace a pair of school shoes.

Give the audience, placement, confirmed offer and intended action when you have them. For copy only, specify the format and number of options. For an editorial review, ask which hook the evidence supports and which claim needs proof.

## Project memory

After a major critique, the skill can save a tested editorial lesson under `.write-ad-copy/lessons/` in the active project when the host has write access. Both project and user-wide installations use project-specific lessons.

The [skill instructions](skills/write-ad-copy/SKILL.md), [research and critique workflow](skills/write-ad-copy/references/context-and-critique.md) and [editorial cases](skills/write-ad-copy/evals/editorial-cases.md) are included in the installation.
