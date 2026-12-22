# vibexe-disegn

Repository: github.com/BoltaboyevRahmatillo/vibexe-disegn (skill name: `vibexe-design`)

A design skill for AI coding agents. It makes the agent pick one original visual direction per website, name the brand properly, and build real interactive components instead of a generic template.

## What is inside

- `SKILL.md` holds the rules: naming, visual do's and don'ts, a short decision step, nine layout patterns (A to I), and engineering standards.

## How to use it

1. Copy the `vibexe-design` folder into your agent's skills directory (check your agent's docs for the skills folder), or paste the body of `SKILL.md` into the system prompt of any other agent.
2. Ask for a site as usual, for example "Build a landing page for a courier service in Tashkent with a price calculator".
3. The agent will pick one pattern, choose a surface, one type system and one accent, then build the page.
4. To force a direction, describe it in your request ("light, editorial", "dark with amber", "pattern C"). Whatever you describe overrides the skill.
5. Industry shortlists and a variation rule keep two projects from ending up with the same look, hosting sites included.

## In VibexeAether Sol

Sol applies this skill automatically to website and UI tasks. If you describe the design yourself, Sol follows your description instead.

## Notes

- Give the agent your real brand name. Otherwise it invents one.
- Vary the pattern between projects, or all your sites will start to look alike.

## Version 3

Exact type and spacing values, no invented facts, no utility classes without a framework, and a visual check before handing over.
