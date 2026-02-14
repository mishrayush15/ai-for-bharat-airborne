# Airborne - Design Document

## 1. System Overview

Airborne is a cloud-based, microservices-oriented platform that intelligently processes software errors, aggregates solutions from multiple developer communities, and synthesizes actionable fix guides using AI. The system is designed for high availability, scalability, and cost efficiency.

### 1.1 Design Principles
- **Modularity**: Independent, loosely-coupled services
- **Scalability**: Horizontal scaling for all components
- **Performance**: Aggressive caching and async processing
- **Reliability**: Graceful degradation and fault tolerance
- **Cost Efficiency**: Smart caching to minimize API calls
- **User-Centric**: Fast, intuitive, and accessible interface

## 2. Architecture Overview

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Web    │  │   IDE    │  │  Mobile  │  │   API    │   │
│  │   App    │  │  Plugin  │  │   App    │  │  Client  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────▼────────┐
                    │   API Gateway  │
                    │  (Rate Limit,  │
                    │   Auth, Route) │
                    └───────┬────────┘
                            │
┌───────────────────────────┼────────────────────────────────┐
│                    Backend Services                         │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Frontend   │  │   Backend    │  │   Worker     │    │
│  │   (Next.js)  │  │  (Express)   │  │   Services   │    │
│  └──────────────┘  └──────┬───────┘  └──────┬───────┘    │
│                            │                  │             │
│  ┌────────────────────────┼──────────────────┼──────────┐ │
│  │                        │                  │           │ │
│  │  ┌─────────────────┐  │  ┌──────────────▼────────┐  │ │
│  │  │ Error Processor │◄─┼──┤  Research Orchestrator │  │ │
│  │  │   Service       │  │  │      Service           │  │ │
│  │  └────────┬────────┘  │  └──────────┬─────────────┘  │ │
│  │           │            │             │                │ │
│  │  ┌────────▼────────┐  │  ┌──────────▼─────────────┐  │ │
│  │  │  AI Synthesis   │◄─┼──┤   Platform Adapters    │  │ │
│  │  │    Service      │  │  │  (SO, GitHub, Medium)  │  │ │
│  │  └─────────────────┘  │  └────────────────────────┘  │ │
│  └────────────────────────┼─────────────────────────────┘ │
└───────────────────────────┼────────────────────────────────┘
                            │
┌───────────────────────────┼────────────────────────────────┐
│                    Data Layer                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  PostgreSQL  │  │    Redis     │  │      S3      │    │
│  │  (Primary)   │  │   (Cache)    │  │  (Storage)   │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────┼────────────────────────────────┐
│                  External Services                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   LLM    │  │  Stack   │  │  GitHub  │  │  Other   │  │
│  │   APIs   │  │ Overflow │  │   API    │  │ Platforms│  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

#### Frontend
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **UI Library**: React 18+
- **Styling**: Tailwind CSS
- **State Management**: Zustand / React Query
- **Code Highlighting**: Prism.js / Shiki
- **Forms**: React Hook Form + Zod validation

#### Backend
- **Runtime**: Node.js 20+ LTS
- **Framework**: Express.js
- **Language**: TypeScript
- **API Documentation**: OpenAPI/Swagger
- **Validation**: Zod
- **Authentication**: JWT + Passport.js

#### Data Layer
- **Primary Database**: PostgreSQL 15+
- **Cache**: Redis 7+
- **Object Storage**: AWS S3 / CloudFlare R2
- **Search**: PostgreSQL Full-Text Search (initial)

#### Infrastructure
- **Cloud Provider**: AWS / GCP / Azure
- **Container Orchestration**: Kubernetes / ECS
- **CI/CD**: GitHub Actions
- **Monitoring**: Datadog / New Relic
- **Logging**: ELK Stack / CloudWatch
- **CDN**: CloudFlare

## 3. Detailed Component Design

### 3.1 Frontend Application (Next.js)

#### 3.1.1 Page Structure
```
/app
  ├── (auth)
  │   ├── login
  │   ├── signup
  │   └── reset-password
  ├── (dashboard)
  │   ├── page.tsx              # Dashboard home
  │   ├── history
  │   ├── saved
  │   └── settings
  ├── submit
  │   └── page.tsx              # Error submission
  ├── solution/[id]
  │   └── page.tsx              # Solution detail view
  └── api
      └── [...routes]           # API routes for BFF pattern
```

