# Implementation Plan: AI-Powered PRD Builder

**Branch**: `1-ai-prd-builder` | **Date**: 2025-11-17 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/1-ai-prd-builder/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

AI-Powered PRD Builder: A multi-step wizard application that helps product managers create comprehensive Product Requirements Documents through AI-guided clarification questions and iterative refinement. The system uses user-configured AI credentials (OpenRouter/OpenAI-compatible) to analyze product descriptions, generate relevant questions, and assist with document refinement.

## Technical Context

**Framework**: Next.js 16.x with App Router
**React Version**: React 19.2 with modern hooks and concurrent features
**Language**: TypeScript with strict mode enabled
**Styling**: Tailwind CSS v4 with custom theme system
**State Management**: Built-in React patterns (useState, useReducer, Context) + Zustand for complex state
**Data Fetching**: Next.js data fetching patterns (fetch, Server Actions) + streaming AI responses
**Testing**: Jest + React Testing Library for unit/integration, Playwright for E2E
**Storage**: Supabase PostgreSQL database with Row Level Security (RLS) + encrypted localStorage for client-side state
**Target Platform**: Web application with SSR/SSG capabilities, client-side AI interactions
**Project Type**: Web application (Next.js App Router structure) with AI integration
**Performance Goals**: Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1; AI responses < 15s
**Bundle Constraints**: Initial load < 100KB gzipped, code splitting implemented
**Security Requirements**: Input validation, CSRF protection, secure headers, credential encryption
**Scale/Scope**: Multi-user SaaS application supporting 100+ PRD documents per workspace, 10+ workspaces per user, real-time collaboration

**Backend & Authentication Requirements**:
- **Database**: Supabase PostgreSQL with Row Level Security (RLS)
- **Authentication**: Supabase Auth with email/password, social providers, and magic links
- **Real-time**: Supabase Realtime for collaborative features
- **Storage**: Supabase Storage for file uploads and exports

**AI Integration Requirements**:
- **Primary Provider**: OpenRouter (OpenAI-compatible API)
- **Authentication**: User-provided API keys stored in Supabase encrypted storage
- **Models**: Support for GPT, Claude, Llama families via OpenRouter
- **Response Handling**: Streaming responses for real-time AI interaction
- **Error Handling**: Graceful degradation for API failures, credential validation

## Technical Decisions (RESOLVED)

**Backend & Database**: Supabase PostgreSQL with Row Level Security (RLS)
- Rationale: Managed PostgreSQL, real-time subscriptions, built-in auth, file storage, excellent TypeScript support
- Implementation: Supabase client with RLS policies, real-time subscriptions for collaboration, database functions for complex queries

**Authentication**: Supabase Auth with multiple providers
- Rationale: Secure authentication, social providers (Google, GitHub, etc.), magic links, JWT tokens with RLS integration
- Implementation: Supabase Auth client, middleware for route protection, session management with Zustand

**AI SDK Choice**: Vercel AI SDK (ai package) with OpenAI SDK base for OpenRouter integration
- Rationale: Next.js 16 compatibility, built-in streaming support, OpenRouter native support, excellent TypeScript support
- Implementation: `import { openai } from '@ai-sdk/openai'; import { streamText } from 'ai';`

**Encryption Strategy**: Supabase Vault + client-side encryption for sensitive data
- Rationale: Server-side encryption for API keys, client-side encryption for wizard state, zero-knowledge architecture
- Implementation: Supabase Vault for AI credentials, Web Crypto API for temporary client data

**State Management**: Zustand with Supabase sync for persistent state
- Rationale: Lightweight (2.5KB), real-time sync with Supabase, optimistic updates, offline support
- Implementation: Zustand stores with Supabase subscriptions, conflict resolution, cache invalidation

**Template Rendering**: Component-based templates with markdown export capability
- Rationale: Rich editing experience, perfect AI integration, clean export, flexible and maintainable
- Implementation: React components for editing, structured data format, markdown generation for export

