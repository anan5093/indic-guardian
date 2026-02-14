# Design Document: Indic-Guardian

## Overview

The Indic-Guardian system is built as an asynchronous, event-driven pipeline that processes government documents through four main stages: document reception, OCR extraction, LLM summarization, and TTS audio generation. The architecture prioritizes the 30-second end-to-end latency requirement while maintaining high accuracy and DPDP Act compliance.

The system uses a microservices architecture with the following key design principles:
- **Async-first**: All processing stages run asynchronously using Celery task queues
- **Fail-fast**: Early validation and error detection to minimize wasted processing
- **Privacy-by-design**: Encryption and automatic deletion built into every component
- **Dialect-aware**: Language and dialect context flows through the entire pipeline
- **Observable**: Comprehensive logging and metrics at each stage

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[Citizen via WhatsApp] -->|Upload Image| WA[WhatsApp Gateway]
    WA -->|Webhook| API[FastAPI Server]
    API -->|Enqueue| Redis[(Redis Queue)]
    
    Redis -->|Task| OCR[OCR Worker]
    Redis -->|Task| LLM[Summarization Worker]
    Redis -->|Task| TTS[TTS Worker]
    Redis -->|Task| Delivery[Delivery Worker]
    
    OCR -->|Text| Storage[(Encrypted Storage)]
    LLM -->|Summary| Storage
    TTS -->|Audio| Storage
    
    Storage -->|Retrieve| Delivery
    Delivery -->|Send Audio| WA
    WA -->|Deliver| User
    
    API -->|Log| Compliance[Compliance Manager]
    OCR -->|Log| Compliance
    LLM -->|Log| Compliance
    TTS -->|Log| Compliance
    Compliance -->|Auto-delete| Storage
```

### Component Architecture

The system consists of six primary components:

1. **WhatsApp Gateway**: Handles bidirectional communication with WhatsApp Business Cloud API
2. **FastAPI Server**: Receives webhooks, validates requests, enqueues processing tasks
3. **OCR Worker**: Extracts text from document images using Surya OCR or PaddleOCR
4. **Summarization Worker**: Simplifies text using Krutrim-2 or BharatGPT with Chain-of-Verification
5. **TTS Worker**: Generates dialect-specific audio using Bhashini TTS or AI4Bharat
6. **Compliance Manager**: Enforces DPDP Act requirements, manages encryption and deletion

### Data Flow

1. Citizen sends document image → WhatsApp Gateway receives webhook
2. FastAPI validates image, stores encrypted copy, enqueues OCR task
3. OCR Worker extracts text, detects language, stores encrypted text
4. Summarization Worker simplifies text to 70-80 words, applies dialect adaptation
5. TTS Worker generates audio at 140 WPM with natural prosody
6. Delivery Worker sends audio via WhatsApp, schedules deletion
7. Compliance Manager deletes all artifacts after 24 hours

## Components and Interfaces

### 1. WhatsApp Gateway

**Responsibilities:**
- Receive incoming messages and media from WhatsApp Business Cloud API
- Send outgoing messages, audio files, and interactive buttons
- Handle webhook verification and signature validation
- Manage message delivery status and retries

**Key Interfaces:**

```python
class WhatsAppGateway:
    def receive_webhook(self, payload: dict, signature: str) -> WebhookEvent:
        """Validate and parse incoming WhatsApp webhook"""
        
    def send_text_message(self, phone_number: str, message: str, language: str) -> MessageID:
        """Send text message in specified language"""
        
    def send_audio_message(self, phone_number: str, audio_url: str, caption: str) -> MessageID:
        """Send audio file with text caption"""
        
    def send_interactive_buttons(self, phone_number: str, message: str, buttons: List[Button]) -> MessageID:
        """Send message with interactive button choices"""
        
    def get_delivery_status(self, message_id: MessageID) -> DeliveryStatus:
        """Check if message was delivered successfully"""
```

**Configuration:**
- WhatsApp Business Account ID
- Phone Number ID
- Access Token (rotated every 60 days)
- Webhook verification token
- API version: v18.0 or later

### 2. FastAPI Server

**Responsibilities:**
- Expose webhook endpoint for WhatsApp Gateway
- Validate incoming requests and media files
- Enqueue processing tasks to Redis/Celery
- Provide health check and metrics endpoints
- Serve partner organization dashboard

**Key Interfaces:**

```python
class FastAPIServer:
    @app.post("/webhook/whatsapp")
    async def handle_whatsapp_webhook(self, request: Request) -> Response:
        """Process incoming WhatsApp webhooks"""
        
    @app.get("/health")
    async def health_check(self) -> HealthStatus:
        """Return system health and component status"""
        
    @app.get("/metrics")
    async def get_metrics(self) -> PrometheusMetrics:
        """Expose Prometheus-compatible metrics"""
        
    @app.post("/api/v1/process")
    async def process_document(self, document: UploadFile, user_id: str) -> TaskID:
        """Direct API for partner integrations"""
