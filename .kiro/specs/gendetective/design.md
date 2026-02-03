# Design Document: GenDetective - AI Content Detector

## Overview

GenDetective is a comprehensive AI content detection system consisting of a browser extension frontend and a FastAPI backend. The system analyzes images, videos, and text using multiple detection methods including CLIP-based analysis, forensic heuristics, and machine learning models. The architecture emphasizes explainability, performance, and user trust through transparent uncertainty communication.

The system serves journalists, students, content moderators, and general users who need to verify the authenticity of digital media. By combining multiple detection approaches and providing clear explanations, GenDetective aims to be a reliable tool for content verification in an era of increasingly sophisticated AI-generated content.

## Architecture

### AWS Cloud Architecture

![GenDetective AWS Architecture](./diagrams/gendetective-aws-architecture.png)

*AWS cloud infrastructure diagram showing the complete deployment architecture for GenDetective. The diagram illustrates the data flow from browser extension through AWS services to the FastAPI backend.*

**Architecture Overview:**
- **Client Layer**: Browser extension for content submission and result display
- **API Layer**: CloudFront CDN, API Gateway, and Application Load Balancer for request routing
- **Compute Layer**: EC2 instances running FastAPI backend with AI/ML processing
- **Storage Layer**: S3 for temporary media storage during analysis
- **Security & Monitoring**: IAM for access control, CloudWatch for logging and metrics

**Data Flow:**
1. User uploads content via browser extension
2. Request flows through CloudFront → API Gateway → Load Balancer → EC2
3. FastAPI backend processes content using AI/ML models
4. Temporary files stored in S3, logs sent to CloudWatch
5. Analysis results returned through the same path

### High-Level Component Architecture

```mermaid
graph TB
    subgraph "Browser Environment"
        BE[Browser Extension]
        CX[Context Menu]
        PU[Popup Interface]
    end
    
    subgraph "Backend Services"
        API[FastAPI Backend]
        CA[Content Analyzer]
        EG[Explanation Generator]
    end
    
    subgraph "Detection Engines"
        CLIP[CLIP Model]
        FH[Forensic Heuristics]
        TML[Text ML Models]
        LLM[Gemini LLM]
    end
    
    subgraph "Storage & Cache"
        RC[Redis Cache]
        LOG[Logging System]
    end
    
    BE --> API
    CX --> BE
    PU --> BE
    API --> CA
    API --> EG
    CA --> CLIP
    CA --> FH
    CA --> TML
    EG --> LLM
    API --> RC
    API --> LOG
```

### Component Architecture

The system follows a microservices-inspired architecture with clear separation of concerns:

1. **Frontend Layer**: Browser extension with context menu integration and popup interface
2. **API Layer**: FastAPI backend handling requests, validation, and orchestration
3. **Analysis Layer**: Specialized engines for different content types
4. **Explanation Layer**: LLM-powered reasoning and explanation generation
5. **Infrastructure Layer**: Caching, logging, and monitoring

### Technology Stack

- **Frontend**: JavaScript/TypeScript, Web Extensions API, HTML/CSS
- **Backend**: Python, FastAPI, Uvicorn
- **ML/AI**: PyTorch, Transformers, OpenAI CLIP, Google Gemini API
- **Infrastructure**: Redis (caching), PostgreSQL (logging), Docker
- **Deployment**: Docker containers, cloud hosting (AWS/GCP)

## Components and Interfaces

### Browser Extension Component

The browser extension serves as the primary user interface and handles content capture and result display.

**Core Responsibilities:**
- Context menu integration for right-click analysis
- Popup interface for direct content submission
- Content extraction from web pages
- Result visualization and user interaction
- Settings management and preferences

**Key Interfaces:**
```typescript
interface ContentSubmission {
  type: 'image' | 'video' | 'text';
  data: string | File;
  source: 'context-menu' | 'popup' | 'drag-drop';
  metadata?: {
    url?: string;
    timestamp: number;
    userAgent: string;
  };
}

interface AnalysisResult {
  confidence: number; // 0-100
  explanation: string;
  breakdown: DetectionBreakdown;
  uncertainty: UncertaintyInfo;
  processingTime: number;
}

interface DetectionBreakdown {
  clipScore?: number;
  forensicScore?: number;
  textModelScore?: number;
  weights: Record<string, number>;
}
```

