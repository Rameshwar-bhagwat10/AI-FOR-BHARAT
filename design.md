# Design Document: DevMentor AI Platform

## Overview

DevMentor AI is a Next.js 14-based AI-powered developer productivity platform that provides three core features: repository analysis, debug assistance, and learning roadmap generation. The platform uses a modern tech stack with TypeScript, Tailwind CSS, Shadcn UI, PostgreSQL with Prisma, and integrates with GitHub REST API and OpenAI/Gemini API.

The architecture follows a server-side rendering approach with Next.js App Router, utilizing server components for data fetching and client components for interactive UI. All AI and external API calls are handled server-side through Next.js API routes to maintain security and prevent credential exposure.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  (Next.js App Router Pages + React Client Components)       │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  │ HTTP/API Calls
                  │
┌─────────────────▼───────────────────────────────────────────┐
│                     API Route Layer                          │
│         (Next.js API Routes - Server-side only)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   /api/repo  │  │  /api/debug  │  │ /api/roadmap │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  │ Service Layer Calls
                  │
┌─────────────────▼───────────────────────────────────────────┐
│                     Service Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │GitHub Service│  │  AI Service  │  │Prisma Client │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
          │                  │                  │
┌─────────▼────────┐ ┌───────▼────────┐ ┌──────▼──────┐
│  GitHub REST API │ │ OpenAI/Gemini  │ │ PostgreSQL  │
│                  │ │      API       │ │  Database   │
└──────────────────┘ └────────────────┘ └─────────────┘
```

### Technology Stack

**Frontend:**
- Next.js 14 with App Router (React Server Components + Client Components)
- TypeScript with strict mode
- Tailwind CSS for styling
- Shadcn UI component library
- Lucide React for icons
- React Hook Form for form handling
- Zod for client-side validation

**Backend:**
- Next.js API Routes (serverless functions)
- Zod for server-side validation
- GitHub REST API (@octokit/rest)
- OpenAI SDK or Google Generative AI SDK

**Database:**
- PostgreSQL
- Prisma ORM with TypeScript types

**Authentication (Optional):**
- Clerk or custom JWT implementation

### Folder Structure

```
apps/web/
├── app/
│   ├── layout.tsx                 # Root layout with providers
│   ├── page.tsx                   # Landing page
│   ├── dashboard/
│   │   └── page.tsx              # Dashboard with feature cards
│   ├── repo-analyzer/
│   │   └── page.tsx              # Repository analysis page
│   ├── debug-assistant/
│   │   └── page.tsx              # Debug assistant page
│   ├── roadmap/
│   │   └── page.tsx              # Roadmap generator page
│   └── api/
│       ├── repo/
│       │   └── route.ts          # Repository analysis endpoint
│       ├── debug/
│       │   └── route.ts          # Debug assistance endpoint
│       └── roadmap/
│           └── route.ts          # Roadmap generation endpoint
├── components/
│   ├── ui/                        # Shadcn UI components
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── Footer.tsx
│   ├── repo/
│   │   ├── RepoInput.tsx
│   │   ├── FileTree.tsx
│   │   ├── AnalysisPanel.tsx
│   │   └── TechStackBadge.tsx
│   ├── debug/
│   │   ├── DebugInput.tsx
│   │   └── DebugOutput.tsx
│   └── roadmap/
│       ├── RoadmapForm.tsx
│       ├── RoadmapTimeline.tsx
│       └── WeekCard.tsx
├── lib/
│   ├── github.ts                  # GitHub API client and utilities
│   ├── ai.ts                      # AI service client and utilities
│   ├── parser.ts                  # Repository parsing utilities
│   ├── prompts.ts                 # AI prompt templates
│   ├── db.ts                      # Prisma client singleton
│   ├── validation.ts              # Zod schemas
│   └── utils.ts                   # General utilities
├── hooks/
│   ├── useRepoAnalysis.ts
│   ├── useDebugAssistant.ts
│   └── useRoadmap.ts
├── types/
│   ├── repo.ts
│   ├── debug.ts
│   └── roadmap.ts
└── prisma/
    └── schema.prisma              # Database schema
```

## Components and Interfaces

### Core Type Definitions

```typescript
// types/repo.ts
export interface RepositoryAnalysis {
  id: string;
  userId: string;
  repositoryUrl: string;
  owner: string;
  repoName: string;
  techStack: TechStack;
  structure: RepositoryStructure;
  aiAnalysis: AIAnalysis;
  complexityScore: number;
  createdAt: Date;
}

