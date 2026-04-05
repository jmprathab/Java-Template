# Java Template

> A modern multi-module Java template with Gradle, JUnit 5, and devcontainer support.

## Overview

[Add a brief description of your project here]

## Features

- ☕ Modern Java with toolchain support
- 🏗️ Multi-module Gradle project structure
- ✅ JUnit 5 testing framework pre-configured
- 🐳 VS Code devcontainer for consistent development environment
- 🔧 Gradle wrapper for reproducible builds
- 📝 Issue templates and PR templates
- 🤝 Contributing guidelines and Code of Conduct

## Prerequisites

- Java (check `build.gradle` for required version, or use the devcontainer)
- Gradle (or use `./gradlew`)

## Quick Start

### Using Devcontainer (Recommended)

1. Open the project in VS Code
2. Click "Reopen in Container" when prompted
3. Wait for the container to build

### Manual Setup

```bash
# Clone the repository
git clone <repository-url>
cd Java-Template

# Build the project
./gradlew build

# Run tests
./gradlew test

# Run the hello-world example
./gradlew :hello-world:run
```

## TODO: Customizing This Template

After cloning this template for your project, complete these tasks:

- [ ] **Update Gradle version**
  ```bash
  ./gradlew wrapper --gradle-version latest
  ```
- [ ] **Update Java version** in `build.gradle` (line with `JavaLanguageVersion.of(...)`)
- [ ] **Update dependency versions** in `build.gradle`:
- [ ] **Update project metadata** in `build.gradle`:
  - Change `group = 'me.prathab'` if required
  - Update `version` as needed
- [ ] **Update project name** in `settings.gradle` (change `rootProject.name`)
- [ ] **Customize README**:
  - Replace project description in Overview section
  - Update Contact and Acknowledgments sections
  - Remove this TODO section once complete
- [ ] **Remove or rename example module**:
  - Delete `hello-world/` directory or rename for your use case
  - Update `settings.gradle` accordingly
- [ ] **Update LICENSE.md** with appropriate copyright holder and year
- [ ] **Set up CI/CD** (optional):
  - Add `.github/workflows/ci.yml` for automated builds and tests
  - Include `./gradlew spotlessCheck` for format validation
- [ ] **Update devcontainer** (if needed):
  - Adjust Java version in `.devcontainer/devcontainer.json`
  - Add any additional VS Code extensions

## Project Structure

```
.
├── hello-world/              # Example starter module
│   └── src/main/java/...     # Java source files
├── .devcontainer/            # VS Code devcontainer configuration
├── .github/                  # Issue templates and PR template
├── gradle/                   # Gradle wrapper files
├── build.gradle              # Root build configuration
├── settings.gradle           # Multi-module configuration
└── gradle.properties         # Gradle settings
```

## Adding New Modules

1. Create a new directory for your module
2. Add it to `settings.gradle`:
   ```groovy
   include 'your-module-name'
   ```
3. The module automatically inherits Java toolchain and JUnit configuration

## Building and Testing

```bash
# Build all modules
./gradlew build

# Run tests for all modules
./gradlew test

# Build a specific module
./gradlew :module-name:build

# Clean build artifacts
./gradlew clean
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Acknowledgments

[Add any acknowledgments, credits, or inspirations here]

## Contact

[Add contact information or links to discussion forums/chat]
