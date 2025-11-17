# Supabase Integration Guide

**Date**: 2025-11-17
**Feature**: AI-Powered PRD Builder
**Purpose**: Complete guide for Supabase backend and authentication integration

## Overview

This document outlines the complete Supabase integration strategy for the AI-Powered PRD Builder, including database schema, authentication setup, real-time features, and security implementation.

## Supabase Architecture

### Database Schema

#### 1. User Profiles Table

```sql
-- Extended user profiles with subscription and usage tracking
CREATE TABLE public.user_profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  email TEXT NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  subscription_tier TEXT DEFAULT 'free' CHECK (subscription_tier IN ('free', 'pro', 'enterprise')),
  usage_quota JSONB DEFAULT '{"workspaces": 3, "prds_per_workspace": 10, "ai_calls_per_month": 100}'::jsonb,
  current_usage JSONB DEFAULT '{"workspaces": 0, "prds_per_workspace": 0, "ai_calls_per_month": 0}'::jsonb,
  preferences JSONB DEFAULT '{"theme": "system", "notifications": true, "default_ai_model": "anthropic/claude-3-haiku"}'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- RLS Policies
CREATE POLICY "Users can view own profile" ON public.user_profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON public.user_profiles
  FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can insert own profile" ON public.user_profiles
  FOR INSERT WITH CHECK (auth.uid() = id);
```

#### 2. Workspaces Table

```sql
CREATE TABLE public.workspaces (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  owner_id UUID REFERENCES public.user_profiles(id) NOT NULL,
  settings JSONB DEFAULT '{"default_template": "saas", "ai_model": "anthropic/claude-3-haiku", "auto_save": true, "theme": "system"}'::jsonb,
  is_active BOOLEAN DEFAULT false,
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

#### 3. PRD Documents Table

```sql
CREATE TABLE public.prd_documents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  workspace_id UUID REFERENCES public.workspaces(id) NOT NULL,
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  template_id UUID REFERENCES public.prd_templates(id),
  template_type TEXT NOT NULL CHECK (template_type IN ('saas', 'mobile_app', 'hardware', 'custom')),
  status TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'in_review', 'approved', 'archived')),
  version INTEGER DEFAULT 1,
  content JSONB DEFAULT '{}'::jsonb,
  metadata JSONB DEFAULT '{}'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  last_modified_by UUID REFERENCES auth.users(id)
);

-- RLS Policies (through workspace ownership)
CREATE POLICY "Users can view PRDs in own workspaces" ON public.prd_documents
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );

CREATE POLICY "Users can create PRDs in own workspaces" ON public.prd_documents
  FOR INSERT WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );

CREATE POLICY "Users can update PRDs in own workspaces" ON public.prd_documents
  FOR UPDATE USING (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );

CREATE POLICY "Users can delete PRDs in own workspaces" ON public.prd_documents
  FOR DELETE USING (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );
```

#### 4. AI Configurations Table

```sql
CREATE TABLE public.ai_configurations (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  workspace_id UUID REFERENCES public.workspaces(id) NOT NULL,
  provider TEXT NOT NULL CHECK (provider IN ('openrouter', 'openai', 'anthropic', 'custom')),
  api_key_encrypted TEXT NOT NULL, -- Encrypted API key
  model TEXT NOT NULL,
  base_url TEXT,
  temperature DECIMAL(3,2) DEFAULT 0.7 CHECK (temperature >= 0 AND temperature <= 1),
  max_tokens INTEGER DEFAULT 2000 CHECK (max_tokens >= 100 AND max_tokens <= 4096),
  is_active BOOLEAN DEFAULT false,
  last_validated TIMESTAMP WITH TIME ZONE,
  validation_status TEXT DEFAULT 'unknown' CHECK (validation_status IN ('valid', 'invalid', 'expired', 'rate_limited', 'unknown')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  UNIQUE(workspace_id, provider, model)
);

-- RLS Policies (through workspace ownership)
CREATE POLICY "Users can view AI configs in own workspaces" ON public.ai_configurations
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );

CREATE POLICY "Users can manage AI configs in own workspaces" ON public.ai_configurations
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM public.workspaces
      WHERE id = workspace_id AND owner_id = auth.uid()
    )
  );
