# Placement Ace Community Contributions Guide ðŸ¬

Welcome! Placement Ace is designed to be a collaborative open-source platform. We welcome contributions from developers, students, and educators. By sharing interview experiences, coding problems, and their solutions, you help candidates around the world prepare more effectively.

This guide explains how you can contribute questions, solutions, and test cases directly to the **Placement-Ace-System-OpenSource** via Pull Requests (PRs).

---

## How Questions Work in Placement Ace

The Placement Ace ecosystem loads questions through three main mechanisms:
1. **Dynamic CSV Ingestion**: The main application fetches verified company-wise question banks in CSV format from our centralized repository (`https://github.com/liquidslr/interview-company-wise-problems`).
2. **AI Question Generation**: If a company's CSV is not available, the system dynamically generates questions on-the-fly using the `getCodingQuestionsFlow` AI agent.
3. **Community Crowdsourcing**: The `community-contributions/` directory in this repository is the entry point for crowdsourced questions. Verified questions contributed here are periodically compiled and synced to the application's global database.

---

## How to Contribute Questions & Solutions

You can add new questions and solutions by submitting a Pull Request to this repository. Follow these steps:

### 1. Find or Create the Problem File
- Check if the question already exists in `community-contributions/problems/`.
- If it does not exist, create a new file named `[company-name]-[question-slug].md` under `community-contributions/problems/`. For example: `google-merge-intervals.md`.

### 2. Follow the Standard Template
Ensure your file follows the structure defined in [template_question.md](./template_question.md). It must contain:
- **Metadata Frontmatter**: Company name, role targets, difficulty, and topics/tags.
- **Problem Statement**: Clear constraints, input/output specifications, and example cases.
- **Solution Implementation**: High-quality code solutions in at least two common programming languages (e.g., JavaScript/TypeScript, Python, C++, Java) along with time and space complexity analysis.
- **Explanation**: A breakdown of the logic and optimal approach.

### 3. Submission Workflow
1. **Fork** the repository `Placement-Ace-System-OpenSource`.
2. **Clone** your fork locally.
3. Create a feature branch:
   ```bash
   git checkout -b feature/contrib-[company]-[problem-name]
   ```
4. Add your markdown file using the template.
5. Commit your changes with a clear message:
   ```bash
   git commit -m "docs(community): add [Company] [Problem Name] question and solution"
   ```
6. Push to your fork and open a **Pull Request** targeting the `main` branch.

---

## Coding Standards for Solutions

- **Optimal Solutions**: Always include the most optimal approach (e.g., $O(N)$ time instead of brute-force $O(N^2)$).
- **Readability**: Use clean variable names and add concise comments explaining edge cases.
- **Type-safety**: For TypeScript/JavaScript, include type annotations where applicable.
- **Language Templates**: Try to provide code snippets in languages supported by the main application:
  - Python
  - JavaScript / TypeScript
  - C++
  - Java
  - C#

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*