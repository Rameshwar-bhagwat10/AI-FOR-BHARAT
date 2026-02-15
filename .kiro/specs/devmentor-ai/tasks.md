# Implementation Plan: DevMentor AI Platform

## Overview

This implementation plan breaks down the DevMentor AI platform into discrete coding tasks. The platform will be built using Next.js 14 with TypeScript, integrating with GitHub REST API and OpenAI/Gemini API, using PostgreSQL with Prisma ORM, and styled with Tailwind CSS and Shadcn UI components.

The implementation follows an incremental approach: set up infrastructure first, then implement core services, followed by UI components, and finally integrate everything together with proper testing throughout.

## Tasks

- [ ] 1. Project Setup and Infrastructure
  - Initialize Next.js 14 project with TypeScript and App Router
  - Configure Tailwind CSS and install Shadcn UI
  - Set up Prisma with PostgreSQL connection
  - Create environment variable configuration (.env.example)
  - Install core dependencies (Octokit, OpenAI SDK, Zod, Lucide icons)
  - Configure TypeScript with strict mode
  - Set up testing framework (Jest/Vitest and fast-check)
  - _Requirements: 14.1, 14.4_

- [ ] 2. Database Schema and Models
  - [ ] 2.1 Create Prisma schema with User, RepositoryAnalysis, DebugQuery, and LearningRoadmap models
    - Define all models with proper relationships
    - Add indexes for performance
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_
  
  - [ ] 2.2 Create database migration and seed data
    - Generate Prisma client
    - Run initial migration
    - _Requirements: 6.1_
  
  - [ ] 2.3 Create Prisma client singleton utility
    - Implement lib/db.ts with singleton pattern
    - _Requirements: 6.1_

- [ ]* 3. Validation Schemas
  - [ ]* 3.1 Create Zod schemas for all API inputs
    - Repository URL validation schema
    - Debug query validation schema
    - Roadmap request validation schema
    - _Requirements: 7.1, 7.4_
  
  - [ ]* 3.2 Write property test for URL validation
    - **Property 1: GitHub URL Validation**
    - **Validates: Requirements 1.1, 7.1**
  
  - [ ]* 3.3 Write property test for request payload validation
    - **Property 9: Request Payload Validation**
    - **Validates: Requirements 7.4, 7.6**

- [ ] 4. GitHub Service Implementation
  - [ ] 4.1 Implement GitHub API client in lib/github.ts
    - Create GitHubService class with Octokit
    - Implement fetchRepositoryTree method
    - Implement fetchRepositoryMetadata method
    - Add error handling for API failures
    - _Requirements: 4.1, 4.2, 4.3, 4.5_
  
  - [ ] 4.2 Implement tech stack detection logic
    - Create extractTechStack method
    - Detect languages from config files (package.json, requirements.txt, etc.)
    - Identify frameworks and tools
    - _Requirements: 1.3, 12.1_
  
  - [ ] 4.3 Implement repository structure parser
    - Create parseTreeToStructure method in lib/parser.ts
    - Identify frontend/backend folders
    - Identify database config files
    - _Requirements: 1.4_
  
  - [ ]* 4.4 Write property test for tech stack detection
    - **Property 2: Tech Stack Detection Accuracy**
    - **Validates: Requirements 1.3, 12.1**
  
  - [ ]* 4.5 Write property test for structure identification
    - **Property 3: Repository Structure Identification**
    - **Validates: Requirements 1.4**
  
  - [ ]* 4.6 Write unit tests for GitHub service
    - Test with mocked GitHub API responses
    - Test error handling for rate limits and failures
    - _Requirements: 4.4, 4.5_