**Streaming Implementation**: Server-Sent Events (SSE) via Next.js API routes with Supabase real-time
- Rationale: Native Next.js 16 support, simple EventSource API, excellent reliability, mobile compatibility
- Implementation: API route with SSE headers, client-side hook with error handling, real-time collaboration via Supabase

**File Storage**: Supabase Storage for exports and attachments
- Rationale: CDN delivery, automatic resizing, access control via RLS, public/private buckets
- Implementation: Supabase Storage client, upload/resume functionality, signed URLs for secure access

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Required Compliance Gates

**Clean Code & Modularity**:
- [x] Components follow single responsibility principle
- [x] Functions are small (< 50 lines) and focused
- [x] Clear naming conventions applied
- [x] Minimal complexity (Cyclomatic complexity < 10)

**Next.js 15 Best Practices**:
- [x] Uses App Router (not pages router)
- [x] Server Components preferred over Client Components
- [x] Route handlers for API endpoints (not pages/api)
- [x] Proper use of next/image for optimization
- [x] Metadata API for SEO/metadata

**React v19 Modern Patterns**:
- [x] No deprecated patterns (no forwardRef required)
- [x] Server-first approach implemented
- [x] Client Components only when necessary for interactivity
- [x] Modern hooks and concurrent features utilized
- [x] Built-in React state management preferred