```

**Validation Logic:**
- Image format: JPEG, PNG, PDF only
- File size: Maximum 16MB
- Signature verification for webhooks
- Rate limiting: 100 requests/minute per phone number
- Duplicate detection: Reject same image within 5 minutes

### 3. OCR Worker

**Responsibilities:**
- Extract text from document images with layout awareness
- Preprocess images to enhance quality
- Detect Indic scripts and language
- Preserve table structures and reading order
- Flag low-confidence extractions

**Key Interfaces:**

```python
class OCRWorker:
    def extract_text(self, image_path: str) -> OCRResult:
        """Extract text from document image"""
        
    def preprocess_image(self, image: Image) -> Image:
        """Enhance image quality before OCR"""
        
    def detect_script(self, image: Image) -> IndicScript:
        """Identify the Indic script used in document"""
        
    def preserve_layout(self, ocr_boxes: List[BoundingBox]) -> str:
        """Reconstruct text in logical reading order"""
        
    def calculate_confidence(self, ocr_result: OCRResult) -> float:
        """Compute overall extraction confidence score"""
```

**OCR Engine Selection:**
- **Primary**: Surya OCR (optimized for Indic scripts, layout-aware)
- **Fallback**: PaddleOCR (broader language support)
- **Preprocessing**: OpenCV for contrast enhancement, deskewing, noise removal

**Layout Handling:**
- Use bounding box coordinates to determine reading order
- Detect table structures using horizontal/vertical line detection
- Preserve multi-column layouts by sorting boxes left-to-right, top-to-bottom
- Handle mixed script documents (English + Indic)

**Performance Targets:**
- Single page: < 3 seconds
- Multi-page (up to 5): < 8 seconds
- Minimum accuracy: 95% character-level for clear images

### 4. Summarization Worker

**Responsibilities:**
- Simplify complex legal/bureaucratic language
- Condense long documents to 70-80 words
- Adapt language to target dialect
- Verify factual accuracy using Chain-of-Verification
- Identify document types for contextual summarization

**Key Interfaces:**

```python
class SummarizationWorker:
    def summarize(self, text: str, source_lang: str, target_dialect: str) -> Summary:
        """Generate vernacular summary of document"""
        
    def detect_document_type(self, text: str) -> DocumentType:
        """Identify government scheme or document category"""
        
    def apply_chain_of_verification(self, summary: str, original: str) -> VerificationResult:
        """Validate summary accuracy against original"""
        
    def adapt_to_dialect(self, text: str, dialect: str) -> str:
        """Convert standard language to regional dialect"""
        
    def extract_key_entities(self, text: str) -> List[Entity]:
        """Identify scheme names, dates, amounts, locations"""
```

**LLM Configuration:**
- **Primary**: Krutrim-2 (12B parameters, Indic-optimized)
- **Fallback**: BharatGPT (128K context, 22 languages)
- **Temperature**: 0.3 (low for factual accuracy)
- **Max tokens**: 150 (to enforce 70-80 word limit)
- **System prompt**: Instructs model to use conversational vernacular

**Chain-of-Verification Prompting:**
1. Generate initial summary
2. Extract key claims from summary
3. Verify each claim against original document
4. Regenerate summary with corrections if needed
5. Compute confidence score based on verification results

**Dialect Adaptation:**
- Maintain dialect-specific vocabulary mappings (e.g., Bhojpuri vs. standard Hindi)
- Use dialect-aware prompts for LLM
- Preserve government scheme names and technical terms
- Apply post-processing rules for common dialect patterns

**Document Type Recognition:**
- Pattern matching for scheme names (PMAY, MGNREGA, PM-Kisan, etc.)
- Header/footer analysis for document categories
- Keyword extraction for legal notices, land records, ration cards
- Contextual summarization based on identified type

### 5. TTS Worker

**Responsibilities:**
- Generate natural-sounding audio in target dialect
- Maintain 140 WPM speaking rate for comprehension
- Apply prosody modeling for natural intonation
- Normalize audio volume and format for WhatsApp
- Handle numbers, technical terms, and punctuation

**Key Interfaces:**

```python
class TTSWorker:
    def generate_audio(self, text: str, dialect: str, gender: str) -> AudioFile:
        """Convert text to speech in specified dialect"""
        
    def select_voice(self, dialect: str, gender: str) -> VoiceID:
        """Choose appropriate voice model for dialect"""
        
    def apply_prosody(self, text: str, dialect: str) -> ProsodyMarkedText:
        """Add intonation and emphasis markers"""
        
    def normalize_audio(self, audio: AudioFile) -> AudioFile:
        """Normalize volume to -16 LUFS and convert to AAC"""
        
    def handle_special_tokens(self, text: str) -> str:
        """Format numbers, dates, and technical terms for TTS"""
