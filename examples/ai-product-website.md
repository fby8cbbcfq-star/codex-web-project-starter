# Example: AI Product Website

This example shows how `web-project-starter` can turn a rough AI product idea into a structured website planning brief and a Codex-ready development task.

---

# User Input

I am building an AI product website.

The product is an AI workspace that combines multiple AI models, task agents, and API tools in one place.

Target users include ecommerce sellers, content creators, small teams, and people who want to use AI agents but do not know how to configure them.

The website should feel professional, creative, and useful.

I want the homepage to explain:

- multiple AI models in one workspace;
- task agents for ecommerce image generation, video generation, PPT generation, and local tool deployment;
- API Hub for unified API access;
- a simple workflow from idea to output;
- users do not need to register many different AI tools.

The main CTA should guide users to start creating or enter the workspace.

I have some visual references, but I do not want to copy them directly.

---

# Skill Response Example

## 1. Project Summary

### Project Name

AI Model Hub

### One-Sentence Description

An AI workspace that combines model chat, task agents, and API management into one unified platform.

### Project Type

AI product homepage / SaaS landing page

### Current Stage

The user has a rough project idea, target users, core features, and visual direction, but still needs a structured homepage plan.

---

## 2. Target Users

### Primary Users

- Ecommerce sellers
- Content creators
- Small business teams
- Users who want to use AI agents without complex setup

### Secondary Users

- Developers who need API access
- Startup teams
- AI tool users who currently switch between many platforms

### User Pain Points

1. They need to register and pay for many different AI tools.
2. They do not know how to configure complex AI agents.
3. They want to generate useful outputs faster, especially images, videos, and documents.
4. They need a simple workspace instead of scattered tools.

---

## 3. Website Audience

The homepage is mainly for potential users who want to understand what the platform does quickly.

After visiting the page, users should believe:

- this platform can reduce tool switching;
- AI agents can help them finish real tasks;
- the product is easier to use than configuring everything manually;
- the platform is suitable for ecommerce and creative workflows.

---

## 4. Core Value Proposition

### Main Value

One workspace for AI models, task agents, and API tools.

### Supporting Values

1. Use multiple AI models from one account.
2. Start task agents without complex configuration.
3. Generate ecommerce images, videos, PPTs, and other outputs through guided workflows.
4. Manage AI workflows and API access in one place.

### Differentiation

Unlike single-model chat tools or scattered AI websites, this product focuses on task-based AI workflows and centralized access.

---

## 5. Page Goal

### Primary Goal

Guide users to start using the platform.

### Main Call to Action

Start creating

### Secondary Call to Action

View agents

---

## 6. Main User Journey

1. User enters the homepage.
2. User sees the platform name and core value.
3. User understands that models, agents, and APIs are connected in one workspace.
4. User sees examples of task agents.
5. User understands the workflow from input to output.
6. User clicks the main CTA to start creating or enter the workspace.

---

## 7. Recommended Homepage Sections

1. Hero section - Explain the product in one sentence and show the main CTA.
2. Model Hub section - Show that multiple AI models can be accessed in one place.
3. Agent Workflow section - Explain task agents and guided workflows.
4. Ecommerce Agent section - Highlight image and video generation for sellers.
5. API Hub section - Explain unified API access.
6. Workflow section - Show the process from idea to upload to output.
7. Use Cases section - Show ecommerce, content creation, teams, and developers.
8. Final CTA section - Guide users to start creating.

---

## 8. Visual Direction

### Overall Feeling

Professional, creative, modern AI workspace.

### Color Direction

Clean light background with strong accent colors. Avoid overly dark or overly playful styles.

### Typography Direction

Clear hierarchy, large hero headline, readable body text, concise card titles.

### Layout Direction

Dashboard-inspired structure with cards, workflow panels, and agent modules.

### Motion Direction

Subtle motion is preferred. Avoid heavy cinematic animation in the first version unless performance is tested.

---

## 9. Asset Requirements

### Existing Assets

Unknown.

### Needed Assets

- Hero visual: AI workspace dashboard preview
- Model icons: GPT, Claude, Gemini, image, video, voice
- Agent cards: Image Agent, Video Agent, PPT Agent, API Hub
- Workflow diagram: choose agent, upload input, generate result, download output
- Product screenshots: workspace interface preview

### Placeholder Plan

Use clear placeholders first:

- [Hero visual: AI workspace dashboard with model and agent panels]
- [Agent card visual: ecommerce image generation workflow]
- [Workflow diagram: input, AI processing, final output]
- [API Hub visual: connected API nodes]

---

## 10. Technical Constraints

### Existing Project

Unknown.

### Framework

To be inspected before implementation.

### Protected Areas

Codex should not modify:

- authentication logic;
- payment logic;
- database files;
- API keys;
- environment files;
- existing backend routes;
- unrelated pages.

---

# Codex Task Example

## Goal

Create a structured homepage skeleton for the AI Model Hub product based on the project brief.

## Context

The product is an AI workspace that combines model chat, task agents, and API management. The homepage should explain the value clearly and guide users to start creating.

## Files to inspect first

- `package.json`
- `src/`
- `app/`
- `pages/`
- `components/`
- `modules/`

Inspect only the files that exist in the current project.

## Files likely to modify

Codex should identify the actual homepage file after inspection.

Possible files may include:

- `src/app/page.tsx`
- `src/pages/index.tsx`
- `src/components/HomePage.tsx`
- `src/modules/home/`

## Hard constraints

- Do not rebuild the whole project.
- Do not change the tech stack.
- Do not delete existing features.
- Do not modify authentication, payment, database, or security logic.
- Do not expose API keys or secrets.
- Do not add heavy dependencies without justification.
- Keep the page responsive.
- Report all modified files.

## Functional Requirements

1. Add a hero section with product name, short description, and CTA buttons.
2. Add a section explaining model aggregation.
3. Add a section showing agent workflows.
4. Add cards for Image Agent, Video Agent, PPT Agent, and API Hub.
5. Add a simple workflow section.
6. Add a final CTA section.
7. Use clear placeholders for missing images.

## Visual Requirements

1. Use a clean, modern, AI-product style.
2. Keep layout spacious and readable.
3. Use strong section hierarchy.
4. Use cards for agents and features.
5. Avoid copying any reference website directly.

## Responsive Requirements

1. Desktop layout should feel complete and balanced.
2. Mobile layout should stack sections vertically.
3. CTA buttons should remain easy to tap.
4. Cards should not overflow horizontally.
5. Text should not overlap.

## Validation Commands

Run available commands only after inspecting `package.json`.

Possible commands:

```bash
npm run build
npm run lint
npm run type-check
npm run dev