# Design Document: Auto Media AI Platform

## Overview

The Auto Media AI Platform is a cloud-native, microservices-based system that automates the entire content creation and publishing lifecycle. The architecture follows a modular design with independent, scalable components communicating through well-defined interfaces. The system integrates with external AI services (Seedance 2.0 for media generation) and social media platforms (Instagram Graph API) while orchestrating complex workflows through n8n.

The platform operates as an event-driven pipeline where each stage produces outputs consumed by the next stage, enabling full automation from user input to published content.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Interface] --> API[API Gateway]
    API --> Auth[Authentication Service]
    API --> ScriptGen[Script Generator Service]
    API --> AvatarMgr[Avatar Manager Service]
    API --> Pipeline[Pipeline Orchestrator]
    
    ScriptGen --> LLM[LLM Service]
    AvatarMgr --> AvatarStore[(Avatar Storage)]
    
    Pipeline --> MediaGen[Media Generator Service]
    Pipeline --> WorkflowOrch[n8n Workflow Orchestrator]
    
    MediaGen --> Seedance[Seedance 2.0 API]
    MediaGen --> MediaStore[(Media Storage)]
    
    WorkflowOrch --> Publisher[Publisher Service]
    Publisher --> Instagram[Instagram Graph API]
    Publisher --> PlatformRegistry[Platform Registry]
    
    subgraph "Core Services"
        ScriptGen
        AvatarMgr
        MediaGen
        Publisher
    end
    
    subgraph "External Services"
        Seedance
        Instagram
        LLM
    end
    
    subgraph "Data Layer"
        AvatarStore
        MediaStore
        UserDB[(User Database)]
        ConfigDB[(Configuration Database)]
    end
    
    Auth --> UserDB
    Pipeline --> ConfigDB
```

### Component Responsibilities

1. **API Gateway**: Entry point for all client requests, handles routing and rate limiting
2. **Authentication Service**: Manages user authentication, authorization, and session management
3. **Script Generator Service**: Interfaces with LLM to generate content scripts based on user context
4. **Avatar Manager Service**: Handles one-time avatar generation, storage, and retrieval
5. **Pipeline Orchestrator**: Coordinates end-to-end workflow execution across all services
6. **Media Generator Service**: Interfaces with Seedance 2.0 for AI media creation
7. **n8n Workflow Orchestrator**: Manages workflow definitions, execution, and monitoring
8. **Publisher Service**: Handles platform-specific publishing logic and API integration
9. **Platform Registry**: Maintains configuration for supported publishing platforms

### Scalability Strategy

Each service is independently deployable and scalable:
- **Horizontal scaling**: Services scale based on load (Kubernetes HPA)
- **Async processing**: Heavy operations (media generation) use message queues
- **Caching**: Avatar and user preference data cached in Redis
- **CDN**: Generated media served through CDN for fast delivery
- **Database sharding**: User data partitioned by user ID for scale

## Components and Interfaces

### 1. Script Generator Service

**Purpose**: Generate high-quality, platform-optimized content scripts using LLM

**Interface**:
```typescript
interface ScriptGeneratorService {
  generateScript(request: ScriptRequest): Promise<ScriptResponse>
  validateContext(context: ContentContext): ValidationResult
}

interface ScriptRequest {
  userId: string
  context: ContentContext
  preferences?: ScriptPreferences
}

interface ContentContext {
  topic: string
  niche: string
  targetAudience: string
  tone: string
  targetPlatform: Platform
}

interface ScriptPreferences {
  length?: number
  includeHook?: boolean
  includeCTA?: boolean
  ctaType?: string
}

interface ScriptResponse {
  scriptId: string
  content: string
  hook: string
  structure: ScriptStructure
  cta: string
  metadata: ScriptMetadata
}

interface ScriptStructure {
  sections: Section[]
  estimatedDuration: number
}

interface Section {
  type: 'hook' | 'intro' | 'body' | 'conclusion' | 'cta'
  content: string
  timing: number
}
```

**Implementation Notes**:
- Uses prompt engineering to structure LLM requests
- Implements retry logic for LLM API failures
- Validates generated scripts against platform constraints (length, format)
- Caches common script templates for performance

### 2. Avatar Manager Service

**Purpose**: Manage persistent AI avatars with one avatar per user

**Interface**:
```typescript
interface AvatarManagerService {
  generateAvatar(userId: string, preferences: AvatarPreferences): Promise<Avatar>
  getAvatar(userId: string): Promise<Avatar>
  hasAvatar(userId: string): Promise<boolean>
  updateAvatarVersion(userId: string, version: AvatarVersion): Promise<Avatar>
  deleteAvatar(userId: string): Promise<void>
}

