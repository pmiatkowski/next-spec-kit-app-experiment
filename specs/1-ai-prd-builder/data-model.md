# Data Model: AI-Powered PRD Builder (Supabase Integration)

**Date**: 2025-11-17
**Feature**: AI-Powered PRD Builder
**Phase**: Phase 1 - Design & Contracts
**Database**: Supabase PostgreSQL with Row Level Security (RLS)

## Core Entities

### 1. User (Auth Users Table)

```sql
-- Supabase auth.users table is extended with profile data
CREATE TABLE public.user_profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  subscription_tier TEXT DEFAULT 'free', -- free, pro, enterprise
  usage_quota JSONB DEFAULT '{"workspaces": 3, "prds_per_workspace": 10, "ai_calls_per_month": 100}'::jsonb,
  current_usage JSONB DEFAULT '{"workspaces": 0, "prds_per_workspace": 0, "ai_calls_per_month": 0}'::jsonb,
  preferences JSONB DEFAULT '{"theme": "system", "notifications": true, "default_ai_model": "anthropic/claude-3-haiku"}'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- RLS Policy: Users can only read/update their own profile
CREATE POLICY "Users can view own profile" ON public.user_profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON public.user_profiles
  FOR UPDATE USING (auth.uid() = id);
```

```typescript
interface UserProfile {
  id: string;                   // UUID from auth.users
  email: string;                // User email
  fullName?: string;            // User display name
  avatarUrl?: string;           // Profile picture URL
  subscriptionTier: 'free' | 'pro' | 'enterprise';
  usageQuota: UsageQuota;       // Usage limits
  currentUsage: CurrentUsage;   // Current usage tracking
  preferences: UserPreferences; // User preferences
  createdAt: Date;              // Creation timestamp
  updatedAt: Date;              // Last modification timestamp
}

interface UsageQuota {
  workspaces: number;
  prdsPerWorkspace: number;
  aiCallsPerMonth: number;
}

interface CurrentUsage {
  workspaces: number;
  prdsPerWorkspace: number;
  aiCallsPerMonth: number;
}

interface UserPreferences {
  theme: 'light' | 'dark' | 'system';
  notifications: boolean;
  defaultAiModel: string;
}
```

### 2. Workspace

```sql
CREATE TABLE public.workspaces (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  owner_id UUID REFERENCES public.user_profiles(id) NOT NULL,
  settings JSONB DEFAULT '{"default_template": "saas", "ai_model": "anthropic/claude-3-haiku", "auto_save": true, "theme": "system"}'::jsonb,
  is_active BOOLEAN DEFAULT false,
  prd_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- RLS Policies
CREATE POLICY "Users can view own workspaces" ON public.workspaces
  FOR SELECT USING (auth.uid() = owner_id);

CREATE POLICY "Users can create own workspaces" ON public.workspaces
  FOR INSERT WITH CHECK (auth.uid() = owner_id);

CREATE POLICY "Users can update own workspaces" ON public.workspaces
  FOR UPDATE USING (auth.uid() = owner_id);

CREATE POLICY "Users can delete own workspaces" ON public.workspaces
  FOR DELETE USING (auth.uid() = owner_id);
```

```typescript
interface Workspace {
  id: string;                    // UUID v4
  name: string;                  // User-defined workspace name
  description?: string;          // Optional workspace description
  ownerId: string;               // User ID who owns this workspace
  settings: WorkspaceSettings;   // Workspace-specific settings
  isActive: boolean;             // Whether this is the active workspace
  prdCount: number;              // Number of PRDs in workspace (calculated)
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
}

interface WorkspaceSettings {
  defaultTemplate?: PRDTemplateType;  // Default template for new PRDs
  aiModel?: string;                   // Preferred AI model
  autoSave: boolean;                  // Auto-save enabled
  theme: 'light' | 'dark' | 'system'; // UI theme preference
}
```

### 2. PRD Document

```typescript
interface PRDDocument {
  id: string;                    // UUID v4
  workspaceId: string;           // Parent workspace
  title: string;                 // PRD title
  description: string;           // Brief product description
  templateId: string;            // Template used
  templateType: PRDTemplateType; // Template type for quick reference
  status: PRDStatus;             // Current status
  version: number;               // Document version
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
  lastModifiedBy: 'user' | 'ai'; // Who made the last change
  content: PRDContent;           // Document content
  metadata: PRDMetadata;         // Additional metadata
  aiHistory: AIInteraction[];    // AI interaction history
}

enum PRDStatus {
  DRAFT = 'draft',
  IN_REVIEW = 'in_review',
  APPROVED = 'approved',
  ARCHIVED = 'archived'
}

enum PRDTemplateType {
  SAAS = 'saas',
  MOBILE_APP = 'mobile_app',
  HARDWARE = 'hardware',
  CUSTOM = 'custom'
}
```

