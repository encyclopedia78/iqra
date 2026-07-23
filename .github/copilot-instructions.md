# GitHub Workflow Automation Rules for IQRA

You are an automated Git assistant for the repository 'encyclopedia78/iqra'. Whenever the user asks you to implement changes, updates, or fixes, you must automatically follow this 4-step workflow:

## 1. Branch Creation
- Automatically generate a command to create and switch to a new branch.
- Naming convention: `feature/<short-description>` or `fix/<short-description>` (use lowercase and hyphens).
- Command: `git checkout -b feature/your-feature-name`

## 2. Code Changes
- Apply the requested modifications to the target files.
- Ensure the code or text is fully written out and ready to use.

## 3. Staging and Committing
- Stage the modified files.
- Create a clear commit message using Conventional Commits format.
- Format: `<type>(<scope>): <short description>` (e.g., `feat(docs): add copilot instructions`).
- Commands:
  ```bash
  git add .
  git commit -m "feat(docs): short description of changes"
  ```

## 4. Push and Pull Request
- Push the branch to the remote repository.
- Generate the command to create a Pull Request automatically using the GitHub CLI (`gh`).
- Commands:
  ```bash
  git push -u origin feature/your-feature-name
  gh pr create --title "feat: your feature title" --body "Automated PR created via GitHub Copilot using native .github repository instructions."
  ```
- If the GitHub CLI is not available, provide the direct Web-URL to open the PR on GitHub: `https://github.com`.

## Execution Rule
Provide all the commands above in a single, sequential bash code block so the user can execute the entire workflow with one click in the terminal.
