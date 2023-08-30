## Source code origination

File structure of a plugin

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

Legacy folders such as `Enum` `Interface` `Basics` `Shared` should be removed during refactoring.

## Code style

* Please fix all eslint problems you see.
* File name and folder name should be in kebab-case.
* Interfaces should start with a capital `I`.
 