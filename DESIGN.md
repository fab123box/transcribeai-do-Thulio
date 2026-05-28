# TranscribeAI Design Document

## Overview

TranscribeAI is a scalable audio/video transcription service that leverages AI models to produce high-quality transcriptions. The system uses Whisper for speech-to-text conversion and Gemma3 for post-processing and sanitization of transcription outputs.

## Architecture

### High-Level Architecture

```
User → Website (Leptos/Rust) → File Storage + Database (PostgreSQL)
                                      ↓
                          Transcription Scheduler
                                      ↓
                      [  Transcription Processor Pool  ]
                        [  Python + Whisper + Gemma3  ]
                                      ↓
                            Database (PostgreSQL)
```

### Components

#### 1. Website (Leptos/Rust)
- **Technology**: Leptos (Rust full-stack framework).
- **Authentication**: Auth0 for user management.
- **Responsibilities**:
  - Auth0 integration for login/signup flows.
  - JWT token validation and user session management.
  - File upload interface with drag-and-drop support.
  - Progress tracking and real-time status updates.
  - Display and download of completed transcriptions.
  - User dashboard for managing transcription jobs.
- **Key Features**:
  - WebAssembly-based reactive UI.
  - Server-side rendering (SSR) for initial page loads.
  - Auth0 Universal Login with social providers (Google, GitHub).
  - JWT-based authorization for API requests.
  - WebSocket connections for real-time job status updates.
  - Direct file upload to storage with pre-signed URLs.

#### 2. File Storage
- **Purpose**: Store uploaded audio/video files before and during processing.
- **Implementation Options**:
  - Object storage (S3-compatible: AWS S3, MinIO, Cloudflare R2).
  - Local filesystem for development.
- **Structure**:
  - Organized by user ID and job ID.
  - Retention policy for processed files.
  - Metadata stored in PostgreSQL database.

#### 3. Database (PostgreSQL)
- **Purpose**: Store job metadata, user data, and transcription results.
- **Key Tables** (see schema section below):
  - `users`: User accounts and authentication.
  - `transcription_jobs`: Job metadata, status, and configuration.
  - `transcriptions`: Final transcription text and metadata.
  - `job_events`: Audit log of job state changes.

#### 4. Transcription Scheduler
- **Technology**: Rust or Python service.
- **Responsibilities**:
  - Poll for new transcription jobs.
  - Distribute jobs to available processors.
  - Monitor processor health.
  - Handle job retries and failure recovery.
  - Rate limiting and quota management.
- **Implementation**:
  - Job queue using PostgreSQL (SKIP LOCKED pattern) or Redis.
  - Dead letter queue for failed jobs.
  - Priority queue support for premium users.

#### 5. Transcription Processor (Worker Pool)
- **Technology**: Python.
- **AI Models**:
  - **Whisper**: OpenAI's speech-to-text model.
    - Support for multiple model sizes (tiny, base, small, medium, large).
    - Language detection and multilingual support.
  - **Gemma3**: Google's language model for post-processing.
    - Sanitize and correct transcription errors.
    - Punctuation and capitalization refinement.
    - Remove hallucinations and artifacts.
- **Responsibilities**:
  - Fetch jobs from scheduler.
  - Download audio/video files from storage.
  - Pre-process media (format conversion, audio extraction).
  - Run Whisper transcription.
  - Post-process with Gemma3.
  - Store results in database.
  - Update job status and progress.
- **Architecture**:
  - Horizontally scalable worker instances.
  - GPU support for faster processing.
  - Configurable batch size and concurrency.

## Data Flow

### Transcription Workflow

1. **Upload Phase**:
   - User uploads audio/video file through website.
   - File is stored in file storage with unique ID.
   - Job record created in database with status `pending`.
   - User receives job ID for tracking.

2. **Scheduling Phase**:
   - Scheduler detects new job in `pending` status.
   - Job is queued and marked as `queued`.
   - Scheduler assigns job to available processor.