interface AvatarPreferences {
  style?: string
  gender?: string
  age?: string
  ethnicity?: string
  customAttributes?: Record<string, any>
}

interface Avatar {
  avatarId: string
  userId: string
  imageUrl: string
  modelData: string  // Reference to 3D model or AI model parameters
  version: number
  createdAt: Date
  metadata: AvatarMetadata
}

interface AvatarMetadata {
  style: string
  attributes: Record<string, any>
  generationModel: string
}

interface AvatarVersion {
  versionNumber: number
  changes: string
  imageUrl: string
  modelData: string
}
```

**Implementation Notes**:
- Enforces one-avatar-per-user constraint at database level (unique constraint on userId)
- Stores avatar model data in object storage (S3/GCS)
- Maintains version history in separate table for optional versioning
- Implements lazy loading for avatar retrieval
- Uses database transactions to prevent race conditions during generation

### 3. Media Generator Service

**Purpose**: Interface with Seedance 2.0 to generate AI-powered media

**Interface**:
```typescript
interface MediaGeneratorService {
  generateMedia(request: MediaRequest): Promise<MediaResponse>
  getMediaStatus(jobId: string): Promise<MediaStatus>
  validateInputs(script: string, avatar: Avatar): ValidationResult
}

interface MediaRequest {
  userId: string
  scriptId: string
  script: string
  avatar: Avatar
  platform: Platform
  options?: MediaOptions
}

interface MediaOptions {
  resolution?: string
  duration?: number
  aspectRatio?: string
  includeSubtitles?: boolean
  backgroundMusic?: boolean
}

interface MediaResponse {
  mediaId: string
  jobId: string
  status: 'pending' | 'processing' | 'completed' | 'failed'
  estimatedCompletion?: Date
}

interface MediaStatus {
  jobId: string
  status: 'pending' | 'processing' | 'completed' | 'failed'
  progress: number
  mediaUrl?: string
  error?: string
}

interface GeneratedMedia {
  mediaId: string
  userId: string
  scriptId: string
  videoUrl: string
  thumbnailUrl: string
  duration: number
  format: string
  resolution: string
  fileSize: number
  createdAt: Date
  metadata: MediaMetadata
}

interface MediaMetadata {
  platform: Platform
  hasVoiceover: boolean
  hasSubtitles: boolean
  aspectRatio: string
}
```

**Implementation Notes**:
- Implements async job pattern for long-running Seedance operations
- Uses webhook callbacks from Seedance for status updates
- Stores generated media in object storage with CDN distribution
- Implements exponential backoff for Seedance API retries
- Validates media format compatibility before returning to pipeline

### 4. Pipeline Orchestrator

**Purpose**: Coordinate end-to-end workflow execution across all services

**Interface**:
```typescript
interface PipelineOrchestrator {
  startPipeline(request: PipelineRequest): Promise<PipelineExecution>
  getPipelineStatus(executionId: string): Promise<PipelineStatus>
  cancelPipeline(executionId: string): Promise<void>
  retryFailedStage(executionId: string, stage: PipelineStage): Promise<void>
}

interface PipelineRequest {
  userId: string
  context: ContentContext
  publishConfig: PublishConfiguration
}

interface PublishConfiguration {
  platforms: Platform[]
  scheduledTime?: Date
  caption?: string
  tags?: string[]
}

interface PipelineExecution {
  executionId: string
  userId: string
  status: 'running' | 'completed' | 'failed' | 'cancelled'
  currentStage: PipelineStage
  stages: StageExecution[]
  createdAt: Date
  completedAt?: Date
}

interface StageExecution {
  stage: PipelineStage
  status: 'pending' | 'running' | 'completed' | 'failed' | 'skipped'
  startedAt?: Date
  completedAt?: Date
  output?: any
  error?: string
}

type PipelineStage = 
  | 'script_generation'
  | 'avatar_retrieval'
  | 'media_generation'
  | 'workflow_processing'
  | 'publishing'