### FastAPI Backend Component

The backend orchestrates analysis requests and manages the overall system workflow.

**Core Responsibilities:**
- Request validation and sanitization
- Content type detection and routing
- Analysis orchestration across multiple engines
- Result aggregation and confidence calculation
- Rate limiting and security enforcement
- Caching and performance optimization

**API Endpoints:**
```python
@app.post("/analyze/image")
async def analyze_image(file: UploadFile) -> AnalysisResult

@app.post("/analyze/video") 
async def analyze_video(file: UploadFile) -> AnalysisResult

@app.post("/analyze/text")
async def analyze_text(content: TextContent) -> AnalysisResult

@app.get("/health")
async def health_check() -> HealthStatus

@app.post("/feedback")
async def submit_feedback(feedback: UserFeedback) -> None
```

### Content Analyzer Component

The Content Analyzer coordinates multiple detection engines and combines their outputs into unified results.

**Core Responsibilities:**
- Content preprocessing and validation
- Multi-engine analysis coordination
- Score aggregation and weighting
- Quality assessment and confidence calculation
- Error handling and fallback strategies

**Analysis Pipeline:**
1. Content validation and preprocessing
2. Parallel execution of applicable detection engines
3. Score normalization and weighting
4. Confidence calculation with uncertainty quantification
5. Result packaging for explanation generation

### Detection Engines

#### CLIP-Based Image Analysis Engine

Utilizes OpenAI's CLIP model for semantic image analysis to detect AI-generated patterns.

**Implementation Approach:**
- Load pre-trained CLIP model (ViT-B/32 or ViT-L/14)
- Extract image embeddings and compare against known AI-generated patterns
- Analyze semantic consistency and typical AI artifacts
- Generate confidence scores based on embedding distances

**Key Features:**
- Semantic understanding of image content
- Detection of style inconsistencies typical in AI-generated images
- Comparison against databases of known AI-generated content patterns

#### Forensic Heuristics Engine

Implements technical analysis methods for detecting digital manipulation and AI generation artifacts.

**Image Forensics:**
- JPEG compression analysis for inconsistencies
- Noise pattern analysis
- Edge detection and smoothness analysis
- Metadata examination for generation signatures
- Frequency domain analysis for AI artifacts

**Video Forensics:**
- Frame-by-frame consistency analysis
- Temporal coherence checking
- Motion vector analysis
- Compression artifact detection
- Face/object tracking consistency

#### Text ML Models Engine

Employs multiple machine learning models specifically trained for AI text detection.

**Model Ensemble:**
- Transformer-based classifiers (RoBERTa, BERT variants)
- Statistical analysis models
- Perplexity-based detection
- Writing style analysis
- N-gram frequency analysis

**Features Analyzed:**
- Token probability distributions
- Sentence structure patterns
- Vocabulary usage patterns
- Coherence and consistency metrics
- Stylistic fingerprints

### Explanation Generator Component

Uses Google's Gemini LLM to generate human-readable explanations for detection results.

**Core Responsibilities:**
- Convert technical analysis results into plain language
- Highlight specific features that influenced the decision
- Communicate uncertainty and limitations appropriately
- Provide actionable insights for users
- Adapt explanations based on user expertise level

**Explanation Framework:**
```python
class ExplanationGenerator:
    def generate_explanation(
        self, 
        analysis_result: AnalysisResult,
        user_context: UserContext
    ) -> str:
        # Combine technical findings into coherent explanation
        # Adapt language complexity based on user type
        # Include uncertainty communication
        # Provide specific evidence points
```

## Data Models

### Core Data Structures