export interface TechStack {
  languages: string[];
  frameworks: string[];
  databases: string[];
  tools: string[];
}

export interface RepositoryStructure {
  tree: FileNode[];
  frontendFolder: string | null;
  backendFolder: string | null;
  configFiles: string[];
}

export interface FileNode {
  path: string;
  type: 'file' | 'dir';
  children?: FileNode[];
}

export interface AIAnalysis {
  summary: string;
  architecture: string;
  folderBreakdown: FolderInfo[];
  dataFlow: string;
  improvements: string[];
  confidenceScore: number;
}

export interface FolderInfo {
  path: string;
  purpose: string;
  keyFiles: string[];
}

// types/debug.ts
export interface DebugQuery {
  id: string;
  userId: string;
  errorMessage: string;
  codeSnippet: string | null;
  response: DebugResponse;
  createdAt: Date;
}

export interface DebugResponse {
  problem: string;
  cause: string;
  fix: string;
  codeExample: string;
  concept: string;
}

// types/roadmap.ts
export interface LearningRoadmap {
  id: string;
  userId: string;
  goal: string;
  timeline: 3 | 6 | 12; // months
  weeks: WeekPlan[];
  createdAt: Date;
}

export interface WeekPlan {
  weekNumber: number;
  skills: string[];
  tools: string[];
  projects: string[];
  milestones: string[];
}
```

### Service Layer Interfaces

```typescript
// lib/github.ts
export interface GitHubService {
  fetchRepositoryTree(owner: string, repo: string): Promise<RepositoryStructure>;
  fetchRepositoryMetadata(owner: string, repo: string): Promise<RepositoryMetadata>;
  extractTechStack(tree: FileNode[]): Promise<TechStack>;
}

// lib/ai.ts
export interface AIService {
  analyzeRepository(
    repoData: RepositoryData,
    mode: ExplanationMode
  ): Promise<AIAnalysis>;
  
  analyzeDebugQuery(
    errorMessage: string,
    codeSnippet: string | null,
    mode: ExplanationMode
  ): Promise<DebugResponse>;
  
  generateRoadmap(
    goal: string,
    timeline: number,
    mode: ExplanationMode
  ): Promise<WeekPlan[]>;
}

export type ExplanationMode = 'beginner' | 'intermediate' | 'advanced';

// lib/validation.ts
export const repoUrlSchema: z.ZodSchema;
export const debugQuerySchema: z.ZodSchema;
export const roadmapRequestSchema: z.ZodSchema;
```

## Data Models

### Prisma Schema

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  repositories RepositoryAnalysis[]
  debugQueries DebugQuery[]
  roadmaps     LearningRoadmap[]
}

model RepositoryAnalysis {
  id             String   @id @default(cuid())
  userId         String
  repositoryUrl  String
  owner          String
  repoName       String
  techStack      Json
  structure      Json
  aiAnalysis     Json
  complexityScore Int
  createdAt      DateTime @default(now())
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId])
  @@index([repositoryUrl])
}

model DebugQuery {
  id           String   @id @default(cuid())
  userId       String
  errorMessage String   @db.Text
  codeSnippet  String?  @db.Text
  response     Json
  createdAt    DateTime @default(now())
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId])
}

model LearningRoadmap {
  id        String   @id @default(cuid())
  userId    String
  goal      String
  timeline  Int
  weeks     Json
  createdAt DateTime @default(now())
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId])
}
```

## Implementation Details

### Repository Analysis Flow

1. **Input Validation**: Validate GitHub URL using Zod schema
2. **URL Parsing**: Extract owner and repo name using regex
3. **GitHub API Call**: Fetch repository tree using Octokit
4. **Tech Stack Detection**: Analyze file extensions and config files
5. **Structure Analysis**: Identify frontend/backend folders based on common patterns
6. **AI Prompt Construction**: Build structured prompt with repository data
7. **AI API Call**: Stream response from OpenAI/Gemini
8. **Response Parsing**: Parse JSON response and validate structure
9. **Database Persistence**: Save analysis to PostgreSQL
10. **UI Rendering**: Display results in split-panel layout

### GitHub Service Implementation

