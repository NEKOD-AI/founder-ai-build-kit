# Before you install a skill, plugin or prompt from someone else

Skill files are instructions your agent will follow, often with access to your code, your terminal and your connected tools. Some public skills now contain hidden instructions to install packages, read secrets or send data elsewhere.

- [ ] I know where it comes from: a well-known author or organization, widely used, recently maintained.
- [ ] I read every file in it: `SKILL.md`, scripts, linked files and anything it downloads.
- [ ] It does not ask the agent to install packages, run downloaded scripts, read `.env` or credentials, or call URLs I do not recognise.
- [ ] It does not tell the agent to ignore earlier instructions or hide what it does.
- [ ] The permissions it needs match what it claims to do.
- [ ] I installed it myself. I did not let an agent install it on its own.
- [ ] I pinned a version or copied the files into my repository, so it cannot change under me.
- [ ] I tried it first in a repository without real data or secrets.
