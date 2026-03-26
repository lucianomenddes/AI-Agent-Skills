# 🤖 AI Agent Skills: Frontend Architect Reactjs v19

This repository contains a collection of **Agent Skills** designed to extend the capabilities of AI assistants (such as GitHub Copilot, Claude Code, and ChatGPT) with cutting-edge architecture patterns, specifically focused on the **React 19** and **Next.js 15** ecosystem.

These skills follow the open standard of [agentskills.io](https://agentskills.io), utilizing **progressive disclosure** to keep the model's context window clean and efficient.

## 🛠️ What are these Skills?

Unlike a simple "prompt," an **Agent Skill** is a modular set of instructions (`SKILL.md`), technical references, and executable scripts that teach the agent how to perform complex tasks with surgical precision.

### Available Skills in this Repo:

- **`frontend-architect-Reactjs_v19_Nextjs_v15`**: Specialist in React 19 (Actions, `useActionState`, direct refs) and Next.js 15 (App Router).
- **`shadcn-ui-master`**: Standardization of visual components and accessibility using Tailwind CSS.

---

## ⚖️ Pros and Cons

Using Agent Skills in GitHub Copilot changes the dynamic from "question-answer" to "expert orchestration."

### Advantages
- **Code Consistency**: Ensures the agent follows the same functional patterns across all files.
- **Smart Context**: The agent only loads technical details when the skill is activated (saves tokens and avoids confusion).
- **Zero Version Hallucination**: Forces the use of new APIs (like React 19) instead of obsolete patterns the model learned during base training.
- **Portability**: Your "golden rules" travel with you to any project.

### Disadvantages
- **Maintenance**: If a library changes its API drastically, you need to update the skill's reference file.
- **Initial Overhead**: Requires a folder configuration (`.agents/skills`) in the repository.
- **Model Dependency**: Less powerful models might ignore complex instructions within the `SKILL.md`.

---

## 🚀 How to install in a new project

The most efficient way to manage these skills is via **Git Submodules**, allowing you to update the rules in a single place and replicate them to all your projects.

### 1. Add Skills to the project
In the root of your frontend project, run:
```bash
git submodule add https://github.com/your-user/your-ai-skills.git .agents/skills
```

### 2. Sync (after cloning an existing project)
If you clone a repository that already uses this submodule, activate the skills with:
```bash
git submodule update --init --recursive
```

---

## 📂 File Structure
```text
.agents/skills/frontend-architect-Reactjs_v19_Nextjs_v15/
├── SKILL.md                  # Master instructions and activation triggers
├── references/               # Deep technical documentation (e.g., React 19 docs)
├── assets/                   # Code templates and success examples
└── scripts/                  # Validation scripts (Python/Node)
```

---

## 💡 How to use in Copilot

1. Open **GitHub Copilot Chat** in VS Code.
2. Ensure **Agent mode** is selected.
3. Type `/skills` to confirm that `frontend-architect-Reactjs_v19_Nextjs_v15` is active.
4. **Example command:**
   > "Create a product registration form using the rules from my v19 skill and shadcn."