```

#### 5. PRD Templates Table

```sql
CREATE TABLE public.prd_templates (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('saas', 'mobile_app', 'hardware', 'custom')),
  description TEXT,
  sections JSONB DEFAULT '[]'::jsonb, -- Array of section objects
  is_built_in BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Public read access for templates, admin write access
CREATE POLICY "Anyone can view active templates" ON public.prd_templates
  FOR SELECT USING (is_active = true);

CREATE POLICY "Admins can manage templates" ON public.prd_templates
  FOR ALL USING (
    EXISTS (
      SELECT 1 FROM public.user_profiles
      WHERE id = auth.uid() AND subscription_tier = 'enterprise'
    )
  );
```

#### 6. AI Interactions Table (for tracking and analytics)

```sql
CREATE TABLE public.ai_interactions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) NOT NULL,
  workspace_id UUID REFERENCES public.workspaces(id),
  prd_id UUID REFERENCES public.prd_documents(id),
  type TEXT NOT NULL CHECK (type IN ('clarification_questions', 'content_generation', 'content_refinement', 'feature_addition')),
  prompt TEXT NOT NULL,
  response TEXT,
  model TEXT NOT NULL,
  tokens_used INTEGER DEFAULT 0,
  response_time_ms INTEGER,
  error_message TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  -- Index for performance
  INDEX idx_ai_interactions_user_id (user_id),
  INDEX idx_ai_interactions_workspace_id (workspace_id),
  INDEX idx_ai_interactions_created_at (created_at)
);

-- RLS Policies
CREATE POLICY "Users can view own AI interactions" ON public.ai_interactions
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can create own AI interactions" ON public.ai_interactions
  FOR INSERT WITH CHECK (auth.uid() = user_id);
```

### Database Functions

#### 1. Update Usage Quotas

```sql
CREATE OR REPLACE FUNCTION public.increment_ai_usage(
  p_user_id UUID,
  p_tokens INTEGER DEFAULT 1
)
RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  UPDATE public.user_profiles
  SET
    current_usage = jsonb_set(
      current_usage,
      '{ai_calls_per_month}',
      (current_usage->>'ai_calls_per_month')::integer + p_tokens
    ),
    updated_at = NOW()
  WHERE id = p_user_id;
END;
$$;
```

#### 2. Workspace Statistics

```sql
CREATE OR REPLACE FUNCTION public.get_workspace_stats(p_workspace_id UUID)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_result JSONB;
BEGIN
  SELECT jsonb_build_object(
    'prd_count', COUNT(*)::integer,
    'latest_prd', (
      SELECT jsonb_build_object(
        'id', id,
        'title', title,
        'updated_at', updated_at
      )
      FROM public.prd_documents
      WHERE workspace_id = p_workspace_id
      ORDER BY updated_at DESC
      LIMIT 1
    ),
    'ai_usage', (
      SELECT COALESCE(SUM(tokens_used), 0)
      FROM public.ai_interactions
      WHERE workspace_id = p_workspace_id
      AND created_at >= date_trunc('month', CURRENT_DATE)
    )
  ) INTO v_result
  FROM public.prd_documents
  WHERE workspace_id = p_workspace_id;

  RETURN v_result;
END;
$$;
```

### Triggers

#### 1. Update Timestamps

```sql
-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION public.handle_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$;

-- Triggers for all tables with updated_at
CREATE TRIGGER handle_user_profiles_updated_at
  BEFORE UPDATE ON public.user_profiles
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();

CREATE TRIGGER handle_workspaces_updated_at
  BEFORE UPDATE ON public.workspaces
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();

CREATE TRIGGER handle_prd_documents_updated_at
  BEFORE UPDATE ON public.prd_documents
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();

CREATE TRIGGER handle_ai_configurations_updated_at
  BEFORE UPDATE ON public.ai_configurations
  FOR EACH ROW EXECUTE FUNCTION public.handle_updated_at();
