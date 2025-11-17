# Quick Start Guide: AI-Powered PRD Builder

**Version**: 1.0.0
**Date**: 2025-11-17
**Feature**: AI-Powered PRD Builder

## Overview

The AI-Powered PRD Builder is a Next.js 16 application that helps product managers create comprehensive Product Requirements Documents through AI-guided wizard flows. This guide will help you get started quickly with development and deployment.

## Prerequisites

### Development Environment
- **Node.js**: 18.x or higher
- **npm**: 9.x or higher (or yarn 1.22.x+)
- **Git**: Latest version
- **VS Code**: Recommended with extensions:
  - TypeScript and JavaScript Language Features
  - Tailwind CSS IntelliSense
  - ES7+ React/Redux/React-Native snippets

### AI Service Requirements
- **OpenRouter Account**: Sign up at [OpenRouter.ai](https://openrouter.ai)
- **API Key**: Generate API key from OpenRouter dashboard
- **Model Selection**: Choose your preferred model (e.g., `anthropic/claude-3-haiku`, `openai/gpt-4`)

## Quick Setup (5 Minutes)

### 1. Clone and Install

```bash
# Clone the repository
git clone <repository-url>
cd next-spec-kit-app

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
```

### 2. Configure Environment

Edit `.env.local` with your configuration:

```env
# AI Configuration (Optional - users will configure in app)
OPENROUTER_API_KEY=your_default_api_key_here
OPENROUTER_MODEL=anthropic/claude-3-haiku

# App Configuration
NEXT_PUBLIC_APP_NAME="PRD Builder"
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Development
NODE_ENV=development
```

### 3. Start Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to see the application.

## First PRD Creation (10 Minutes)

### Step 1: Configure AI Credentials

1. Navigate to **Settings** → **AI Configuration**
2. Select **OpenRouter** as provider
3. Enter your **API Key** from OpenRouter
4. Choose your preferred **Model** (e.g., `anthropic/claude-3-haiku`)
5. Click **Validate & Save**

### Step 2: Create Your Workspace

1. Click **Create Workspace**
2. Enter workspace name (e.g., "Mobile App Project")
3. Add optional description
4. Click **Create Workspace**

### Step 3: Start PRD Wizard

1. In your workspace, click **Create New PRD**
2. **Step 1**: Enter brief product description
   ```
   Example: "A mobile app for tracking daily habits and productivity with social features"
   ```
3. **Step 2**: Choose PRD template (SaaS, Mobile App, or Hardware)
4. **Step 3**: Answer AI clarification questions
   - AI will analyze your description and ask relevant questions
   - Provide detailed answers for better PRD quality
   - Request additional rounds if needed (warning after 5 rounds)
5. **Step 4**: Review generated PRD preview
6. **Step 5**: Refine sections with AI assistance
7. **Step 6**: Save and export your PRD

## Development Workflow

### Core Commands

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm run start            # Start production server
npm run lint             # Run ESLint
npm run type-check       # Run TypeScript check

# Testing (when implemented)
npm run test             # Run unit tests
npm run test:e2e         # Run E2E tests
npm run test:coverage    # Generate coverage report
```

### Project Structure

```
next-spec-kit-app/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth route group
│   ├── dashboard/                # Dashboard pages
│   ├── api/                      # API routes
│   │   ├── ai/                   # AI integration endpoints
│   │   ├── workspaces/           # Workspace management
│   │   └── prds/                 # PRD operations
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout
│   └── page.tsx                  # Homepage
├── components/                   # React components
│   ├── ui/                       # Reusable UI components
│   ├── wizard/                   # Wizard step components
│   ├── prd/                      # PRD display/edit components
│   └── ai/                       # AI interaction components
├── lib/                          # Utilities and services
│   ├── ai/                       # AI service integration
│   ├── crypto/                   # Encryption utilities
│   ├── storage/                  # Local storage management
│   └── validation/               # Form validation schemas
├── hooks/                        # Custom React hooks
├── types/                        # TypeScript type definitions
├── specs/                        # Feature specifications
│   └── 1-ai-prd-builder/         # Current feature specs
└── public/                       # Static assets
```

### Key Files to Understand

1. **`lib/ai/openrouter.ts`** - AI service integration
2. **`lib/crypto/secure-storage.ts`** - Credential encryption
3. **`hooks/useStreamingAI.ts`** - Streaming AI responses
4. **`stores/wizard-store.ts`** - Wizard state management
5. **`components/wizard/`** - Multi-step wizard components

## AI Integration Details

### Supported Providers

The application primarily supports **OpenRouter** with these popular models:

```typescript
// Recommended Models (balance of quality and cost)
const recommendedModels = [
  'anthropic/claude-3-haiku',     // Fast, cost-effective
  'openai/gpt-4o-mini',           // Good quality, affordable
  'anthropic/claude-3-sonnet',    // High quality
  'openai/gpt-4o',                // Premium quality
];

// Usage in AI configuration
const aiConfig = {
  provider: 'openrouter',
  model: 'anthropic/claude-3-haiku',
  temperature: 0.7,
  maxTokens: 2000
};
```

### Streaming Implementation

The application uses **Server-Sent Events (SSE)** for real-time AI responses:

```typescript
// Client-side streaming hook
const { startStreaming, isStreaming, content, error } = useStreamingAI();

// Usage in wizard step
await startStreaming(
  "Generate clarification questions based on this product description",
  conversationContext,
  userApiKey,
  selectedModel
);
```

### Credential Security

API keys are encrypted using the **Web Crypto API** with AES-GCM:

```typescript
// Automatic encryption/decryption
await SecureStorage.setSecureItem('api_key', userApiKey);
const decryptedKey = await SecureStorage.getSecureItem('api_key');
```

## Template System

### Built-in Templates

1. **SaaS Template**
   - Sections: Overview, Problem Statement, Solution, Features, Pricing, Metrics
   - AI prompts optimized for subscription-based products

2. **Mobile App Template**
   - Sections: Overview, User Experience, Features, Platform Requirements, Monetization
   - AI prompts optimized for mobile applications

3. **Hardware Template**
   - Sections: Overview, Specifications, Manufacturing, Supply Chain, Timeline
   - AI prompts optimized for physical products

### Custom Templates

Create custom templates by extending the base template interface:

```typescript
const customTemplate: PRDTemplate = {
  id: generateUUID(),
  name: 'Custom Template',
  type: 'custom',
  sections: [
    {
      id: 'overview',
      type: 'overview',
      title: 'Product Overview',
      required: true,
      order: 1,
      aiPrompt: 'Generate a comprehensive product overview...',
      placeholderText: 'Enter product overview here...'
    }
    // Add more sections...
  ]
};
```

## State Management

### Wizard State

The wizard uses **Zustand** for state management with persistence:

```typescript
interface WizardState {
  currentStep: WizardStep;
  data: WizardData;
  canProceed: boolean;
  canGoBack: boolean;
  progress: number;
}

// Usage in components
const { currentStep, data, canProceed } = useWizardStore();
```

### Workspace Management

Multiple workspaces with isolated PRD collections:

```typescript
// Switch between workspaces
const switchWorkspace = (workspaceId: string) => {
  useWorkspaceStore.setState({ activeWorkspaceId: workspaceId });
};

// Access workspace-specific data
const { activeWorkspace, workspaces } = useWorkspaceStore();
```

## Performance Optimization

### Core Web Vitals Targets

- **LCP** (Largest Contentful Paint): < 2.5s
- **FID** (First Input Delay): < 100ms
- **CLS** (Cumulative Layout Shift): < 0.1

### Optimization Features

1. **Code Splitting**: Automatic route-based code splitting
2. **Image Optimization**: Next.js Image component for all images
3. **Bundle Analysis**: `npm run analyze` for bundle inspection
4. **Caching Strategy**: LocalStorage for user data, API caching for templates

## Testing Strategy

### Unit Testing (Jest + React Testing Library)

```bash
# Run unit tests
npm run test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

### E2E Testing (Playwright)

```bash
# Install Playwright
npm install --save-dev @playwright/test

# Run E2E tests
npm run test:e2e

# Run tests in headed mode
npm run test:e2e:headed
```

### Testing Checklist

- [ ] Wizard step navigation
- [ ] AI streaming responses
- [ ] Credential encryption/decryption
- [ ] Workspace switching
- [ ] PRD export functionality
- [ ] Form validation
- [ ] Error handling
- [ ] Mobile responsiveness

## Deployment

### Production Build

```bash
# Build for production
npm run build

# Test production build locally
npm run start

# Check build size
npm run analyze
```

### Environment Variables

Production environment variables:

```env
# Required
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://your-domain.com

# Optional (default AI provider)
OPENROUTER_API_KEY=your_production_api_key
OPENROUTER_MODEL=anthropic/claude-3-haiku

# Security
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=https://your-domain.com
```

### Deployment Platforms

The application is compatible with:

1. **Vercel** (Recommended)
   - Automatic deployment from Git
   - Built-in performance monitoring
   - Edge functions support

2. **Netlify**
   - Static site generation
   - Form handling
   - Edge functions

3. **Docker**
   ```dockerfile
   FROM node:18-alpine
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci --only=production
   COPY . .
   RUN npm run build
   EXPOSE 3000
   CMD ["npm", "start"]
   ```

## Troubleshooting

### Common Issues

1. **AI API Errors**
   ```
   Error: 401 - Invalid API Key
   ```
   **Solution**: Verify API key in workspace settings, check OpenRouter subscription

2. **Streaming Not Working**
   ```
   Error: EventSource connection failed
   ```
   **Solution**: Check network connection, verify API endpoint, ensure HTTPS in production

3. **Storage Errors**
   ```
   Error: Failed to decrypt data
   ```
   **Solution**: Clear browser storage, re-enter AI credentials

4. **Build Errors**
   ```
   Error: TypeScript compilation failed
   ```
   **Solution**: Run `npm run type-check`, fix type errors

### Debug Mode

Enable debug logging:

```typescript
// In development, add to .env.local
NEXT_PUBLIC_DEBUG=true

// Debug logging will appear in console
console.log('AI Service:', { model, temperature, maxTokens });
```

### Performance Monitoring

Monitor Core Web Vitals in production:

```typescript
// Add to layout.tsx
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send to your analytics service
  console.log('Web Vital:', metric);
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

## Next Steps

1. **Customize Templates**: Modify existing templates or create new ones
2. **Add AI Providers**: Extend support for other AI services
3. **Implement Collaboration**: Add real-time collaboration features
4. **Add Analytics**: Track user behavior and PRD quality metrics
5. **Mobile App**: Create React Native companion app

## Support

- **Documentation**: Check `/docs` directory for detailed API documentation
- **Issues**: Report bugs and request features via GitHub Issues
- **Community**: Join our Discord community for discussions and support

---

**Happy PRD Building!** 🚀

This quick start guide should get you up and running with the AI-Powered PRD Builder in under 15 minutes. For more detailed information, refer to the comprehensive documentation in the `/docs` directory.