- [ ] 5. AI Service Implementation
  - [ ] 5.1 Implement AI service client in lib/ai.ts
    - Create AIService class with OpenAI/Gemini client
    - Implement analyzeRepository method with streaming
    - Implement analyzeDebugQuery method
    - Implement generateRoadmap method
    - Add error handling for API failures
    - _Requirements: 5.1, 5.2, 5.3, 5.6_
  
  - [ ] 5.2 Implement prompt builder utilities in lib/prompts.ts
    - Create buildRepositoryAnalysisPrompt function
    - Create buildDebugAnalysisPrompt function
    - Create buildRoadmapPrompt function
    - Support three explanation modes (beginner, intermediate, advanced)
    - _Requirements: 5.2, 5.4_
  
  - [ ]* 5.3 Write property test for AI response structure
    - **Property 4: AI Response Structure Validation**
    - **Validates: Requirements 1.5, 2.2, 3.2, 5.2**
  
  - [ ]* 5.4 Write property test for explanation mode differentiation
    - **Property 24: Explanation Mode Differentiation**
    - **Validates: Requirements 5.4**
  
  - [ ]* 5.5 Write property test for streaming responses
    - **Property 20: AI Response Streaming**
    - **Validates: Requirements 5.3, 13.1**
  
  - [ ]* 5.6 Write unit tests for AI service
    - Test with mocked AI API responses
    - Test error handling
    - _Requirements: 5.6_

- [ ] 6. Security and Input Sanitization
  - [ ] 6.1 Implement input sanitization utilities in lib/utils.ts
    - Create sanitizeCodeSnippet function
    - Remove script tags, SQL injection patterns, command injection patterns
    - _Requirements: 2.4, 7.2_
  
  - [ ]* 6.2 Write property test for input sanitization
    - **Property 5: Input Sanitization**
    - **Validates: Requirements 2.4, 7.2**
  
  - [ ]* 6.3 Write unit test for credentials security
    - **Property 23: Credentials Server-Side Only**
    - Verify API keys not in client bundle
    - _Requirements: 5.1, 5.7, 7.5_

- [ ] 7. Repository Analysis API Route
  - [ ] 7.1 Implement /api/repo/route.ts
    - Handle POST requests with URL and mode
    - Validate input with Zod schema
    - Call GitHub service to fetch repository data
    - Call AI service to generate analysis
    - Calculate complexity score
    - Persist to database
    - Return structured response
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 6.2, 12.3_
  
  - [ ]* 7.2 Write property test for complexity score calculation
    - **Property 19: Complexity Score Calculation**
    - **Validates: Requirements 12.3**
  
  - [ ]* 7.3 Write unit tests for repository API route
    - Test successful analysis flow
    - Test error handling for invalid URLs
    - Test error handling for non-existent repositories
    - _Requirements: 1.8_

- [ ] 8. Debug Assistant API Route
  - [ ] 8.1 Implement /api/debug/route.ts
    - Handle POST requests with error message and optional code snippet
    - Validate input with Zod schema
    - Sanitize code snippet input
    - Call AI service to generate debug response
    - Persist to database
    - Return structured response
    - _Requirements: 2.1, 2.2, 2.4, 6.4_
  
  - [ ]* 8.2 Write unit tests for debug API route
    - Test successful debug flow
    - Test with and without code snippets
    - Test empty error message validation
    - _Requirements: 2.5_

- [ ] 9. Roadmap Generator API Route
  - [ ] 9.1 Implement /api/roadmap/route.ts
    - Handle POST requests with goal and timeline
    - Validate input with Zod schema
    - Call AI service to generate roadmap
    - Verify week count matches timeline
    - Persist to database
    - Return structured response
    - _Requirements: 3.1, 3.2, 6.3_
  
  - [ ]* 9.2 Write property test for roadmap week count
    - **Property 6: Roadmap Week Count Consistency**
    - **Validates: Requirements 3.2**
  
  - [ ]* 9.3 Write unit tests for roadmap API route
    - Test successful roadmap generation
    - Test empty goal validation
    - Test different timeline options
    - _Requirements: 3.5_

