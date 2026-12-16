# Project-rules-file
Internship
# Task 19 – Project Rules File

## 📌 Project Overview

The **Project Rules File** demonstrates how an `AGENTS.md` file helps AI coding agents understand and follow project-specific instructions.

It provides clear guidelines about the project's technology stack, folder structure, coding standards, security practices, testing requirements, and development workflow.

The main objective is to improve AI-generated code quality, maintain consistency, reduce unnecessary changes, and make AI-assisted development more reliable.

## 🎯 Objectives

- Create a project-specific `AGENTS.md` file.
- Help AI agents understand the existing project structure.
- Define coding standards and naming conventions.
- Provide installation, execution, and testing instructions.
- Establish database and API handling guidelines.
- Define security and input validation requirements.
- Prevent unnecessary modifications to existing files.
- Compare AI-generated code with and without project instructions.

## 🛠️ Technologies Used

The technology stack and dependencies are identified by inspecting the existing project.

- **AGENTS.md** – AI agent project instructions.
- **Markdown** – Documentation.
- **Existing project stack** – Follow the actual technologies and dependencies discovered during project inspection.

## 📂 Project Structure

```text
Task_19_Project_Rules_File/
│
├── AGENTS.md
├── README.md
│
├── examples/
│   ├── without-project-rules.md
│   └── with-project-rules.md
│
└── screenshots/
```

## 📖 About AGENTS.md

`AGENTS.md` is a documentation file that provides instructions to AI coding agents working on a project.

It helps AI agents understand:

1. Project overview and technology stack.
2. Folder structure and important files.
3. Installation and execution commands.
4. Coding standards and naming conventions.
5. Database and API handling rules.
6. Security and validation requirements.
7. Testing guidelines.
8. Actions that must be avoided.
9. Before-and-after development workflow.

## ⚙️ How to Use

1. Place `AGENTS.md` in the appropriate project directory.
2. Open the project using an AI coding assistant that supports project instruction files.
3. Ask the AI agent to perform a coding task.
4. The agent should read and follow the project instructions before modifying code.
5. Review the generated changes.
6. Run the required tests before accepting the changes.

**Example prompt:**

```text
Read AGENTS.md before making any changes.

Add input validation to the existing user registration feature.
Follow the project's coding standards and existing structure.
Do not modify unrelated files.
Add or update relevant tests.
Explain all changes made.
```

## 🧪 AI Output Comparison

The same coding task is performed in two different ways.

### 1. Without Project Rules

The AI agent generates code without receiving project-specific instructions.

Possible issues include:
- Inconsistent coding styles.
- Incorrect file placement.
- Missing validation.
- Missing tests.
- Unnecessary file modifications.
- Use of unsuitable dependencies.

### 2. With Project Rules

The AI agent reads and follows `AGENTS.md` before generating code.

Expected improvements include:
- Consistent coding standards.
- Correct project structure.
- Better input validation.
- Appropriate testing.
- Fewer unnecessary changes.
- Better alignment with existing technologies.

**Actual outputs are documented in:**

- `examples/without-project-rules.md`
- `examples/with-project-rules.md`

## 📊 Comparison

| Criteria | Without AGENTS.md | With AGENTS.md |
|---|---|---|
| Coding Style | May be inconsistent | Follows defined standards |
| Project Structure | May use unsuitable locations | Follows existing structure |
| Validation | May be incomplete | Follows validation rules |
| Testing | Tests may be overlooked | Follows testing requirements |
| Dependencies | May suggest unnecessary packages | Respects existing dependencies |
| File Changes | May modify unrelated files | Limits changes to task scope |

*The comparison should be based on the actual generated examples, not assumed results.*

## 🔐 Security Guidelines

- Never expose API keys, passwords, or secrets.
- Validate and sanitize user inputs.
- Follow secure database handling practices.
- Avoid hardcoding sensitive information.
- Do not modify unrelated project files.
- Require human review before accepting AI-generated changes.

## 🚫 Restrictions

The AI agent must never:

- Delete or overwrite existing files without permission.
- Modify unrelated project folders.
- Change Git configuration or repository settings.
- Install unnecessary dependencies.
- Expose confidential information.
- Claim tests passed without executing them.
- Accept generated code without human review.

## 📸 Screenshots

The `screenshots/` folder is reserved for genuine screenshots showing:

- Task 19 folder structure.
- `AGENTS.md` instructions.
- AI output without project rules.
- AI output with project rules.
- Final comparison.

## ✅ Expected Outcome

By completing this task, we demonstrate how project-specific AI instructions can improve consistency, maintainability, security, and reliability in AI-assisted software development.

## 👨‍💻 Conclusion

The `AGENTS.md` file acts as a guideline for AI coding agents. It helps them understand the project before generating or modifying code.

Using project-specific instructions makes AI-assisted development more structured, predictable, and easier for developers to review.

**Human review and testing remain essential before accepting AI-generated code.**