```

**TTS Engine Selection:**
- **Primary**: Bhashini TTS (government-backed, 22+ languages)
- **Fallback**: AI4Bharat IndicTTS (prosody modeling)
- **Voice selection**: Gender-appropriate voices per dialect
- **Output format**: AAC 64kbps (optimized for WhatsApp)

**Prosody Modeling:**
- Detect sentence boundaries and add appropriate pauses
- Emphasize key information (amounts, dates, deadlines)
- Apply dialect-specific intonation patterns
- Handle code-switching (English words in Indic text)

**Audio Processing:**
- Speaking rate: 140 WPM (configurable per dialect)
- Volume normalization: -16 LUFS (ITU-R BS.1770 standard)
- Sample rate: 24kHz (downsampled to 16kHz for WhatsApp)
- Silence trimming: Remove leading/trailing silence > 0.5s

**Performance Targets:**
- 70-80 word summary: < 8 seconds generation time
- Audio duration: 30-35 seconds at 140 WPM

### 6. Compliance Manager

**Responsibilities:**
- Enforce DPDP Act 2023 requirements
- Manage user consent and preferences
- Encrypt data at rest and in transit
- Schedule and execute automatic data deletion
- Maintain audit logs for compliance reporting
- Validate data processing purposes

**Key Interfaces:**

```python
class ComplianceManager:
    def request_consent(self, user_id: str, language: str) -> ConsentStatus:
        """Request and record user consent for data processing"""
        
    def encrypt_data(self, data: bytes, data_type: DataType) -> EncryptedData:
        """Encrypt sensitive data using AES-256"""
        
    def decrypt_data(self, encrypted: EncryptedData) -> bytes:
        """Decrypt data for processing"""
        
    def schedule_deletion(self, data_id: str, retention_hours: int) -> DeletionTask:
        """Schedule automatic data deletion"""
        
    def execute_deletion(self, user_id: str) -> DeletionReport:
        """Immediately delete all user data"""
        
    def log_access(self, user_id: str, data_type: DataType, purpose: str) -> AuditEntry:
        """Record data access for audit trail"""
        
    def generate_compliance_report(self, start_date: date, end_date: date) -> ComplianceReport:
        """Generate DPDP Act compliance report"""