### 3. PRD Content

```typescript
interface PRDContent {
  sections: Record<string, SectionContent>;  // Key-value pairs of section ID to content
  features: Feature[];                        // Product features list
  userStories: UserStory[];                   // User stories
  successCriteria: SuccessCriterion[];        // Success criteria
  technicalRequirements: TechnicalRequirement[]; // Technical requirements
}

interface SectionContent {
  id: string;                    // Section identifier
  type: SectionType;             // Section type
  title: string;                 // Section title
  content: string;               // Markdown content
  isAIGenerated: boolean;        // Whether content was AI-generated
  lastModified: Date;            // Last modification timestamp
  aiPrompt?: string;             // AI prompt used for generation
  order: number;                 // Display order
}

enum SectionType {
  OVERVIEW = 'overview',
  PROBLEM_STATEMENT = 'problem_statement',
  SOLUTION = 'solution',
  FEATURES = 'features',
  USER_STORIES = 'user_stories',
  SUCCESS_CRITERIA = 'success_criteria',
  TECHNICAL_REQUIREMENTS = 'technical_requirements',
  TIMELINE = 'timeline',
  RESOURCES = 'resources',
  RISKS = 'risks',
  CUSTOM = 'custom'
}
```

### 4. Feature

```typescript
interface Feature {
  id: string;                    // UUID v4
  title: string;                 // Feature title
  description: string;           // Feature description
  priority: FeaturePriority;     // Feature priority
  status: FeatureStatus;         // Development status
  acceptanceCriteria: string[];  // Acceptance criteria list
  userStories: string[];         // Associated user stories
  estimatedEffort?: string;      // Estimated effort (e.g., "2 weeks")
  dependencies: string[];        // Feature dependencies
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
  aiGenerated: boolean;          // Whether feature was AI-generated
  aiContext?: AIInteraction;     // AI interaction that created this feature
}

enum FeaturePriority {
  P0 = 'P0',                     // Critical
  P1 = 'P1',                     // High
  P2 = 'P2',                     // Medium
  P3 = 'P3'                      // Low
}

enum FeatureStatus {
  BACKLOG = 'backlog',
  IN_PROGRESS = 'in_progress',
  IN_REVIEW = 'in_review',
  DONE = 'done',
  BLOCKED = 'blocked'
}
```

### 5. User Story

```typescript
interface UserStory {
  id: string;                    // UUID v4
  title: string;                 // User story title
  description: string;           // User story description (As a..., I want..., so that...)
  acceptanceCriteria: string[];  // Acceptance criteria
  priority: FeaturePriority;     // Story priority
  storyPoints?: number;          // Agile story points
  status: StoryStatus;           // Current status
  assignedTo?: string;           // Assigned team member
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
  featureId?: string;            // Associated feature ID
}

enum StoryStatus {
  TODO = 'todo',
  IN_PROGRESS = 'in_progress',
  IN_REVIEW = 'in_review',
  DONE = 'done',
  BLOCKED = 'blocked'
}
```

### 6. AI Interaction

```typescript
interface AIInteraction {
  id: string;                    // UUID v4
  type: AIInteractionType;       // Type of interaction
  context: AIMessage[];          // Conversation context
  prompt: string;                // User prompt
  response: string;              // AI response
  model: string;                 // AI model used
  tokensUsed: number;            // Tokens consumed
  responseTime: number;          // Response time in milliseconds
  timestamp: Date;               // Interaction timestamp
  metadata: AIMetadata;          // Additional metadata
}

enum AIInteractionType {
  CLARIFICATION_QUESTIONS = 'clarification_questions',
  CONTENT_GENERATION = 'content_generation',
  CONTENT_REFINEMENT = 'content_refinement',
  FEATURE_ADDITION = 'feature_addition',
  SUMMARY_GENERATION = 'summary_generation'
}

interface AIMessage {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: Date;
}

interface AIMetadata {
  round?: number;                // Clarification round number
  sectionId?: string;            // Target section for content generation
  featureId?: string;            // Target feature for refinement
  temperature?: number;          // AI temperature setting
  maxTokens?: number;            // Max tokens used
}
```

