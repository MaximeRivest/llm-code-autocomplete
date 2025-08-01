# GitHub Repository Setup

Since GitHub CLI is not installed, please follow these steps to create the repository:

## Option 1: Using GitHub Web Interface

1. Go to https://github.com/new
2. Create a new repository with these settings:
   - Repository name: `llm-code-autocomplete`
   - Description: `AI-powered code completion VSCode extension supporting any OpenAI-compatible API`
   - Public repository: ✓ (checked)
   - Initialize repository: ✗ (unchecked - important!)

3. After creating, copy the repository URL (it will be something like: `https://github.com/YOUR_USERNAME/llm-code-autocomplete.git`)

4. In your terminal, run these commands:
   ```bash
   cd /home/maxime/Projects/llm-code-autocomplete
   git remote add origin https://github.com/YOUR_USERNAME/llm-code-autocomplete.git
   git push -u origin main
   ```

## Option 2: Install GitHub CLI and run automated command

1. Install GitHub CLI:
   ```bash
   # For Ubuntu/Debian
   sudo apt install gh
   
   # For other systems, see: https://cli.github.com/
   ```

2. Authenticate with GitHub:
   ```bash
   gh auth login
   ```

3. Create and push the repository:
   ```bash
   gh repo create llm-code-autocomplete --public --description "AI-powered code completion VSCode extension supporting any OpenAI-compatible API" --source=. --remote=origin --push
   ```

## Repository is ready!

Your local repository has been initialized with all the code and is ready to be pushed to GitHub. Just follow one of the options above.