## Source Code Organization

The file structure of a plugin should be organized as follows:

```
|- common/
|- models/
|- services/
|- commands/
  |- commands/
  |- mutations/
  |- operations/
|- controllers/
|- views/
|- plugin.ts
|- index.ts
```

During the refactoring process, it is recommended to remove legacy folders such as `Enum`, `Interface`, `Basics`, and `Shared`.

Avoid creating barrel imports (index.ts) unless it is the main root index.ts file of a plugin.

## Code Style

To ensure code quality and consistency, please adhere to the following guidelines:

- Resolve all ESLint issues that are identified in the code.
- Use kebab-case for both file names and folder names.
- Interfaces should be named starting with a capital "I".