### 7. AI Configuration

```typescript
interface AIConfiguration {
  id: string;                    // UUID v4
  workspaceId: string;           // Associated workspace
  provider: AIProvider;          // AI service provider
  apiKey: string;                // Encrypted API key
  model: string;                 // Model name
  baseUrl?: string;              // Custom base URL
  temperature: number;           // AI temperature (0.0-1.0)
  maxTokens: number;             // Maximum tokens per response
  isActive: boolean;             // Whether this config is active
  lastValidated: Date;           // Last validation timestamp
  validationStatus: ValidationStatus; // Validation status
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
}

enum AIProvider {
  OPENROUTER = 'openrouter',
  OPENAI = 'openai',
  ANTHROPIC = 'anthropic',
  CUSTOM = 'custom'
}

enum ValidationStatus {
  VALID = 'valid',
  INVALID = 'invalid',
  EXPIRED = 'expired',
  RATE_LIMITED = 'rate_limited',
  UNKNOWN = 'unknown'
}
```

### 8. PRD Template

```typescript
interface PRDTemplate {
  id: string;                    // UUID v4
  name: string;                  // Template name
  type: PRDTemplateType;         // Template type
  description: string;           // Template description
  sections: TemplateSection[];   // Template sections
  isBuiltIn: boolean;            // Whether this is a built-in template
  isActive: boolean;             // Whether template is active
  createdAt: Date;               // Creation timestamp
  updatedAt: Date;               // Last modification timestamp
}

interface TemplateSection {
  id: string;                    // Section identifier
  type: SectionType;             // Section type
  title: string;                 // Section title
  description: string;           // Section description
  required: boolean;             // Whether section is required
  order: number;                 // Display order
  aiPrompt: string;              // AI prompt for content generation
  placeholderText: string;       // Placeholder text for empty sections
  maxLength?: number;            // Maximum content length
  format: 'markdown' | 'plain' | 'structured'; // Content format
}
```

### 9. Wizard State

```typescript
interface WizardState {
  currentStep: WizardStep;       // Current wizard step
  isCompleted: boolean;          // Whether wizard is completed
  canProceed: boolean;           // Whether user can proceed to next step
  canGoBack: boolean;            // Whether user can go back to previous step
  progress: number;              // Progress percentage (0-100)
  data: WizardData;              // Wizard form data
  errors: Record<string, string>; // Validation errors
  lastSaved?: Date;              // Last auto-save timestamp
}

enum WizardStep {
  INITIAL_DESCRIPTION = 'initial_description',
  TEMPLATE_SELECTION = 'template_selection',
  CLARIFICATION_QUESTIONS = 'clarification_questions',
  PRD_PREVIEW = 'prd_preview',
  REFINEMENT = 'refinement',
  FINALIZATION = 'finalization'
}

interface WizardData {
  workspaceId: string;           // Target workspace
  briefDescription: string;      // Initial product description
  selectedTemplate: PRDTemplate; // Selected template
  clarificationRounds: ClarificationRound[]; // Clarification history
  generatedPRD: PRDDocument;     // Generated PRD
  refinements: Refinement[];     // Applied refinements
}

interface ClarificationRound {
  roundNumber: number;           // Round number (1-based)
  questions: string[];           // AI-generated questions
  userAnswers: string[];         // User responses
  aiAnalysis: string;            // AI analysis of responses
  timestamp: Date;               // Round timestamp
  shouldContinue: boolean;       // Whether user chose to continue
}

interface Refinement {
  id: string;                    // UUID v4
  sectionId: string;             // Target section
  originalContent: string;       // Original content
  refinedContent: string;        // Refined content
  userPrompt: string;            // User refinement request
  aiResponse: string;            // AI refinement response
  timestamp: Date;               // Refinement timestamp
  applied: boolean;              // Whether refinement was applied
}
```

### 10. Metadata