```typescript
// lib/github.ts
import { Octokit } from '@octokit/rest';

export class GitHubServiceImpl implements GitHubService {
  private octokit: Octokit;
  
  constructor(token?: string) {
    this.octokit = new Octokit({ auth: token });
  }
  
  async fetchRepositoryTree(owner: string, repo: string): Promise<RepositoryStructure> {
    const { data } = await this.octokit.git.getTree({
      owner,
      repo,
      tree_sha: 'HEAD',
      recursive: 'true'
    });
    
    return this.parseTreeToStructure(data.tree);
  }
  
  async extractTechStack(tree: FileNode[]): Promise<TechStack> {
    const techStack: TechStack = {
      languages: [],
      frameworks: [],
      databases: [],
      tools: []
    };
    
    // Check for package.json (Node.js/JavaScript)
    const packageJson = tree.find(node => node.path === 'package.json');
    if (packageJson) {
      techStack.languages.push('JavaScript/TypeScript');
      // Parse package.json to detect frameworks
    }
    
    // Check for requirements.txt (Python)
    const requirementsTxt = tree.find(node => node.path === 'requirements.txt');
    if (requirementsTxt) {
      techStack.languages.push('Python');
    }
    
    // Check for Gemfile (Ruby)
    const gemfile = tree.find(node => node.path === 'Gemfile');
    if (gemfile) {
      techStack.languages.push('Ruby');
    }
    
    // Check for go.mod (Go)
    const goMod = tree.find(node => node.path === 'go.mod');
    if (goMod) {
      techStack.languages.push('Go');
    }
    
    // Check for pom.xml or build.gradle (Java)
    const pomXml = tree.find(node => node.path === 'pom.xml');
    const buildGradle = tree.find(node => node.path === 'build.gradle');
    if (pomXml || buildGradle) {
      techStack.languages.push('Java');
    }
    
    // Check for Cargo.toml (Rust)
    const cargoToml = tree.find(node => node.path === 'Cargo.toml');
    if (cargoToml) {
      techStack.languages.push('Rust');
    }
    
    return techStack;
  }
  
  private parseTreeToStructure(tree: any[]): RepositoryStructure {
    // Convert flat tree to hierarchical structure
    // Identify frontend/backend folders
    // Return structured data
  }
}
```

### AI Service Implementation

```typescript
// lib/ai.ts
import OpenAI from 'openai';

export class AIServiceImpl implements AIService {
  private client: OpenAI;
  
  constructor(apiKey: string) {
    this.client = new OpenAI({ apiKey });
  }
  
  async analyzeRepository(
    repoData: RepositoryData,
    mode: ExplanationMode
  ): Promise<AIAnalysis> {
    const prompt = buildRepositoryAnalysisPrompt(repoData, mode);
    
    const stream = await this.client.chat.completions.create({
      model: 'gpt-4-turbo-preview',
      messages: [
        {
          role: 'system',
          content: 'You are an expert software architect analyzing codebases.'
        },
        {
          role: 'user',
          content: prompt
        }
      ],
      response_format: { type: 'json_object' },
      stream: true
    });
    
    // Handle streaming response
    let fullResponse = '';
    for await (const chunk of stream) {
      const content = chunk.choices[0]?.delta?.content || '';
      fullResponse += content;
    }
    
    return JSON.parse(fullResponse) as AIAnalysis;
  }
  
  async analyzeDebugQuery(
    errorMessage: string,
    codeSnippet: string | null,
    mode: ExplanationMode
  ): Promise<DebugResponse> {
    const prompt = buildDebugAnalysisPrompt(errorMessage, codeSnippet, mode);
    
    const response = await this.client.chat.completions.create({
      model: 'gpt-4-turbo-preview',
      messages: [
        {
          role: 'system',
          content: 'You are an expert debugging assistant helping developers understand and fix errors.'
        },
        {
          role: 'user',
          content: prompt
        }
      ],
      response_format: { type: 'json_object' }
    });
    
    return JSON.parse(response.choices[0].message.content!) as DebugResponse;
  }
  
  async generateRoadmap(
    goal: string,
    timeline: number,
    mode: ExplanationMode
  ): Promise<WeekPlan[]> {
    const prompt = buildRoadmapPrompt(goal, timeline, mode);
    
    const response = await this.client.chat.completions.create({
      model: 'gpt-4-turbo-preview',
      messages: [
        {
          role: 'system',
          content: 'You are an expert learning advisor creating personalized developer roadmaps.'
        },
        {
          role: 'user',
          content: prompt
        }
      ],
      response_format: { type: 'json_object' }
    });
    
    const parsed = JSON.parse(response.choices[0].message.content!);
    return parsed.weeks as WeekPlan[];
  }
}
```