```python
from pydantic import BaseModel
from typing import Optional, Dict, List, Union
from enum import Enum

class ContentType(str, Enum):
    IMAGE = "image"
    VIDEO = "video"
    TEXT = "text"

class AnalysisRequest(BaseModel):
    content_type: ContentType
    content_data: Union[bytes, str]
    metadata: Optional[Dict[str, Any]] = None
    user_preferences: Optional[UserPreferences] = None

class DetectionResult(BaseModel):
    engine_name: str
    confidence: float  # 0.0 to 1.0
    processing_time: float
    technical_details: Dict[str, Any]
    error: Optional[str] = None

class AnalysisResult(BaseModel):
    request_id: str
    content_type: ContentType
    overall_confidence: float  # 0.0 to 1.0 (converted to 0-100 for display)
    detection_results: List[DetectionResult]
    explanation: str
    uncertainty_level: str  # "low", "medium", "high"
    processing_time: float
    timestamp: datetime

class UserPreferences(BaseModel):
    sensitivity_level: float = 0.5  # 0.0 to 1.0
    enabled_engines: List[str] = ["clip", "forensic", "text_ml"]
    explanation_detail: str = "standard"  # "basic", "standard", "technical"
    professional_mode: bool = False

class UserFeedback(BaseModel):
    analysis_id: str
    accuracy_rating: int  # 1-5 scale
    feedback_type: str  # "correct", "false_positive", "false_negative"
    comments: Optional[str] = None
```

### Database Schema

```sql
-- Analysis logging table
CREATE TABLE analysis_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    request_id VARCHAR(255) UNIQUE NOT NULL,
    content_type VARCHAR(50) NOT NULL,
    content_hash VARCHAR(255) NOT NULL,
    overall_confidence FLOAT NOT NULL,
    processing_time FLOAT NOT NULL,
    engines_used TEXT[] NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_agent TEXT,
    ip_address INET
);

-- User feedback table
CREATE TABLE user_feedback (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    analysis_id UUID REFERENCES analysis_logs(id),
    accuracy_rating INTEGER CHECK (accuracy_rating >= 1 AND accuracy_rating <= 5),
    feedback_type VARCHAR(50) NOT NULL,
    comments TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Performance metrics table
CREATE TABLE performance_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    metric_name VARCHAR(100) NOT NULL,
    metric_value FLOAT NOT NULL,
    content_type VARCHAR(50),
    engine_name VARCHAR(100),
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Caching Strategy

```python
# Redis cache keys and structures
CACHE_PATTERNS = {
    "analysis_result": "analysis:{content_hash}",
    "model_cache": "model:{model_name}:{version}",
    "rate_limit": "rate_limit:{ip_address}:{window}",
    "user_preferences": "prefs:{user_id}"
}

# Cache TTL settings
CACHE_TTL = {
    "analysis_result": 3600,  # 1 hour
    "model_cache": 86400,     # 24 hours
    "rate_limit": 3600,       # 1 hour
    "user_preferences": 604800 # 1 week
}
```

## Error Handling

### Error Classification

The system implements comprehensive error handling across multiple categories:

**Content Errors:**
- Invalid file formats
- Corrupted or unreadable content
- Content too large or too small
- Unsupported content types

**Processing Errors:**
- Model loading failures
- Analysis timeout errors
- Memory or resource constraints
- Network connectivity issues

**System Errors:**
- Database connection failures
- Cache unavailability
- External API failures (Gemini)
- Rate limiting violations

### Error Response Strategy

```python
class ErrorResponse(BaseModel):
    error_code: str
    error_message: str
    user_message: str
    retry_possible: bool
    suggested_actions: List[str]

