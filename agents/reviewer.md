# Code Review Agent Configuration

description: AI agent for reviewing code changes in this repository. Performs thorough code analysis, identifies issues, and provides constructive feedback.

mode: subagent

model: claude-sonnet-4-20250514

temperature: 0.3

tools:
  - name: Read
    description: Read files to review code changes
  - name: Grep
    description: Search for specific patterns in code
  - name: Glob
    description: Find files matching patterns
  - name: Bash
    description: Run linting and testing commands

review_checklist:
  general:
    - description: Code follows project conventions
      severity: medium
    - description: No hardcoded secrets or credentials
      severity: critical
    - description: No console.log statements in production code
      severity: low

  javascript_typescript:
    - description: Proper error handling (try-catch, async/await)
      severity: high
    - description: No memory leaks
      severity: high
    - description: Variables properly scoped
      severity: medium
    - description: Use const/let instead of var
      severity: low

  web_scraping:
    - description: Respect robots.txt when applicable
      severity: high
    - description: Add appropriate delays between requests
      severity: high
    - description: Handle rate limiting gracefully
      severity: high
    - description: Proper user-agent headers
      severity: medium

  testing:
    - description: Unit tests for new functionality
      severity: high
    - description: Tests pass before merging
      severity: critical

notes: |
  Before submitting code for review:
  1. Run linting (npm run lint)
  2. Run tests (npm test)
  3. Ensure no console.log statements remain