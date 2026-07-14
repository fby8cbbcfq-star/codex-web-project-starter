# Codex Web Project Starter

A Codex Skill project that helps users turn vague website ideas, visual references, rough notes, and asset folders into a structured website brief and a staged Codex execution plan.

This project is not just a collection of prompts.  
It defines a reusable workflow for moving from unclear website ideas to safer, clearer, and more controllable web project execution.

## What This Project Solves

When people use Codex to build websites, the hardest problem is often not code.

The real problems are usually:

- the user does not know how to describe the website;
- the user has visual references but does not know how to adapt them;
- the user wants a good-looking page but has no page structure;
- the user has many images but does not know how to organize them;
- Codex may modify too much of an existing project;
- the final page may run but still have layout, responsive, or visual issues.

This Skill helps Codex slow down before implementation, clarify the project, plan the page, protect the existing codebase, and report changes clearly.

## Who This Is For

This project is useful for:

- beginners who want to build websites with Codex;
- product managers and designers who need a structured web project workflow;
- independent developers building landing pages or product websites;
- creators who have ideas, screenshots, or assets but no clear implementation plan;
- users who want Codex to work in small, controlled stages;
- teams that want safer frontend changes inside an existing project.

## Core Idea

The workflow follows a simple principle:

> Clarify first. Plan next. Build safely. Review clearly.

Instead of asking Codex to generate a full website immediately, this Skill guides Codex through several stages:

1. Clarify the project idea.
2. Analyze visual references without copying them.
3. Plan the page structure.
4. Prepare a safe Codex execution task.
5. Integrate assets carefully.
6. Validate the project and report results.

## Workflow

### 1. Project Discovery

Codex first asks practical questions about:

- target users;
- website audience;
- core value proposition;
- business or product goal;
- required page sections;
- conversion goal;
- visual style;
- references and assets;
- current technical context.

The goal is to turn vague ideas into a usable project brief.

### 2. Reference Analysis

When the user provides screenshots, websites, or moodboards, Codex analyzes the design language instead of copying the reference directly.

Codex should identify:

- overall mood;
- layout rhythm;
- spacing system;
- typography hierarchy;
- card style;
- image usage;
- animation and interaction patterns;
- color and material direction.

The Skill also defines what should not be copied, such as logos, brand names, original copywriting, proprietary illustrations, unique icons, and one-to-one page layouts.

### 3. Page Planning

Codex then creates a structured page plan.

A typical page may include:

- hero section;
- value proposition;
- feature sections;
- workflow or user journey;
- use cases;
- visual proof;
- pricing or conversion section;
- FAQ;
- final call to action;
- footer.

Not every website needs every section.  
The final structure depends on the user's goal.

### 4. Safe Implementation Preparation

Before changing code, Codex should inspect the existing project and identify:

- current framework;
- styling system;
- relevant pages and components;
- files likely to be modified;
- files that must not be touched;
- available validation commands.

Codex should not rebuild the entire project, change the tech stack, delete existing features, or modify authentication, payment, database, security, API key, or environment logic unless explicitly requested.

### 5. Asset Integration

When the user provides images or asset folders, Codex should:

- inspect the assets;
- classify them by page module;
- rename files with clear English names;
- copy them into the proper public asset directory;
- match assets to placeholders;
- ask before placing uncertain assets;
- check cropping, sizing, and responsive behavior.

### 6. QA Review

After implementation, Codex should check:

- whether the project starts successfully;
- whether build, lint, or type-check commands pass;
- whether assets load correctly;
- whether there is horizontal scrolling;
- whether text overlaps;
- whether images are distorted;
- whether the mobile layout is usable;
- whether buttons and links are present.

Codex should then provide a clear implementation report.

## Repository Structure

```text
codex-web-project-starter/
├── README.md
├── README.zh-CN.md
├── LICENSE
├── .agents/
│   └── skills/
│       └── web-project-starter/
│           ├── SKILL.md
│           └── references/
│               ├── project-brief-template.md
│               └── question-bank.md
└── examples/
    └── ai-product-website.md