- [ ] 10. Data Persistence and Caching
  - [ ]* 10.1 Write property test for data persistence round-trip
    - **Property 7: Data Persistence Round-Trip**
    - **Validates: Requirements 6.2, 6.3, 6.4**
  
  - [ ]* 10.2 Write property test for user data association
    - **Property 8: User Data Association**
    - **Validates: Requirements 6.5**
  
  - [ ] 10.3 Implement caching for GitHub API responses
    - Add in-memory cache with TTL
    - Cache repository tree and metadata
    - _Requirements: 13.3_
  
  - [ ]* 10.4 Write property test for GitHub API caching
    - **Property 21: GitHub API Response Caching**
    - **Validates: Requirements 13.3**

- [ ] 11. Checkpoint - Core Services Complete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Shadcn UI Components Setup
  - [ ] 12.1 Install and configure Shadcn UI components
    - Install button, input, select, card, tabs, skeleton components
    - Configure component variants and styles
    - _Requirements: 8.1, 8.2_
  
  - [ ] 12.2 Create custom UI components in components/ui/
    - Create loading skeleton components
    - Create error message component
    - Create glassmorphism card wrapper
    - _Requirements: 8.2, 8.5, 8.6_

- [ ] 13. Layout Components
  - [ ] 13.1 Create root layout in app/layout.tsx
    - Set up HTML structure with dark theme
    - Add global styles and fonts
    - Configure metadata
    - Add error boundary
    - _Requirements: 8.1, 8.7_
  
  - [ ] 13.2 Create Header component in components/layout/Header.tsx
    - Add navigation links
    - Add logo and branding
    - Make responsive
    - _Requirements: 10.3_
  
  - [ ] 13.3 Create Sidebar component in components/layout/Sidebar.tsx
    - Add feature navigation
    - Make collapsible on mobile
    - _Requirements: 10.3_
  
  - [ ]* 13.4 Write property test for navigation consistency
    - **Property 14: Navigation Consistency**
    - **Validates: Requirements 10.3**
  
  - [ ]* 13.5 Write unit test for error boundary
    - **Property 27: Error Boundary Containment**
    - **Validates: Requirements 8.7**

- [ ] 14. Landing Page
  - [ ] 14.1 Create landing page in app/page.tsx
    - Implement hero section with headline and CTA
    - Implement features section
    - Implement "How it works" section
    - Implement final CTA section
    - Make fully responsive
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_
  
  - [ ]* 14.2 Write unit tests for landing page structure
    - Test hero section exists
    - Test features section exists
    - Test "How it works" section exists
    - Test final CTA section exists
    - _Requirements: 9.1, 9.2, 9.3, 9.4_
  
  - [ ]* 14.3 Write property test for responsive layout
    - **Property 11: Responsive Layout Rendering**
    - Test at mobile, tablet, and desktop widths
    - _Requirements: 8.4, 9.5_

- [ ] 15. Dashboard Page
  - [ ] 15.1 Create dashboard page in app/dashboard/page.tsx
    - Display three main feature cards
    - Add activity summary section
    - Make cards clickable with navigation
    - _Requirements: 10.1, 10.2, 10.4_
  
  - [ ]* 15.2 Write unit tests for dashboard structure
    - Test three feature cards exist
    - Test activity summary exists
    - _Requirements: 10.1, 10.2_
  
  - [ ]* 15.3 Write property test for feature card navigation
    - **Property 15: Feature Card Navigation**
    - **Validates: Requirements 10.4**

