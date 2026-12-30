# Job Application Skills

A set of AI assistant skills for tailoring CVs, writing cover letters, screening job
listings for red flags, and answering application form questions — built for use with
Claude Skills, and adaptable to ChatGPT Custom GPTs or Gemini Gems.

## What's here

- **job-application-protocol/** — the full compiled system, everything in one skill
- **job-fit-flag-analyzer/** — screens a job description for red flags and dealbreakers before you invest time
- **cv-tailoring-engine/** — rewrites your CV against a specific job description
- **cover-letter-writer/** — writes a tailored, non-generic-sounding cover letter
- **application-qa-assistant/** — answers open-text application questions and prepares interview answers in your own voice

## Setup

Each skill needs your own profile before it can do anything useful. Copy
`references/PROFILE_TEMPLATE.md` from any of the folders above, and either:

1. Paste it into a new conversation with the AI assistant and answer its questions, or
2. Fill it in yourself first, then save it as `references/profile.md` next to the skill.

None of these skills come with anyone's personal data pre-filled. The template is blank
by design. Every skill reads `references/profile.md`, so keep that file name.

## Using with Claude

Zip the skill folder (it contains `SKILL.md` and a `references/` folder) and upload it as
a Skill in Claude's settings.

## Using with ChatGPT or Gemini

Versions for ChatGPT Custom GPTs and Gemini Gems are planned, not included yet. The
`SKILL.md` text can be pasted into a Custom GPT's instructions as a starting point, with
the profile template uploaded as a Knowledge file, but it is untested there.