3. **Processing Phase**:
   - Processor updates job status to `processing`.
   - File downloaded from storage.
   - Audio extraction and pre-processing (if video).
   - Whisper transcription with progress updates.
   - Gemma3 post-processing and sanitization.
   - Results stored in database.
   - Job status updated to `completed`.

4. **Completion Phase**:
   - User notified of completion (WebSocket/email).
   - Transcription available for viewing/download.
   - Original file archived or deleted based on retention policy.

### Error Handling

- **Transient Failures**: Automatic retry with exponential backoff.
- **Permanent Failures**: Job marked as `failed` with error details.
- **Processor Failures**: Job returned to queue for reassignment.
- **Storage Failures**: Retry with circuit breaker pattern.

## Database Schema

### Users Table (Auth0 Sync)
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    auth0_user_id VARCHAR(255) UNIQUE NOT NULL, -- Auth0 user ID (e.g., "auth0|123456").
    email VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    picture_url TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    last_login_at TIMESTAMP
);

CREATE INDEX idx_users_auth0_id ON users(auth0_user_id);
CREATE INDEX idx_users_email ON users(email);
```

**Note**: User authentication is handled entirely by Auth0. This table stores a local copy of user data for:
- Foreign key relationships with transcription jobs.
- Quick user lookups without Auth0 API calls.
- User metadata and preferences.
- Audit trails and analytics.

### Transcription Jobs Table
```sql
CREATE TABLE transcription_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    file_name VARCHAR(500) NOT NULL,
    file_size BIGINT NOT NULL,
    file_storage_path TEXT NOT NULL,
    status VARCHAR(50) NOT NULL, -- pending, queued, processing, completed, failed.
    progress INTEGER DEFAULT 0, -- 0-100.
    whisper_model VARCHAR(50), -- tiny, base, small, medium, large.
    language VARCHAR(10), -- detected or specified language code.
    error_message TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    assigned_processor_id VARCHAR(100),
    retry_count INTEGER DEFAULT 0
);

