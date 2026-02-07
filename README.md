# Claude PM Skills

Claude Code skills for product managers.

## jira-ticket-generator

Creates well-structured Jira tickets for features, bugs, and enhancements.
Produces tickets with clear context for engineers without being prescriptive
about implementation.

## release-notes-writer

Transforms commit logs, pull requests, or ticket lists into polished,
user-facing release notes. Supports multiple formats (changelog, Slack
announcement, email) and automatically categorizes changes into features,
improvements, bug fixes, and breaking changes.

## Installation

Copy the skill to your project:

    mkdir -p .claude/skills
    curl -o .claude/skills/jira-ticket-generator.md \
      https://raw.githubusercontent.com/martymarkenson/claude-pm/main/skills/jira-ticket-generator.md

## Usage

Claude Code will use the skill automatically when relevant, or invoke directly:

    /jira-ticket-generator

## Examples

**Feature request:**

    > We need a dashboard showing user engagement metrics like daily active
    > users, session duration, and feature adoption rates

Creates a ticket with user story, requirements, acceptance criteria, and
suggested data considerations.

**Bug report:**

    > The export button returns a 500 error when users try to download
    > their data as CSV

Creates a ticket with steps to reproduce, expected vs actual behavior,
and testable acceptance criteria.

**Enhancement:**

    > Add pagination to the users table - it's getting slow with 10k+ records

Creates a ticket scoped to the specific improvement with clear done criteria.

## Contributing

PRs welcome for new PM-focused skills.