```

## Supabase Client Configuration

### 1. Client Setup

```typescript
// lib/supabase/client.ts
import { createClient } from '@supabase/supabase-js';
import { Database } from './types';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey, {
  auth: {
    persistSession: true,
    autoRefreshToken: true,
    detectSessionInUrl: true,
  },
  realtime: {
    params: {
      eventsPerSecond: 10,
    },
  },
});
```

### 2. Server-Side Client

```typescript
// lib/supabase/server.ts
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs';
import { cookies } from 'next/headers';
import { Database } from './types';

export function createServerSupabaseClient() {
  return createServerComponentClient<Database>({
    cookies,
  });
}
```

### 3. Middleware for Authentication

```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export async function middleware(req: NextRequest) {
  const res = NextResponse.next();
  const supabase = createMiddlewareClient({ req, res });

  const {
    data: { session },
  } = await supabase.auth.getSession();

  // Redirect to login if accessing protected routes without session
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    const redirectUrl = req.nextUrl.clone();
    redirectUrl.pathname = '/auth/signin';
    redirectUrl.searchParams.set('redirect', req.nextUrl.pathname);
    return NextResponse.redirect(redirectUrl);
  }

  // Redirect to dashboard if accessing auth routes with session
  if (session && req.nextUrl.pathname.startsWith('/auth')) {
    const redirectUrl = req.nextUrl.clone();
    redirectUrl.pathname = '/dashboard';
    return NextResponse.redirect(redirectUrl);
  }

  return res;
}

export const config = {
  matcher: ['/dashboard/:path*', '/auth/:path*'],
};
```

## Authentication Implementation

### 1. Authentication Hooks

```typescript
// hooks/use-auth.ts
import { useState, useEffect } from 'react';
import { User, Session } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase/client';
import { UserProfile } from '@/types';

interface AuthState {
  user: User | null;
  profile: UserProfile | null;
  session: Session | null;
  loading: boolean;
}

export function useAuth() {
  const [state, setState] = useState<AuthState>({
    user: null,
    profile: null,
    session: null,
    loading: true,
  });

  useEffect(() => {
    // Get initial session
    const getInitialSession = async () => {
      const { data: { session } } = await supabase.auth.getSession();

      if (session?.user) {
        const { data: profile } = await supabase
          .from('user_profiles')
          .select('*')
          .eq('id', session.user.id)
          .single();

        setState({
          user: session.user,
          profile,
          session,
          loading: false,
        });
      } else {
        setState({
          user: null,
          profile: null,
          session: null,
          loading: false,
        });
      }
    };

    getInitialSession();

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        if (session?.user) {
          const { data: profile } = await supabase
            .from('user_profiles')
            .select('*')
            .eq('id', session.user.id)
            .single();

          setState({
            user: session.user,
            profile,
            session,
            loading: false,
          });
        } else {
          setState({
            user: null,
            profile: null,
            session: null,
            loading: false,
          });
        }
      }
    );

    return () => subscription.unsubscribe();
  }, []);

  const signUp = async (email: string, password: string, fullName?: string) => {
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        data: {
          full_name: fullName,
        },
      },
    });

    if (error) throw error;

    // Create user profile
    if (data.user?.id) {
      await supabase.from('user_profiles').insert({
        id: data.user.id,
        email: data.user.email!,
        full_name: fullName,
      });
    }

    return data;
  };

  const signIn = async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) throw error;
    return data;
  };

  const signOut = async () => {
    const { error } = await supabase.auth.signOut();
    if (error) throw error;
  };

  const resetPassword = async (email: string) => {
    const { error } = await supabase.auth.resetPasswordForEmail(email);
    if (error) throw error;
  };

  return {
    ...state,
    signUp,
    signIn,
    signOut,
    resetPassword,
  };
}
```

### 2. Auth Components

```typescript
// components/auth/login-form.tsx
'use client';

import { useState } from 'react';
import { useAuth } from '@/hooks/use-auth';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

export function LoginForm() {
  const { signIn, loading } = useAuth();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError('');

    try {
      await signIn(email, password);
    } catch (err: any) {
      setError(err.message);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <Input
          type="email"
          placeholder="Email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>
      <div>
        <Input
          type="password"
          placeholder="Password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>
      {error && <p className="text-red-500 text-sm">{error}</p>}
      <Button type="submit" disabled={loading} className="w-full">
        {loading ? 'Signing in...' : 'Sign In'}
      </Button>
    </form>
  );
}
```

## Real-time Features

### 1. Real-time Subscriptions

```typescript
// hooks/use-realtime.ts
import { useEffect, useState } from 'react';
import { RealtimeChannel } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase/client';
import { PRDDocument } from '@/types';

