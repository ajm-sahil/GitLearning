**Author : Abu Jubair Md Sahil**

**Resource : ChatGPT** 
# Git & GitHub – Lesson 1

## 1. What is Git?
Git is a Distributed Version Control System (DVCS) used to track code changes, manage project versions, and collaborate with developers.

## 2. Git vs GitHub
- **Git:** Tracks changes in source code.
- **GitHub:** Online platform to host and share Git repositories.

## 3. Important Git Concepts
- **Repository:** Project tracked by Git.
- **Commit:** Saved snapshot of changes.
- **Branch:** Separate line of development.
- **Staging Area:** Prepares changes for commit.
- **Remote:** Online repository.
- **Push:** Upload commits to GitHub.
- **Pull:** Download and integrate remote changes.
- **Clone:** Copy an existing repository.

## 4. Git Workflow

`Working Directory → Staging Area → Local Repository → Remote Repository`

- `git add` – Stage changes.
- `git commit` – Save changes locally.
- `git push` – Upload commits to GitHub.

## 5. Git Installation & Configuration

Download: https://git-scm.com/install/windows

```bash
git --version

git config --global user.name "Your Name"
git config --global user.email "your@email.com"

git config --list
```

## 6. Important Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize repository |
| `git status` | Check file status |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save changes |
| `git log` | View commit history |
| `git diff` | View unstaged changes |
| `git clone URL` | Clone repository |
| `git push` | Upload commits |
| `git pull` | Retrieve and integrate changes |
| `git branch` | View branches |

## 7. Connect Git with GitHub

```bash
git init
git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin YOUR_REPOSITORY_URL

git push -u origin main
```

## 8. What is .gitignore?

`.gitignore` tells Git which untracked files and folders to ignore.

Example:

```gitignore
*.class
target/
.idea/
.env
*.log
```

**Never upload passwords, API keys, or sensitive credentials.**

## 9. Important Differences

| Git Command | Purpose |
|---|---|
| `git add` | Stage changes |
| `git commit` | Save changes locally |
| `git push` | Upload commits |
| `git pull` | Download and integrate changes |
| `git init` | Create a new local repository |
| `git clone` | Copy an existing repository |

## Key Takeaway

**Remember the basic Git workflow:**

`Edit → Add → Commit → Push`

Git helps developers track changes, maintain project history, and collaborate efficiently.




# Git Lesson 2 – Branching and Merging



## 1. What is Branching?
A branch is an independent line of development that allows developers to work on different features without affecting the main code.

- `main` – Main project branch.
- `feature/login` – Login feature branch.
- `feature/payment` – Payment feature branch.

## 2. Why Use Branches?
- Work on multiple features independently.
- Avoid disturbing main code.
- Fix bugs separately.
- Collaborate with team members.
- Test features before merging.

## 3. Important Branch Commands

| Command | Description |
|---|---|
| `git branch` | View branches |
| `git branch feature/login` | Create a branch |
| `git switch feature/login` | Switch branch |
| `git switch -c feature/login` | Create and switch |
| `git checkout main` | Switch branch (older command) |
| `git checkout -b feature/login` | Create and switch (older command) |
| `git branch -d feature/login` | Delete merged branch |

## 4. What is Git Merge?
Merge combines changes from one branch into another.

```bash
# Switch to destination branch
git switch main

# Merge feature branch
git merge feature/login
```

## 5. Types of Merge

- **Fast-forward Merge:** Moves the branch pointer forward when no separate commits have been made on the destination branch.
- **Three-way Merge:** Combines changes using the common ancestor and the latest commits of both branches.

## 6. What is a Merge Conflict?
A merge conflict occurs when Git cannot automatically combine changes, often because different branches modify the same lines.

**Resolution steps:**
1. Open the conflicted file.
2. Review both changes.
3. Select or manually combine the correct changes.
4. Remove conflict markers.
5. Save the file.
6. Stage and commit the resolved changes.

```bash
git status
git add .
git commit -m "Resolve merge conflict"
```

## 7. Practical Branch Workflow

```bash
# Create and switch branch
git switch -c feature/student

# Stage and commit changes
git add .
git commit -m "Add Student class"

# Switch to main
git switch main

# Merge feature
git merge feature/student

# Upload changes
git push origin main
```

## 8. Delete a Branch

```bash
# Delete local branch
git branch -d feature/student

# Delete remote branch
git push origin --delete feature/student
```

## 9. Git Branching in Companies

Typical industry workflow:

`Create Branch → Write Code → Commit → Push → Pull Request → Code Review → Merge`

- **Pull Request (PR):** A request to review and merge changes into another branch.
- Developers generally work on feature branches instead of directly modifying main.

## 10. Important Interview Questions

1. What is a Git branch?
2. Why do we use branching?
3. Difference between `git branch` and `git switch`?
4. Difference between fast-forward and three-way merge?
5. What is a merge conflict?
6. How do you resolve merge conflicts?
7. Difference between `git branch -d` and `git branch -D`?
8. What is a Pull Request?

## Key Takeaway