**Performance Optimization**:
- [x] Core Web Vitals targets defined (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- [x] Code splitting strategy implemented
- [x] Bundle size budgets established
- [x] Image optimization strategy defined
- [x] Caching strategy for data fetching

**Security Requirements**:
- [x] Input validation strategy defined
- [x] Authentication/authorization approach specified
- [x] Environment variables for sensitive config
- [x] Security headers implementation planned
- [x] Dependency security scan process defined

**Testing & Quality Assurance**:
- [x] Unit test coverage strategy defined
- [x] Integration testing approach planned
- [x] Accessibility compliance (WCAG 2.1 AA minimum) planned
- [x] TypeScript strict mode compliance verified
- [x] ESLint configuration compliance checked

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# AI-Powered PRD Builder Architecture
app/
├── (dashboard)/                 # Dashboard route group
│   ├── workspaces/              # Workspace management pages
│   │   ├── page.tsx            # Workspaces list
│   │   ├── [workspaceId]/      # Dynamic workspace routes
│   │   │   ├── page.tsx        # Workspace overview
│   │   │   ├── prds/           # PRD management
│   │   │   │   ├── page.tsx    # PRDs list
│   │   │   │   ├── create/     # PRD creation wizard
│   │   │   │   │   └── page.tsx
│   │   │   │   └── [prdId]/    # Individual PRD pages
│   │   │   │       ├── page.tsx
│   │   │   │       └── edit/   # PRD editing
│   │   │   │           └── page.tsx
│   │   │   └── settings/       # Workspace settings
│   │   │       └── page.tsx
│   │   └── layout.tsx          # Workspace layout
│   └── layout.tsx              # Dashboard layout
├── api/                         # API routes (Server Components)
│   ├── ai/                     # AI integration endpoints
│   │   ├── clarify/route.ts    # Generate clarification questions
│   │   ├── generate/route.ts   # Generate PRD content
│   │   ├── refine/route.ts     # Refine PRD content
│   │   └── stream/route.ts     # Streaming AI responses
│   ├── workspaces/             # Workspace management APIs
│   │   ├── route.ts            # GET/POST workspaces
│   │   └── [workspaceId]/      # Individual workspace operations
│   │       ├── route.ts        # GET/PUT/DELETE workspace
│   │       ├── prds/           # PRD operations
│   │       │   └── route.ts    # PRD CRUD operations
│   │       └── ai-config/      # AI configuration
│   │           └── route.ts    # AI configuration management
│   ├── templates/              # Template management
│   │   └── route.ts            # GET templates
│   └── wizard/                 # Wizard state management
│       └── state/route.ts      # Wizard state persistence
├── globals.css                 # Global styles with Tailwind
├── layout.tsx                  # Root layout
├── page.tsx                    # Landing page
├── loading.tsx                 # Root loading state
├── error.tsx                   # Root error boundary
└── not-found.tsx               # 404 page

components/
├── ui/                         # Reusable UI components
│   ├── button.tsx             # Base button component
│   ├── input.tsx              # Base input component
│   ├── modal.tsx              # Modal component
│   ├── loading-spinner.tsx    # Loading spinner
│   └── toast.tsx              # Notification system
├── auth/                       # Authentication components
│   ├── auth-guard.tsx         # Route protection wrapper
│   ├── login-form.tsx         # Login/signup form
│   ├── magic-link-form.tsx    # Magic link authentication
│   └── social-auth.tsx        # Social provider buttons
├── wizard/                     # Multi-step wizard components
│   ├── wizard-container.tsx   # Main wizard wrapper
│   ├── step-indicator.tsx     # Progress indicator
│   ├── steps/                 # Individual wizard steps
│   │   ├── initial-description.tsx
│   │   ├── template-selection.tsx
│   │   ├── clarification-questions.tsx
│   │   ├── prd-preview.tsx
│   │   └── refinement.tsx
│   └── wizard-navigation.tsx  # Previous/Next buttons
├── prd/                        # PRD display and editing
│   ├── prd-viewer.tsx         # PRD display component
│   ├── prd-editor.tsx         # PRD editing interface
│   ├── section-editor.tsx     # Individual section editing
│   ├── feature-list.tsx       # Features management
│   └── user-stories.tsx       # User stories management
├── ai/                         # AI interaction components
│   ├── streaming-response.tsx # Streaming AI response display
│   ├── clarification-form.tsx # Clarification questions form
│   ├── refinement-panel.tsx   # AI refinement interface
│   └── model-selector.tsx     # AI model selection
├── workspace/                  # Workspace management
│   ├── workspace-card.tsx     # Workspace display card
│   ├── workspace-form.tsx     # Workspace creation/editing
│   └── workspace-switcher.tsx # Workspace navigation
└── export/                     # Export functionality
    ├── markdown-exporter.tsx  # Markdown export
    └── export-button.tsx      # Export controls

lib/
├── supabase/                   # Supabase integration
│   ├── client.ts              # Supabase client configuration
│   ├── auth.ts                # Authentication helpers
│   ├── database.ts            # Database operations
│   ├── realtime.ts            # Real-time subscriptions
│   ├── storage.ts             # File storage operations
│   └── types.ts               # Generated database types
├── ai/                         # AI service integration
│   ├── openrouter.ts          # OpenRouter API client
│   ├── streaming.ts           # Streaming response handling
│   └── prompt-templates.ts    # AI prompt templates
├── crypto/                     # Security utilities
│   ├── secure-storage.ts      # Encrypted localStorage
│   └── encryption.ts          # Web Crypto API utilities
├── database/                   # Database layer
│   ├── workspaces.ts          # Workspace database operations
│   ├── prds.ts                # PRD database operations
│   ├── users.ts               # User profile operations
│   └── ai-config.ts           # AI configuration operations
├── validation/                 # Form validation schemas
│   ├── workspace-schema.ts    # Workspace validation
│   ├── prd-schema.ts          # PRD validation
│   └── ai-config-schema.ts    # AI configuration validation
├── utils/                      # General utilities
│   ├── date.ts                # Date formatting utilities
│   ├── file.ts                # File handling utilities
│   └── format.ts              # Text formatting utilities
└── constants/                  # Application constants
    ├── templates.ts           # Built-in PRD templates
    ├── ai-models.ts           # Supported AI models
    └── defaults.ts            # Default configurations

hooks/                           # Custom React hooks
├── use-streaming-ai.ts        # Streaming AI responses
├── use-wizard-state.ts        # Wizard state management
├── use-workspace.ts           # Workspace operations
├── use-auth.ts                # Authentication state
├── use-supabase.ts            # Supabase client integration
├── use-realtime.ts            # Real-time subscriptions
├── use-ai-config.ts           # AI configuration
├── use-prd-operations.ts      # PRD CRUD operations
└── use-file-upload.ts         # File upload operations

stores/                          # State management (Zustand)
├── auth-store.ts              # Authentication state
├── wizard-store.ts            # Wizard state
├── workspace-store.ts         # Workspace state
├── ai-store.ts                # AI configuration state
├── realtime-store.ts          # Real-time collaboration state
└── ui-store.ts                # UI state (modals, toasts)

types/                           # TypeScript type definitions
├── workspace.ts               # Workspace types
├── prd.ts                     # PRD document types
├── ai.ts                      # AI interaction types
├── wizard.ts                  # Wizard state types
├── api.ts                     # API response types
└── index.ts                   # Type exports

public/                          # Static assets
├── icons/                     # Application icons
├── images/                    # Static images
├── templates/                 # Default PRD templates
│   ├── saas-template.json
│   ├── mobile-app-template.json
│   └── hardware-template.json
└── assets/                    # Other static assets

supabase/                        # Supabase configuration
├── migrations/                # Database migrations
│   ├── 20240101_create_users.sql
│   ├── 20240102_create_workspaces.sql
│   ├── 20240103_create_prds.sql
│   ├── 20240104_create_ai_configs.sql
│   └── 20240105_create_rls_policies.sql
├── functions/                 # Database functions
│   ├── update_prd_version.sql
│   ├── generate_prd_summary.sql
│   └── calculate_workspace_stats.sql
├── triggers/                  # Database triggers
│   ├── update_updated_at.sql
│   └── audit_changes.sql
└── seed.sql                   # Seed data for development

tests/                           # Test files
├── __mocks__/                 # Mock implementations
├── setup.ts                   # Test configuration
├── components/                # Component tests
│   ├── wizard/
│   ├── prd/
│   └── ai/
├── hooks/                     # Hook tests
├── lib/                       # Library tests
└── e2e/                       # End-to-end tests
    ├── wizard.spec.ts
    ├── prd-creation.spec.ts
    └── ai-integration.spec.ts
```

**Architecture Decision**: Next.js 16 App Router with Server Components for API routes, Client Components for interactive wizard and AI features, Zustand for state management, and encrypted localStorage for data persistence.

## Implementation Phases

### Phase 0: Research & Analysis ✅ COMPLETED
- [x] Technology research and decision making
- [x] AI SDK evaluation (Vercel AI SDK selected)
- [x] Security strategy definition (Web Crypto API)
- [x] State management approach (Zustand)
- [x] Template rendering strategy (React components)
- [x] Streaming implementation (Server-Sent Events)
- [x] Constitution compliance verification

### Phase 1: Core Infrastructure & Supabase Setup
**Estimated Time**: 2-3 weeks

#### 1.1 Project Setup & Dependencies
- [ ] Install required dependencies: `ai`, `@ai-sdk/openai`, `zustand`, `zod`, `@supabase/supabase-js`, `@supabase/auth-helpers-nextjs`
- [ ] Set up TypeScript configuration with strict mode
- [ ] Configure ESLint and Prettier rules
- [ ] Set up Tailwind CSS with custom theme
- [ ] Create basic folder structure

#### 1.2 Supabase Setup & Configuration
- [ ] Create Supabase project and configure database
- [ ] Set up Supabase client with TypeScript types
- [ ] Configure authentication providers (email, social, magic links)
- [ ] Implement Row Level Security (RLS) policies
- [ ] Set up database tables for users, workspaces, PRDs, AI configs
- [ ] Configure Supabase Storage for file uploads

#### 1.3 Authentication System
- [ ] Implement Supabase Auth integration
- [ ] Create login/signup forms with social providers
- [ ] Set up middleware for route protection
- [ ] Implement session management with Zustand
- [ ] Add password reset and email verification flows

#### 1.4 Database Layer
- [ ] Implement database operations with Supabase client
- [ ] Create database type definitions
- [ ] Set up real-time subscriptions for collaboration
- [ ] Implement optimistic updates and conflict resolution
- [ ] Add database error handling and retry logic

### Phase 2: AI Integration
**Estimated Time**: 2-3 weeks

#### 2.1 AI Service Layer
- [ ] Implement OpenRouter API client using Vercel AI SDK
- [ ] Create streaming response handler
- [ ] Implement AI configuration management
- [ ] Add error handling and retry logic
- [ ] Create AI prompt templates system

#### 2.2 Wizard State Machine
- [ ] Implement wizard step navigation logic
- [ ] Create step validation system
- [ ] Add progress tracking and persistence
- [ ] Implement context preservation across steps
- [ ] Create wizard recovery system

#### 2.3 AI Interaction Components
- [ ] Build streaming response display component
- [ ] Create clarification questions interface
- [ ] Implement AI refinement panel
- [ ] Add user interruption support
- [ ] Create conversation history display

### Phase 3: Core Features
**Estimated Time**: 3-4 weeks

#### 3.1 Workspace Management
- [ ] Implement workspace CRUD operations
- [ ] Create workspace switching interface
- [ ] Add workspace settings management
- [ ] Implement workspace isolation
- [ ] Create workspace analytics dashboard

#### 3.2 PRD Template System
- [ ] Create built-in PRD templates (SaaS, Mobile, Hardware)
- [ ] Implement template rendering engine
- [ ] Create template customization interface
- [ ] Add template validation
- [ ] Implement template export/import

#### 3.3 Multi-Step Wizard
- [ ] Build initial description step
- [ ] Create template selection interface
- [ ] Implement clarification questions flow
- [ ] Create PRD preview component
- [ ] Add refinement and finalization steps

### Phase 4: Advanced Features
**Estimated Time**: 2-3 weeks

#### 4.1 PRD Editor & Management
- [ ] Implement rich PRD editing interface
- [ ] Create section-based editing system
- [ ] Add feature and user story management
- [ ] Implement version control system
- [ ] Add collaboration features (future)

#### 4.2 Export & Integration
- [ ] Implement markdown export functionality
- [ ] Create PDF export capability
- [ ] Add print-friendly formatting
- [ ] Create share links (future)
- [ ] Implement integration APIs (future)

#### 4.3 AI Enhancements
- [ ] Add AI-powered content suggestions
- [ ] Implement smart section completion
- [ ] Create AI quality scoring system
- [ ] Add multi-language support (future)
- [ ] Implement custom AI model training (future)

### Phase 5: Testing & Polish
**Estimated Time**: 1-2 weeks

#### 5.1 Testing Suite
- [ ] Implement unit tests for core functions
- [ ] Create component tests for UI elements
- [ ] Build integration tests for API endpoints
- [ ] Add E2E tests for critical user flows
- [ ] Implement performance testing

#### 5.2 Performance & Optimization
- [ ] Optimize bundle size with code splitting
- [ ] Implement loading states and skeletons
- [ ] Add Core Web Vitals monitoring
- [ ] Optimize AI response caching
- [ ] Implement offline functionality

#### 5.3 Accessibility & UX
- [ ] Add comprehensive ARIA labels
- [ ] Implement keyboard navigation
- [ ] Add screen reader support
- [ ] Create responsive design for mobile
- [ ] Add dark/light theme support

## Complexity Tracking

No constitution violations were identified. All technical decisions align with the Next Spec Kit App Constitution requirements for Next.js 16 best practices, React 19 patterns, performance optimization, security-first development, and clean code principles.

### Complexity Justification

| Component | Complexity Level | Justification |
|-----------|-----------------|---------------|
| AI Integration | Medium | Required streaming responses and multi-provider support |
| Security Layer | Medium | Necessary for encrypted credential storage |
| State Management | Low-Medium | Complex wizard flow but simplified with Zustand |
| Template System | Medium | Flexible rendering needed for multiple PRD types |
| Wizard Navigation | Low-Medium | Standard multi-step form with persistence |

All complexity is justified by feature requirements and maintains clean code principles with single-responsibility components and clear separation of concerns.
