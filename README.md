# Android App Generator Skill

A reusable instruction file for AI coding agents with filesystem and terminal access.

## Use
Give your agent the raw URL to `SKILL.md`, then send:

```text
Read and follow the skill at:
https://raw.githubusercontent.com/krunal-laxmisooft/000-krunal-android-skill-test/main/SKILL.md

APP_NAME: Quick Notes
PACKAGE_ID: com.example.quicknotes
APP_PROMPT: Build an offline notes app with create, edit, delete, search, Room persistence, and light/dark themes.

Create the actual project in the current workspace. Run build, tests and lint if available. Report blockers and verified APK location.
```

The agent must be able to fetch the file or you must provide it locally. A GitHub link alone does not install a skill in every agent. For agents supporting local Agent Skills, install the skill folder in the agent's documented skills directory. For GitHub Copilot repository skills, use `.github/skills/000-krunal-android-skill-test/SKILL.md` in the target repository if supported by your client. Android SDK, compatible JDK, Gradle and dependency access are needed for building.
