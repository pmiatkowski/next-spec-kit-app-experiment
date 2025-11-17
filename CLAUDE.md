# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Core Development

- `npm run dev` - Start development server (<http://localhost:3000>)
- `npm run build` - Build production application
- `npm start` - Start production server
- `npm run lint` - Run ESLint checks

### Git Operations

- Use standard Git commands - this is a standard Next.js project
- No custom build or deployment scripts detected

## Architecture Overview

This is a Next.js 16 application with the following key characteristics:

### Tech Stack

- **Framework**: Next.js 16 with App Router
- **Runtime**: React 19.2.0 with TypeScript
- **Styling**: Tailwind CSS v4 with custom theme system
- **Linting**: ESLint with Next.js configuration (Core Web Vitals + TypeScript)

### Project Structure

- **App Router**: Uses Next.js App Router structure in `app/` directory
- **Font System**: Geist Sans and Geist Mono fonts with CSS variables
- **Theme System**: Custom CSS variables for light/dark mode support
- **Path Mapping**: `@/*` maps to root directory for imports

### Key Files

- `app/layout.tsx` - Root layout with font configuration and metadata
- `app/page.tsx` - Homepage component with Tailwind styling
- `app/globals.css` - Global styles with Tailwind import and custom theme variables
- `next.config.ts` - Minimal Next.js configuration (ready for customization)

### Styling Architecture

- Uses Tailwind CSS v4 with PostCSS
- Custom theme system with CSS variables for colors and fonts
- Automatic dark mode support via `prefers-color-scheme`
- Geist font family integration

## SpeckKit Integration

This project includes **SpeckKit** - a comprehensive specification and development workflow system. The `.github/` directory contains specialized agents and prompts for:

### Available Commands

- `/speckit.specify` - Create feature specifications from natural language
- `/speckit.plan` - Generate technical implementation plans
- `/speckit.tasks` - Create actionable development tasks
- `/speckit.implement` - Execute implementation plans
- `/speckit.clarify` - Resolve specification ambiguities
- `/speckit.analyze` - Cross-artifact consistency analysis
- `/speckit.checklist` - Generate custom checklists
- `/speckit.constitution` - Manage project constitution
- `/speckit.taskstoissues` - Convert tasks to GitHub issues

### SpeckKit Workflow

1. **Specify**: Use `/speckit.specify` to create feature specifications
2. **Plan**: Use `/speckit.plan` to generate technical plans
3. **Task**: Use `/speckit.tasks` to break down into actionable tasks
4. **Implement**: Use `/speckit.implement` to execute the plan

### File Structure

- `.specify/` - Templates and scripts for specification workflow
- `.github/agents/` - Specialized agent configurations
- `.github/prompts/` - Prompt templates for commands

## Development Guidelines

### Code Style

- Follow ESLint configuration (Core Web Vitals + TypeScript rules)
- Use TypeScript strict mode
- Leverage Tailwind CSS utility classes
- Maintain React 19 patterns (no more forwardRef needed for most components)

### Import Patterns

- Use `@/*` path mapping for internal imports
- Geist fonts are available as CSS variables: `--font-geist-sans`, `--font-geist-mono`

### Theme Development

- Custom colors defined in CSS variables: `--background`, `--foreground`
- Dark mode automatically handled via media queries
- Extend theme using Tailwind's `@theme inline` directive in `globals.css`

## Environment Notes

### Platform

- Windows-based development environment
- Standard Node.js/NPM setup
- Git repository initialized on master branch

### Next Considerations

- Ready for additional pages and API routes
- Static optimization opportunities available
- Configured for modern deployment targets (ES2017+)