```

**DPDP Act 2023 Compliance:**

1. **Consent Management:**
   - Explicit opt-in required before first processing
   - Consent message in user's language
   - Easy withdrawal mechanism via WhatsApp command
   - Granular consent for different processing purposes

2. **Data Minimization:**
   - Only collect document images and phone numbers
   - No storage of unnecessary metadata
   - Immediate deletion of intermediate processing artifacts

3. **Purpose Limitation:**
   - Data used only for document summarization
   - No secondary use without additional consent
   - Clear communication of processing purpose

4. **Security Measures:**
   - AES-256 encryption for data at rest
   - TLS 1.3 for data in transit
   - Encrypted Redis queues for task data
   - Secure key management using AWS KMS or HashiCorp Vault

5. **Data Retention:**
   - Document images: Deleted after 24 hours
   - Extracted text: Deleted after 24 hours
   - Audio files: Deleted after 24 hours
   - Audit logs: Retained for 3 years (anonymized)
   - User preferences: Retained until consent withdrawal

6. **User Rights:**
   - Right to access: Provide data summary on request
   - Right to deletion: Delete all data within 48 hours
   - Right to correction: Allow preference updates
   - Right to data portability: Export user data in JSON format

**Encryption Implementation:**
- Algorithm: AES-256-GCM
- Key rotation: Every 90 days
- Per-user encryption keys derived from master key
- Secure key storage in AWS KMS or HashiCorp Vault

**Audit Logging:**
- Log all data access events with timestamp, user ID, purpose
- Store logs in append-only database
- Anonymize logs after 90 days (remove phone numbers)
- Retain anonymized logs for 3 years for compliance audits

## Data Models

### Core Data Models

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Optional, List

class IndicScript(Enum):
    DEVANAGARI = "devanagari"
    TAMIL = "tamil"
    TELUGU = "telugu"
    BENGALI = "bengali"
    GUJARATI = "gujarati"
    KANNADA = "kannada"
    MALAYALAM = "malayalam"
    PUNJABI = "punjabi"
    ODIA = "odia"
    URDU = "urdu"

class DocumentType(Enum):
    PMAY = "pmay"  # Pradhan Mantri Awas Yojana
    MGNREGA = "mgnrega"  # Mahatma Gandhi National Rural Employment Guarantee Act
    PM_KISAN = "pm_kisan"  # PM-Kisan Samman Nidhi
    AADHAAR = "aadhaar"
    LAND_RECORD = "land_record"
    RATION_CARD = "ration_card"
    LEGAL_NOTICE = "legal_notice"
    UNKNOWN = "unknown"

class ProcessingStage(Enum):
    RECEIVED = "received"
    OCR_QUEUED = "ocr_queued"
    OCR_PROCESSING = "ocr_processing"
    OCR_COMPLETE = "ocr_complete"
    SUMMARIZATION_QUEUED = "summarization_queued"
    SUMMARIZATION_PROCESSING = "summarization_processing"
    SUMMARIZATION_COMPLETE = "summarization_complete"
    TTS_QUEUED = "tts_queued"
    TTS_PROCESSING = "tts_processing"
    TTS_COMPLETE = "tts_complete"
    DELIVERED = "delivered"
    FAILED = "failed"

@dataclass
class DocumentRequest:
    """Represents a document processing request"""
    request_id: str
    user_phone: str
    partner_org_id: Optional[str]
    image_url: str
    image_format: str
    image_size_bytes: int
    received_at: datetime
    preferred_dialect: Optional[str]
    stage: ProcessingStage
    error_message: Optional[str] = None

@dataclass
class OCRResult:
    """Result of OCR text extraction"""
    request_id: str
    extracted_text: str
    detected_script: IndicScript
    detected_language: str
    confidence_score: float
    processing_time_ms: int
    layout_preserved: bool
    flagged_for_review: bool
    ocr_engine_used: str

@dataclass
class Summary:
    """Generated summary of document"""
    request_id: str
    original_text: str
    summary_text: str
    source_language: str
    target_dialect: str
    word_count: int
    document_type: DocumentType
    key_entities: List[str]
    confidence_score: float
    verification_passed: bool
    processing_time_ms: int
    llm_model_used: str

@dataclass
class AudioFile:
    """Generated audio file"""
    request_id: str
    audio_url: str
    audio_format: str
    audio_size_bytes: int
    duration_seconds: float
    speaking_rate_wpm: int
    dialect: str
    voice_gender: str
    lufs_level: float
    processing_time_ms: int
    tts_engine_used: str

@dataclass
class UserPreferences:
    """User preferences and consent"""
    user_phone: str
    preferred_dialect: str
    preferred_voice_gender: str
    consent_given: bool
    consent_timestamp: datetime
    partner_org_id: Optional[str]
    created_at: datetime
    updated_at: datetime

@dataclass
class AuditLog:
    """Audit log entry for compliance"""
    log_id: str
    user_phone_hash: str  # Hashed for privacy
    data_type: str
    action: str
    purpose: str
    timestamp: datetime
    component: str
    success: bool
```

### Database Schema

**PostgreSQL Tables:**

```sql
-- User preferences and consent
CREATE TABLE user_preferences (
    user_phone VARCHAR(20) PRIMARY KEY,
    preferred_dialect VARCHAR(50),
    preferred_voice_gender VARCHAR(10),
    consent_given BOOLEAN NOT NULL,
    consent_timestamp TIMESTAMP NOT NULL,
    partner_org_id VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Document processing requests (deleted after 24 hours)
CREATE TABLE document_requests (
    request_id UUID PRIMARY KEY,
    user_phone VARCHAR(20) NOT NULL,
    partner_org_id VARCHAR(50),
    image_url TEXT NOT NULL,
    image_format VARCHAR(10),
    image_size_bytes INTEGER,
    received_at TIMESTAMP DEFAULT NOW(),
    preferred_dialect VARCHAR(50),
    stage VARCHAR(50) NOT NULL,
    error_message TEXT,
    scheduled_deletion_at TIMESTAMP NOT NULL
);

-- Audit logs (anonymized after 90 days, retained for 3 years)
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY,
    user_phone_hash VARCHAR(64) NOT NULL,
    data_type VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    purpose TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT NOW(),
    component VARCHAR(50) NOT NULL,
    success BOOLEAN NOT NULL,
    anonymized BOOLEAN DEFAULT FALSE
);

-- Partner organizations
CREATE TABLE partner_organizations (
    org_id VARCHAR(50) PRIMARY KEY,
    org_name VARCHAR(200) NOT NULL,
    whatsapp_number VARCHAR(20) UNIQUE NOT NULL,
    contact_email VARCHAR(200),
    created_at TIMESTAMP DEFAULT NOW(),
    active BOOLEAN DEFAULT TRUE
);

-- Processing metrics (aggregated, no PII)
CREATE TABLE processing_metrics (
    metric_id UUID PRIMARY KEY,
    date DATE NOT NULL,
    partner_org_id VARCHAR(50),
    total_requests INTEGER,
    successful_requests INTEGER,
    failed_requests INTEGER,
    avg_processing_time_ms INTEGER,
    languages_served JSONB,
    document_types_processed JSONB
);
```

