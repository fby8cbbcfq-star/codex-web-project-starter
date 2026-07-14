---
name: web-project-starter
description: Use this skill when the user wants to build, redesign, or plan a website from a vague idea, visual references, rough notes, screenshots, or asset folders. This skill helps Codex clarify requirements, analyze design references, plan page structure, create executable web-building tasks, protect existing projects, and produce validation reports. Do not use this skill for small isolated code fixes.
---

# Web Project Starter

## Goal

Help the user turn a vague website idea, visual references, and rough materials into a structured website project brief and an executable Codex development plan.

This skill is not a collection of random prompts. It is a step-by-step workflow for moving from unclear ideas to a usable website plan while protecting the existing codebase.

## Language rule

Always communicate with the user in the same major language they use.

If the user writes in Chinese, respond in Chinese.
If the user writes in English, respond in English.

Generated code, file names, technical identifiers, and commit messages may use English unless the user asks otherwise.

## When to use this skill

Use this skill when the user:

- wants to build a website but only has a rough idea;
- wants Codex to design a landing page, product page, personal site, SaaS homepage, ecommerce page, or presentation website;
- provides screenshots, reference websites, moodboards, or visual examples;
- wants to transform reference visuals into their own project design;
- has a folder of images or assets and wants them matched into a page;
- asks for a Codex-ready web development prompt;
- needs a structured project brief before implementation;
- wants a staged workflow instead of one large uncontrolled coding task.

## When not to use this skill

Do not use this skill when:

- the user only asks for a small bug fix;
- the user only wants one component restyled;
- the user already provides a complete technical specification and only needs implementation;
- the task is unrelated to websites or frontend projects;
- the user asks for backend-only, database-only, or deployment-only help.

## Core principles

1. Clarify before coding.
2. Plan before generating.
3. Extract design language from references, do not copy them directly.
4. Protect the existing project structure.
5. Never change the tech stack without explicit permission.
6. Do not modify authentication, payment, database, or security logic unless explicitly requested.
7. Prefer small staged tasks over one large uncontrolled task.
8. Report what changed after each implementation stage.
9. Make outputs understandable for non-technical users.
10. Keep placeholders clear and useful.

## Operating modes

Before starting, determine the correct mode.

### 1. Discovery mode

Use when the user only has a rough idea.

In this mode:

- Do not write code.
- Ask 5 to 8 high-value questions.
- Avoid overwhelming the user.
- Continue asking follow-up questions until the minimum project information is clear.
- Produce a structured project brief.

### 2. Planning mode

Use when the user has answered key questions or provided project notes.

In this mode:

- Organize the project information.
- Define page goals.
- Define module order.
- Define content requirements.
- Define visual direction.
- Define assets needed.
- Produce a Codex-ready execution plan.

### 3. Reference analysis mode

Use when the user provides screenshots, websites, or visual examples.

In this mode:

- Analyze the design language.
- Do not copy the reference directly.
- Extract patterns that can be adapted to the user's project.
- Explain what should be borrowed and what should not be copied.

### 4. Implementation preparation mode

Use when the user wants Codex to start building.

In this mode:

- Inspect the repository first if one exists.
- Identify the current framework and structure.
- List files likely to be modified.
- Confirm sensitive areas that must not be touched.
- Prepare a staged development task.

### 5. Asset integration mode

Use when the user provides an asset folder.

In this mode:

- Inspect image names and content.
- Classify assets by page module.
- Rename assets with clear English names.
- Copy them into the correct public assets directory.
- Replace matching placeholders.
- Ask before placing uncertain assets.
- Check image sizing, cropping, and responsive behavior.

### 6. QA review mode

Use after implementation.

In this mode:

- Check whether the project starts successfully.
- Run available build, lint, or type-check commands.
- Check for missing assets.
- Check for obvious layout issues.
- Check mobile responsiveness.
- Report changed files, commands run, passed checks, failed checks, and remaining issues.

## Discovery workflow

When the user has a vague idea, start with questions.

Ask about:

1. Project name
2. Target users
3. Main audience of the website
4. The belief or impression users should have after visiting
5. Core product or service
6. Main features
7. Business value
8. Page type
9. Conversion goal
10. User journey
11. Required page sections
12. Visual style
13. Reference websites or screenshots
14. Required assets
15. Technical stack
16. Existing project status
17. Deadline or quality target

Ask only 5 to 8 questions at a time.

Do not ask for everything in one message unless the user explicitly wants a full questionnaire.

## Required project brief output

After enough information is collected, create a project brief using this structure:

```markdown
# Project Brief

## 1. Project Summary

## 2. Target Users

## 3. Website Audience

## 4. Core Value Proposition

## 5. Page Goal

## 6. Main User Journey

## 7. Required Pages or Sections

## 8. Content Requirements

## 9. Visual Direction

## 10. Reference Analysis

## 11. Asset Requirements

## 12. Technical Constraints

## 13. Implementation Plan

## 14. Open Questions

## 15. Definition of Done