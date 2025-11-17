# CLAUDE.md for mcp-get

**Last Updated**: November 17, 2025 | **Version**: 1.0.114 | **Status**: Production

This guide provides comprehensive information for AI assistants (Claude) working on the mcp-get codebase. It covers project structure, development workflows, coding standards, and common tasks.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Quick Reference](#quick-reference)
- [Codebase Architecture](#codebase-architecture)
- [Build/Lint/Test Commands](#buildlinttest-commands)
- [Code Style Guidelines](#code-style-guidelines)
- [Testing Guidelines](#testing-guidelines)
- [Package Registry Structure](#package-registry-structure)
- [PR Guidelines](#pr-guidelines)
- [Current State & Known Issues](#current-state--known-issues)
- [Common Development Tasks](#common-development-tasks)

---

## Project Overview

### What is mcp-get?

mcp-get is a **command-line package manager** for Model Context Protocol (MCP) servers. It enables users to discover, install, and manage MCP servers that connect Large Language Models (LLMs) to external data sources, tools, and services.

**Key Features:**
- One-command installation of MCP servers
- Multi-runtime support (Node.js, Python, Go)
- Automatic Claude Desktop configuration
- Interactive package browsing with fuzzy search
- Environment variable management
- Version pinning support
- Cross-platform compatibility (Windows, macOS, Linux)

**Published To:**
- NPM: `@michaellatman/mcp-get`
- Website: [mcp-get.com](https://mcp-get.com)
- Repository: [github.com/michaellatman/mcp-get](https://github.com/michaellatman/mcp-get)

### Technology Stack
- **Language**: TypeScript 4.0+ with ES2022 target
- **Module System**: ES Modules
- **Testing**: Jest 29 with ts-jest
- **Linting**: ESLint with TypeScript plugin
- **CI/CD**: GitHub Actions
- **Package Manager**: NPM

---

## Quick Reference

### Most Common Commands
```bash
# Development
npm run build                # Compile TypeScript
npm test                     # Run all tests
npm run lint                 # Check code quality
npm run pr-check            # Validate packages before PR

# Testing
npm run test:watch          # Watch mode for tests
npm run test:coverage       # Generate coverage report
npm run test:file <file>    # Test specific file

# Package Management
npm run registry:add <file> # Add/validate package
npm run registry:convert    # Convert old format

# CLI Testing
npm run test:list           # Test list command
npm run test:install        # Test install command
npm run test:uninstall      # Test uninstall command
```

### Project Statistics
- **Total Packages**: 78+ curated MCP servers
- **Test Suites**: 9 suites, 65 tests (100% passing)
- **Test Execution**: ~5 seconds
- **TypeScript**: Strict mode enabled
- **Dependencies**: 10 production, 11 development

---

## Codebase Architecture

### Directory Structure

```
mcp-get/
├── .github/workflows/          # CI/CD Pipelines
│   ├── pr-check.yml           # Package validation
│   ├── jest-tests.yml         # Test execution
│   ├── eslint.yml             # Code linting
│   ├── publish.yml            # NPM publishing
│   └── update-packages.yml    # Automated updates
│
├── packages/                   # Package Registry (78+ files)
│   ├── package-name.json      # Regular packages
│   └── scope--name.json       # Scoped packages
│
├── src/
│   ├── commands/              # CLI Command Implementations
│   │   ├── install.ts         # Package installation
│   │   ├── list.ts            # Browse packages
│   │   ├── installed.ts       # View installed
│   │   └── uninstall.ts       # Remove packages
│   │
│   ├── utils/                 # Core Utilities
│   │   ├── config-manager.ts         # Claude config management
│   │   ├── package-registry.ts       # Package loading
│   │   ├── package-management.ts     # Installation logic
│   │   ├── package-resolver.ts       # Package resolution
│   │   ├── runtime-utils.ts          # Runtime detection
│   │   ├── display.ts                # UI formatting
│   │   ├── ui.ts                     # Interactive UI
│   │   └── __tests__/                # Utility tests
│   │
│   ├── types/                 # TypeScript Definitions
│   │   ├── package.ts         # Package interface
│   │   └── index.ts           # Exported types
│   │
│   ├── helpers/               # Helper Functions
│   ├── extractors/            # Package Extractors
│   ├── scripts/               # Build Scripts
│   │   ├── pr-check.js        # PR validation
│   │   ├── add-package.js     # Package addition
│   │   └── convert-packages.js # Format conversion
│   │
│   ├── __tests__/             # Main Test Suites
│   ├── index.ts               # CLI Entry Point
│   └── auto-update.ts         # Self-update Logic
│
├── CLAUDE.md                   # This file
├── UPDATES.md                  # Status report
├── README.md                   # User documentation
├── package.json                # NPM configuration
├── tsconfig.json              # TypeScript config
└── jest.config.mjs            # Jest configuration
```

### Key Components

#### 1. CLI Entry Point (`src/index.ts`)
- Parses command-line arguments
- Routes to appropriate command handler
- Handles version specification (e.g., `install package@version`)
- Supports flags: `--ci`, `--restart-claude`

#### 2. Commands (`src/commands/`)
Each command is self-contained with clear responsibilities:
- **list.ts**: Interactive package browser with autocomplete/fuzzy search
- **install.ts**: Handles installation flow, env vars, config updates
- **installed.ts**: Displays currently installed packages
- **uninstall.ts**: Removes packages and cleans up config

#### 3. Utilities (`src/utils/`)

**config-manager.ts**:
- Manages `claude_desktop_config.json` across platforms
- Platform-specific path resolution (Windows/macOS/Linux)
- Reads/writes configuration safely with backups

**package-registry.ts**:
- Loads individual package JSON files from `packages/` directory
- Fallback to legacy `package-list.json` for backward compatibility
- Filename normalization for scoped packages (`@scope/name` → `scope--name.json`)

**package-management.ts**:
- Analytics consent handling
- Runtime-specific installation (npm/uvx/go)
- Environment variable configuration
- Integration with mcp-get.com API

**runtime-utils.ts**:
- Detects available runtimes (Node.js, Python, Go)
- Validates runtime versions
- Checks for required tools (uvx for Python)

#### 4. Type Definitions (`src/types/`)

**Package Interface**:
```typescript
interface Package {
  name: string;                      // Package name (npm/pip/go)
  description: string;               // Brief description
  runtime: 'node' | 'python' | 'go'; // Runtime environment
  vendor: string;                    // Author/organization
  sourceUrl: string;                 // Source code URL
  homepage: string;                  // Documentation URL
  license: string;                   // License type
  version?: string;                  // Optional version pin
  environmentVariables?: {           // Required env vars
    [key: string]: {
      description: string;
      required: boolean;
    }
  };
}
```

#### 5. Testing Infrastructure

**Test Organization**:
- `src/__tests__/`: Command-level tests
- `src/utils/__tests__/`: Utility-level tests
- Each test file mocks external dependencies
- Type-safe mocking with TypeScript interfaces

**Test Coverage**:
- 9 test suites
- 65 tests total
- 100% passing rate
- ~5 second execution time

---

## Build/Lint/Test Commands

### Build Commands
```bash
npm run build          # Compile TypeScript to JavaScript (dist/)
npm start              # Run compiled code
npm run prepare        # Auto-run before npm install (builds project)
```

**Build Process**:
1. TypeScript compiler (`tsc`) transpiles `src/` → `dist/`
2. Sets executable permission on `dist/index.js`
3. Output: ES2022 JavaScript with ES Modules

### Testing Commands
```bash
npm test                              # Run all tests
npm run test:file <file.test.ts>     # Run specific test file
npm run test:watch                   # Watch mode for development
npm run test:coverage                # Generate coverage report

# Manual CLI Testing
npm run test:list                    # Test list command
npm run test:install                 # Test install command
npm run test:installed               # Test installed command
npm run test:uninstall               # Test uninstall command
```

**Test Configuration**:
- Framework: Jest 29 with ts-jest
- Environment: Node.js
- Module format: ESM with experimental VM modules
- Pattern: `**/__tests__/**/*.test.ts`

### Linting Commands
```bash
npm run lint           # Check code quality (ESLint)
npm run lint:fix       # Auto-fix linting issues
```

**Linting Rules**:
- TypeScript ESLint plugin with recommended rules
- Strict type checking
- No explicit `any` types (enforced)
- Unused variable detection

### Package Registry Commands
```bash
npm run pr-check                    # Validate packages before PR
npm run registry:convert            # Convert old package-list.json format
npm run registry:add <file.json>    # Add/validate new package
```

**PR Check Validation**:
- Required fields verification
- Runtime validation (node/python/go)
- Package publication verification (npm/PyPI/Go)
- Environment variable schema validation
- Filename matching package name
- URL format validation

### Publishing Commands
```bash
npm run version:patch   # Bump patch version (1.0.0 → 1.0.1)
npm run version:minor   # Bump minor version (1.0.0 → 1.1.0)
npm run version:major   # Bump major version (1.0.0 → 2.0.0)
npm run publish:npm     # Build and publish to NPM
```

**Publishing Process** (automated via GitHub Actions):
1. Push to main branch
2. GitHub Action auto-bumps patch version
3. Commits version bump with `[skip ci]`
4. Publishes to NPM with `--access public`
5. Creates git tag

---

## Code Style Guidelines

### Module System
- **ES Modules** exclusively (not CommonJS)
- **Import extensions**: Always use `.js` extension in imports (TypeScript requirement for ESM)
- **Module type**: Set in `package.json` as `"type": "module"`

**Example**:
```typescript
// Correct
import { Package } from '../types/package.js';
import { ConfigManager } from './config-manager.js';

// Incorrect
import { Package } from '../types/package';  // Missing .js extension
```

### Formatting Rules
- **Indentation**: 2 spaces (no tabs)
- **Semicolons**: Required at end of statements
- **Quotes**: Single quotes for strings
- **Line length**: Keep reasonable (no hard limit, but aim for ~100 chars)
- **Trailing commas**: Not required, avoid before closing brackets

**Example**:
```typescript
const myFunction = (param: string): void => {
  const result = doSomething(param);
  console.log('Result:', result);
};
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Functions | camelCase | `installPackage()` |
| Variables | camelCase | `packageName` |
| Constants | UPPER_SNAKE_CASE | `PACKAGES_DIR` |
| Interfaces | PascalCase | `Package`, `ResolvedPackage` |
| Classes | PascalCase | `ConfigManager` |
| Files | kebab-case | `package-management.ts` |
| Types | PascalCase | `PackageList`, `EnvVars` |

### TypeScript Best Practices

**Type Annotations**:
- Always specify return types for functions
- Always type function parameters
- Avoid `any` (use `unknown` if truly dynamic)
- Use interfaces for object shapes
- Export types from dedicated files

**Example**:
```typescript
// Good
export async function installPackage(pkg: Package): Promise<void> {
  // Implementation
}

// Bad
export async function installPackage(pkg: any) {
  // Implementation
}
```

**Interfaces**:
- Place interfaces in `src/types/` directory
- One interface per logical concept
- Use descriptive names
- Document complex fields

### Error Handling

**Standard Pattern**:
```typescript
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  console.error('Operation failed:', error);
  throw error;  // or handle appropriately
}
```

**Guidelines**:
- Always use try/catch for async operations
- Log errors with `console.error()`
- Provide user-friendly error messages
- Propagate errors when appropriate
- Exit with code 1 for fatal errors

### Async Patterns

**Preferred Pattern**:
```typescript
// Good: async/await
async function loadData(): Promise<Data> {
  const result = await fetchData();
  return processData(result);
}

// Avoid: Promise chains
function loadData(): Promise<Data> {
  return fetchData()
    .then(result => processData(result));
}
```

### Import Organization

**Order**:
1. External packages (npm modules)
2. Internal modules (relative imports)
3. Type imports (if using TypeScript)

**Example**:
```typescript
// External packages
import fs from 'fs';
import path from 'path';
import inquirer from 'inquirer';

// Internal modules
import { Package } from '../types/package.js';
import { ConfigManager } from './config-manager.js';
import { loadAllPackages } from './package-registry.js';
```

### CLI Command Structure

All commands follow this pattern:

```typescript
// src/commands/example.ts
import inquirer from 'inquirer';
import { Package } from '../types/package.js';
import { utilityFunction } from '../utils/helper.js';

export async function exampleCommand(): Promise<void> {
  try {
    // 1. Gather input (if interactive)
    const answers = await inquirer.prompt([...]);

    // 2. Perform operation
    const result = await performOperation(answers);

    // 3. Provide feedback
    console.log('Success:', result);
  } catch (error) {
    console.error('Error:', error);
    process.exit(1);
  }
}
```

---

## Testing Guidelines

### Testing Framework
- **Jest** 29 with **ts-jest** for TypeScript support
- **ESM modules** with experimental VM modules
- **Node.js** test environment

### Test File Structure

**Location**:
- Command tests: `src/__tests__/`
- Utility tests: `src/utils/__tests__/`

**Naming**: `<module-name>.test.ts`

### Mock Patterns

**Properly Typed Mocks**:
```typescript
// Define mock interface
interface InstallPackageMock {
  (pkg: Package): Promise<void>;
  mockResolvedValueOnce: () => InstallPackageMock;
  mockRejectedValueOnce: (error: Error) => InstallPackageMock;
}

// Create mock with proper typing
const mockInstallPkg = jest.fn() as unknown as InstallPackageMock;

// Mock module
jest.unstable_mockModule('../utils/package-management.js', () => ({
  installPackage: mockInstallPkg
}));
```

**Common Mocks**:
- `inquirer.prompt` - For interactive prompts
- `chalk` - For terminal styling
- File system operations (`fs`)
- Child process execution (`exec`)

### Interactive CLI Testing

**Pattern**:
```typescript
// Mock inquirer prompt
const mockPrompt = jest.fn() as unknown as PromptMock;
jest.unstable_mockModule('inquirer', () => ({
  default: {
    prompt: mockPrompt
  }
}));

// Set response values
mockPrompt.mockResolvedValueOnce({ selectedPackage: 'test-package' });

// Run command
await listCommand();

// Verify interactions
expect(mockPrompt).toHaveBeenCalledWith(expect.arrayContaining([
  expect.objectContaining({ name: 'selectedPackage' })
]));
```

### Test Organization

**Standard Test Structure**:
```typescript
import { describe, it, expect, beforeEach, afterEach } from '@jest/globals';

describe('Feature Name', () => {
  beforeEach(() => {
    // Setup mocks
  });

  afterEach(() => {
    // Cleanup
    jest.clearAllMocks();
  });

  it('should handle normal case', async () => {
    // Arrange
    const input = 'test';

    // Act
    const result = await functionUnderTest(input);

    // Assert
    expect(result).toBe('expected');
  });

  it('should handle error case', async () => {
    // Test error scenarios
  });
});
```

### Coverage Guidelines
- Aim for **80%+ coverage** on critical paths
- Cover happy path scenarios
- Cover error scenarios
- Test edge cases
- Mock external dependencies

**Run Coverage**:
```bash
npm run test:coverage
```

---

## Package Registry Structure

### Overview

The package registry has migrated from a monolithic `package-list.json` to individual JSON files in the `packages/` directory. This provides better scalability, easier PR reviews, and automatic package discovery.

### File Naming Convention

**Regular Packages**:
```
packages/package-name.json
```
Example: `packages/airtable-mcp-server.json`

**Scoped Packages**:
```
packages/scope--package-name.json
```
Example: `packages/modelcontextprotocol--server-brave-search.json`

**Rules**:
- Replace `@` prefix with nothing
- Replace `/` with `--` (double hyphens)
- Keep lowercase
- Add `.json` extension

### Package File Format

**Required Fields**:
```json
{
  "name": "package-name",
  "description": "Brief description of the package",
  "vendor": "Author or Organization Name",
  "sourceUrl": "https://github.com/owner/repo",
  "homepage": "https://github.com/owner/repo",
  "license": "MIT",
  "runtime": "node",
  "environmentVariables": {}
}
```

**With Environment Variables**:
```json
{
  "name": "airtable-mcp-server",
  "description": "Airtable database integration for MCP",
  "vendor": "Adam Jones",
  "sourceUrl": "https://github.com/domdomegg/airtable-mcp-server",
  "homepage": "https://github.com/domdomegg/airtable-mcp-server",
  "license": "MIT",
  "runtime": "node",
  "environmentVariables": {
    "AIRTABLE_API_KEY": {
      "description": "API key for Airtable API",
      "required": true
    },
    "AIRTABLE_BASE_ID": {
      "description": "Base ID to connect to",
      "required": false
    }
  }
}
```

### Field Requirements

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Exact package name (npm/pip/go) |
| `description` | string | ✅ | Brief package description |
| `vendor` | string | ✅ | Author or organization |
| `sourceUrl` | string | ✅ | Source code repository URL |
| `homepage` | string | ✅ | Documentation/homepage URL |
| `license` | string | ✅ | License type (MIT, Apache-2.0, etc.) |
| `runtime` | string | ✅ | `node`, `python`, or `go` |
| `environmentVariables` | object | ✅ | Environment variables (can be empty `{}`) |

### Adding a New Package

**Step 1: Create Package File**
```bash
# Create JSON file in packages/ directory
touch packages/my-new-package.json
```

**Step 2: Add Package Metadata**
```json
{
  "name": "my-new-package",
  "description": "Description here",
  "vendor": "Your Name",
  "sourceUrl": "https://github.com/username/my-new-package",
  "homepage": "https://github.com/username/my-new-package",
  "license": "MIT",
  "runtime": "node",
  "environmentVariables": {
    "API_KEY": {
      "description": "API key for service",
      "required": true
    }
  }
}
```

**Step 3: Validate Package**
```bash
npm run registry:add packages/my-new-package.json
```

**Step 4: Run PR Check**
```bash
npm run pr-check
```

**Step 5: Submit PR**
- Ensure all checks pass
- PR will be automatically validated by CI

### Package Validation

The `pr-check` script validates:
1. ✅ All required fields present
2. ✅ Valid runtime (`node`, `python`, or `go`)
3. ✅ Package published to registry (npm/PyPI/Go)
4. ✅ Valid URL format for `sourceUrl` and `homepage`
5. ✅ Filename matches package name
6. ✅ Environment variables have descriptions if required
7. ✅ JSON formatting (2-space indentation, no trailing commas)

### Legacy Format Support

The codebase still supports the old `package-list.json` format as a fallback. If you encounter a PR using the old format, convert it using:

```bash
npm run registry:convert
```

---

## PR Guidelines

### General PR Process

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** changes
4. **Test** thoroughly
5. **Run** validation checks
6. **Submit** pull request
7. **Respond** to review feedback

### Package Addition PRs

**Pre-submission Checklist**:
- [ ] Package is published to npm/PyPI/Go
- [ ] JSON file uses correct naming convention
- [ ] All required fields are present
- [ ] Environment variables documented
- [ ] URLs are valid and accessible
- [ ] `npm run pr-check` passes
- [ ] No linting errors (`npm run lint`)
- [ ] Tests pass (`npm test`)

**Required Format**:
```json
{
  "name": "exact-package-name",
  "description": "Clear, concise description",
  "vendor": "Author or Organization",
  "sourceUrl": "https://github.com/owner/repo",
  "homepage": "https://github.com/owner/repo",
  "license": "MIT",
  "runtime": "node",
  "environmentVariables": {}
}
```

**Scoped Package Naming**:
- Package: `@modelcontextprotocol/server-brave-search`
- Filename: `modelcontextprotocol--server-brave-search.json`
- Rule: Remove `@`, replace `/` with `--`

### Code Change PRs

**Pre-submission Checklist**:
- [ ] Code follows style guidelines
- [ ] Tests added for new functionality
- [ ] All tests pass (`npm test`)
- [ ] No linting errors (`npm run lint`)
- [ ] TypeScript compiles without errors (`npm run build`)
- [ ] Updated documentation if needed
- [ ] Commit messages are clear and descriptive

**Branch Naming**:
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`

**Commit Messages**:
- Format: `type: description`
- Types: `feat`, `fix`, `docs`, `test`, `chore`, `refactor`
- Example: `feat: add fuzzy search to package list`

### Converting Old Format PRs

If a PR uses the old `package-list.json` format:

1. **Convert** to individual package files:
   ```bash
   npm run registry:convert
   ```

2. **Follow** proper naming convention
3. **Preserve** all metadata exactly
4. **Validate** with `npm run pr-check`
5. **Reference** original PR in new PR description
6. **Close** original PR with link to new PR

---

## Current State & Known Issues

### Status Summary
- ✅ **Version**: 1.0.114 (production)
- ✅ **Tests**: 65/65 passing (100%)
- ⚠️ **Linting**: 23 errors to fix
- ⚠️ **Security**: 32 npm audit vulnerabilities
- ✅ **CI/CD**: All workflows operational
- ✅ **Package Registry**: 78+ packages

### Known Issues

#### 1. Linting Errors (23 total)

**Test Files (18 errors)**:
- Unused variables in `auto-update.test.ts`
- Unused imports in `package-publication.test.ts`
- Multiple `any` type violations
- Unused mock variables in `config-manager.test.ts`

**Source Files (5 errors)**:
- `any` types in `auto-update.ts`
- Unused variable in `modelcontextprotocol-extractor.ts`
- `any` type in `types/package.ts`

**Fix Commands**:
```bash
npm run lint:fix  # Auto-fix what's possible
npm run lint      # Check remaining issues
```

#### 2. Security Vulnerabilities (32 total)

**Severity Breakdown**:
- 26 moderate
- 6 low

**Key Vulnerabilities**:
- `@babel/helpers`: RegExp complexity
- `@eslint/plugin-kit`: RegExp DoS
- Jest ecosystem vulnerabilities

**Mitigation**:
```bash
npm audit          # Review details
npm audit fix      # Apply safe fixes
```

**Note**: Most vulnerabilities are in development dependencies and don't affect production runtime.

#### 3. File Extension Issue

File without `.json` extension:
```
packages/last9-mcp-server
```

**Fix**:
```bash
mv packages/last9-mcp-server packages/last9-mcp-server.json
```

### Maintenance Priorities

**High Priority** 🔴:
1. Fix linting errors
2. Resolve file extension issue
3. Address security vulnerabilities

**Medium Priority** 🟡:
4. Increase test coverage to 80%+
5. Improve documentation
6. Performance optimization

**Low Priority** 🟢:
7. Code quality improvements
8. Feature enhancements
9. Developer experience improvements

---

## Common Development Tasks

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/michaellatman/mcp-get.git
cd mcp-get

# Install dependencies
npm install

# Build project
npm run build

# Run tests
npm test

# Test CLI locally
npm run test:list
```

### Making Code Changes

```bash
# Create feature branch
git checkout -b feature/my-feature

# Make changes to source files
# Edit files in src/

# Build
npm run build

# Run tests
npm test

# Check linting
npm run lint

# Fix auto-fixable issues
npm run lint:fix
```

### Adding a New Package

```bash
# Create package file
cat > packages/my-package.json << EOF
{
  "name": "my-package",
  "description": "My awesome MCP server",
  "vendor": "Your Name",
  "sourceUrl": "https://github.com/username/my-package",
  "homepage": "https://github.com/username/my-package",
  "license": "MIT",
  "runtime": "node",
  "environmentVariables": {}
}
EOF

# Validate package
npm run registry:add packages/my-package.json

# Run PR check
npm run pr-check

# Commit
git add packages/my-package.json
git commit -m "feat: add my-package to registry"
```

### Running PR Checks Locally

```bash
# Full PR validation
npm run pr-check

# Individual checks
npm test              # Run tests
npm run lint          # Check linting
npm run build         # Check TypeScript compilation
```

### Debugging

**CLI Commands**:
```bash
# Run command directly
npm run test:list
npm run test:install

# Run with debugging
node --inspect-brk --loader ts-node/esm src/index.ts list
```

**Tests**:
```bash
# Run specific test
npm run test:file src/__tests__/install.test.ts

# Run with watch mode
npm run test:watch

# Run with verbose output
NODE_OPTIONS=--experimental-vm-modules jest --config jest.config.mjs --verbose
```

### Releasing New Version

**Automated** (via GitHub Actions):
- Push to `main` branch triggers auto-publish
- Version is auto-bumped (patch)
- Published to NPM automatically

**Manual**:
```bash
# Bump version
npm run version:patch  # 1.0.0 → 1.0.1
npm run version:minor  # 1.0.0 → 1.1.0
npm run version:major  # 1.0.0 → 2.0.0

# Publish
npm run publish:npm
```

### Troubleshooting

**Tests Failing**:
```bash
# Clear Jest cache
npx jest --clearCache

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Check for TypeScript errors
npm run build
```

**Linting Issues**:
```bash
# Auto-fix
npm run lint:fix

# Check specific file
npx eslint src/utils/package-management.ts
```

**Build Errors**:
```bash
# Clean build
rm -rf dist/
npm run build

# Check TypeScript config
cat tsconfig.json
```

---

## Additional Resources

### Documentation
- **README.md**: User-facing documentation
- **UPDATES.md**: Current status and analysis
- **MCP Docs**: [modelcontextprotocol.io](https://modelcontextprotocol.io)
- **NPM Package**: [@michaellatman/mcp-get](https://www.npmjs.com/package/@michaellatman/mcp-get)

### Links
- **Repository**: https://github.com/michaellatman/mcp-get
- **Issues**: https://github.com/michaellatman/mcp-get/issues
- **Website**: https://mcp-get.com
- **NPM**: https://www.npmjs.com/package/@michaellatman/mcp-get

### Contact
- **GitHub Issues**: Primary support channel
- **Pull Requests**: Contributions welcome

---

**Last Updated**: November 17, 2025
**Document Version**: 2.0
**Status**: Current and accurate
