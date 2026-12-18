---
title: Project Guidelines
description: Development guidelines and conventions for the @grafctory/tape package.
---

# References

## LogTape Documentation

- [@logtape/logtape](https://logtape.org/) - logging framework this package wraps
  ([GitHub](https://github.com/dahlia/logtape/tree/HEAD/packages/logtape))
- [Getting Started](https://logtape.org/intro)
- [Hierarchical Category System](https://logtape.org/manual/categories)
- [Configuration](https://logtape.org/manual/config)
- [Text Formatters](https://logtape.org/manual/formatters)

# NPM Scripts

- **`npm run clean`** - Remove dependencies and build artefacts
- **`npm run prime`** - Install dependencies from the lockfile
- **`npm run setup`** - Install dependencies and link sibling `@grafctory/*` repositories
- **`npm run build`** - Compile sources and generate docs
- **`npm run check`** - Run the test suite
- **`npm run proof`** - Serve live docs

> [!CAUTION]
> **`prime` and `setup` are not interchangeable.** Run `prime` when finalising a public release: `@grafctory/*` imports
> resolve to the published releases recorded in the lockfile. Run `setup` for local development against unpublished
> sibling branches: imports resolve to the working copies in the neighbouring repositories.
