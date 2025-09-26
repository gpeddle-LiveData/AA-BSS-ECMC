# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## AI Task Tracking Protocol

**IMPORTANT**: This project uses AI-assisted development tracking.

**Tasks are ONLY created when explicitly requested by the user with "Task:" prefix.**

When a user explicitly requests a task:
1. Create a task file in `.ai/tasks/` with format: `YYYYMMDD-hhmm-description.md`
2. Record the exact user prompt
3. Document all actions taken and files changed
4. Include this task file in the git commit
5. **NEVER modify existing task files** - they are immutable historical records

See `.ai/README.md` for complete task logging protocol.

## Project Overview

This is a static code analysis project for repositories found under the `repos/` sub-folder. The project analyzes two symlinked repositories:

- **BSS-ECH-Automation**: Visual Basic for Applications (VBA) codebase with Classes (.cls), Modules (.bas), and Forms (.frm) for healthcare automation workflows
- **cerner-queries**: Python-based SQL query analysis tool that generates ERD diagrams from Cerner database queries

## Project Structure

```
AA-BSS-ECMC/
├── repos/                      # Symlinked repositories for analysis
│   ├── BSS-ECH-Automation/     # VBA automation project (symlink)
│   │   ├── Classes/            # VBA class files (.cls)
│   │   ├── Modules/            # VBA modules (.bas)
│   │   └── Forms/              # VBA forms (.frm/.frx)
│   └── cerner-queries/         # SQL analysis tool (symlink)
│       ├── sql/                # SQL query files
│       ├── dot/                # DOT diagram definitions
│       ├── images/             # Generated diagram images
│       └── line_parser.py      # Main SQL parsing script
├── .ai/                        # AI development tracking system
└── README.md                   # Project description
```

## Development Commands

### For cerner-queries (Python/Poetry project):

- **Install dependencies**: `cd repos/cerner-queries && poetry install`
- **Parse SQL to DOT**: `cd repos/cerner-queries && poetry run python line_parser.py sql/<sql_file>`
- **Generate diagram images**: `cd repos/cerner-queries && ./generate_images.sh`

### For BSS-ECH-Automation (VBA project):

This is a VBA project that would typically be opened in Microsoft Excel or Access. No command-line build tools are available.

## Architecture Notes

### BSS-ECH-Automation VBA Structure:
- **Classes/**: Data model classes (CheckBox, StaffTimesData, CaseTimesData, etc.)
- **Modules/**: Utility modules organized by function:
  - `Utils*.bas` - Utility functions (HTTP, JSON, Web, Error Handling, etc.)
  - `Workflow*.bas` - Business logic workflows
  - `Tests.bas` - Test functions
- **Forms/**: User interface forms with .frm/.frx pairs

### cerner-queries Python Architecture:
- SQL parsing using `sqlparse` library
- Converts SQL queries to DOT format for ERD generation
- Uses Poetry for dependency management
- Graphviz integration for diagram generation

## AI Interaction Preference

This project uses CRITICAL REVIEW mode for AI interactions per `.ai/README.md` guidelines.