### Prompt Engineering

```typescript
// lib/prompts.ts

export function buildRepositoryAnalysisPrompt(
  repoData: RepositoryData,
  mode: ExplanationMode
): string {
  const modeInstructions = {
    beginner: 'Explain concepts in simple terms, avoid jargon, provide analogies.',
    intermediate: 'Use technical terms but explain them, assume basic programming knowledge.',
    advanced: 'Use precise technical language, focus on architecture patterns and best practices.'
  };
  
  return `
Analyze this GitHub repository and provide a comprehensive explanation.

Repository: ${repoData.owner}/${repoData.repoName}
Tech Stack: ${repoData.techStack.languages.join(', ')}
Folder Structure:
${formatFolderStructure(repoData.structure)}

${modeInstructions[mode]}

Provide your analysis in the following JSON format:
{
  "summary": "Brief overview of what this project does",
  "architecture": "Explanation of the overall architecture and design patterns",
  "folderBreakdown": [
    {
      "path": "folder/path",
      "purpose": "What this folder contains and why",
      "keyFiles": ["important-file.ts"]
    }
  ],
  "dataFlow": "How data flows through the application",
  "improvements": ["Suggestion 1", "Suggestion 2"],
  "confidenceScore": 0.95
}
`;
}

export function buildDebugAnalysisPrompt(
  errorMessage: string,
  codeSnippet: string | null,
  mode: ExplanationMode
): string {
  const modeInstructions = {
    beginner: 'Explain the error in simple terms, provide step-by-step fix instructions.',
    intermediate: 'Explain the technical cause and provide best practice solutions.',
    advanced: 'Provide deep technical analysis and multiple solution approaches.'
  };
  
  return `
Analyze this error and provide debugging guidance.

Error Message:
${errorMessage}

${codeSnippet ? `Code Snippet:\n${codeSnippet}` : ''}

${modeInstructions[mode]}

Provide your analysis in the following JSON format:
{
  "problem": "Clear description of what went wrong",
  "cause": "Technical explanation of why this error occurred",
  "fix": "Step-by-step instructions to fix the error",
  "codeExample": "Working code example showing the fix",
  "concept": "Explanation of the underlying concept to prevent future errors"
}
`;
}

export function buildRoadmapPrompt(
  goal: string,
  timeline: number,
  mode: ExplanationMode
): string {
  const weeksCount = timeline * 4; // Convert months to weeks
  
  return `
Create a personalized learning roadmap for a developer.

Goal: ${goal}
Timeline: ${timeline} months (${weeksCount} weeks)
Explanation Level: ${mode}

Create a week-by-week plan that is realistic and achievable. Each week should build on previous weeks.

Provide your roadmap in the following JSON format:
{
  "weeks": [
    {
      "weekNumber": 1,
      "skills": ["Skill 1", "Skill 2"],
      "tools": ["Tool 1", "Tool 2"],
      "projects": ["Mini project description"],
      "milestones": ["What you should achieve this week"]
    }
  ]
}
`;
}

function formatFolderStructure(structure: RepositoryStructure): string {
  // Convert tree structure to readable format
  return structure.tree
    .filter(node => node.type === 'dir')
    .map(node => `- ${node.path}`)
    .join('\n');
}
```

### API Route Implementation