```typescript
interface PRDMetadata {
  version: string;               // Document version
  author: string;                // Document author
  reviewers: string[];           // Document reviewers
  approvalDate?: Date;           // Approval date
  targetRelease?: string;        // Target release/version
  stakeholders: string[];        // Key stakeholders
  dependencies: string[];        // External dependencies
  assumptions: string[];         // Key assumptions
  constraints: string[];         // Project constraints
  risks: Risk[];                 // Identified risks
  metrics: ProjectMetric[];      // Success metrics
}

interface Risk {
  id: string;                    // UUID v4
  description: string;           // Risk description
  probability: RiskProbability;  // Risk probability
  impact: RiskImpact;            // Risk impact
  mitigation: string;            // Mitigation strategy
  owner?: string;                // Risk owner
  status: RiskStatus;            // Risk status
}

enum RiskProbability {
  LOW = 'low',
  MEDIUM = 'medium',
  HIGH = 'high',
  CRITICAL = 'critical'
}

enum RiskImpact {
  LOW = 'low',
  MEDIUM = 'medium',
  HIGH = 'high',
  CRITICAL = 'critical'
}

enum RiskStatus {
  OPEN = 'open',
  MITIGATED = 'mitigated',
  ACCEPTED = 'accepted',
  CLOSED = 'closed'
}

interface ProjectMetric {
  id: string;                    // UUID v4
  name: string;                  // Metric name
  description: string;           // Metric description
  target: string;                // Target value
  unit: string;                  // Unit of measurement
  frequency: MeasurementFrequency; // Measurement frequency
  owner?: string;                // Metric owner
}

enum MeasurementFrequency {
  DAILY = 'daily',
  WEEKLY = 'weekly',
  MONTHLY = 'monthly',
  QUARTERLY = 'quarterly',
  YEARLY = 'yearly'
}
```

## Data Relationships

```
Workspace (1) -----> (N) PRDDocument
    |
    +----> (1) AIConfiguration

PRDDocument (1) -----> (N) Feature
    |
    +----> (N) UserStory
    |
    +----> (N) AIInteraction
    |
    +----> (1) PRDTemplate

PRDTemplate (1) -----> (N) TemplateSection

WizardState (1) -----> (1) WizardData
    |
    +----> (N) ClarificationRound
    |
    +----> (N) Refinement
```

## Validation Rules

### Workspace Validation
- Name required (min 3 characters, max 100 characters)
- Description optional (max 500 characters)
- Unique workspace names within user scope

### PRD Document Validation
- Title required (min 5 characters, max 200 characters)
- Description required (min 10 characters, max 1000 characters)
- Template ID required and must exist
- At least one required section must be populated

### AI Configuration Validation
- API key required and valid format
- Model required and supported by provider
- Temperature must be between 0.0 and 1.0
- Max tokens must be positive and reasonable (100-4096)

### Wizard State Validation
- Current step must be valid WizardStep enum value
- Progress must be between 0 and 100
- Required data for current step must be present
- Cannot proceed to next step if current step invalid

## State Transitions

### PRD Document Status Flow
```
DRAFT -> IN_REVIEW -> APPROVED
  |         |           |
  v         v           v
ARCHIVED  ARCHIVED    ARCHIVED
```

### Feature Status Flow
```
BACKLOG -> IN_PROGRESS -> IN_REVIEW -> DONE
   |           |           |         |
   v           v           v         v
BLOCKED    BLOCKED     BLOCKED   (final)
```

### AI Configuration Validation Flow
```
INVALID -> VALID -> EXPIRED -> RATE_LIMITED
    ^         |         |           |
    |         v         v           v
UNKNOWN -> VALID -> EXPIRED -> RATE_LIMITED
```

## Performance Considerations

### Indexing Strategy
- Workspace ID on PRDDocument for fast workspace queries
- CreatedAt timestamps for chronological sorting
- Status fields for filtering operations
- Template type for template-based queries

### Caching Strategy
- Active workspace cached in memory
- Frequently accessed templates cached
- AI configuration cached for active workspace
- Recent PRD documents cached for quick access

### Storage Optimization
- Use JSON serialization for complex objects
- Compress large text fields (AI responses, content)
- Implement lazy loading for AI interaction history
- Archive old PRD versions separately

## Security Considerations

### Data Encryption
- AI API keys encrypted at rest using AES-GCM
- Sensitive PRD content optionally encrypted
- Workspace-specific encryption keys

### Access Control
- Workspace isolation enforced at data layer
- API key access restricted to workspace owner
- Audit trail for sensitive operations

### Data Validation
- Input sanitization for all user inputs
- AI prompt injection prevention
- Content length limits enforced
- File upload restrictions (if applicable)

This data model provides a comprehensive foundation for the AI-Powered PRD Builder while maintaining performance, security, and scalability requirements.