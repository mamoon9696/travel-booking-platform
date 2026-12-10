# Git and GitHub Workflow — Travel Booking Platform

## 1. Create a repository
1. Create a new repository on GitHub named `travel-booking-platform`.
2. Clone it locally, or initialize Git in your existing project folder.

```bash
git init
git branch -M main
git add .
git commit -m "Initial project structure"
git remote add origin https://github.com/YOUR-USERNAME/travel-booking-platform.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and use your real repository URL.

## 2. Recommended branch workflow
- `main`: stable, reviewed work.
- `develop`: combined development work (optional for small student teams).
- `feature/account-registration`: one branch per feature.

```bash
git switch -c feature/account-registration
# make and test your changes
git add .
git commit -m "Add account registration"
git push -u origin feature/account-registration
```

Open a Pull Request on GitHub, review it, and merge when ready.

## 3. Useful commands
```bash
git status
git log --oneline --graph --all
git pull
git switch main
git switch -c feature/package-search
git add path/to/changed-file
git commit -m "Add package search"
git push
```

## 4. Good practices
- Commit small, working changes with clear messages.
- Never commit passwords, API keys, tokens, or real customer data.
- Add a `.gitignore` for dependencies, build output, local environment files, and IDE files.
- Review `git status` before committing.
- Do not rewrite shared branch history unless your team agrees.