export function useRealtimePRD(workspaceId: string) {
  const [prds, setPrds] = useState<PRDDocument[]>([]);
  const [channel, setChannel] = useState<RealtimeChannel | null>(null);

  useEffect(() => {
    // Initial fetch
    const fetchPRDs = async () => {
      const { data } = await supabase
        .from('prd_documents')
        .select('*')
        .eq('workspace_id', workspaceId)
        .order('updated_at', { ascending: false });

      if (data) setPrds(data);
    };

    fetchPRDs();

    // Set up real-time subscription
    const newChannel = supabase
      .channel(`workspace_${workspaceId}_prds`)
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'prd_documents',
          filter: `workspace_id=eq.${workspaceId}`,
        },
        (payload) => {
          if (payload.eventType === 'INSERT') {
            setPrds(prev => [payload.new as PRDDocument, ...prev]);
          } else if (payload.eventType === 'UPDATE') {
            setPrds(prev =>
              prev.map(prd =>
                prd.id === payload.new.id ? payload.new as PRDDocument : prd
              )
            );
          } else if (payload.eventType === 'DELETE') {
            setPrds(prev => prev.filter(prd => prd.id !== payload.old.id));
          }
        }
      )
      .subscribe();

    setChannel(newChannel);

    return () => {
      if (channel) supabase.removeChannel(channel);
    };
  }, [workspaceId]);

  return { prds, channel };
}
```

### 2. Collaboration Features

```typescript
// hooks/use-collaboration.ts
import { useEffect, useState } from 'react';
import { RealtimeChannel } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase/client';

interface CollaborationEvent {
  type: 'cursor_position' | 'selection_change' | 'edit';
  userId: string;
  data: any;
  timestamp: number;
}

export function useCollaboration(prdId: string) {
  const [activeUsers, setActiveUsers] = useState<Record<string, any>>({});
  const [channel, setChannel] = useState<RealtimeChannel | null>(null);

  useEffect(() => {
    const newChannel = supabase
      .channel(`prd_${prdId}_collaboration`)
      .on('presence', { event: 'sync' }, () => {
        const newState = newChannel.presenceState();
        setActiveUsers(newState);
      })
      .on('presence', { event: 'join' }, ({ key, newPresences }) => {
        console.log('User joined:', key, newPresences);
      })
      .on('presence', { event: 'leave' }, ({ key, leftPresences }) => {
        console.log('User left:', key, leftPresences);
      })
      .subscribe((status) => {
        if (status === 'SUBSCRIBED') {
          // Track current user presence
          newChannel.track({
            user_id: supabase.auth.getUser().then(({ data }) => data.user?.id),
            online_at: new Date().toISOString(),
          });
        }
      });

    setChannel(newChannel);

    return () => {
      if (channel) supabase.removeChannel(channel);
    };
  }, [prdId]);

  const broadcastEvent = (event: CollaborationEvent) => {
    if (channel) {
      channel.send({
        type: 'broadcast',
        event: 'collaboration',
        payload: event,
      });
    }
  };

  return { activeUsers, broadcastEvent };
}
```

## Security Implementation

### 1. Row Level Security (RLS)

All database tables are protected with RLS policies that ensure users can only access their own data. The policies use `auth.uid()` to identify the current user and enforce ownership-based access control.

### 2. API Key Encryption

```typescript
// lib/crypto/encryption.ts
import { createClient } from '@supabase/supabase-js';

export async function encryptAPIKey(apiKey: string): Promise<string> {
  // Use Supabase Vault or server-side encryption
  const response = await fetch('/api/encrypt', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ data: apiKey }),
  });

  const { encrypted } = await response.json();
  return encrypted;
}

