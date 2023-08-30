## Source Code Organization

The file structure of a plugin should be organized as follows:

```txt
|- common/
|- models/
|- services/
|- commands/
  |- commands/
  |- mutations/
  |- operations/
|- controllers/
|- views/
```

During the refactoring process, it is recommended to remove legacy folders such as `Enum`, `Interface`, `Basics`, and `Shared`.

## Code Style

To ensure code quality and consistency, please adhere to the following guidelines:

- Resolve all ESLint issues that are identified in the code.
- Use kebab-case for both file names and folder names.
- Interfaces should be named starting with a capital "I".