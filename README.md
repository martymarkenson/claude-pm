# Claude PM Skills

Claude Code skills for product managers.

## Skills

### jira-ticket-generator

Creates well-structured Jira tickets for features, bugs, and enhancements.
Produces tickets with clear context for engineers without being prescriptive
about implementation.

### release-notes-writer

Transforms commit logs, pull requests, or ticket lists into polished,
user-facing release notes. Supports multiple formats (changelog, Slack
announcement, email) and automatically categorizes changes into features,
improvements, bug fixes, and breaking changes.

### sql-report-generator

Turns plain-English business questions into safe, read-only SQL queries
using your project's actual database schema. Connects via `psql` to run
queries and return results — great for quick KPI checks, funnel analysis,
and ad-hoc data exploration.

## Installation

Copy the skills you need to your project:

    mkdir -p .claude/skills
    curl -o .claude/skills/jira-ticket-generator.md \
      https://raw.githubusercontent.com/martymarkenson/claude-pm/main/.claude/skills/jira-ticket-generator.md

Then copy the environment template and fill in your credentials:

    cp .env.example .env

If your project already has a `.gitignore`, make sure `.env` is listed in it
to avoid committing secrets.

## Setup

Credentials are managed through a `.env` file in the project root. Each skill
reads the variables it needs automatically — configure once and forget.

1. **Copy the template:**

       cp .env.example .env

2. **Fill in the values you need.** You only need to configure the services
   you plan to use:
   - **PostgreSQL** (`DATABASE_URL`) — required for `sql-report-generator`
   - **Jira** (`JIRA_BASE_URL`, `JIRA_USER_EMAIL`, `JIRA_API_TOKEN`) — for future API integration
   - **GitHub** (`GITHUB_TOKEN`, plus optional `GITHUB_ORG` / `GITHUB_REPO`) — for future API integration

3. **Never commit `.env`.** The included `.gitignore` prevents this, but if
   you copied these skills into an existing project, add `.env` to your
   project's `.gitignore` as well.

## Usage

Claude Code will use the skill automatically when relevant, or invoke directly:

    /jira-ticket-generator
    /sql-reporting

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

**Data question:**

    > How many users used the share feature in the last 7 days?

Generates a read-only SQL query, runs it against your database, and presents
the results with a plain-English explanation.

## Contributing

PRs welcome for new PM-focused skills.
