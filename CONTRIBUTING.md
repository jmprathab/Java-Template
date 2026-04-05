# Contributing

Thanks for your interest in contributing to this project! This guide will help you get started.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR-USERNAME/REPO-NAME.git`
3. Create a branch: `git checkout -b feature/your-feature-name`

## Development Setup

This project uses Java and Gradle. The easiest way to get started is using the devcontainer:

1. Open the project in VS Code
2. When prompted, click "Reopen in Container"
3. Wait for the container to build

Alternatively, ensure you have:
- Java installed
- Appropriate Gradle or use the wrapper: `./gradlew`

## Building and Testing

```bash
# Build the project
./gradlew build

# Run tests
./gradlew test

# Run a specific module
./gradlew :module-name:run
```

## Coding Standards

- Follow standard Java conventions
- Write meaningful commit messages
- Add tests for new functionality
- Ensure all tests pass before submitting a PR

## Submitting Changes

1. Make your changes in a new branch
2. Add tests if applicable
3. Run `./gradlew test` to ensure all tests pass
4. Commit your changes with a clear commit message
5. Push to your fork
6. Open a Pull Request with a clear title and description

## Pull Request Guidelines

- Link to the issue your PR addresses
- Describe what your changes do and why
- Include test results
- Keep PRs focused on a single feature or fix

## Code Review Process

- Maintainers will review your PR
- Address any feedback or requested changes
- Once approved, your PR will be merged

## Questions?

Feel free to open an issue for questions or discussion!

## Code of Conduct

Please note that this project is released with a [Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.