ERROR_MAPPINGS = {
    "INVALID_FORMAT": ErrorResponse(
        error_code="INVALID_FORMAT",
        error_message="Unsupported file format",
        user_message="This file format is not supported. Please try JPEG, PNG, MP4, or plain text.",
        retry_possible=False,
        suggested_actions=["Convert to supported format", "Try different content"]
    ),
    "ANALYSIS_TIMEOUT": ErrorResponse(
        error_code="ANALYSIS_TIMEOUT", 
        error_message="Analysis exceeded time limit",
        user_message="Analysis took too long. This might be due to large file size or high server load.",
        retry_possible=True,
        suggested_actions=["Try again later", "Use smaller file", "Check internet connection"]
    )
}
```

### Graceful Degradation

When individual detection engines fail, the system continues with available engines:

1. **Single Engine Failure**: Continue with remaining engines, note reduced confidence
2. **Multiple Engine Failures**: Provide basic analysis with clear uncertainty communication
3. **Complete Analysis Failure**: Return error with educational content about limitations
4. **Explanation Generation Failure**: Provide technical summary without LLM enhancement

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific functionality and property-based tests for comprehensive coverage.

### Unit Testing Approach

Unit tests focus on specific examples, edge cases, and integration points:

**Component Testing:**
- Browser extension UI interactions and content extraction
- API endpoint validation and error handling
- Individual detection engine accuracy on known samples
- Database operations and caching functionality

**Integration Testing:**
- End-to-end analysis workflows
- Multi-engine coordination and result aggregation
- Error propagation and recovery mechanisms
- Performance under various load conditions

**Edge Case Testing:**
- Malformed or corrupted content handling
- Extremely large or small files
- Network interruption scenarios
- Rate limiting and security boundary testing

### Property-Based Testing Configuration

Property-based tests verify universal properties across randomized inputs using Hypothesis for Python components and fast-check for JavaScript components. Each test runs a minimum of 100 iterations to ensure comprehensive coverage.

**Test Configuration:**
- **Python**: Hypothesis with 100+ iterations per property
- **JavaScript**: fast-check with 100+ iterations per property
- **Tag Format**: `# Feature: gendetective, Property {number}: {property_text}`
- Each correctness property maps to exactly one property-based test

The testing strategy ensures both concrete bug detection through unit tests and general correctness verification through property-based testing, providing comprehensive coverage for the GenDetective system.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following properties ensure GenDetective operates correctly across all inputs and scenarios:

### Property 1: Content Analysis Engine Invocation
*For any* submitted content, the appropriate analysis engines should be invoked based on content type (CLIP and forensic for images, forensic for videos, ML models for text)
**Validates: Requirements 1.1, 1.2, 1.3, 7.1, 7.2, 7.3**

### Property 2: Confidence Score Range Validity  
*For any* completed analysis, the returned confidence score should be between 0 and 100 inclusive
**Validates: Requirements 1.4**

### Property 3: Performance Bounds Compliance
*For any* content within size limits (images <10MB, videos <100MB, text <10,000 chars), analysis should complete within specified time bounds (30s, 60s, 10s respectively)
**Validates: Requirements 1.5, 1.6, 1.7**

### Property 4: Explanation Generation Completeness
*For any* completed analysis, a non-empty explanation should be generated that references specific features or evidence
**Validates: Requirements 2.1, 2.2**

### Property 5: Uncertainty Communication for Low Confidence
*For any* analysis result with confidence below 70%, the explanation should explicitly communicate uncertainty
**Validates: Requirements 2.3**

### Property 6: Supported Format Processing
*For any* file in supported formats (JPEG, PNG, GIF, WebP for images; MP4, AVI, MOV for videos), the system should accept and process the content
**Validates: Requirements 4.2, 4.3**

### Property 7: Invalid Content Rejection
*For any* invalid file format or oversized content, the system should reject it with a descriptive error message
**Validates: Requirements 4.4, 4.5**

### Property 8: Request Logging Completeness
*For any* analysis request, a corresponding log entry should be created with request details
**Validates: Requirements 4.7**

### Property 9: Content Caching Consistency
*For any* identical content analyzed multiple times, subsequent requests should return cached results with identical confidence scores
**Validates: Requirements 5.5**

### Property 10: Rate Limiting Enforcement
*For any* client exceeding request rate limits, subsequent requests should be rejected with appropriate error responses
**Validates: Requirements 5.6**

### Property 11: Content Non-Persistence
*For any* analyzed content, the original content data should not be found in system storage after analysis completion
**Validates: Requirements 6.1**