- [ ] 16. Repository Analyzer Components
  - [ ] 16.1 Create RepoInput component in components/repo/RepoInput.tsx
    - Add URL input field with validation
    - Add explanation mode selector
    - Add submit button with loading state
    - _Requirements: 1.1_
  
  - [ ] 16.2 Create FileTree component in components/repo/FileTree.tsx
    - Display hierarchical file structure
    - Make folders expandable/collapsible
    - Add icons for files and folders
    - _Requirements: 1.6_
  
  - [ ] 16.3 Create AnalysisPanel component in components/repo/AnalysisPanel.tsx
    - Display AI analysis with tabs (Summary, Architecture, Improvements)
    - Format content with proper styling
    - _Requirements: 1.6, 1.7_
  
  - [ ] 16.4 Create TechStackBadge component in components/repo/TechStackBadge.tsx
    - Display tech stack badges
    - Show complexity score
    - Show confidence score
    - _Requirements: 12.2, 12.3, 12.4_
  
  - [ ]* 16.5 Write property test for tech stack badge display
    - **Property 25: Tech Stack Badge Display**
    - **Validates: Requirements 12.2**
  
  - [ ]* 16.6 Write property test for confidence score display
    - **Property 26: Confidence Score Display**
    - **Validates: Requirements 12.4**

- [ ] 17. Repository Analyzer Page
  - [ ] 17.1 Create repository analyzer page in app/repo-analyzer/page.tsx
    - Integrate RepoInput component
    - Implement API call to /api/repo
    - Display loading state during analysis
    - Display FileTree and AnalysisPanel on success
    - Display error message on failure
    - _Requirements: 1.1, 1.2, 1.5, 1.6, 1.7, 1.8, 8.5, 8.6_
  
  - [ ] 17.2 Create custom hook useRepoAnalysis in hooks/useRepoAnalysis.ts
    - Handle API call state management
    - Handle streaming response
    - Handle error states
    - _Requirements: 5.3, 13.1_
  
  - [ ]* 17.3 Write property test for loading state display
    - **Property 12: Loading State Display**
    - **Validates: Requirements 8.5**
  
  - [ ]* 17.4 Write property test for error message display
    - **Property 13: Error Message Display**
    - **Validates: Requirements 1.8, 8.6**

- [ ] 18. Debug Assistant Components
  - [ ] 18.1 Create DebugInput component in components/debug/DebugInput.tsx
    - Add error message textarea
    - Add optional code snippet textarea
    - Add explanation mode selector
    - Add submit button with loading state
    - Implement validation for empty error message
    - _Requirements: 2.1, 2.5_
  
  - [ ] 18.2 Create DebugOutput component in components/debug/DebugOutput.tsx
    - Display structured sections (Problem, Cause, Fix, Concept)
    - Format code examples with syntax highlighting
    - _Requirements: 2.3_

- [ ] 19. Debug Assistant Page
  - [ ] 19.1 Create debug assistant page in app/debug-assistant/page.tsx
    - Integrate DebugInput component
    - Implement API call to /api/debug
    - Display loading state during analysis
    - Display DebugOutput on success
    - Display error message on failure
    - _Requirements: 2.1, 2.2, 2.3, 2.5, 8.5, 8.6_
  
  - [ ] 19.2 Create custom hook useDebugAssistant in hooks/useDebugAssistant.ts
    - Handle API call state management
    - Handle error states
    - _Requirements: 2.2_

- [ ] 20. Roadmap Generator Components
  - [ ] 20.1 Create RoadmapForm component in components/roadmap/RoadmapForm.tsx
    - Add goal input field
    - Add timeline selector (3/6/12 months)
    - Add explanation mode selector
    - Add submit button with loading state
    - Implement validation for empty goal
    - _Requirements: 3.1, 3.5_
  
  - [ ] 20.2 Create RoadmapTimeline component in components/roadmap/RoadmapTimeline.tsx
    - Display timeline visualization
    - Render week cards in chronological order
    - _Requirements: 3.3_
  
  - [ ] 20.3 Create WeekCard component in components/roadmap/WeekCard.tsx
    - Display week number and content
    - Make expandable/collapsible
    - Show skills, tools, projects, and milestones
    - _Requirements: 3.3_