#### 3.1.2 Key Components
- **ErrorSubmissionForm**: Multi-step form with file upload
- **SolutionCard**: Displays individual solutions with metadata
- **AIFixGuide**: Renders structured AI-generated guide
- **CodeBlock**: Syntax-highlighted code with copy button
- **SearchBar**: Filters and searches saved solutions
- **LoadingStates**: Skeleton loaders for async operations

#### 3.1.3 State Management
- **Global State**: User auth, theme preferences
- **Server State**: React Query for API data caching
- **Form State**: React Hook Form for complex forms
- **URL State**: Search params for filters and pagination

### 3.2 Backend API (Express)

#### 3.2.1 API Structure
```
/api
  ├── /v1
  │   ├── /auth
  │   │   ├── POST /register
  │   │   ├── POST /login
  │   │   ├── POST /refresh
  │   │   └── POST /logout
  │   ├── /errors
  │   │   ├── POST /submit
  │   │   ├── GET /:id
  │   │   ├── GET /history
  │   │   └── DELETE /:id
  │   ├── /solutions
  │   │   ├── GET /:id
  │   │   ├── POST /:id/feedback
  │   │   ├── POST /:id/save
  │   │   └── GET /saved
  │   └── /users
  │       ├── GET /profile
  │       ├── PATCH /profile
  │       └── GET /usage
```

#### 3.2.2 Middleware Stack
1. **Request Logging**: Morgan / Winston
2. **CORS**: Configured for frontend domains
3. **Rate Limiting**: Express-rate-limit
4. **Authentication**: JWT verification
5. **Validation**: Zod schema validation
6. **Error Handling**: Centralized error handler

#### 3.2.3 Core Modules
- **AuthController**: User authentication and authorization
- **ErrorController**: Error submission and retrieval
- **SolutionController**: Solution management
- **UserController**: User profile and settings

### 3.3 Error Processor Service

#### 3.3.1 Responsibilities
- Clean and normalize error logs
- Extract technical signals
- Generate search queries
- Detect duplicate submissions

#### 3.3.2 Processing Pipeline
```typescript
interface ErrorProcessingPipeline {
  input: RawErrorInput;
  stages: [
    LogCleaner,
    SignalExtractor,
    QueryGenerator,
    DuplicateDetector
  ];
  output: ProcessedError;
}
```

#### 3.3.3 Signal Extraction Algorithm

1. **Language Detection**: Regex patterns + ML classifier
2. **Framework Identification**: Import statements, file extensions
3. **Error Type Classification**: Exception names, error codes
4. **Context Extraction**: File paths, line numbers, function names

#### 3.3.4 Query Generation Strategy
- **Primary Query**: Exact error message + language
- **Secondary Query**: Error type + framework
- **Tertiary Query**: Semantic description of problem
- **Fallback Query**: Broader context-based search

### 3.4 Research Orchestrator Service

#### 3.4.1 Responsibilities
- Coordinate multi-platform searches
- Manage API rate limits
- Aggregate and deduplicate results
- Score and rank solutions

#### 3.4.2 Platform Adapters

```typescript
interface PlatformAdapter {
  search(query: string): Promise<SearchResult[]>;
  fetchContent(url: string): Promise<Content>;
  rateLimit: RateLimiter;
  authenticate(): Promise<void>;
}

class StackOverflowAdapter implements PlatformAdapter { }
class GitHubAdapter implements PlatformAdapter { }
class MediumAdapter implements PlatformAdapter { }
```

#### 3.4.3 Search Orchestration Flow
1. Receive processed error and queries
2. Dispatch parallel searches to all platforms
3. Apply timeout (30s per platform)
4. Collect results with metadata
5. Deduplicate across platforms
6. Score and rank results
7. Return top N results (configurable, default: 20)

#### 3.4.4 Ranking Algorithm
```typescript
score = (
  relevanceScore * 0.4 +
  communityScore * 0.3 +
  recencyScore * 0.2 +
  qualityScore * 0.1
)

relevanceScore = cosineSimilarity(query, result)
communityScore = normalize(upvotes, views, acceptedAnswer)
recencyScore = exponentialDecay(age, halfLife=365days)
qualityScore = hasCode ? 1.0 : 0.5
```

