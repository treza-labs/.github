# Contributing to Treza

Thank you for your interest in contributing to Treza! We're building privacy infrastructure for crypto and finance, and we welcome contributions from the community.

## Getting Started

### Prerequisites

- Node.js 18+ (we recommend using [nvm](https://github.com/nvm-sh/nvm))
- pnpm or npm
- Git
- For smart contracts: Foundry or Hardhat

### Repository Overview

| Repository | Description | Stack |
|------------|-------------|-------|
| [treza-contracts](https://github.com/treza-labs/treza-contracts) | Smart contracts (EVM + Solana) | Solidity, Anchor |
| [treza-sdk](https://github.com/treza-labs/treza-sdk) | TypeScript SDK | TypeScript, Rollup |
| [treza-app](https://github.com/treza-labs/treza-app) | Web application | Next.js, React |
| [treza-terraform](https://github.com/treza-labs/treza-terraform) | Enclave infrastructure | Terraform, Python |
| [treza-xyz](https://github.com/treza-labs/treza-xyz) | Marketing website | Next.js |

### Development Setup

1. Fork the repository you want to contribute to
2. Clone your fork locally
3. Install dependencies:
   ```bash
   npm install
   # or
   pnpm install
   ```
4. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## How to Contribute

### Reporting Bugs

- Check existing issues first to avoid duplicates
- Use the bug report template
- Include reproduction steps
- Provide environment details (OS, Node version, etc.)

### Suggesting Features

- Open a feature request issue
- Explain the use case and benefits
- Be open to discussion about implementation approaches

### Submitting Code

1. **Write quality code**
   - Follow existing code style
   - Add tests for new functionality
   - Update documentation as needed

2. **Commit messages**
   - Use clear, descriptive commit messages
   - Reference related issues (e.g., "Fixes #123")
   - Keep commits focused and atomic

3. **Pull requests**
   - Fill out the PR template completely
   - Link related issues
   - Ensure all checks pass
   - Be responsive to review feedback

## Code Standards

### TypeScript/JavaScript

- Use TypeScript for new code
- Follow ESLint configuration
- Use meaningful variable names
- Add JSDoc comments for public APIs

### Solidity

- Follow Solidity style guide
- Add NatSpec comments
- Write comprehensive tests
- Consider gas optimization

### Testing

- Write unit tests for new features
- Ensure existing tests pass
- Add integration tests where appropriate
- Test edge cases and error conditions

## Pull Request Process

1. **Before submitting**
   - Run tests locally: `npm test`
   - Run linter: `npm run lint`
   - Build the project: `npm run build`

2. **PR requirements**
   - Tests pass
   - No linter errors
   - Documentation updated
   - Changelog entry (if applicable)

3. **Review process**
   - PRs require at least one approval
   - Address all review comments
   - Keep discussions constructive

## Community Guidelines

- Be respectful and inclusive
- Help others learn and grow
- Give credit where due
- Follow our [Code of Conduct](CODE_OF_CONDUCT.md)

## Questions?

- Open a GitHub Discussion
- Join our [Telegram](https://t.me/trezalabs)
- Follow us on [Twitter/X](https://twitter.com/trezalabs)

## Recognition

Contributors who make significant improvements may be:
- Listed in our contributors page
- Mentioned in release notes
- Invited to our contributor community

---

Thank you for helping build the future of privacy infrastructure! 🔐
