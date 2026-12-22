# Development Guide

This document provides a general checklist. Add project-specific setup commands once the actual application or codebase is defined.

## Prerequisites

Install the language runtime, package manager, and tools required by the project. Use versions specified by the project's configuration files where available.

## Setup

1. Clone the repository.
2. Read the project-specific installation instructions.
3. Install dependencies using the project's documented package manager.
4. Configure local environment variables using a safe example file, if provided. Never commit real secrets.

## Before submitting changes

- Run the project's test suite.
- Run formatting and lint checks.
- Review the complete diff.
- Check for accidental secrets or unrelated files.
- Update documentation where needed.

## Using Claude during development

Claude can assist with understanding code, exploring possible fixes, drafting tests, and improving documentation. Provide relevant context and clear constraints.

Treat suggestions as proposals, not verified facts. Check APIs and dependencies against authoritative project documentation, inspect generated changes, and run the relevant tests yourself.

## Project-specific commands

Replace this section with the real commands once the project's language and tooling are known.

```sh
# Example placeholders — replace with actual project commands
# install dependencies
# run tests
# run formatter
# run linter
```