**Redis Data Structures:**

```python
# Task queues
QUEUE_OCR = "indic_guardian:queue:ocr"
QUEUE_SUMMARIZATION = "indic_guardian:queue:summarization"
QUEUE_TTS = "indic_guardian:queue:tts"
QUEUE_DELIVERY = "indic_guardian:queue:delivery"

# Temporary encrypted data (TTL: 24 hours)
KEY_ENCRYPTED_IMAGE = "indic_guardian:encrypted:image:{request_id}"
KEY_ENCRYPTED_TEXT = "indic_guardian:encrypted:text:{request_id}"
KEY_ENCRYPTED_AUDIO = "indic_guardian:encrypted:audio:{request_id}"

# Processing status (TTL: 48 hours)
KEY_REQUEST_STATUS = "indic_guardian:status:{request_id}"

# Rate limiting (TTL: 1 minute)
KEY_RATE_LIMIT = "indic_guardian:ratelimit:{user_phone}"

# Duplicate detection (TTL: 5 minutes)
KEY_IMAGE_HASH = "indic_guardian:dedup:{image_hash}"
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, let me analyze the acceptance criteria for testability:


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Redundancy Analysis:**

1. **Format validation (1.1, 1.3, 1.4)**: These can be combined into a single comprehensive property about input validation
2. **Performance requirements (1.2, 2.6, 4.6, 5.6, 6.1, 6.2)**: These are all timing constraints that can be tested but should be separate as they measure different components
3. **Script support (2.2, 3.4)**: Both test language/script coverage and can be combined
4. **Encryption round-trip (7.2)**: This is a classic round-trip property
5. **Deletion scheduling (7.4, 7.5)**: Both test deletion but through different triggers - keep separate
6. **Bhashini integration (13.1, 13.2)**: These test service selection and fallback - can be combined into one property
7. **Error logging (8.5) and audit logging (7.6)**: Different purposes, keep separate
8. **Retry logic (6.3, 6.4)**: These test the same retry mechanism at different stages - combine

**Properties to Combine:**
- 1.1, 1.3, 1.4 → Single property: Input validation correctness
- 13.1, 13.2 → Single property: Service provider selection with fallback
- 6.3, 6.4 → Single property: Delivery retry with exhaustion handling

**Properties to Keep Separate:**
- All performance properties (different components, different thresholds)
- Encryption (7.2) - critical security property
- Deletion properties (7.4, 7.5) - different triggers
- All example-based tests (specific scenarios)

### Correctness Properties

Property 1: Input Format Validation
*For any* file upload, the WhatsApp_Gateway should accept the file if and only if it is in JPEG, PNG, or PDF format and is 16MB or smaller, and should respond with an appropriate error message in the user's language for invalid inputs
**Validates: Requirements 1.1, 1.3, 1.4**

Property 2: Acknowledgment Timeliness
*For any* valid document image received, the WhatsApp_Gateway should send an acknowledgment message within 2 seconds
**Validates: Requirements 1.2**

Property 3: Independent Request Processing
*For any* sequence of document images sent by a user, each image should be assigned a unique request ID and processed independently
**Validates: Requirements 1.5**

Property 4: OCR Accuracy Threshold
*For any* clear document image containing Indic scripts, the OCR_Engine should extract text with at least 95% character-level accuracy when compared to ground truth
**Validates: Requirements 2.1**

Property 5: Indic Script Support Coverage
*For any* document written in Devanagari, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam, Punjabi, Odia, or Urdu scripts, the OCR_Engine should successfully extract text
**Validates: Requirements 2.2, 3.4**

Property 6: Layout Preservation
*For any* document containing tables or multi-column layouts, the OCR_Engine should extract text in the correct logical reading order
**Validates: Requirements 2.3**

Property 7: Low Confidence Flagging
*For any* OCR extraction with confidence score below 80%, the OCR_Engine should flag the document for manual review and notify the user
**Validates: Requirements 2.5**

Property 8: OCR Performance Bound
*For any* document up to 5 pages, the OCR_Engine should complete text extraction within 8 seconds
**Validates: Requirements 2.6**

Property 9: Language Detection Accuracy
*For any* extracted text in a supported language, the Summarization_Engine should detect the source language with at least 98% accuracy
**Validates: Requirements 3.1**

Property 10: Dialect Inference
*For any* user with WhatsApp language settings or phone number region data, the Indic_Guardian should infer their preferred dialect correctly
**Validates: Requirements 3.2**

Property 11: Preference Persistence
*For any* user whose dialect preference is stored, subsequent requests should use the same dialect without re-prompting
**Validates: Requirements 3.5**

Property 12: Summary Length Constraint
*For any* extracted text exceeding 500 words, the Summarization_Engine should produce a summary between 70-80 words
**Validates: Requirements 4.1**

Property 13: Scheme Name Preservation
*For any* document containing government scheme names (PMAY, MGNREGA, PM-Kisan, etc.), the summary should retain these names exactly as they appear in the original text
**Validates: Requirements 4.5**

Property 14: Summarization Performance Bound
*For any* extracted text, the Summarization_Engine should complete summarization within 10 seconds
**Validates: Requirements 4.6**

Property 15: Low Confidence Disclaimer
*For any* summarization with confidence score below 85%, the final audio response should include a disclaimer
**Validates: Requirements 4.7**

Property 16: Speaking Rate Consistency
*For any* generated audio, the TTS_Engine should produce speech at 140 words per minute (±10 WPM tolerance)
**Validates: Requirements 5.2**

Property 17: Voice Availability
*For any* supported language, the TTS_Engine should have both male and female voice options available
**Validates: Requirements 5.3**

Property 18: Audio Format Compliance
*For any* generated audio file, it should be in valid AAC format suitable for WhatsApp delivery
**Validates: Requirements 5.5**

Property 19: TTS Performance Bound
*For any* 70-80 word summary, the TTS_Engine should complete audio generation within 8 seconds
**Validates: Requirements 5.6**

Property 20: Audio Volume Normalization
*For any* generated audio file, the LUFS level should be -16 (±1 LUFS tolerance) for consistent playback
**Validates: Requirements 5.7**

Property 21: Audio Delivery Timeliness
*For any* completed audio file, the WhatsApp_Gateway should deliver it to the user within 2 seconds
**Validates: Requirements 6.1**

Property 22: End-to-End Pipeline Performance
*For any* document upload, the complete pipeline from image receipt to audio delivery should complete within 30 seconds
**Validates: Requirements 6.2**

Property 23: Delivery Retry with Exhaustion Handling
*For any* audio delivery that fails, the WhatsApp_Gateway should retry up to 3 times with exponential backoff, and if all retries fail, should notify the user with an error message and log the failure
**Validates: Requirements 6.3, 6.4**

Property 24: Audio Caption Inclusion
*For any* audio message delivered, it should include a non-empty text caption summarizing the document type and key points
**Validates: Requirements 6.5**

Property 25: Encryption Round-Trip
*For any* document image, extracted text, or audio file, encrypting then decrypting should produce data identical to the original
**Validates: Requirements 7.2**

Property 26: Automatic Deletion Scheduling
*For any* completed processing request, the Compliance_Manager should schedule deletion of all associated data (images, text, audio) within 24 hours
**Validates: Requirements 7.4**

Property 27: Manual Deletion Completeness
*For any* user-requested data deletion, all associated data should be purged within 48 hours and a confirmation should be sent to the user
**Validates: Requirements 7.5**

Property 28: Audit Log Completeness
*For any* data access or processing operation, a corresponding audit log entry should be created with timestamp, user identifier, data type, action, and purpose
**Validates: Requirements 7.6**

Property 29: Status Update Frequency
*For any* processing request exceeding expected duration, status updates should be sent to the user every 15 seconds
**Validates: Requirements 8.3**

Property 30: Error Message Localization
*For any* system error, the error message sent to the user should be in their preferred language and include support contact information
**Validates: Requirements 8.4**

Property 31: Error Logging Without PII
*For any* error that occurs, the error log should contain sufficient debugging context but should not include sensitive user data like phone numbers or document content
**Validates: Requirements 8.5**

Property 32: Partner Association Tracking
*For any* citizen onboarded through a partner organization, all their document processing requests should be associated with that partner for reporting purposes
**Validates: Requirements 9.3**

Property 33: Queue Notification Under Load
*For any* message received when system capacity is exceeded, the request should be queued and the user should be informed of the expected wait time
**Validates: Requirements 10.2**

Property 34: Document Type Classification
*For any* document containing identifiable markers for PMAY, MGNREGA, PM-Kisan, Aadhaar, land records, ration cards, or legal notices, the system should correctly classify the document type
**Validates: Requirements 11.1**

Property 35: Quality Metrics Collection
*For any* processed document, the system should record OCR accuracy, summarization confidence, and audio quality metrics
**Validates: Requirements 12.1**

Property 36: Quality Alert Triggering
*For any* processing request where quality metrics fall below defined thresholds, an administrator alert should be triggered and the document should be flagged
**Validates: Requirements 12.2**

Property 37: Audit Sample Anonymization
*For any* document sampled for quality audits, personally identifiable information should be removed or anonymized before storage
**Validates: Requirements 12.4**

Property 38: Feedback Correlation
*For any* user feedback submitted, it should be correctly correlated with the corresponding processing logs using the request ID
**Validates: Requirements 12.5**

Property 39: Service Provider Selection with Fallback
*For any* TTS or translation request, the system should use Bhashini services when available, and automatically fall back to alternative providers (AI4Bharat) when Bhashini is unavailable
**Validates: Requirements 13.1, 13.2**

Property 40: Bhashini Usage Reporting
*For any* processing request that uses Bhashini services, usage statistics should be reported to Bhashini endpoints for national tracking
**Validates: Requirements 13.3**

Property 41: Bhashini Rate Limit Compliance
*For any* sequence of Bhashini API calls, the system should respect rate limits and include proper authentication headers
**Validates: Requirements 13.4**

## Error Handling

### Error Categories

The system handles four categories of errors:

1. **User Errors**: Invalid inputs, unsupported formats, unclear images
2. **Processing Errors**: OCR failures, summarization failures, TTS failures
3. **System Errors**: Service unavailability, timeout, resource exhaustion
4. **Compliance Errors**: Consent not given, data retention violations

### Error Handling Strategy

**User Errors:**
- Provide clear, actionable feedback in user's language
- Suggest corrective actions (e.g., "Please send a clearer image")
- Do not log sensitive data
- Do not charge/count against quotas

**Processing Errors:**
- Retry with exponential backoff (3 attempts)
- Fall back to alternative services when available
- Flag for manual review if confidence is low
- Notify user with estimated resolution time
- Log errors with request ID for debugging

**System Errors:**
- Return generic error message to user
- Log detailed error with stack trace
- Alert on-call engineer if error rate exceeds threshold
- Provide support contact information
- Ensure graceful degradation (queue requests if possible)

**Compliance Errors:**
- Block processing immediately
- Request consent if missing
- Notify user of compliance requirement
- Log compliance violation for audit
- Do not proceed until resolved

### Error Response Format

All error messages follow this structure:

```python
@dataclass
class ErrorResponse:
    error_code: str  # e.g., "OCR_FAILED", "INVALID_FORMAT"
    user_message: str  # Localized, user-friendly message
    suggested_action: str  # What user should do next
    support_contact: Optional[str]  # For system errors
    request_id: str  # For tracking
    timestamp: datetime