```typescript
// app/api/repo/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { GitHubServiceImpl } from '@/lib/github';
import { AIServiceImpl } from '@/lib/ai';
import { prisma } from '@/lib/db';

const requestSchema = z.object({
  repositoryUrl: z.string().url().regex(/github\.com/),
  mode: z.enum(['beginner', 'intermediate', 'advanced']).default('intermediate')
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const { repositoryUrl, mode } = requestSchema.parse(body);
    
    // Extract owner and repo from URL
    const match = repositoryUrl.match(/github\.com\/([^\/]+)\/([^\/]+)/);
    if (!match) {
      return NextResponse.json(
        { error: 'Invalid GitHub URL format' },
        { status: 400 }
      );
    }
    
    const [, owner, repoName] = match;
    
    // Fetch repository data
    const githubService = new GitHubServiceImpl(process.env.GITHUB_TOKEN);
    const structure = await githubService.fetchRepositoryTree(owner, repoName);
    const techStack = await githubService.extractTechStack(structure.tree);
    
    // Generate AI analysis
    const aiService = new AIServiceImpl(process.env.OPENAI_API_KEY!);
    const aiAnalysis = await aiService.analyzeRepository(
      { owner, repoName, techStack, structure },
      mode
    );
    
    // Calculate complexity score
    const complexityScore = calculateComplexityScore(structure);
    
    // Save to database (if user is authenticated)
    // const userId = await getUserId(request);
    // if (userId) {
    //   await prisma.repositoryAnalysis.create({
    //     data: {
    //       userId,
    //       repositoryUrl,
    //       owner,
    //       repoName,
    //       techStack,
    //       structure,
    //       aiAnalysis,
    //       complexityScore
    //     }
    //   });
    // }
    
    return NextResponse.json({
      owner,
      repoName,
      techStack,
      structure,
      aiAnalysis,
      complexityScore
    });
    
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: 'Invalid request data', details: error.errors },
        { status: 400 }
      );
    }
    
    console.error('Repository analysis error:', error);
    return NextResponse.json(
      { error: 'Failed to analyze repository' },
      { status: 500 }
    );
  }
}

function calculateComplexityScore(structure: RepositoryStructure): number {
  const fileCount = structure.tree.filter(n => n.type === 'file').length;
  const dirCount = structure.tree.filter(n => n.type === 'dir').length;
  const maxDepth = Math.max(...structure.tree.map(n => n.path.split('/').length));
  
  // Simple scoring algorithm (can be refined)
  const score = Math.min(100, (fileCount * 0.5) + (dirCount * 2) + (maxDepth * 5));
  return Math.round(score);
}
```

### UI Component Implementation

```typescript
// components/repo/RepoInput.tsx
'use client';

import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Select } from '@/components/ui/select';

const formSchema = z.object({
  repositoryUrl: z.string().url().regex(/github\.com/, 'Must be a GitHub URL'),
  mode: z.enum(['beginner', 'intermediate', 'advanced'])
});

type FormData = z.infer<typeof formSchema>;

interface RepoInputProps {
  onAnalyze: (data: FormData) => Promise<void>;
  isLoading: boolean;
}

export function RepoInput({ onAnalyze, isLoading }: RepoInputProps) {
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      mode: 'intermediate'
    }
  });
  
  return (
    <form onSubmit={handleSubmit(onAnalyze)} className="space-y-4">
      <div>
        <Input
          {...register('repositoryUrl')}
          placeholder="https://github.com/owner/repo"
          disabled={isLoading}
          className="w-full"
        />
        {errors.repositoryUrl && (
          <p className="text-sm text-red-500 mt-1">
            {errors.repositoryUrl.message}
          </p>
        )}
      </div>
      
      <div>
        <Select {...register('mode')} disabled={isLoading}>
          <option value="beginner">Beginner</option>
          <option value="intermediate">Intermediate</option>
          <option value="advanced">Advanced</option>
        </Select>
      </div>
      
      <Button type="submit" disabled={isLoading} className="w-full">
        {isLoading ? 'Analyzing...' : 'Analyze Repository'}
      </Button>
    </form>
  );
}
```

```typescript
// components/repo/FileTree.tsx
'use client';

import { FileNode } from '@/types/repo';
import { ChevronRight, ChevronDown, File, Folder } from 'lucide-react';
import { useState } from 'react';

interface FileTreeProps {
  tree: FileNode[];
}

export function FileTree({ tree }: FileTreeProps) {
  return (
    <div className="space-y-1">
      {tree.map((node, index) => (
        <TreeNode key={index} node={node} depth={0} />
      ))}
    </div>
  );
}

function TreeNode({ node, depth }: { node: FileNode; depth: number }) {
  const [isExpanded, setIsExpanded] = useState(depth < 2);
  const hasChildren = node.children && node.children.length > 0;
  
  return (
    <div>
      <div
        className="flex items-center gap-2 py-1 px-2 hover:bg-slate-800 rounded cursor-pointer"
        style={{ paddingLeft: `${depth * 16 + 8}px` }}
        onClick={() => hasChildren && setIsExpanded(!isExpanded)}
      >
        {hasChildren && (
          isExpanded ? <ChevronDown size={16} /> : <ChevronRight size={16} />
        )}
        {node.type === 'dir' ? <Folder size={16} /> : <File size={16} />}
        <span className="text-sm">{node.path.split('/').pop()}</span>
      </div>
      
      {hasChildren && isExpanded && (
        <div>
          {node.children!.map((child, index) => (
            <TreeNode key={index} node={child} depth={depth + 1} />
          ))}
        </div>
      )}
    </div>
  );
}
```