- [ ] 21. Roadmap Generator Page
  - [ ] 21.1 Create roadmap page in app/roadmap/page.tsx
    - Integrate RoadmapForm component
    - Implement API call to /api/roadmap
    - Display loading state during generation
    - Display RoadmapTimeline on success
    - Add download as markdown button
    - Display error message on failure
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 8.5, 8.6_
  
  - [ ] 21.2 Create custom hook useRoadmap in hooks/useRoadmap.ts
    - Handle API call state management
    - Handle error states
    - Implement markdown export function
    - _Requirements: 3.2, 3.4_
  
  - [ ]* 21.3 Write unit test for markdown download
    - Test download functionality
    - Test markdown format
    - _Requirements: 3.4_

- [ ] 22. Checkpoint - UI Components Complete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 23. Authentication Implementation (Optional)
  - [ ] 23.1 Set up authentication provider (Clerk or JWT)
    - Configure authentication provider
    - Add sign up and login pages
    - _Requirements: 11.1, 11.2, 11.3_
  
  - [ ] 23.2 Implement route protection middleware
    - Protect dashboard and feature routes
    - Redirect unauthenticated users to login
    - _Requirements: 11.4, 11.5_
  
  - [ ]* 23.3 Write property test for password hashing
    - **Property 16: Password Hashing Security**
    - **Validates: Requirements 11.2**
  
  - [ ]* 23.4 Write property test for authentication token issuance
    - **Property 17: Authentication Token Issuance**
    - **Validates: Requirements 11.3**
  
  - [ ]* 23.5 Write property test for protected route authorization
    - **Property 18: Protected Route Authorization**
    - **Validates: Requirements 11.4, 11.5**

- [ ] 24. Rate Limiting Implementation
  - [ ] 24.1 Implement rate limiting middleware
    - Add rate limiting to all API routes
    - Configure limits (e.g., 100 requests per minute)
    - Return 429 status when limit exceeded
    - _Requirements: 7.3_
  
  - [ ]* 24.2 Write property test for rate limiting
    - **Property 10: Rate Limiting Enforcement**
    - **Validates: Requirements 7.3**

- [ ] 25. Error Handling and Graceful Degradation
  - [ ]* 25.1 Write property test for graceful error handling
    - **Property 22: Graceful Error Handling**
    - Test GitHub API failures
    - Test AI API failures
    - **Validates: Requirements 4.5, 5.6, 13.5**
  
  - [ ]* 25.2 Write unit tests for error responses
    - Test validation error format
    - Test authentication error format
    - Test rate limit error format
    - Test server error format
    - _Requirements: 7.6_

- [ ] 26. Performance Optimization
  - [ ] 26.1 Implement optimistic UI updates
    - Add optimistic updates for form submissions
    - Show immediate feedback before server response
    - _Requirements: 13.2_
  
  - [ ] 26.2 Implement lazy loading for components
    - Lazy load heavy components
    - Lazy load images
    - _Requirements: 13.4_
  
  - [ ]* 26.3 Write property test for optimistic UI
    - **Property 32: Optimistic UI Updates**
    - **Validates: Requirements 13.2**

- [ ] 27. Final Integration and Polish
  - [ ] 27.1 Wire all components together
    - Ensure all pages are accessible from navigation
    - Ensure all API routes are properly connected
    - Test end-to-end user flows
    - _Requirements: All_
  
  - [ ] 27.2 Add final styling touches
    - Apply glassmorphism effects consistently
    - Add hover transitions and glow effects
    - Ensure consistent spacing and typography
    - _Requirements: 8.1, 8.2, 8.3_
  
  - [ ] 27.3 Verify mobile responsiveness
    - Test all pages on mobile viewport
    - Fix any layout issues
    - _Requirements: 8.4_

- [ ] 28. Final Checkpoint - Complete Application
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at major milestones
- Property tests validate universal correctness properties (minimum 100 iterations each)
- Unit tests validate specific examples and edge cases
- Authentication (Task 23) is optional but recommended for production
- The implementation builds incrementally: infrastructure → services → UI → integration
- All API keys must remain server-side only (never exposed to client)
- Use TypeScript strict mode throughout for type safety
- Follow Next.js 14 App Router conventions (Server Components by default, Client Components when needed)
