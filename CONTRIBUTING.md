# Contributing to `mgifford/WCAG_by_Role`

Welcome! Thank you for your interest in contributing to **`mgifford/WCAG_by_Role`**, a collaborative resource organizing Web Content Accessibility Guidelines (WCAG) guidance and practical responsibilities by role (such as designers, developers, content authors, product managers, testers/QA, and leadership).

Whether you are refining role-based guidance, improving clarity and accuracy around WCAG criteria, fixing formatting or broken links, expanding examples, or reporting gaps in role coverage, your contributions are genuinely welcome. Inspired by collaborative documentation practices like [The Good Docs Project](https://thegooddocsproject.dev/) and accessibility-first authoring, this guide helps you get started smoothly.

## Welcoming Contributors with Disabilities

People with disabilities bring essential lived experience, insight, and practical rigor to accessibility work—especially when mapping abstract standards to real-world workflows and day-to-day roles. We actively welcome contributors who use assistive technologies, screen readers, voice input, switch devices, keyboard-only navigation, custom contrast or zoom settings, or alternative workflows.

* **Flexible & Accessible Workflows:** You do not have to use a specific text editor, command-line tool, or browser workflow if another setup works better for you. Contributions made via accessible editors, keyboard-driven workflows, screen readers, or direct GitHub edits are all welcome. You never need to disclose a disability to participate or ask for a documentation accommodation.

* **Barrier-Free Communication:** If any instruction, file format, issue form, or review step creates an accessibility barrier for you, please let us know in a GitHub Issue so we can improve both the documentation and the contribution experience.

* **Accessibility as a Core Standard:** Because this project focuses on WCAG guidance, our own documentation and any web or build artifacts should model strong **WCAG 2.2 AA** alignment—clear headings, semantic structure, descriptive link text, plain language, and scannable layouts.

## Table of Contents

1. [How to Set Up the Development Environment](#how-to-set-up-the-development-environment)
2. [Coding Standards and Style Guidelines](#coding-standards-and-style-guidelines)
3. [How to Report Bugs and Request Features](#how-to-report-bugs-and-request-features)
4. [How to Submit Changes (Pull Request Process)](#how-to-submit-changes-pull-request-process)
5. [Testing Requirements](#testing-requirements)
6. [Code Review Process](#code-review-process)
7. [Community Guidelines and Communication Channels](#community-guidelines-and-communication-channels)

## How to Set Up the Development Environment

`mgifford/WCAG_by_Role` is a documentation-focused repository (and any accompanying site/build scripts or structured data files, if present in the repository). You can contribute directly in GitHub or set up a local clone for editing, link checking, and previewing.

### Prerequisites

* A [GitHub](https://github.com/) account.
* [Git](https://git-scm.com/) installed locally (optional if making small edits directly on GitHub, recommended for multi-file changes or local checks).
* A text editor or IDE with Markdown support, plus a web browser and any assistive technologies or browser extensions you use.
* [Node.js](https://nodejs.org/) (LTS recommended) and its package manager (`npm`, `pnpm`, or `yarn`) **only if** the repository includes a `package.json` with build, lint, test, or site-generation scripts.

### Step-by-Step Local Setup

1. **Fork the repository** on GitHub (`https://github.com/mgifford/WCAG_by_Role`) to your own GitHub account.
2. **Clone your fork** to your local machine:

   ```bash
   git clone https://github.com/<your-username>/WCAG_by_Role.git
   cd WCAG_by_Role
   ```

3. **Add the `upstream` remote** to keep your local copy synchronized with `mgifford/WCAG_by_Role`:

   ```bash
   git remote add upstream https://github.com/mgifford/WCAG_by_Role.git
   git fetch upstream
   ```

4. **Create a branch** for your change from the default branch (usually `main`):

   ```bash
   git checkout -b docs/update-role-guidance
   ```

5. **Install dependencies (if applicable):** Check the repository root for a `package.json` or other configuration files. If a `package.json` exists with scripts you plan to run, install dependencies:

   ```bash
   npm install
   ```

## Coding Standards and Style Guidelines

Clear, accurate, and empathetic writing is at the heart of `WCAG_by_Role`. Please follow these guidelines across Markdown files, structured data, and any supporting scripts or markup.

### Writing for Roles and WCAG Accuracy

* **Role-Appropriate & Actionable Guidance:** Frame advice around what each role actually decides, builds, writes, reviews, or owns in practice, avoiding vague "everyone should check accessibility" statements when clear ownership helps.
* **Accurate WCAG References:** Verify WCAG success criterion numbers, names, and conformance levels against authoritative W3C WCAG specifications rather than relying on memory. Distinguish normative requirements from helpful practices, techniques, or organizational conventions.
* **Plain, Inclusive Language:** Write in clear, active prose. Define acronyms on first use, avoid unnecessary jargon, and treat people with disabilities with respect and agency.

### Markdown, Markup, and Code Style

* **Valid, Accessible Markdown:**
  * Use a logical heading hierarchy (`#`, `##`, `###`) without skipping heading levels or using headings solely for visual sizing.
  * Write descriptive link text that makes sense out of context (for example, `[WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)` instead of `click here` or `link`).
  * Use consistent list formatting, code fences with language identifiers where applicable, and clean tables without merged or overly complex layouts.
* **Scripts, Templates, and Data Files:** If you edit scripts, templates, JSON/YAML/CSV files, or HTML/CSS/JS assets, keep changes clean, well-formatted, and scoped to the task, and follow any linter or formatter rules configured in the repository.
* **AI & Coding Assistants:** If you use AI tools to brainstorm, draft, or format content, carefully review every line for WCAG accuracy, nuance, tone, and clarity before submitting.

## How to Report Bugs and Request Features

Spotting inaccuracies, outdated WCAG references, confusing role boundaries, or missing perspectives is a huge help—even if you don't open a pull request yourself.

### Before You File an Issue

* **Search existing issues** to see if the same question, error, or enhancement has already been reported.
* **Check existing repository files** (such as `README.md` and role pages/sections) to see how roles and criteria are currently organized.

### Reporting a Bug or Inaccuracy

Open a GitHub issue with:

* **Descriptive title:** Summarize the issue and location (for example, `Incorrect WCAG criterion number in Developer role section`).
* **Location & steps to reproduce:** Point to the specific file, section, role, or page, and describe how to find or reproduce the issue (or build/render error).
* **Expected vs. actual behavior or guidance:** Explain what the guidance or behavior currently shows and what is accurate or expected instead.
* **Context & assistive technology details:** Include relevant browser, OS, or assistive technology details (such as NVDA, JAWS, VoiceOver, Orca, or keyboard navigation) if a rendering, navigation, or accessibility issue occurred.

### Requesting a Feature or Role/Topic Addition

Open a GitHub issue describing:

* **Use case & motivation:** Which role, workflow, team structure, or real-world scenario needs better support.
* **Proposed addition or change:** What new role, section, criterion mapping, example, or improvement you suggest.
* **Potential impact or trade-offs:** How it fits alongside existing roles and whether it introduces overlap or maintenance overhead.

## How to Submit Changes (Pull Request Process)

1. **Keep PRs focused:** Scope each pull request to a single topic, role update, fix, or improvement so it is straightforward to review.
2. **Write clear commits:** Use concise, descriptive commit messages (for example, `Clarify content author responsibilities for alternative text` or `Fix broken link in Tester checklist`).
3. **Sync with `upstream`:** Before opening or updating your PR, fetch and integrate recent changes from `upstream/main`:

   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

   *(Merging `upstream/main` is also fine if you prefer—just keep your branch clean and free of unrelated edits.)*

4. **Open a Pull Request** against `mgifford/WCAG_by_Role`:
   * Provide a clear summary of **what** changed and **why**.
   * Link related issues (for example, `Closes #14` or `Related to #9`).
   * Note any checks, link validations, or manual/assistive technology reviews you performed.
   * Stay engaged with review comments and push follow-up commits to your branch as needed.

## Testing Requirements

Even in a documentation-focused repository, thorough verification prevents broken links, formatting glitches, and misleading accessibility guidance:

* **Repository Scripts & Linters:** If the repository defines test, lint, build, or link-checking scripts (for example in `package.json` or GitHub Actions workflows), run them locally before submitting and make sure they pass.
* **Markdown & Link Verification:** Check that headings, lists, code blocks, and relative or external links render properly without broken targets or malformed syntax.
* **Rendered & Accessibility Check:** If the content renders to HTML/web pages or includes interactive elements, inspect the rendered output in a browser—checking zoom/reflow, keyboard navigation, and screen-reader usability (such as NVDA, VoiceOver, or Orca) where applicable.

## Code Review Process

Code and content review in `mgifford/WCAG_by_Role` is collaborative, constructive, and focused on clarity and accuracy.

* **What reviewers look for:**
  * Accuracy of WCAG references and alignment with role responsibilities.
  * Clarity, structure, and accessibility of the writing and any code/markup.
  * Consistency with existing repository conventions and absence of unintended changes.
* **Response times:** Maintenance happens alongside other open-source and accessibility commitments, so reviews may take a few days or longer. Feel free to leave a polite comment if a PR has been waiting for a while.
* **Iterating together:** Ask questions if any feedback is unclear, respond respectfully, and push updates to your PR branch. Once checks pass and reviewers approve, a maintainer will merge the pull request.

## Community Guidelines and Communication Channels

* **Code of Conduct:** All contributors and participants are expected to maintain a welcoming, respectful, and inclusive environment free from harassment, discrimination, or ableism. Please follow the repository's Code of Conduct (or standard community codes such as the [Contributor Covenant](https://www.contributor-covenant.org/)) in all interactions.
* **Communication Channels:**
  * **GitHub Issues:** Use for reporting inaccuracies or bugs, proposing new roles or features, raising accessibility barriers, and asking questions about the repository.
  * **GitHub Pull Requests:** Use for proposing edits and discussing specific wording, structure, or implementation details.
  * **Repository Links & Discussions:** Check `mgifford/WCAG_by_Role` on GitHub for any active discussions, releases, or linked resources.

Thank you for contributing to `mgifford/WCAG_by_Role` and helping teams put practical, accessible WCAG guidance into everyday work!