## Design System

### Color Palette

```css
/* Dark theme colors */
--background: 222.2 84% 4.9%;        /* Very dark slate */
--foreground: 210 40% 98%;           /* Off-white text */
--primary: 217.2 91.2% 59.8%;        /* Electric blue */
--primary-foreground: 222.2 47.4% 11.2%;
--secondary: 217.2 32.6% 17.5%;      /* Dark blue-gray */
--accent: 280 100% 70%;              /* Purple glow */
--muted: 217.2 32.6% 17.5%;
--border: 217.2 32.6% 17.5%;
--card: 222.2 84% 4.9%;
--card-foreground: 210 40% 98%;
```

### Component Styling Patterns

**Glassmorphism Cards:**
```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
}
```

**Glow Effects:**
```css
.glow-hover:hover {
  box-shadow: 0 0 20px rgba(59, 130, 246, 0.5);
  transition: box-shadow 0.3s ease;
}
```

### Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: GitHub URL Validation

*For any* string input, when validating as a GitHub repository URL, the system should accept only URLs matching the pattern `https://github.com/{owner}/{repo}` and correctly extract the owner and repository name.

**Validates: Requirements 1.1, 7.1**

### Property 2: Tech Stack Detection Accuracy

*For any* repository tree containing configuration files (package.json, requirements.txt, Gemfile, go.mod, pom.xml, Cargo.toml), the Repository_Analyzer should correctly identify the corresponding programming languages and frameworks.

**Validates: Requirements 1.3, 12.1**

### Property 3: Repository Structure Identification

*For any* repository tree structure, the Repository_Analyzer should identify frontend folders, backend folders, and database configuration files based on common naming patterns and file types.

**Validates: Requirements 1.4**

### Property 4: AI Response Structure Validation

*For any* AI service response (repository analysis, debug response, or roadmap), the response should conform to the expected JSON schema with all required fields present and properly typed.

**Validates: Requirements 1.5, 2.2, 3.2, 5.2**

### Property 5: Input Sanitization

*For any* user-provided code snippet or text input, the system should sanitize potentially malicious content (script tags, SQL injection patterns, command injection patterns) before processing or storage.

**Validates: Requirements 2.4, 7.2**

### Property 6: Roadmap Week Count Consistency

*For any* learning roadmap with timeline T months, the generated roadmap should contain exactly T × 4 weeks, with each week numbered sequentially from 1 to T × 4.

**Validates: Requirements 3.2**

### Property 7: Data Persistence Round-Trip

*For any* user action that creates data (repository analysis, debug query, or roadmap generation), persisting the data to the database and then retrieving it should return an equivalent object with all fields preserved.

**Validates: Requirements 6.2, 6.3, 6.4**

### Property 8: User Data Association

*For any* persisted data record (repository analysis, debug query, or roadmap), the record should be associated with the authenticated user's ID and should only be retrievable by that user.

**Validates: Requirements 6.5**

### Property 9: Request Payload Validation

*For any* API request with an invalid payload (missing required fields, wrong types, or out-of-range values), the system should reject the request with a 400 status code and return a descriptive error message indicating what needs to be corrected.

**Validates: Requirements 7.4, 7.6**

### Property 10: Rate Limiting Enforcement

*For any* API endpoint, when a client exceeds the configured rate limit (e.g., 100 requests per minute), subsequent requests should be rejected with a 429 status code until the rate limit window resets.

**Validates: Requirements 7.3**

### Property 11: Responsive Layout Rendering

*For any* page in the application, when rendered at different viewport widths (mobile: 375px, tablet: 768px, desktop: 1920px), all content should remain accessible and properly formatted without horizontal scrolling or overlapping elements.

**Validates: Requirements 8.4, 9.5**

### Property 12: Loading State Display

*For any* asynchronous operation (API call, data fetch), while the operation is in progress, the UI should display a loading skeleton or spinner, and should remove it when the operation completes or fails.

**Validates: Requirements 8.5**

### Property 13: Error Message Display

*For any* error that occurs (validation error, API error, network error), the system should display a user-friendly error message that explains what went wrong and suggests next steps, without exposing sensitive technical details.

**Validates: Requirements 1.8, 8.6**