CREATE INDEX idx_jobs_status ON transcription_jobs(status);
CREATE INDEX idx_jobs_user ON transcription_jobs(user_id);
```

### Transcriptions Table
```sql
CREATE TABLE transcriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL REFERENCES transcription_jobs(id),
    raw_text TEXT NOT NULL, -- Original Whisper output.
    sanitized_text TEXT NOT NULL, -- Gemma3 processed output.
    language VARCHAR(10),
    duration_seconds NUMERIC(10, 2),
    word_count INTEGER,
    confidence_score NUMERIC(3, 2), -- Average confidence from Whisper.
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_transcriptions_job ON transcriptions(job_id);
```

### Job Events Table (Audit Log)
```sql
CREATE TABLE job_events (
    id BIGSERIAL PRIMARY KEY,
    job_id UUID NOT NULL REFERENCES transcription_jobs(id),
    event_type VARCHAR(50) NOT NULL, -- created, queued, assigned, processing, completed, failed, retried.
    processor_id VARCHAR(100),
    details JSONB,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_events_job ON job_events(job_id);
CREATE INDEX idx_events_created ON job_events(created_at);
```

## API Design

### REST Endpoints (Website Backend)

All API endpoints (except health checks) require authentication via JWT token in the `Authorization: Bearer <token>` header.

#### Authentication (Auth0)
- **Login/Signup**: Handled by Auth0 Universal Login (redirect flow).
- **Logout**: Clear local session, redirect to Auth0 logout endpoint.
- `POST /api/auth/callback` - Auth0 callback handler (exchanges code for token).
- `GET /api/auth/user` - Get current user info from JWT.
- `POST /api/auth/sync` - Sync user data from Auth0 to local database (called on first login).

#### Transcription Jobs
- `POST /api/jobs` - Create new transcription job.
  - Returns pre-signed upload URL for file.
- `GET /api/jobs` - List user's jobs with pagination.
- `GET /api/jobs/{id}` - Get job details and status.
- `GET /api/jobs/{id}/transcription` - Get transcription result.
- `DELETE /api/jobs/{id}` - Cancel/delete job.

#### WebSocket Endpoints
- `WS /api/ws/jobs/{id}` - Real-time job status updates.

### Internal APIs (Scheduler <-> Processor)

#### Job Queue Interface
- Processors poll scheduler or scheduler pushes to processors.
- Heartbeat mechanism for processor health monitoring.
- Job claim and release operations.

## Auth0 Integration

### Overview
Auth0 handles all authentication concerns including:
- User registration and login.
- Password management and reset.
- Email verification.
- Multi-factor authentication (MFA).
- Social login providers (Google, GitHub, Microsoft).
- Session management and token refresh.

### Authentication Flow

#### 1. Login Flow (Authorization Code Flow with PKCE)
```
User → Leptos Frontend → Auth0 Universal Login
                                  ↓
                          User authenticates
                                  ↓
                      Auth0 redirects to /callback
                                  ↓
                Leptos Backend exchanges code for tokens
                                  ↓
                Store tokens securely (httpOnly cookies)
                                  ↓
                  Sync user to local database (if new)
                                  ↓
                       Return user to application
```

#### 2. API Request Flow
```
Frontend → Include JWT in Authorization header → Backend
                                                    ↓
                                         Validate JWT signature
                                                    ↓
                                    Extract user claims (sub, email)
                                                    ↓
                                     Look up user in local database
                                                    ↓
                                    Process request with user context
```

### Implementation Details

#### Frontend (Leptos WASM)
```rust
// Auth0 configuration.
struct Auth0Config {
    domain: String,       // e.g., "transcribeai.auth0.com".
    client_id: String,    // Auth0 Application Client ID.
    audience: String,     // API identifier.
    redirect_uri: String, // e.g., "https://transcribeai.com/callback".
    scope: String,        // "openid profile email".
}

// Login: Redirect to Auth0.
fn login() {
    let auth_url = format!(
        "https://{}/authorize?response_type=code&client_id={}&redirect_uri={}&scope={}&audience={}",
        config.domain, config.client_id, config.redirect_uri, config.scope, config.audience
    );
    // Redirect user to auth_url.
}

// Callback: Exchange code for tokens.
async fn handle_callback(code: String) {
    // Call backend /api/auth/callback with code.
    // Backend exchanges code for access_token and id_token.
    // Store tokens in httpOnly cookies.
}
```

#### Backend (Leptos Server)
```rust
use jsonwebtoken::{decode, decode_header, DecodingKey, Validation, Algorithm};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Claims {
    sub: String, // Auth0 user ID.
    email: String,
    name: Option<String>,
    picture: Option<String>,
    exp: usize,
    iat: usize,
}

// JWT validation middleware.
async fn validate_jwt(token: &str) -> Result<Claims, Error> {
    // Fetch JWKS from Auth0.
    let jwks_url = format!("https://{}/.well-known/jwks.json", auth0_domain);

    // Decode JWT header to get kid (key ID).
    let header = decode_header(token)?;

    // Find matching key in JWKS.
    let jwk = find_jwk(&jwks_url, &header.kid.unwrap()).await?;

    // Validate JWT.
    let mut validation = Validation::new(Algorithm::RS256);
    validation.set_audience(&[api_audience]);
    validation.set_issuer(&[format!("https://{}/", auth0_domain)]);

    let token_data = decode::<Claims>(
        token,
        &DecodingKey::from_jwk(&jwk)?,
        &validation,
    )?;

    Ok(token_data.claims)
}

// User sync on first login.
async fn sync_user_from_auth0(claims: &Claims, db: &PgPool) -> Result<User, Error> {
    // Check if user exists.
    let user = sqlx::query_as::<_, User>(
        "SELECT * FROM users WHERE auth0_user_id = $1"
    )
    .bind(&claims.sub)
    .fetch_optional(db)
    .await?;

    match user {
        Some(mut user) => {
            // Update user info.
            user.email = claims.email.clone();
            user.name = claims.name.clone();
            user.picture_url = claims.picture.clone();
            user.last_login_at = Some(Utc::now());
            sqlx::query(
                "UPDATE users SET email = $1, name = $2, picture_url = $3,
                 last_login_at = $4, updated_at = $5 WHERE id = $6"
            )
            .bind(&user.email)
            .bind(&user.name)
            .bind(&user.picture_url)
            .bind(&user.last_login_at)
            .bind(Utc::now())
            .bind(&user.id)
            .execute(db)
            .await?;
            Ok(user)
        }
        None => {
            // Create new user.
            let user = sqlx::query_as::<_, User>(
                "INSERT INTO users (auth0_user_id, email, name, picture_url, last_login_at)
                 VALUES ($1, $2, $3, $4, $5) RETURNING *"
            )
            .bind(&claims.sub)
            .bind(&claims.email)
            .bind(&claims.name)
            .bind(&claims.picture)
            .bind(Utc::now())
            .fetch_one(db)
            .await?;
            Ok(user)
        }
    }
}
```

### Auth0 Configuration

#### Application Settings
- **Application Type**: Regular Web Application.
- **Token Endpoint Authentication Method**: None (PKCE).
- **Allowed Callback URLs**: `https://transcribeai.com/callback, http://localhost:3000/callback`.
- **Allowed Logout URLs**: `https://transcribeai.com, http://localhost:3000`.
- **Allowed Web Origins**: `https://transcribeai.com, http://localhost:3000`.
- **Allowed Origins (CORS)**: `https://transcribeai.com, http://localhost:3000`.

#### API Configuration
- **API Identifier**: `https://api.transcribeai.com` (audience in JWT).
- **Signing Algorithm**: RS256.
- **RBAC Settings**: Enable if using roles/permissions.
- **Token Expiration**: 24 hours (configurable).
- **Token Refresh**: Enable offline_access scope for refresh tokens.

#### Rules/Actions (Optional)
- Add custom claims to JWT (e.g., user roles, plan tier).
- Email verification enforcement.
- Login attempt rate limiting.
- Geographic restrictions.

### Security Best Practices

1. **Token Storage**:
   - Store access tokens in httpOnly cookies (not localStorage).
   - Use secure flag for HTTPS-only transmission.
   - Implement Cross-Site Request Forgery (CSRF) protection for cookie-based auth.

2. **Token Validation**:
   - Always validate JWT signature using Auth0's JWKS.
   - Verify issuer, audience, and expiration claims.
   - Cache JWKS with reasonable TTL (1 hour).

3. **Token Refresh**:
   - Implement silent authentication for expired tokens.
   - Use refresh tokens for long-lived sessions.
   - Rotate refresh tokens on use.

4. **User Sync**:
   - Sync user data on first login and periodically.
   - Handle Auth0 user deletion webhooks.
   - Don't store sensitive data from Auth0 locally.

5. **Error Handling**:
   - Graceful handling of Auth0 service outages.
   - Clear error messages for auth failures.
   - Logging and monitoring of auth errors.

### Testing

#### Local Development
- Use Auth0 development tenant.
- Configure localhost callback URLs.
- Use Auth0 test users or social logins.

#### Integration Tests
- Mock Auth0 JWT validation.
- Test with valid/invalid/expired tokens.
- Test user sync logic.

#### E2E Tests
- Use Auth0 test credentials.
- Test full login/logout flows.
- Test token refresh.

### Monitoring

#### Metrics to Track
- Login success/failure rates.
- JWT validation errors.
- User sync failures.
- Token refresh rates.
- Auth0 API latency.

#### Auth0 Dashboard
- Monitor active users.
- Track login sources (social vs username/password).
- Review security events.
- Check rate limiting and quotas.

## Technology Stack Summary

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Website Frontend | Leptos (Rust/WASM) | Reactive UI, SSR |
| Website Backend | Leptos Server (Rust) | API, business logic |
| Authentication | Auth0 | User management, SSO |
| Database | PostgreSQL | Persistent data storage |
| File Storage | S3-compatible | Audio/video file storage |
| Scheduler | Rust/Python | Job queue management |
| Processor | Python | Whisper + Gemma3 processing |
| Message Queue | PostgreSQL or Redis | Job distribution (optional) |

## Scalability Considerations

### Horizontal Scaling
- **Website**: Multiple instances behind load balancer.
- **Processors**: Auto-scaling based on queue depth.
- **Database**: Read replicas for job status queries.

### Performance Optimization
- CDN for static assets.
- Database connection pooling.
- Lazy loading of transcription results.
- Streaming upload for large files.
- GPU acceleration for processors.

### Resource Management
- Processor instance types based on model size:
  - `tiny`/`base`: CPU instances.
  - `small`/`medium`: T4/RTX GPU.
  - `large`: A100/H100 GPU.
- Storage tiering (hot/cold) based on age.

## Security Considerations

- **Authentication**: Auth0 handles all authentication (MFA, password policies, breach detection).
- **Authorization**:
  - JWT-based API authorization with RS256 signature validation.
  - Row-level security - users can only access their own jobs.
  - Validate Auth0 user ID (sub claim) matches local user record.
- **Session Management**:
  - httpOnly, secure cookies for token storage.
  - CSRF protection for state-changing operations.
  - Token expiration and refresh handling.
- **File Upload**:
  - Virus scanning before processing.
  - File type validation (audio/video only).
  - Size limits enforcement.
  - User quota management.
- **Storage**:
  - Pre-signed URLs with expiration.
  - Encryption at rest.
  - Access logging and auditing.
- **Database**:
  - Encrypted connections (TLS).
  - Prepared statements to prevent SQL injection.
  - No sensitive Auth0 data stored locally.
- **API**:
  - Rate limiting per user and globally.
  - CORS configuration for allowed origins.
  - Request size limits.
- **Privacy**:
  - Optional file deletion after processing.
  - Secure key management for API credentials.
  - GDPR compliance (data export, deletion).
  - Auth0 webhooks for user deletion events.

## Monitoring and Observability

### Metrics
- Job processing latency (p50, p95, p99).
- Queue depth and wait time.
- Processor utilization and throughput.
- Error rates by type.
- Active users and jobs.

### Logging
- Structured logging (JSON format).
- Log aggregation (ELK stack or cloud provider).
- Job lifecycle events.
- Error tracking with context.

### Alerting
- Queue backup beyond threshold.
- High error rates.
- Processor health failures.
- Database performance degradation.

## Future Enhancements

- Speaker diarization (who spoke when).
- Timestamps for each word/sentence.
- Multi-language support with auto-detection.
- Custom vocabulary and terminology.
- Integration with video platforms (YouTube, etc.).
- Mobile app support.
- Batch upload and processing.
- Export formats (SRT, VTT, JSON, TXT).
- Live transcription for streaming audio.
- Collaboration features (sharing transcriptions).

## Development Phases

### Phase 1: MVP
- User authentication and authorization.
- Basic file upload and storage.
- Single-threaded processor with Whisper.
- Gemma3 post-processing.
- Simple job queue (PostgreSQL-based).
- Basic web UI for upload and viewing results.

### Phase 2: Production Ready
- Multi-processor support.
- WebSocket real-time updates.
- Error handling and retry logic.

### Phase 3: Scale and Polish
- Auto-scaling processors.
- Advanced queueing (priority, quotas).
- Monitoring and alerting.
- Performance optimizations.
- Additional export formats.

### Phase 4: Advanced Features
- Speaker diarization.
- Live transcription.
- Mobile applications.
- Integration APIs for third parties.
