# Git Development Workflow

## 1. Clone the Repository

```bash
git clone https://github.com/25cs260-Subhalakshmi/SWYNEX-DevTrack-Git-Workflow.git
cd SWYNEX-DevTrack-Git-Workflow
```

## 2. Synchronize Develop

```bash
git switch develop
git pull origin develop
```

## 3. Create a Feature Branch

```bash
git switch -c feature/your-feature-name
```

## 4. Implement and Test Changes

Make the required changes and run the project's automated tests.

## 5. Stage and Commit

```bash
git add .
git commit -m "feat: describe your changes"
```

## 6. Push Your Feature Branch

```bash
git push -u origin feature/your-feature-name
```

## 7. Open a Pull Request

Create a pull request on GitHub targeting `develop`.

## 8. Review and Merge

Review the changes, verify automated checks, and merge the pull request.

## 9. Synchronize Local Develop

```bash
git switch develop
git pull origin develop
```

## 10. Release

When development is complete, merge `develop` into `main` through a pull request and create a versioned release tag.

## Best Practices

- Never commit directly to `main`.
- Use descriptive branch names.
- Keep commits focused and meaningful.
- Test changes before opening pull requests.
- Never commit passwords, API keys, or other secrets.
- Keep documentation synchronized with implementation.