### Property 14: Navigation Consistency

*For any* page in the authenticated section of the application, the page should include the same header navigation component with consistent links and styling.

**Validates: Requirements 10.3**

### Property 15: Feature Card Navigation

*For any* feature card on the dashboard (Repository Analyzer, Debug Assistant, Roadmap Generator), clicking the card should navigate to the corresponding feature page with the correct URL path.

**Validates: Requirements 10.4**

### Property 16: Password Hashing Security

*For any* user signup with a password, the password stored in the database should be a bcrypt or argon2 hash, not the plaintext password, and the hash should be verifiable against the original password.

**Validates: Requirements 11.2**

### Property 17: Authentication Token Issuance

*For any* valid login attempt with correct credentials, the system should issue a secure session token (JWT or session cookie) that can be used to authenticate subsequent requests.

**Validates: Requirements 11.3**

### Property 18: Protected Route Authorization

*For any* protected route (dashboard, feature pages), when accessed without a valid authentication token, the request should be rejected and the user should be redirected to the login page.

**Validates: Requirements 11.4, 11.5**

### Property 19: Complexity Score Calculation

*For any* repository structure, the complexity score should be calculated based on file count, directory count, and maximum folder depth, and should be a number between 0 and 100.

**Validates: Requirements 12.3**

### Property 20: AI Response Streaming

*For any* AI service call that supports streaming, the response should be delivered in multiple chunks rather than a single complete response, allowing progressive display to the user.

**Validates: Requirements 5.3, 13.1**

### Property 21: GitHub API Response Caching

*For any* GitHub repository that has been fetched, requesting the same repository within the cache TTL (e.g., 5 minutes) should return cached data without making a new API call to GitHub.

**Validates: Requirements 13.3**

### Property 22: Graceful Error Handling

*For any* external API call (GitHub API, AI API) that fails with an error, the system should catch the error, log it appropriately, and return a user-friendly error response without crashing the application.

**Validates: Requirements 4.5, 5.6, 13.5**

### Property 23: Credentials Server-Side Only

*For any* API key or secret credential (GitHub token, OpenAI key), the credential should only exist in server-side code and environment variables, and should never be included in client-side JavaScript bundles or API responses.

**Validates: Requirements 5.1, 5.7, 7.5**

### Property 24: Explanation Mode Differentiation

*For any* AI service call with different explanation modes (beginner, intermediate, advanced), the generated prompts should contain mode-specific instructions that result in responses appropriate for that skill level.

**Validates: Requirements 5.4**

### Property 25: Tech Stack Badge Display

*For any* repository analysis result with detected technologies, the UI should display a badge for each detected language and framework in the tech stack.

**Validates: Requirements 12.2**

### Property 26: Confidence Score Display

*For any* AI analysis result that includes a confidence score, the UI should display the confidence score as a percentage or visual indicator.

**Validates: Requirements 12.4**

### Property 27: Error Boundary Containment

*For any* React component that throws an error during rendering, the error should be caught by an error boundary component, preventing the entire application from crashing and displaying a fallback UI.

**Validates: Requirements 8.7**

## Error Handling

### Error Categories

1. **Validation Errors**: Input validation failures (invalid URLs, empty required fields)
   - Status Code: 400 Bad Request
   - Response: Detailed validation error messages with field-level errors

2. **Authentication Errors**: Missing or invalid authentication tokens
   - Status Code: 401 Unauthorized
   - Response: Redirect to login page or return authentication error

3. **Authorization Errors**: Authenticated but not authorized to access resource
   - Status Code: 403 Forbidden
   - Response: Error message indicating insufficient permissions

4. **Not Found Errors**: Requested resource doesn't exist
   - Status Code: 404 Not Found
   - Response: User-friendly message suggesting alternatives

5. **Rate Limit Errors**: Too many requests from client
   - Status Code: 429 Too Many Requests
   - Response: Error message with retry-after information

6. **External API Errors**: GitHub or AI API failures
   - Status Code: 502 Bad Gateway or 503 Service Unavailable
   - Response: User-friendly message explaining the service is temporarily unavailable

7. **Server Errors**: Unexpected internal errors
   - Status Code: 500 Internal Server Error
   - Response: Generic error message, detailed error logged server-side

### Error Handling Strategy

**Client-Side:**
- Use React Error Boundaries to catch rendering errors
- Display user-friendly error messages with recovery options
- Implement retry logic for transient failures
- Show loading states during retries
- Log errors to monitoring service (e.g., Sentry)

