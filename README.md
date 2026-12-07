# SWYNEX DevTrack

### Professional Git Workflow & Repository Engineering Baseline

SWYNEX DevTrack is a Python-based task management application developed to demonstrate professional Git and GitHub workflows, structured repository management, automated testing, and continuous integration practices.

## Project Objectives

- Establish a clean and maintainable Git repository.
- Demonstrate feature-based branching and pull request workflows.
- Implement a modular Python application.
- Integrate automated testing and code quality checks.
- Configure continuous integration using GitHub Actions.
- Maintain clear technical documentation.

## Technology Stack

- Python
- Git and GitHub
- Pytest
- Ruff
- GitHub Actions
- Markdown and YAML

## Repository Structure

```text
SWYNEX-DevTrack-Git-Workflow/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── docs/
├── src/
│   └── devtrack/
├── tests/
├── .gitignore
├── .gitattributes
├── .editorconfig
├── LICENSE
└── README.md
```

## Development Workflow

This project follows a structured Git workflow:

1. `main` – Stable release branch.
2. `develop` – Integration branch.
3. `feature/*` – New feature development.
4. `bugfix/*` – Bug fixes.
5. `hotfix/*` – Critical production fixes.

Features are developed independently, tested, and integrated through pull requests.

## Project Status

🚧 Initial repository setup completed. Application development and CI integration are in progress.

## License

This project is licensed under the MIT License.