interface PipelineStatus {
  executionId: string
  status: string
  progress: number
  currentStage: PipelineStage
  stages: StageExecution[]
  error?: string
}
```

**Implementation Notes**:
- Implements saga pattern for distributed transaction management
- Uses state machine to track pipeline progression
- Stores execution state in database for recovery after failures
- Implements compensation logic for rollback on failures
- Emits events at each stage for monitoring and observability

### 5. Workflow Orchestrator (n8n Integration)

**Purpose**: Execute configurable workflows for media processing and publishing

**Interface**:
```typescript
interface WorkflowOrchestratorService {
  executeWorkflow(workflowId: string, input: WorkflowInput): Promise<WorkflowExecution>
  getWorkflowStatus(executionId: string): Promise<WorkflowStatus>
  registerWorkflow(definition: WorkflowDefinition): Promise<string>
  updateWorkflow(workflowId: string, definition: WorkflowDefinition): Promise<void>
}

interface WorkflowInput {
  mediaId: string
  mediaUrl: string
  platform: Platform
  metadata: Record<string, any>
}

interface WorkflowExecution {
  executionId: string
  workflowId: string
  status: 'running' | 'completed' | 'failed'
  startedAt: Date
  completedAt?: Date
}

interface WorkflowStatus {
  executionId: string
  status: string
  currentNode: string
  output?: any
  error?: string
}

interface WorkflowDefinition {
  name: string
  description: string
  trigger: WorkflowTrigger
  nodes: WorkflowNode[]
}

interface WorkflowTrigger {
  type: 'webhook' | 'schedule' | 'event'
  config: Record<string, any>
}

interface WorkflowNode {
  id: string
  type: string
  parameters: Record<string, any>
  position: [number, number]
}
```

**Implementation Notes**:
- n8n runs as separate service with REST API integration
- Workflows defined in n8n UI and registered via API
- Standard workflows: format conversion, metadata attachment, platform optimization
- Uses n8n webhooks to trigger workflows from Pipeline Orchestrator
- Implements error handling and retry logic within n8n workflows

### 6. Publisher Service

**Purpose**: Handle platform-specific publishing with extensible platform support

**Interface**:
```typescript
interface PublisherService {
  publish(request: PublishRequest): Promise<PublishResult>
  schedulePublish(request: ScheduledPublishRequest): Promise<ScheduleResult>
  cancelScheduled(scheduleId: string): Promise<void>
  getPublishStatus(publishId: string): Promise<PublishStatus>
  registerPlatform(platform: PlatformIntegration): Promise<void>
}

interface PublishRequest {
  userId: string
  mediaId: string
  mediaUrl: string
  platform: Platform
  caption?: string
  metadata?: PublishMetadata
}

interface PublishMetadata {
  tags?: string[]
  location?: string
  mentions?: string[]
  customFields?: Record<string, any>
}

interface ScheduledPublishRequest extends PublishRequest {
  scheduledTime: Date
}

interface PublishResult {
  publishId: string
  platform: Platform
  platformPostId: string
  publishedAt: Date
  postUrl: string
}

interface ScheduleResult {
  scheduleId: string
  scheduledTime: Date
  status: 'scheduled'
}

interface PublishStatus {
  publishId: string
  status: 'scheduled' | 'publishing' | 'published' | 'failed'
  platform: Platform
  platformPostId?: string
  error?: string
}

type Platform = 'instagram' | 'tiktok' | 'youtube' | 'facebook' | 'twitter'

interface PlatformIntegration {
  platform: Platform
  apiEndpoint: string
  authType: 'oauth' | 'api_key'
  formatRequirements: FormatRequirements
  publishHandler: PlatformPublisher
}

interface FormatRequirements {
  supportedFormats: string[]
  maxFileSize: number
  aspectRatios: string[]
  maxDuration?: number
  maxCaptionLength?: number
}

interface PlatformPublisher {
  publish(request: PublishRequest, credentials: PlatformCredentials): Promise<PublishResult>
  validate(media: GeneratedMedia): ValidationResult
}
```

**Implementation Notes**:
- Uses strategy pattern for platform-specific publishing logic
- Instagram implementation uses Graph API with OAuth 2.0
- Scheduled publishing uses job queue (Bull/BullMQ) with Redis
- Implements platform-specific validation before upload
- Stores platform credentials encrypted in database
- Uses circuit breaker pattern for external API calls

### 7. Authentication Service

**Purpose**: Manage user authentication, authorization, and API credentials

**Interface**:
```typescript
interface AuthenticationService {
  register(user: UserRegistration): Promise<User>
  login(credentials: LoginCredentials): Promise<AuthToken>
  refreshToken(refreshToken: string): Promise<AuthToken>
  logout(userId: string): Promise<void>
  storePlatformCredentials(userId: string, platform: Platform, credentials: PlatformCredentials): Promise<void>
  getPlatformCredentials(userId: string, platform: Platform): Promise<PlatformCredentials>
}