```

### Retry Logic

**OCR Retry:**
- Retry with different preprocessing settings
- Try alternative OCR engine (Surya → PaddleOCR)
- Maximum 2 retries
- Total timeout: 15 seconds

**Summarization Retry:**
- Retry with adjusted temperature
- Try alternative LLM (Krutrim-2 → BharatGPT)
- Maximum 2 retries
- Total timeout: 20 seconds

**TTS Retry:**
- Retry with alternative voice
- Try alternative TTS engine (Bhashini → AI4Bharat)
- Maximum 2 retries
- Total timeout: 15 seconds

**Delivery Retry:**
- Exponential backoff: 1s, 2s, 4s
- Maximum 3 retries
- Total timeout: 10 seconds
- Log failure and notify user if all retries fail

### Circuit Breaker Pattern

Implement circuit breakers for external services:

```python
class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, timeout_seconds: int = 60):
        self.failure_threshold = failure_threshold
        self.timeout_seconds = timeout_seconds
        self.failure_count = 0
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout_seconds:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpenError()
        
        try:
            result = func(*args, **kwargs)
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise e
```

Apply circuit breakers to:
- WhatsApp Business API calls
- Bhashini API calls
- OCR service calls
- LLM API calls
- TTS service calls

## Testing Strategy

### Dual Testing Approach

The Indic-Guardian system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of document processing (e.g., sample PMAY document)
- Edge cases (empty images, corrupted files, extremely long text)
- Error conditions (service unavailable, timeout, invalid credentials)
- Integration points (WhatsApp webhook parsing, Bhashini API responses)
- Compliance workflows (consent flow, deletion flow)

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs (e.g., encryption round-trip)
- Performance bounds across random inputs (e.g., OCR within 8 seconds)
- Input validation across all possible formats and sizes
- Language/dialect handling across all supported languages
- Data integrity throughout the pipeline

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Testing Library**: Use `hypothesis` for Python property-based testing

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Seed for reproducibility: Set via environment variable
- Deadline: 30 seconds per test case (some involve actual OCR/LLM calls)
- Shrinking: Enabled to find minimal failing examples

**Test Tagging**:
Each property test must include a comment referencing the design document property:

```python
@given(document_image=valid_document_images())
@settings(max_examples=100)
def test_ocr_accuracy_threshold(document_image):
    """
    Feature: indic-guardian, Property 4: OCR Accuracy Threshold
    For any clear document image containing Indic scripts, the OCR_Engine 
    should extract text with at least 95% character-level accuracy.
    """
    # Test implementation
