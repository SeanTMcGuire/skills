# Claude Code Skills

Personal Claude Code skills by [@SeanTMcGuire](https://github.com/SeanTMcGuire).

## What are skills?

Skills are reusable instructions that extend Claude Code's behavior. Each skill lives in its own directory with a `SKILL.md` file that tells Claude how to act when the skill is invoked.

See the [Claude Code skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) for more on how skills work.

## Installing a skill

```bash
# Install from this repo (installs all skills)
/plugin install https://github.com/SeanTMcGuire/skills

# Or clone and install manually
git clone https://github.com/SeanTMcGuire/skills ~/.claude/skills/SeanTMcGuire
```

## Skills

### `/algorithms-coach`

A Socratic algorithms tutor modeled on a CMU CS TA. Give it an algorithm and what you've figured out so far — it gives you the smallest possible hint to nudge you forward, then waits. Iterates until you understand the algorithm without ever lecturing or giving away the answer.

**Invoke:** `/algorithms-coach`

---

### `/interview-code-feedback`

Evaluates code written for interview practice at the staff/principal engineer level. Produces a structured scorecard followed by three company-specific interviewer paragraphs (Google, Meta, Stripe).

**Invoke:** `/interview-code-feedback`