export async function decryptAPIKey(encryptedKey: string): Promise<string> {
  const response = await fetch('/api/decrypt', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ encrypted: encryptedKey }),
  });

  const { decrypted } = await response.json();
  return decrypted;
}
```

### 3. Rate Limiting and Usage Tracking

```typescript
// lib/usage/usage-tracker.ts
import { supabase } from '@/lib/supabase/client';

export async function trackAIUsage(userId: string, tokensUsed: number) {
  // Update usage in database
  const { error } = await supabase.rpc('increment_ai_usage', {
    p_user_id: userId,
    p_tokens: tokensUsed,
  });

  if (error) console.error('Failed to track usage:', error);
}

export async function checkUsageLimits(userId: string): Promise<boolean> {
  const { data: profile } = await supabase
    .from('user_profiles')
    .select('usage_quota, current_usage')
    .eq('id', userId)
    .single();

  if (!profile) return false;

  const quota = profile.usage_quota.ai_calls_per_month;
  const usage = profile.current_usage.ai_calls_per_month;

  return usage < quota;
}
```

## File Storage

### 1. Supabase Storage Setup

```typescript
// lib/storage/storage.ts
import { supabase } from '@/lib/supabase/client';

export async function uploadFile(
  file: File,
  path: string,
  bucket: string = 'exports'
) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .upload(path, file, {
      cacheControl: '3600',
      upsert: false,
    });

  if (error) throw error;
  return data;
}

export async function getPublicUrl(path: string, bucket: string = 'exports') {
  const { data } = supabase.storage
    .from(bucket)
    .getPublicUrl(path);

  return data.publicUrl;
}

export async function generateSignedUrl(
  path: string,
  bucket: string = 'exports',
  expiresIn: number = 60
) {
  const { data, error } = await supabase.storage
    .from(bucket)
    .createSignedUrl(path, expiresIn);

  if (error) throw error;
  return data.signedUrl;
}
```

## Environment Configuration

### 1. Environment Variables

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# AI Configuration
OPENROUTER_API_KEY=your_openrouter_api_key

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 2. Database Types

```typescript
// lib/supabase/types.ts
export type Database = {
  public: {
    Tables: {
      user_profiles: {
        Row: UserProfile;
        Insert: Omit<UserProfile, 'id' | 'created_at' | 'updated_at'>;
        Update: Partial<Omit<UserProfile, 'id' | 'created_at'>>;
      };
      workspaces: {
        Row: Workspace;
        Insert: Omit<Workspace, 'id' | 'created_at' | 'updated_at'>;
        Update: Partial<Omit<Workspace, 'id' | 'created_at'>>;
      };
      prd_documents: {
        Row: PRDDocument;
        Insert: Omit<PRDDocument, 'id' | 'created_at' | 'updated_at'>;
        Update: Partial<Omit<PRDDocument, 'id' | 'created_at'>>;
      };
      ai_configurations: {
        Row: AIConfiguration;
        Insert: Omit<AIConfiguration, 'id' | 'created_at' | 'updated_at'>;
        Update: Partial<Omit<AIConfiguration, 'id' | 'created_at'>>;
      };
      prd_templates: {
        Row: PRDTemplate;
        Insert: Omit<PRDTemplate, 'id' | 'created_at' | 'updated_at'>;
        Update: Partial<Omit<PRDTemplate, 'id' | 'created_at'>>;
      };
      ai_interactions: {
        Row: AIInteraction;
        Insert: Omit<AIInteraction, 'id' | 'created_at'>;
        Update: Partial<Omit<AIInteraction, 'id' | 'created_at'>>;
      };
    };
  };
};
```

## Deployment Considerations

### 1. Database Migrations

All database changes should be managed through Supabase migrations:

```bash
# Create new migration
supabase db diff --use-migra --schema public -f add_new_feature

# Apply migrations
supabase db push
```

### 2. Backup Strategy

- Enable daily automated backups in Supabase dashboard
- Implement point-in-time recovery for critical data
- Regularly export user data for compliance

### 3. Monitoring

- Set up Supabase dashboards for performance monitoring
- Monitor RLS policy performance
- Track AI usage and quota compliance
- Set up alerts for unusual activity

This comprehensive Supabase integration provides a robust, scalable backend with real-time capabilities, strong security, and excellent developer experience for the AI-Powered PRD Builder.