### 3.5 AI Synthesis Service

#### 3.5.1 Responsibilities
- Analyze multiple solutions
- Identify patterns and consensus
- Generate structured fix guides
- Explain root causes

#### 3.5.2 LLM Integration Architecture
```typescript
interface LLMProvider {
  name: string;
  generateCompletion(prompt: string, options: LLMOptions): Promise<string>;
  estimateCost(tokens: number): number;
}

class OpenAIProvider implements LLMProvider { }
class AnthropicProvider implements LLMProvider { }
class LLMRouter {
  selectProvider(complexity: number, budget: number): LLMProvider;
}
```

#### 3.5.3 Prompt Engineering Strategy
```
System Prompt:
- Role: Expert software engineer and technical writer
- Task: Synthesize debugging solutions
- Constraints: Accurate, concise, educational

User Prompt Template:
- Original error context
- Top N community solutions
- Extracted code snippets
- Metadata (votes, dates, sources)

Output Format:
- Structured JSON with sections
- Step-by-step instructions
- Code examples
- Explanations
```

#### 3.5.4 Synthesis Pipeline
1. **Preprocessing**: Clean and format input data
2. **Token Optimization**: Truncate low-value content
3. **LLM Call**: Generate synthesis with retries
4. **Post-processing**: Parse and validate output
5. **Quality Check**: Ensure completeness
6. **Caching**: Store result for reuse

### 3.6 Database Schema

#### 3.6.1 Core Tables

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  tier VARCHAR(50) DEFAULT 'free',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Error Submissions
CREATE TABLE error_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  raw_input TEXT NOT NULL,
  processed_data JSONB,
  language VARCHAR(50),
  framework VARCHAR(100),
  error_type VARCHAR(100),
  status VARCHAR(50) DEFAULT 'processing',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_error_submissions_user ON error_submissions(user_id);
CREATE INDEX idx_error_submissions_language ON error_submissions(language);
CREATE INDEX idx_error_submissions_created ON error_submissions(created_at DESC);

-- Solutions
CREATE TABLE solutions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  error_submission_id UUID REFERENCES error_submissions(id) ON DELETE CASCADE,
  ai_guide JSONB NOT NULL,
  sources JSONB NOT NULL,
  confidence_score DECIMAL(3,2),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Community Results (cached)
CREATE TABLE community_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  query_hash VARCHAR(64) UNIQUE NOT NULL,
  platform VARCHAR(50) NOT NULL,
  results JSONB NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_community_results_query ON community_results(query_hash);
CREATE INDEX idx_community_results_expires ON community_results(expires_at);