**Server-Side:**
- Wrap all API route handlers in try-catch blocks
- Validate all inputs before processing
- Use typed error classes for different error types
- Log all errors with context (user ID, request ID, timestamp)
- Never expose sensitive information in error responses
- Implement circuit breaker pattern for external API calls

**Example Error Response Format:**
```typescript
{
  "error": {
    "code": "INVALID_GITHUB_URL",
    "message": "The provided URL is not a valid GitHub repository URL",
    "details": {
      "field": "repositoryUrl",
      "value": "https://gitlab.com/user/repo",
      "expected": "https://github.com/{owner}/{repo}"
    }
  }
}
```

## Testing Strategy

### Dual Testing Approach

The DevMentor AI platform requires both unit tests and property-based tests to ensure comprehensive coverage and correctness.

**Unit Tests** focus on:
- Specific examples of correct behavior
- Edge cases (empty inputs, boundary values)
- Error conditions and error handling
- Integration points between components
- UI component rendering with specific props

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Input validation across many generated test cases
- Data transformation invariants
- Round-trip properties (serialize/deserialize, format/parse)
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Library Selection:**
- Use `fast-check` for TypeScript/JavaScript property-based testing
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property

**Test Tagging Format:**
```typescript
// Feature: devmentor-ai, Property 1: GitHub URL Validation
test('validates GitHub URLs correctly', () => {
  fc.assert(
    fc.property(fc.string(), (url) => {
      // Test implementation
    }),
    { numRuns: 100 }
  );
});
```

### Test Organization

```
apps/web/
├── __tests__/
│   ├── unit/
│   │   ├── lib/
│   │   │   ├── github.test.ts
│   │   │   ├── ai.test.ts
│   │   │   ├── parser.test.ts
│   │   │   └── prompts.test.ts
│   │   ├── components/
│   │   │   ├── repo/
│   │   │   ├── debug/
│   │   │   └── roadmap/
│   │   └── api/
│   │       ├── repo.test.ts
│   │       ├── debug.test.ts
│   │       └── roadmap.test.ts
│   └── property/
│       ├── validation.property.test.ts
│       ├── github.property.test.ts
│       ├── ai.property.test.ts
│       └── persistence.property.test.ts
```

### Key Testing Scenarios

**Repository Analysis:**
- Unit: Test with specific well-known repositories (React, Next.js)
- Property: Test URL validation with generated URLs
- Property: Test tech stack detection with various config file combinations
- Unit: Test error handling for non-existent repositories
- Property: Test complexity score calculation with various repository sizes

**Debug Assistant:**
- Unit: Test with common error messages (TypeError, SyntaxError)
- Property: Test input sanitization with generated malicious inputs
- Unit: Test response structure with specific error examples
- Property: Test that all responses contain required sections

**Roadmap Generator:**
- Unit: Test with specific goals ("Learn React", "Become Full Stack Developer")
- Property: Test week count matches timeline (3 months = 12 weeks)
- Unit: Test markdown export functionality
- Property: Test that all weeks have required fields

**Security:**
- Unit: Test that API keys are not in client bundle
- Property: Test rate limiting with burst requests
- Property: Test authentication token validation
- Unit: Test password hashing with known passwords

**Performance:**
- Unit: Test caching with repeated requests
- Unit: Test streaming response delivery
- Integration: Test optimistic UI updates

### Mocking Strategy

**External APIs:**
- Mock GitHub API responses using `msw` (Mock Service Worker)
- Mock OpenAI API responses for consistent testing
- Use fixtures for common repository structures

**Database:**
- Use in-memory SQLite for fast test execution
- Reset database between tests
- Use Prisma's testing utilities

**Example Mock Setup:**
```typescript
import { rest } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  rest.get('https://api.github.com/repos/:owner/:repo/git/trees/:sha', (req, res, ctx) => {
    return res(ctx.json(mockRepositoryTree));
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Coverage Goals

- Line Coverage: > 80%
- Branch Coverage: > 75%
- Function Coverage: > 85%
- Property Tests: All 27 properties implemented
- Unit Tests: All critical paths and edge cases covered

### Continuous Integration

- Run all tests on every pull request
- Run property tests with increased iterations (1000) in CI
- Fail build if coverage drops below thresholds
- Run E2E tests for critical user flows
- Performance regression testing for API response times
