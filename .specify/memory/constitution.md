<!--
Sync Impact Report:
Version change: 0.0.0 → 1.0.0 (initial ratification)
Added sections: Core Principles (6 principles), Technology Standards, Development Workflow, Governance
Modified principles: N/A (initial creation)
Removed sections: N/A (initial creation)
Templates updated: ✅ plan-template.md, ✅ tasks-template.md, ✅ spec-template.md (validated alignment)
Follow-up TODOs: N/A (all placeholders resolved)
-->

# Next Spec Kit App Constitution

## Core Principles

### I. Clean Code & Modularity

All code MUST follow clean code principles with single responsibility, clear naming, and minimal complexity. Components and functions MUST be small, focused, and reusable. Code structure MUST prioritize readability and maintainability over cleverness. Every module MUST have a clear purpose and well-defined interfaces.

### II. Next.js 15 Best Practices

All implementations MUST leverage Next.js 16 features including App Router, Server Components, and optimized data fetching patterns. Route handlers MUST be used for API endpoints instead of pages/api. Dynamic imports MUST be used for code splitting. Image optimization MUST use next/image component. Metadata API MUST be used for SEO and page metadata.

### III. React v19.2 Modern Patterns

All React components MUST use React 19 patterns including modern hooks, concurrent features, and Server Components where appropriate. ForwardRef MUST NOT be used (React 19 removed this requirement). Components MUST be designed with Server-first approach, client components only when necessary for interactivity. State management MUST prefer built-in React patterns over external libraries.

### IV. Performance Optimization

All features MUST be performance-optimized with Core Web Vitals targets: LCP < 2.5s, FID < 100ms, CLS < 0.1. Bundle size MUST be optimized through code splitting and tree shaking. Images MUST be optimized with proper sizing, format, and loading strategies. Database queries and API calls MUST be optimized with caching strategies. Performance budgets MUST be established and monitored.

### V. Security-First Development

All code MUST follow security best practices including input validation, output sanitization, and proper authentication/authorization. Environment variables MUST be used for sensitive configuration. CSRF protection, rate limiting, and secure headers MUST be implemented. Dependencies MUST be regularly updated for security patches. Security testing MUST be part of the development workflow.

### VI. Testing & Quality Assurance

All critical functionality MUST have comprehensive test coverage including unit tests, integration tests, and E2E tests. Testing MUST follow the testing pyramid with more unit tests than integration tests. Code MUST pass all linting and type checking rules. Accessibility MUST be tested and validated against WCAG 2.1 AA minimum standards.

## Technology Standards

### Framework Requirements

- **Next.js**: Version 16.x with App Router as default pattern
- **React**: Version 19.2+ with modern hooks and concurrent features
- **TypeScript**: Strict mode enabled with proper type definitions
- **Styling**: Tailwind CSS v4 with custom theme system
- **State Management**: Built-in React patterns (useState, useReducer, Context)
- **Data Fetching**: Next.js data fetching patterns (fetch, Server Actions)

### Performance Standards

- **Core Web Vitals**: LCP < 2.5s, FID < 100ms, CLS < 0.1
- **Bundle Size**: Initial load < 100KB gzipped
- **Image Optimization**: WebP format with responsive sizing
- **API Response**: < 200ms for 95th percentile
- **Database Queries**: Optimized with proper indexing

### Security Requirements

- **Authentication**: Secure session management with HTTP-only cookies
- **Data Validation**: Zod schemas for runtime type checking
- **Headers**: Security headers (CSP, HSTS, X-Frame-Options)
- **Dependencies**: Regular security audits and updates

## Development Workflow

### Code Quality Gates

All code MUST pass these gates before merge:

- TypeScript compilation with strict mode
- ESLint rules with no warnings
- Prettier formatting compliance
- Unit test coverage > 80%
- Accessibility compliance (a11y)
- Performance budgets validation
- Security vulnerability scan

### Branch Strategy

- **Main**: Production-ready code only
- **Develop**: Integration branch for features
- **Feature**: Descriptive names using convention `feature/description`
- **Hotfix**: Critical fixes with direct main merge path

### Review Process

- All code changes require peer review
- Automated checks must pass before human review
- Security reviews required for authentication/authorization changes
- Performance reviews required for Core Web Vitals impact
- Documentation updates required for API changes

## Governance

This constitution supersedes all other development practices and guidelines. All team members MUST comply with these principles. Amendments require consensus approval and documentation of changes.

### Versioning Policy

Constitution follows semantic versioning:

- **MAJOR**: Breaking changes to principles or technology standards
- **MINOR**: Addition of new principles or workflow requirements
- **PATCH**: Clarifications, wording improvements, or non-semantic updates

### Compliance Requirements

- All pull requests MUST verify constitution compliance
- Complexity increases MUST be justified with technical rationale
- Deviations from standards require explicit approval and documentation
- Regular compliance audits MUST be conducted monthly

### Amendment Process

1. Proposed changes documented with rationale
2. Team review and discussion period (minimum 1 week)
3. Consensus approval required (majority + technical lead)
4. Version bump and change documentation
5. Communication and training for affected practices

**Version**: 1.0.0 | **Ratified**: 2025-11-17 | **Last Amended**: 2025-11-17