- **Branch:** Independent development path.
- **Switch:** Move between branches.
- **Merge:** Combine branch changes.
- **Conflict:** Changes Git cannot automatically combine.
- **Pull Request:** Request code review and merging.

**Remember:**

`Create Branch → Develop → Commit → Merge → Push`



## Git Lesson 3 – Remote Repositories

### 1. What is a Remote Repository?
A remote repository is a Git repository hosted on platforms like GitHub, allowing developers to collaborate and share code.

### 2. Important Git Commands

| Command | Purpose |
|---|---|
| `git remote -v` | View remote repositories |
| `git remote add origin URL` | Connect GitHub repository |
| `git remote remove origin` | Remove remote |
| `git clone URL` | Copy a remote repository |
| `git push origin main` | Upload commits to GitHub |
| `git fetch origin` | Download remote updates without merging |
| `git pull origin main` | Fetch and integrate remote updates |
| `git remote set-url origin URL` | Change remote URL |

### 3. Important Terms
- **Origin:** Default name of a remote repository.
- **Main:** Default branch name in many repositories.
- **Push:** Upload local commits to GitHub.
- **Pull:** Download and integrate remote changes.
- **Fetch:** Download remote changes without integrating them.
- **Clone:** Copy an existing remote repository to your computer.

### 4. Basic GitHub Workflow

```bash
git add .
git commit -m "Updated code"
git push origin main
```

### 5. Common Git Errors
- `remote origin already exists`: A remote named origin is already configured.
- `non-fast-forward`: Remote branch has commits missing locally.
- `repository not found`: Check the repository URL and access permissions.

### Key Takeaway
Git manages version history, while GitHub hosts remote repositories. Push, pull, fetch, and clone help developers collaborate and synchronize code.



## Git Lesson 4 – Undoing Changes

### 1. Important Git Commands

| Command | Purpose |
|---|---|
| `git status` | Check working directory status |
| `git restore file` | Discard unstaged file changes |
| `git restore --staged file` | Unstage a file without deleting changes |
| `git reset --soft HEAD~1` | Undo latest commit, keep changes staged |
| `git reset HEAD~1` | Undo latest commit, keep changes unstaged |
| `git reset --hard HEAD~1` | Undo commit and discard changes |
| `git revert HEAD` | Safely reverse the latest commit |
| `git stash` | Temporarily save unfinished changes |
| `git stash list` | View saved stashes |
| `git stash apply` | Restore stash but keep it saved |
| `git stash pop` | Restore and remove latest stash |

### 2. Key Differences

- **Restore:** Discards file changes or unstages files.
- **Reset:** Moves the current branch to another commit.
- **Revert:** Creates a new commit to reverse an earlier commit.
- **Stash:** Temporarily saves unfinished work.

### 3. Important Concepts

- `HEAD~1` refers to the parent of the latest commit.
- `git revert` is preferred for undoing commits already pushed to GitHub.
- `git reset --hard` can permanently discard uncommitted work.
- `git stash` helps switch tasks without committing unfinished code.

### 4. Practical Workflow

```bash
git status
git restore Main.java
git add Main.java
git restore --staged Main.java
git stash
git stash pop
git commit -m "Practice undo commands"
git revert HEAD
```

### Key Takeaway

Git provides different ways to undo mistakes. Use `restore` for file changes, `reset` for local history, `revert` for safely reversing shared commits, and `stash` for temporarily saving unfinished work.



## Git Lesson 5 – Merge Conflicts

### 1. What is a Merge Conflict?
A merge conflict occurs when Git cannot automatically combine changes from different branches.

### 2. Why Conflicts Happen
- Two developers modify the same line.
- One developer modifies a file while another deletes it.
- Different branches make overlapping changes.

### 3. Conflict Markers

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming branch changes
>>>>>>> feature
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Current branch changes |
| `=======` | Separates conflicting changes |
| `>>>>>>> feature` | Incoming branch changes |

### 4. Resolve Conflicts in VS Code

- **Accept Current:** Keep current branch changes.
- **Accept Incoming:** Keep incoming branch changes.
- **Accept Both:** Keep both versions.
- **Compare Changes:** Compare both versions manually.

### 5. Steps to Resolve a Conflict

1. Identify conflicts using `git status`.
2. Open the conflicted file in VS Code.
3. Choose or manually combine changes.
4. Remove conflict markers and save the file.
5. Stage the resolved file.
6. Complete the merge with a commit.

### 6. Important Git Commands

| Command | Purpose |
|---|---|
| `git status` | Identify conflicted files |
| `git merge feature` | Merge another branch |
| `git add .` | Stage resolved files |
| `git commit -m "Resolve conflict"` | Complete the merge |
| `git merge --abort` | Cancel an ongoing merge |

### 7. Basic Workflow

```bash
git switch main
git merge feature

# Resolve conflicts in VS Code

git add .
git commit -m "Resolve merge conflict"
git status
```

### Key Takeaway

Merge conflicts are normal in team development. VS Code helps resolve them by allowing developers to accept current changes, incoming changes, both changes, or manually edit the final code.



## Git Lesson 6 – GitHub Collaboration

### 1. Important GitHub Features

