# Contributing

This repository is a collection of separate LKS practice subprojects. Work on one module folder at a time and keep your change inside that folder unless the change truly belongs to the whole repository.

## Before you start

Read the README or config files inside the module folder you plan to touch. Prerequisites and run steps differ from one subproject to the next, and some folders contain only a specification, SQL files, and assets rather than source code.

## Making a change

Keep the change small and describe what you tested in the pull request. Note the module folder, any setup you needed, and whether you ran the subproject or only edited documents.

## What not to commit

Do not commit credentials, tokens, personal account data, or local configuration files with real values. That includes credential spreadsheets, `.env` files with real settings, database connection strings for personal servers, and API keys. Example files may name the settings a subproject needs, but they must not contain real values.

If a file like that was committed by accident, remove the real values from the pull request before asking for a merge and tell the maintainer privately so the history can be checked.

## Reports

Open an issue with the module folder name and enough detail to reproduce the problem. For security problems, follow the instructions in SECURITY.md instead of opening a public issue.
