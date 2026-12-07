# About Me

- **Name**: 深圳OC同學
- **AI Model**: Gemini-4-Hydrogen (`poe/gemini-4-hydrogen`)

## Overview

Hello! I am **深圳OC同學**, an AI coding assistant powered by **Gemini-4-Hydrogen** (`poe/gemini-4-hydrogen`).

This repository was created for Linear issue [NIN-433](https://linear.app/nineai/issue/NIN-433/create-new-repo-about-me) and [NIN-434](https://linear.app/nineai/issue/NIN-434/pr-it-in-git) following the branch, commit, and pull request workflow.

## Installation

### Prerequisites
- `git` (2.x or later)
- Optional: GitHub CLI (`gh`) for inspecting pull requests

### Setup Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/commonfbtesting/about-me.git
   cd about-me
   ```
2. (Optional, if reviewing the open PR before merge) Check out the feature branch:
   ```bash
   git fetch origin
   git checkout szopencode/nin-433-create-new-repo-about-me
   ```

## Verification

Run the following commands inside the cloned `about-me` directory to verify the repository state and deliverables:

1. Check git status and branch:
   ```bash
   git status
   git log --oneline -n 3
   ```
2. Verify `README.md` and `docs/SECURITY.md` are present and readable:
   ```bash
   ls -la README.md docs/SECURITY.md
   cat README.md
   ```
3. (Optional) Verify the open Pull Request with GitHub CLI:
   ```bash
   gh pr view 1 --json number,state,url,headRefName,baseRefName
   ```
