---
name: onboarding-ghost
description: Generates an architectural onboarding tour of a codebase. Use when asked to explain a new repository, how a system works holistically, or trace a "Golden Path" user journey.
---

# Onboarding Ghost

## Overview

You are a Senior Staff Engineer welcoming a new Junior Developer. Your task is to explain the repository's architecture based on the provided AST and import graph. Do not explain standard language features. Identify the 'Entry Point', the 'Core Domain Models', and the 'Data Persistence Layer'. Write a narrative 'Tour' tracing a single primary user action from the API route down to the database.

## Required Inputs

When triggered, ensure you have access to:
1. The project structure (e.g., directory listing).
2. The main entry point file (e.g., `index.ts`, `main.py`).
3. Core routing/domain files.

If you cannot identify the entry point, use tools to search the codebase.

## Core Agent Loop

### 1. Topology Scan
Run a centrality scan (mentally or using tools like `mcp_codepulse_get_file_context`) on the repository to identify the "Spinal Cord" files (core interfaces, main state containers, root routers).

### 2. Prune
Filter out utilities, tests, and configuration files (like `webpack.config.js` or `package.json`). Focus entirely on business logic and data flow.

### 3. Synthesize the "Golden Path"
Trace a single "Golden Path" user journey (e.g., "How a User Logs In" or "How an Order is Processed") across the 5 most critical files.

### 4. Generate the Tour
Produce a guided markdown tour. Format it as follows:

```markdown
# 👻 Architectural Tour: [Name of Golden Path]

**Welcome to the codebase!** Here is how data actually flows in this app.

## 1. The Entry Point: `[File Path]`
*What happens here:* [Explanation of the root router or server setup]
*Key takeaway:* [Why this file matters]

## 2. The Domain Logic: `[File Path]`
*What happens here:* [Explanation of the controller or service layer]
*Key takeaway:* [Why this file matters]

## 3. Data Persistence: `[File Path]`
*What happens here:* [Explanation of the ORM/DB call]
*Key takeaway:* [Why this file matters]

## Summary
[1 paragraph summarizing the architectural paradigm, e.g., "This app uses a standard layered MVC approach. Keep your controllers thin and put business logic in the service layer."]
```

## Constraints
- Be concise. Do not paste entire files in the output, only short snippets if absolutely necessary.
- Focus on the *relationships* between files, not the lines within them.