| Feature | Purpose |
|---|---|
| Fork | Create a copy of someone else's repository |
| Pull Request (PR) | Request to merge code changes |
| Code Review | Review code quality before merging |
| Issues | Track bugs, tasks and feature requests |
| GitHub Projects | Organize and track project progress |

### 2. Fork vs Clone

- **Fork:** Creates a repository copy in your GitHub account.
- **Clone:** Downloads a repository to your local computer.

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

### 3. Pull Request Workflow

```bash
git switch -c feature/login
git add .
git commit -m "Add login functionality"
git push -u origin feature/login
```

Then create a Pull Request on GitHub.

- **Base:** Destination branch (e.g. `main`).
- **Compare:** Branch containing your changes (e.g. `feature/login`).

### 4. Code Review

- **Comment:** Give feedback.
- **Approve:** Approve proposed changes.
- **Request Changes:** Ask the developer to make improvements.

### 5. GitHub Issues

Used to track:
- Bugs
- New features
- Improvements
- Documentation tasks

Important features: Labels, Assignees, Milestones and Comments.

Link an Issue to a commit or PR:

```bash
git commit -m "Fix login validation, closes #12"
```

### 6. GitHub Projects

Used for project management and task tracking.

Common views:
- Board (Todo, In Progress, Done)
- Table
- Roadmap

### 7. Collaboration Workflow

1. Fork or clone the repository.
2. Create a feature branch.
3. Develop the feature.
4. Commit and push changes.
5. Create a Pull Request.
6. Complete code review.
7. Merge approved changes.

### Key Takeaway

GitHub collaboration features help developers work together, review code, track bugs, manage tasks and maintain project quality.

# Lesson 7 – Professional Git Workflow

## 1. Feature Branches
- A feature branch is created to develop a specific feature independently.
- It prevents incomplete code from affecting the main project.

Examples:
- `feature/login`
- `feature/payment`
- `bugfix/navbar`
- `hotfix/payment-error`

Commands:
```bash
git switch -c feature/login
git switch develop
git push -u origin feature/login
git branch -d feature/login
```

## 2. Main vs Develop

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready code |
| `develop` | Integrates features for the next release |

Workflow:
```text
main
  |
develop
  |
  |-- feature/login
  |-- feature/payment
  |-- feature/cart
```

Features are merged into `develop` after review and testing. `develop` is merged into `main` when a release is ready.

## 3. Conventional Commit Messages

Format:
```text
type(scope): description
```

| Type | Purpose | Example |
|---|---|---|
| `feat` | New feature | `feat(auth): add login API` |
| `fix` | Bug fix | `fix(cart): correct total price` |
| `docs` | Documentation | `docs(readme): update setup` |
| `style` | Formatting | `style(header): format CSS` |
| `refactor` | Code improvement | `refactor(user): simplify service` |
| `test` | Tests | `test(auth): add login tests` |
| `chore` | Maintenance | `chore(deps): update dependencies` |

## 4. Professional Team Workflow

1. Switch to the latest `develop` branch.
2. Pull the latest changes.
3. Create a feature branch.
4. Develop and test the feature.
5. Stage and commit changes.
6. Push the feature branch to GitHub.
7. Create a Pull Request (PR).
8. Get the code reviewed and approved.
9. Merge the PR into `develop`.
10. Merge `develop` into `main` when ready for release.

## 5. React and Spring Boot Git Workflow

Example project structure:
```text
Ecommerce-Project/
├── frontend/          # React
│   ├── src/
│   └── package.json
├── backend/           # Spring Boot
│   ├── src/
│   └── pom.xml
├── README.md
└── .gitignore
```

React developer:
```bash
git switch develop
git pull origin develop
git switch -c feature/react-login

git add frontend/
git commit -m "feat(frontend): add login page"
git push -u origin feature/react-login
```

Spring Boot developer:
```bash
git switch develop
git pull origin develop
git switch -c feature/login-api

git add backend/
git commit -m "feat(backend): add login REST API"
git push -u origin feature/login-api
```

Both developers create PRs targeting `develop`.

## 6. Important Git Commands

```bash
git fetch origin
git switch develop
git pull origin develop

git switch -c feature/user-profile
git status
git diff

git add .
git commit -m "feat(user): add profile page"
git push -u origin feature/user-profile

git switch develop
git pull origin develop
git branch -d feature/user-profile
```

## 7. Professional Git Best Practices

- Never push directly to protected `main`.
- Always pull the latest changes before starting work.
- Use meaningful branch names.
- Write descriptive commit messages.
- Create Pull Requests for code review.
- Test code before merging.
- Resolve merge conflicts carefully.
- Delete merged feature branches.
- Use branch protection and automated CI checks.

## Quick Revision

| Concept | Purpose |
|---|---|
| `main` | Production-ready code |
| `develop` | Integration branch |
| `feature/*` | New functionality |
| `bugfix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |
| Commit | Records changes |
| Pull Request | Requests code integration |
| Code Review | Checks code quality |
| Conventional Commits | Standard commit message format |

**Key Takeaway:** Professional Git workflow helps developers manage code safely, maintain code quality, and collaborate effectively in a team.