-- User Feedback
CREATE TABLE solution_feedback (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  solution_id UUID REFERENCES solutions(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  rating INTEGER CHECK (rating BETWEEN 1 AND 5),
  helpful BOOLEAN,
  comment TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Saved Solutions
CREATE TABLE saved_solutions (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  solution_id UUID REFERENCES solutions(id) ON DELETE CASCADE,
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (user_id, solution_id)
);

-- API Keys
CREATE TABLE api_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  key_hash VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  last_used_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP
);

-- Usage Tracking
CREATE TABLE usage_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  action VARCHAR(100) NOT NULL,
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_usage_logs_user_created ON usage_logs(user_id, created_at DESC);
```

#### 3.6.2 Redis Cache Structure
```
# Query results cache
cache:query:{hash} -> JSON (TTL: 7 days)

# User session
session:{userId} -> JSON (TTL: 24 hours)

# Rate limiting
ratelimit:{userId}:{endpoint} -> counter (TTL: 1 hour)

# Processing queue
queue:errors -> List of error IDs

# LLM response cache
cache:llm:{hash} -> JSON (TTL: 30 days)
```

## 4. Data Flow Diagrams

### 4.1 Error Submission Flow
```
User submits error
  ↓
Frontend validates input
  ↓
POST /api/v1/errors/submit
  ↓
Backend creates error_submission record (status: pending)
  ↓
Enqueue to processing queue
  ↓
Return submission ID to user
  ↓
[Async Processing]
  ↓
Error Processor Service picks up job
  ↓
Clean logs → Extract signals → Generate queries
  ↓
Update error_submission (status: researching)
  ↓
Research Orchestrator dispatches searches
  ↓
Platform Adapters fetch results in parallel
  ↓
Check cache first (Redis)
  ↓
If cache miss, call external APIs
  ↓
Store results in cache
  ↓
Aggregate, deduplicate, rank results
  ↓
Update error_submission (status: synthesizing)
  ↓
AI Synthesis Service receives top results
  ↓
Check LLM cache
  ↓
If cache miss, call LLM API
  ↓
Generate structured fix guide
  ↓
Create solution record
  ↓
Update error_submission (status: completed)
  ↓
Notify user (WebSocket/polling)
  ↓
User views solution
```

### 4.2 Solution Retrieval Flow
```
User requests solution
  ↓
GET /api/v1/solutions/:id
  ↓
Check authorization
  ↓
Query database for solution
  ↓
Check Redis cache
  ↓
If cache hit, return cached data
  ↓
If cache miss, fetch from PostgreSQL
  ↓
Populate cache
  ↓
Return solution with sources
  ↓
Frontend renders solution cards + AI guide
```

## 5. API Design

### 5.1 Error Submission API

```typescript
POST /api/v1/errors/submit

Request:
{
  "error": string,              // Required: error text or log
  "context"?: {
    "language"?: string,
    "framework"?: string,
    "environment"?: string
  },
  "metadata"?: {
    "ide"?: string,
    "os"?: string
  }
}

Response (202 Accepted):
{
  "submissionId": string,
  "status": "pending",
  "estimatedTime": number,      // seconds
  "pollUrl": string
}
```

### 5.2 Solution Retrieval API

```typescript
GET /api/v1/solutions/:id

Response (200 OK):
{
  "id": string,
  "submissionId": string,
  "aiGuide": {
    "summary": string,
    "rootCause": string,
    "steps": Array<{
      "order": number,
      "title": string,
      "description": string,
      "code"?: string,
      "language"?: string
    }>,
    "verification": string,
    "prevention": string,
    "relatedIssues": string[]
  },
  "sources": Array<{
    "platform": string,
    "title": string,
    "url": string,
    "relevanceScore": number,
    "communityScore": number,
    "snippet": string,
    "metadata": {
      "votes": number,
      "views": number,
      "date": string,
      "accepted": boolean
    }
  }>,
  "confidenceScore": number,
  "createdAt": string
}
```

### 5.3 Feedback API

```typescript
POST /api/v1/solutions/:id/feedback

Request:
{
  "rating": number,             // 1-5
  "helpful": boolean,
  "comment"?: string
}

Response (201 Created):
{
  "success": true,
  "feedbackId": string
}
```

## 6. Security Design

### 6.1 Authentication Flow
1. User registers/logs in
2. Server generates JWT with claims (userId, tier, exp)
3. Client stores JWT in httpOnly cookie
4. Client includes JWT in Authorization header
5. Server validates JWT on each request
6. Refresh token rotation for extended sessions

### 6.2 Authorization Model
- **Role-Based Access Control (RBAC)**
  - Roles: free, pro, team, enterprise, admin
  - Permissions: submit_error, view_solution, api_access, team_share

### 6.3 Data Protection
- **At Rest**: AES-256 encryption for sensitive data
- **In Transit**: TLS 1.3 for all communications
- **PII Handling**: Automatic redaction in logs
- **API Keys**: Hashed with bcrypt, never stored plain

### 6.4 Rate Limiting Strategy
```typescript
// Per-user limits
const rateLimits = {
  free: {
    submissions: { max: 10, window: '30d' },
    api: { max: 100, window: '1h' }
  },
  pro: {
    submissions: { max: 500, window: '30d' },
    api: { max: 1000, window: '1h' }
  },
  team: {
    submissions: { max: -1 },  // unlimited
    api: { max: 5000, window: '1h' }
  }
};
```

### 6.5 Input Validation
- **Sanitization**: Remove scripts, SQL injection attempts
- **Size Limits**: Max 50KB per error submission
- **Format Validation**: Zod schemas for all inputs
- **Content Security Policy**: Strict CSP headers

## 7. Performance Optimization

### 7.1 Caching Strategy
