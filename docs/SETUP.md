# Project Setup Guide

## Initial Setup

### 1. Install Dependencies

```bash
npm install
```

This will install all frontend and smart contract dependencies defined in `package.json`.

### 2. Setup Git Hooks

```bash
npm run prepare
```

This initializes Husky git hooks for:
- Pre-commit: Runs lint-staged to lint and format staged files
- Commit-msg: Validates commit messages follow conventional commits

### 3. Configure Environment

```bash
cp .env.example .env
```

Update `.env` with your actual values:
- RPC URLs for networks (Infura, Alchemy, etc.)
- Private key for deployment (never commit this!)
- Etherscan API key for contract verification

## Development Workflow

### Frontend Development

```bash
# Start dev server (http://localhost:3000)
npm run dev

# Run linting
npm run lint

# Fix linting issues
npm run lint:fix

# Format code
npm run format

# Type check
npm run type-check

# Run tests
npm test

# Run tests with UI
npm run test:ui

# Generate coverage
npm run test:coverage
```

### Smart Contract Development

```bash
# Start local Hardhat node
npm run node

# Compile contracts
npm run compile

# Run contract tests
npm run test:contracts

# Lint Solidity
npm run lint:sol

# Deploy to local network
npm run deploy:local

# Deploy to testnet
npm run deploy:testnet
```

## Code Quality Tools

### ESLint (Frontend)

Configuration: `.eslintrc.cjs`
- Extends Airbnb TypeScript standards
- Enforces React best practices
- Configured for TypeScript strict mode

### Prettier (Code Formatting)

Configuration: `.prettierrc`
- Consistent formatting across the codebase
- Separate rules for Solidity files
- Integrates with ESLint

### Solhint (Solidity Linting)

Configuration: `.solhint.json`
- Enforces Solidity best practices
- Security-focused rules
- Naming convention enforcement

### Commitlint

Configuration: `.commitlintrc.json`
- Enforces conventional commits format
- Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

Example commits:
```
feat: add NFT minting functionality
fix: resolve wallet connection issue
docs: update README with deployment instructions
```

## Project Structure

```
nft-marketplace/
├── .github/              # GitHub Actions workflows
├── .husky/               # Git hooks
├── contracts/            # Smart contracts (to be created)
│   ├── src/             # Contract source files
│   ├── test/            # Contract tests
│   └── scripts/         # Deployment scripts
├── docs/                # Documentation
│   ├── CODING_GUIDELINES.md
│   └── SETUP.md
├── src/                 # Frontend source (to be created)
│   ├── components/
│   ├── hooks/
│   ├── stores/
│   ├── utils/
│   └── types/
├── .eslintrc.cjs        # ESLint configuration
├── .prettierrc          # Prettier configuration
├── .solhint.json        # Solhint configuration
├── hardhat.config.ts    # Hardhat configuration
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Dependencies and scripts
```

## IDE Setup

### VS Code (Recommended)

Install these extensions:
- ESLint
- Prettier - Code formatter
- Solidity (Juan Blanco)
- Tailwind CSS IntelliSense
- Error Lens

Workspace settings (`.vscode/settings.json`):
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "[solidity]": {
    "editor.defaultFormatter": "JuanBlanco.solidity"
  }
}
```

## Testing Strategy

### Frontend Tests (Vitest)
- Unit tests for utilities and hooks
- Component tests with React Testing Library
- Integration tests for critical flows
- Aim for >80% coverage

### Smart Contract Tests (Hardhat)
- Unit tests for each contract function
- Integration tests for contract interactions
- Gas optimization tests
- Security tests for edge cases
- Aim for 100% coverage

## CI/CD Pipeline

GitHub Actions workflow (`.github/workflows/ci.yml`):
1. **Lint**: ESLint, Solhint, Prettier check, TypeScript check
2. **Test Frontend**: Run Vitest tests with coverage
3. **Test Contracts**: Compile and test smart contracts
4. **Build**: Build production frontend

All checks must pass before merging PRs.

## Common Commands

```bash
# Full check before committing
npm run lint && npm run type-check && npm test && npm run test:contracts

# Format all files
npm run format

# Clean and reinstall
rm -rf node_modules package-lock.json && npm install

# Update dependencies
npm update

# Check for outdated packages
npm outdated
```

## Troubleshooting

### TypeScript Errors

If you see TypeScript errors after setup:
1. Run `npm install` to ensure all dependencies are installed
2. Restart your IDE/TypeScript server
3. Check `tsconfig.json` paths are correct

### Git Hooks Not Running

If Husky hooks aren't working:
```bash
npm run prepare
chmod +x .husky/pre-commit
chmod +x .husky/commit-msg
```

### Hardhat Compilation Errors

If contracts won't compile:
1. Clear cache: `npx hardhat clean`
2. Reinstall: `npm install`
3. Check Solidity version matches `hardhat.config.ts`

## Next Steps

1. Create `src/` directory structure for frontend
2. Create `contracts/src/` for smart contracts
3. Implement core NFT marketplace contracts
4. Build React components following guidelines
5. Write comprehensive tests
6. Deploy to testnet
7. Audit smart contracts
8. Deploy to mainnet

## Resources

- [Coding Guidelines](./CODING_GUIDELINES.md)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Solidity Documentation](https://docs.soliditylang.org)
- [Hardhat Documentation](https://hardhat.org/docs)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)
