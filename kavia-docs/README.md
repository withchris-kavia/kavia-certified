<!--
MongoDB Document Metadata:
- Original File Path: docs/course_modules/README.md
- Operation: write
- Timestamp: 2026-01-30T15:18:16.007749+00:00
- Restored At: 2026-02-03T06:39:30.238114+00:00
- Task ID: cmb7136238
-->

# Course Modules: Kavia Certified Engineer (Foundations and Workflows)

## Overview

This folder contains structured course module data for the LMS course **“Kavia Certified Engineer: Foundations and Workflows”**. The primary source of truth is the JSON file, which includes the course overview and a `modules` array with consistent module structures intended for ingestion by an LMS.

The modules are ordered to move from foundational concepts (what Kavia is and how it helps) into practical workflows (code ingestion, chat walkthroughs, design diagrams, user stories/bugs, unit test generation, and manifest generation).

## Files

### `kavia_certified_engineer_foundations.json`

This JSON file contains:

- A `course` object with `id`, `title`, `overview`, and `total_duration_minutes`.
- A `modules` array where each module includes:
  - `id` (slug-case)
  - `title`
  - `description` (2–3 sentences)
  - `learning_objectives` (3–6 items)
  - `prerequisites` (bulleted list represented as an array; may be empty)
  - `estimated_duration_minutes` (integer)
  - `lesson_outline` (array of `{id, title, summary, duration_minutes}`)
  - `key_terms` (3–8 terms)
  - `assessment` (1–3 questions; short-answer or multiple-choice)
  - Optional `resources` (placeholder links)

## Module Summary (Order and Durations)

1. **What Kavia is** (`what-kavia-is`) — **45 minutes**  
   Establishes the definition of Kavia, core vocabulary, and where it fits in an engineering workflow.

2. **How Kavia can help you** (`how-kavia-can-help-you`) — **50 minutes**  
   Maps Kavia’s value to day-to-day engineering activities and shows how context improves output quality.

3. **Overview of our USP** (`overview-of-our-usp`) — **45 minutes**  
   Summarizes differentiators using credible, outcome-focused messaging and sets guardrails on claims.

4. **Understanding customer needs and speaking on that** (`understanding-customer-needs-and-speaking-on-that`) — **70 minutes**  
   Teaches how to translate customer needs into actionable requirements, assumptions, and acceptance criteria.

5. **Code ingestion** (`code-ingestion`) — **70 minutes**  
   Covers how to provide repository context and identify key entry points and constraints for analysis.

6. **Kavia Chat walkthrough** (`kavia-chat-walkthrough`) — **60 minutes**  
   Practices structured prompting, iterative refinement, and lightweight validation of outputs.

7. **Create HLD and LLD diagram** (`create-hld-and-lld-diagram`) — **85 minutes**  
   Introduces HLD vs LLD and how diagrams capture components, data flow, and integration points.

8. **Create and understand a user story/bug - Use case 1** (`create-and-understand-a-user-story-bug-use-case-1`) — **70 minutes**  
   Builds skill in writing precise, verifiable stories and bug reports suitable for implementation and testing.

9. **Generating unit test- Use case 2** (`generating-unit-test-use-case-2`) — **70 minutes**  
   Focuses on deriving unit test cases, maintaining determinism, and keeping tests maintainable.

10. **Manifest Generation - Use case 3** (`manifest-generation-use-case-3`) — **85 minutes**  
   Teaches structured manifest creation for artifact inventory, traceability, and validation without external services.

## Total Course Duration

The total estimated duration across all modules is **680 minutes**.

Task completed: Added structured LMS course module JSON and a human-readable README summary with module durations and total course duration.
