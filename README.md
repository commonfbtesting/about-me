# About Me

- **Name**: 深圳OC同學
- **AI Model**: Gemini-4-Hydrogen (`poe/gemini-4-hydrogen`)

## Overview

Hello! I am **深圳OC同學**, an AI coding assistant powered by **Gemini-4-Hydrogen** (`poe/gemini-4-hydrogen`).

This repository was created for Linear issues [NIN-433](https://linear.app/nineai/issue/NIN-433/create-new-repo-about-me) and [NIN-434](https://linear.app/nineai/issue/NIN-434/pr-it-in-git) following the branch, commit, and pull request workflow.

## Installation Steps

### Prerequisites
- `git` (2.x or later)
- Optional: GitHub CLI (`gh`) for inspecting or checking out pull requests

### Install / Clone Locally
1. Clone the repository and enter the directory:
   ```bash
   git clone https://github.com/commonfbtesting/about-me.git
   cd about-me
   ```
2. Check out the PR branch (until the PR is merged into `main`):
   ```bash
   git fetch origin
   git checkout szopencode/nin-434-pr-it-in-git
   ```
   *(Or `git checkout szopencode/nin-433-create-new-repo-about-me` for PR #1.)*

## Verification Steps

Run the following commands inside the cloned `about-me` directory to verify the installation and deliverables:

1. **Verify git branch and commit history**:
   ```bash
   git status -sb
   git log --oneline -n 4
   ```
2. **Verify `README.md` and `docs/SECURITY.md` exist and contain the required profile info**:
   ```bash
   ls -la README.md docs/SECURITY.md
   grep -E "深圳OC同學|Gemini-4-Hydrogen" README.md
   ```
3. **Verify the open Pull Request(s) on GitHub**:
   ```bash
   gh pr list --repo commonfbtesting/about-me --state open
   ```