```

### Test Data Strategy

**Synthetic Data Generation**:
- Generate synthetic documents with known text using Indic fonts
- Create documents with various layouts (single column, multi-column, tables)
- Generate images with controlled quality levels (clear, blurry, low contrast)
- Create text samples in all 22+ supported languages

**Real Data Samples**:
- Maintain anonymized samples of real government documents
- Include examples of PMAY, MGNREGA, PM-Kisan, Aadhaar, land records
- Cover various document qualities and formats
- Update quarterly with new document types

**Ground Truth**:
- Maintain ground truth text for OCR accuracy testing
- Include human-verified summaries for summarization quality
- Store expected audio characteristics (WPM, LUFS) for TTS validation

### Testing Environments

**Local Development**:
- Mock external services (WhatsApp API, Bhashini, LLM APIs)
- Use lightweight OCR/TTS models for fast iteration
- SQLite for database, local Redis for queues

**Staging**:
- Real external services with test credentials
- Production-like infrastructure (Kubernetes, PostgreSQL, Redis)
- Subset of real data for integration testing
- Performance testing with load generation

**Production**:
- Continuous monitoring and alerting
- Canary deployments for new versions
- A/B testing for model improvements
- Real-time quality metrics collection

### Performance Testing

**Load Testing**:
- Simulate 500 messages/second sustained load
- Test 3x traffic spikes (1500 messages/second)
- Measure end-to-end latency under load
- Verify auto-scaling triggers correctly

**Latency Testing**:
- Measure each pipeline stage independently
- Verify 30-second end-to-end target
- Test with various document sizes and complexities
- Monitor tail latencies (p95, p99)

**Stress Testing**:
- Test system behavior at 10x normal load
- Verify graceful degradation (queueing, not dropping)
- Test recovery after service failures
- Verify data integrity under stress

### Compliance Testing

**DPDP Act Validation**:
- Verify consent flow for new users
- Test data deletion within required timeframes
- Validate encryption at rest and in transit
- Audit log completeness and retention
- Test user rights (access, deletion, correction)

**Security Testing**:
- Penetration testing for API endpoints
- Verify authentication and authorization
- Test for injection vulnerabilities
- Validate secure key management
- Test data anonymization in logs

### Continuous Integration

**CI Pipeline**:
1. Lint and format checks (black, flake8, mypy)
2. Unit tests (pytest)
3. Property-based tests (hypothesis)
4. Integration tests (with mocked services)
5. Security scans (bandit, safety)
6. Build Docker images
7. Deploy to staging
8. Run smoke tests
9. Performance regression tests

**Quality Gates**:
- Test coverage > 80%
- All property tests pass (100 iterations each)
- No high-severity security vulnerabilities
- Latency regression < 10% vs baseline
- Zero compliance violations

### Monitoring and Observability

**Metrics**:
- Request rate, error rate, latency (RED metrics)
- Queue depth and processing time per stage
- OCR accuracy, summarization confidence, audio quality
- External service availability and latency
- Resource utilization (CPU, memory, disk)

**Logging**:
- Structured JSON logs with request ID
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Sensitive data redaction in logs
- Centralized log aggregation (ELK stack or similar)

**Tracing**:
- Distributed tracing for end-to-end request flow
- Trace each pipeline stage with timing
- Correlate traces with logs using request ID
- Identify bottlenecks and optimization opportunities

**Alerting**:
- Error rate > 5% for 5 minutes
- Latency p95 > 35 seconds for 5 minutes
- Queue depth > 1000 for 10 minutes
- External service unavailable for 2 minutes
- Quality metrics below threshold for 10 minutes
- Compliance violations (immediate alert)