interface UserRegistration {
  email: string
  password: string
  profile: UserProfile
}

interface UserProfile {
  name: string
  niche?: string
  targetAudience?: string
  preferredTone?: string
  targetPlatforms?: Platform[]
}

interface LoginCredentials {
  email: string
  password: string
}

interface AuthToken {
  accessToken: string
  refreshToken: string
  expiresIn: number
}

interface User {
  userId: string
  email: string
  profile: UserProfile
  createdAt: Date
  onboardingComplete: boolean
}

interface PlatformCredentials {
  platform: Platform
  accessToken: string
  refreshToken?: string
  expiresAt?: Date
  scope?: string[]
}
```

**Implementation Notes**:
- Uses JWT for access tokens with short expiration (15 minutes)
- Refresh tokens stored in database with longer expiration (30 days)
- Passwords hashed with bcrypt (cost factor 12)
- Platform credentials encrypted at rest using AES-256
- Implements OAuth 2.0 flow for Instagram and other platforms
- Rate limiting per user to prevent abuse

## Data Models

### User Model

```typescript
interface User {
  userId: string              // Primary key (UUID)
  email: string               // Unique, indexed
  passwordHash: string
  profile: UserProfile
  preferences: UserPreferences
  onboardingComplete: boolean
  createdAt: Date
  updatedAt: Date
}

interface UserPreferences {
  defaultNiche?: string
  defaultAudience?: string
  defaultTone?: string
  defaultPlatforms?: Platform[]
  notificationChannels?: string[]
  storageQuota?: number
}
```

### Avatar Model

```typescript
interface Avatar {
  avatarId: string           // Primary key (UUID)
  userId: string             // Foreign key, unique constraint
  imageUrl: string
  modelDataUrl: string       // S3/GCS URL to model file
  currentVersion: number
  createdAt: Date
  updatedAt: Date
  metadata: AvatarMetadata
}

interface AvatarVersion {
  versionId: string          // Primary key (UUID)
  avatarId: string           // Foreign key
  versionNumber: number
  imageUrl: string
  modelDataUrl: string
  changes: string
  createdAt: Date
}
```

### Script Model

```typescript
interface Script {
  scriptId: string           // Primary key (UUID)
  userId: string             // Foreign key, indexed
  content: string
  hook: string
  structure: ScriptStructure
  cta: string
  context: ContentContext
  createdAt: Date
  metadata: ScriptMetadata
}
```

### Media Model

```typescript
interface Media {
  mediaId: string            // Primary key (UUID)
  userId: string             // Foreign key, indexed
  scriptId: string           // Foreign key
  videoUrl: string
  thumbnailUrl: string
  duration: number
  format: string
  resolution: string
  fileSize: number
  status: 'processing' | 'ready' | 'failed'
  createdAt: Date
  metadata: MediaMetadata
}
```

### Publication Model

```typescript
interface Publication {
  publishId: string          // Primary key (UUID)
  userId: string             // Foreign key, indexed
  mediaId: string            // Foreign key
  platform: Platform
  platformPostId?: string
  status: 'scheduled' | 'publishing' | 'published' | 'failed'
  scheduledTime?: Date
  publishedAt?: Date
  caption?: string
  metadata?: PublishMetadata
  error?: string
  createdAt: Date
  updatedAt: Date
}
```

### Pipeline Execution Model

```typescript
interface PipelineExecution {
  executionId: string        // Primary key (UUID)
  userId: string             // Foreign key, indexed
  status: 'running' | 'completed' | 'failed' | 'cancelled'
  currentStage: PipelineStage
  stageData: Record<PipelineStage, StageExecution>
  createdAt: Date
  completedAt?: Date
  error?: string
}
```

### Database Schema Relationships

```mermaid
erDiagram
    User ||--o| Avatar : has
    User ||--o{ Script : creates
    User ||--o{ Media : owns
    User ||--o{ Publication : publishes
    User ||--o{ PipelineExecution : initiates
    User ||--o{ PlatformCredentials : stores
    
    Avatar ||--o{ AvatarVersion : versions
    
    Script ||--o{ Media : generates
    Media ||--o{ Publication : published_as
    
    PipelineExecution ||--o{ StageExecution : contains
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

