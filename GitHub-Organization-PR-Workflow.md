# GitHub Organization PR Workflow

This guide covers the complete process from joining a GitHub organization to making a code contribution via a Pull Request (PR). It's designed for the internal collaboration model where members create branches directly in the organization's repository (no fork needed).

## Step 0: Joining the GitHub Organization

Before you can contribute, you must be a member of the organization.

1. **Receive the Invitation**
   - An organization owner or admin will send you an invitation using your GitHub username or email address.
   - You will receive a notification in your email inbox and on the GitHub website (in the notification center, the 🔔 icon).
2. **Accept the Invitation**
   - **Via Email:** Click the "Join @Toronto-Scrum-Team" button in the invitation email.
   - Via GitHub Website:
     - Log in to your GitHub account.
     - Navigate to the organization's page: `https://github.com/Toronto-Scrum-Team`.
     - A banner at the top of the page will prompt you to view and accept the invitation. Click "View invitation" to accept.

------

## Step 1: Setting Up Your Local Environment

### 1. Clone the Repository

Clone the organization's repository to your local machine.

Bash

```
# Using HTTPS (recommended for beginners)
git clone https://github.com/organization-name/repository-name.git

# Or using SSH (requires pre-configured SSH keys)
# git clone git@github.com:organization-name/repository-name.git

# Navigate into the project directory
cd repository-name
```

### 2. Sync the Main Development Branch

Before starting new work, always ensure your local main branch (e.g., `main`, `master`, or `develop`) is up-to-date with the remote repository.

Bash

```
# Switch to the main branch (e.g., main)
git checkout main

# Pull the latest changes from the remote
git pull origin main
```

### 3. Create a Feature Branch

All new features, bug fixes, or changes should be done in a dedicated branch. **Never work directly on the `main` branch.**

- Use a clear and descriptive branch name, following team conventions.
- Common naming patterns: `feature/short-description`, `fix/issue-description`, `docs/topic-update`.

<!-- end list -->

Bash

```
# Create and switch to a new feature branch
git checkout -b feature/new-user-profile
```

------

## Step 2: Local Development & Commits

### 1. Write Code

Make your changes and implement the new feature on the branch you just created.

### 2. Commit Your Changes

Save your work to the local version history. It's best practice to make small, "atomic" commits, where each commit represents a single, logical change.

Bash

```
# Check the status of your changes
git status

# Add all modified files to the staging area
git add .
# Or add a specific file
# git add path/to/your/file.js

# Commit the changes with a clear and concise message
git commit -m "feat: Implement user profile page"
```

> **Tip:** Following a commit message convention like [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/) makes your project history much easier to read and navigate.

------

## Step 3: Pushing & Creating a Pull Request (PR)

### 1. Push Your Branch to the Remote Repository

Push your local feature branch and its commits to the GitHub organization's repository.

```
# Push your branch to the remote named 'origin'
git push origin feature/new-user-profile

# The first time you push, you may need to set the upstream branch
# git push -u origin feature/new-user-profile
```

### 2. Create the Pull Request

1. **Open a PR:** After pushing, go to the repository's main page on GitHub. You will often see a yellow banner with a `Compare & pull request` button for your recently pushed branch. Click it.

2. Fill out the PR Form:

    This is a crucial communication step.

   - **Title:** Write a clear, one-line summary of the change.
   - Description:
     - **What:** Describe the changes you made in detail.
     - **Why:** Explain the reason for the change. If it resolves an issue, link it using keywords like `Closes #123` or `Fixes #123`.
     - **How to test:** (If applicable) Provide clear steps for reviewers to test your changes.
     - **Screenshots/GIFs:** Very helpful for any UI changes.
   - **Reviewers:** On the right-hand sidebar, request reviews from specific team members (request whoever available).
   - **Labels:** Add relevant labels like `bug`, `enhancement`, or `documentation`.

3. **Create PR:** Once you are satisfied with the details, click `Create pull request`.

------

## Step 4: Code Review & Iteration

### 1. Participate in the Discussion

- Team members will review your code and may leave comments or questions on the PR page.
- Monitor notifications and respond to feedback in a timely manner.

### 2. Update Your Code Based on Feedback

- If changes are requested, make them locally on the **same feature branch**.
- After making changes, `add` and `commit` them, then `push` to the remote branch again. The PR will automatically update with your new commits.

```
# Make changes locally...
git add .
git commit -m "fix: Address review comments on input validation"
git push origin feature/new-user-profile
```

------

## Step 5: Merging & Cleaning Up

### 1. Merge the PR

- Once the PR has been approved by the required number of reviewers and all automated checks (CI/CD) have passed, it can be merged.
- A team member with merge permissions (which might be you or a project maintainer) will click the `Merge pull request` button on the PR page.

### 2. Clean Up Your Branches

To keep the repository tidy, delete the feature branch after it has been merged.

1. **Delete the Remote Branch:** GitHub provides a `Delete branch` button on the PR page right after merging. Click it.

2. Delete the Local Branch:

   ```
   # First, switch back to the main branch
   git checkout main
   
   # Ensure it's up-to-date
   git pull origin main
   
   # Now, delete the local feature branch
   git branch -d feature/new-user-profile
   ```