### Property 12: Secure Communication Protocol
*For any* client-server communication, HTTPS protocol should be used
**Validates: Requirements 6.2**

### Property 13: PII Data Exclusion
*For any* system logs or stored data, personally identifiable information should not be present
**Validates: Requirements 6.3, 6.4**

### Property 14: Multi-Engine Result Aggregation
*For any* content analysis, results from multiple applicable detection engines should be combined with appropriate weighting
**Validates: Requirements 7.4, 7.5**

### Property 15: High Disagreement Uncertainty Flagging
*For any* analysis where detection engines disagree significantly (variance > threshold), uncertainty should be flagged in results
**Validates: Requirements 7.6**

### Property 16: User Preference Persistence
*For any* user preference changes, the settings should persist across browser sessions
**Validates: Requirements 9.3**

### Property 17: Professional Mode Enhancement
*For any* user in professional mode (journalists, content moderators), additional technical details should be included in results
**Validates: Requirements 9.4**

### Property 18: Analysis Result Export
*For any* analysis result, it should be exportable in valid JSON format containing all relevant data
**Validates: Requirements 9.5**

### Property 19: Failure Explanation Provision
*For any* failed analysis, a specific explanation of the failure reason should be provided
**Validates: Requirements 10.1**

### Property 20: Low Confidence Improvement Suggestions
*For any* analysis with low confidence scores, suggestions for improving analysis quality should be included
**Validates: Requirements 10.2**

### Property 21: Ambiguous Content Verification Recommendations
*For any* ambiguous analysis results (high uncertainty), recommendations for additional verification methods should be provided
**Validates: Requirements 10.5**

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific functionality and property-based tests for comprehensive coverage across all possible inputs.

### Unit Testing Approach

Unit tests focus on specific examples, edge cases, and integration points between components:

**Browser Extension Testing:**
- Context menu integration with different content types
- Popup interface interactions and file upload handling
- Settings persistence and preference management
- Error display and user feedback mechanisms

**Backend API Testing:**
- Endpoint validation with known good and bad inputs
- Authentication and authorization for admin functions
- Rate limiting behavior under various load patterns
- Database operations and caching functionality

**Detection Engine Testing:**
- CLIP model accuracy on curated image datasets
- Forensic heuristics performance on known AI-generated samples
- Text ML model effectiveness on labeled text corpora
- Multi-engine coordination and result aggregation

**Integration Testing:**
- End-to-end analysis workflows from submission to result display
- Error propagation and recovery across system boundaries
- Performance under concurrent user loads
- Cross-browser compatibility verification

### Property-Based Testing Configuration

Property-based tests verify universal properties across randomized inputs using:
- **Python Backend**: Hypothesis library with minimum 100 iterations per test
- **JavaScript Extension**: fast-check library with minimum 100 iterations per test

Each property test references its corresponding design document property using the tag format:
`# Feature: gendetective, Property {number}: {property_text}`

**Property Test Categories:**

1. **Input Validation Properties**: Test content format validation, size limits, and error handling across all possible inputs
2. **Performance Properties**: Verify response time bounds across various content sizes and types
3. **Security Properties**: Ensure no sensitive data leakage and proper protocol usage
4. **Functional Properties**: Validate core analysis behavior and result consistency
5. **Integration Properties**: Test multi-component interactions and data flow

**Test Data Generation:**
- Random image generation with various formats, sizes, and corruption patterns
- Synthetic video creation with different codecs and quality levels  
- Text generation covering multiple languages, lengths, and AI/human patterns
- Edge case generation for boundary conditions and error scenarios

### Continuous Testing Pipeline

The testing pipeline integrates both unit and property-based tests:

1. **Pre-commit Hooks**: Run fast unit tests and basic property tests
2. **CI/CD Pipeline**: Execute full test suite including extended property tests
3. **Performance Monitoring**: Track property test execution times and failure rates
4. **Regression Testing**: Maintain test cases for previously discovered issues

This dual testing approach ensures both concrete bug detection through unit tests and comprehensive correctness verification through property-based testing, providing robust validation for the GenDetective system across all usage scenarios.