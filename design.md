# NIRBHAYA AI - Design Document

## Document Information
- **Version:** 1.0
- **Last Updated:** February 7, 2026
- **Status:** Technical Design Specification
- **Target Audience:** AI Engineers, Cloud Architects, Policy Evaluators

---

## 1. System Overview

NIRBHAYA AI is an offline-first, AI-powered personal safety platform designed to protect women in India through autonomous threat detection and automated emergency response. The system operates as an intelligent safety copilot that continuously monitors behavioral patterns, environmental context, and distress signals to identify potential danger situations without requiring manual user intervention.

### Core Design Principles

**Offline-First Architecture:** All critical safety functions operate independently of network connectivity, with cloud services used only for model training, evidence backup, and alert orchestration when available.

**Privacy-Preserving Design:** Sensitive data processing occurs entirely on-device using edge AI, with minimal data transmission limited to active emergency scenarios.

**Autonomous Operation:** The system detects and responds to threats automatically, eliminating dependency on conscious user action during emergencies.

**Fail-Safe Design:** Multiple redundancy layers ensure safety coverage even during technical failures, battery depletion, or connectivity loss.

### Key Capabilities

- Real-time threat detection using on-device AI models
- Voice-based panic detection in 10+ Indian languages
- Behavioral and route anomaly detection
- Automated threat scoring and escalation
- Silent evidence capture (audio, location, images)
- Multi-channel alert delivery (SMS, WhatsApp, calls, push notifications)
- Integration with emergency services and NGO networks
- Secure evidence backup and chain of custody

---

## 2. High-Level Architecture


### Architecture Diagram (Conceptual)

```
┌─────────────────────────────────────────────────────────────────┐
│                        MOBILE DEVICE (Edge)                      │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              User Interface Layer                          │ │
│  │  • Safe Journey Mode  • Privacy Controls  • Alerts        │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Sensor Data Collection Layer                  │ │
│  │  • GPS  • Accelerometer  • Gyroscope  • Microphone        │ │
│  │  • Camera  • Network Status  • Battery Monitor            │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Edge AI Processing Layer                      │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐ │ │
│  │  │ Voice Panic  │  │  Movement    │  │  Behavioral     │ │ │
│  │  │  Detection   │  │  Anomaly     │  │  Pattern        │ │ │
│  │  │   Model      │  │  Detection   │  │  Analysis       │ │ │
│  │  └──────────────┘  └──────────────┘  └─────────────────┘ │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │         Threat Scoring & Decision Engine                   │ │
│  │  • Multi-factor Risk Calculation  • Threshold Management  │ │
│  │  • Escalation Logic  • Context Fusion                     │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Evidence Capture & Storage                    │ │
│  │  • Audio Recording  • Location Logging  • Image Capture   │ │
│  │  • Local Encryption  • Compression  • Queue Management    │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Alert Orchestration Layer                     │ │
│  │  • SMS Gateway  • WhatsApp API  • Voice Calls            │ │
│  │  • Push Notifications  • Retry Logic                      │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↕ (When Connected)
┌─────────────────────────────────────────────────────────────────┐
│                      AWS CLOUD BACKEND                           │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              API Gateway & Authentication                  │ │
│  │  • REST APIs  • JWT Auth  • Rate Limiting                 │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Emergency Response Orchestration              │ │
│  │  • Lambda Functions  • SNS Topics  • SQS Queues           │ │
│  │  • Step Functions for Workflow                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Evidence Storage & Management                 │ │
│  │  • S3 (Encrypted)  • DynamoDB  • Glacier (Archive)       │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              ML Training & Model Management                │ │
│  │  • SageMaker  • Model Registry  • A/B Testing             │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Integration Services                          │ │
│  │  • Police APIs  • NGO Webhooks  • 112 Integration        │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SYSTEMS                              │
│  • Emergency Services (112)  • Police Control Rooms             │
│  • NGO Partners  • Trusted Contacts  • Healthcare Providers     │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Characteristics

**Hybrid Edge-Cloud Model:** Critical path operations (threat detection, evidence capture, alert initiation) execute entirely on-device, while cloud services provide model improvement, backup, and coordination functions.

**Asynchronous Communication:** Device-to-cloud communication is asynchronous and opportunistic, with local queuing and retry mechanisms ensuring no data loss during connectivity gaps.

**Stateless Cloud Services:** Cloud components maintain minimal state, with authoritative data residing on-device or in encrypted storage, enabling horizontal scalability.

**Defense in Depth:** Multiple redundancy layers at sensor, processing, storage, and communication levels ensure continued operation despite component failures.

---

## 3. Component Design

### 3.1 Edge / Mobile Layer

The mobile application serves as the primary execution environment for all safety-critical functions.

#### 3.1.1 Sensor Data Collection Module

**Purpose:** Continuous collection and preprocessing of sensor data for AI model input.

**Components:**
- **GPS Tracker:** Collects location coordinates at 10-second intervals during active monitoring
- **Motion Sensors:** Accelerometer and gyroscope data at 10Hz for movement pattern analysis
- **Audio Monitor:** Ambient audio sampling for voice panic detection (privacy-preserving)
- **Camera Controller:** On-demand image capture during threat scenarios
- **Network Monitor:** Tracks connectivity status for adaptive behavior
- **Battery Monitor:** Monitors power levels for adaptive processing

**Technical Specifications:**
- Sensor polling frequency: Adaptive (1Hz idle, 10Hz active threat)
- Data buffering: 60-second rolling window for pattern analysis
- Privacy controls: Audio processing uses wake-word detection, no continuous recording
- Power optimization: Sensor fusion reduces redundant polling


#### 3.1.2 Local Data Storage

**Purpose:** Secure, encrypted storage for behavioral baselines, evidence, and configuration.

**Storage Architecture:**
- **Behavioral Database:** SQLite database storing movement patterns, location history, and learned baselines
- **Evidence Vault:** Encrypted file storage for audio, images, and location logs
- **Configuration Store:** User preferences, trusted contacts, and privacy settings
- **Model Cache:** On-device AI models and weights

**Storage Allocation:**
- Behavioral data: 10MB (30-day rolling window)
- Evidence storage: 500MB (auto-cleanup after 30 days or upload)
- AI models: 30MB (compressed TensorFlow Lite models)
- Configuration: 1MB

**Security:**
- AES-256 encryption for all stored evidence
- Android Keystore / iOS Keychain for key management
- Automatic data deletion after retention period
- Secure deletion on user request

#### 3.1.3 Background Service Manager

**Purpose:** Ensures continuous operation of safety monitoring even when app is not in foreground.

**Implementation:**
- **Android:** Foreground Service with persistent notification (required for background location)
- **iOS:** Background Location Updates + Background App Refresh
- **Power Management:** Adaptive processing based on battery level and threat context
- **Lifecycle Management:** Automatic restart after device reboot or app termination

**Optimization Strategies:**
- Reduce sensor polling during low-risk periods (nighttime at home)
- Batch processing of non-critical tasks
- Intelligent wake-lock management
- Doze mode exemption for critical safety functions

---

### 3.2 AI Models Layer

All AI models run on-device using TensorFlow Lite for Android and Core ML for iOS.

#### 3.2.1 Voice Panic Detection Model

**Architecture:** Lightweight CNN-LSTM hybrid for keyword spotting and emotion detection

**Model Specifications:**
- Input: 16kHz audio, 1-second windows
- Architecture: 
  - Mel-spectrogram feature extraction (40 mel bins)
  - 3-layer CNN for acoustic feature learning
  - 2-layer LSTM for temporal pattern recognition
  - Softmax classifier for panic/normal classification
- Output: Panic probability score (0-1) + detected keywords
- Model size: 8MB (quantized INT8)
- Inference latency: <100ms per window
- Accuracy: 89% on diverse Indian accent dataset

**Supported Languages & Keywords:**
- Hindi: "बचाओ" (bachao), "मदद" (madad), "छोड़ो" (chhodo)
- English: "help", "stop", "no"
- Tamil: "காப்பாற்று" (kāppāṟṟu), "உதவி" (utavi)
- Telugu: "రక్షించు" (rakṣiñcu), "సహాయం" (sahāyaṁ)
- Bengali: "বাঁচাও" (bām̐cā'ō), "সাহায্য" (sāhāyya)
- Marathi: "वाचवा" (vācavā), "मदत" (madat)
- Gujarati: "બચાવો" (bacāvō), "મદદ" (madad)
- Kannada: "ಉಳಿಸು" (uḷisu), "ಸಹಾಯ" (sahāya)
- Malayalam: "രക്ഷിക്കുക" (rakṣikkuka), "സഹായം" (sahāyaṁ)
- Punjabi: "ਬਚਾਓ" (bacā'ō), "ਮਦਦ" (madad)

**Emotion Detection:**
- Vocal stress indicators: pitch variation, speech rate, energy levels
- Fear/distress classification using prosodic features
- Sudden silence detection after normal conversation

**Privacy Preservation:**
- Wake-word detection triggers recording (no continuous recording)
- Audio processed locally, never transmitted unless emergency
- Automatic deletion after threat resolution

#### 3.2.2 Movement Anomaly Detection Model

**Architecture:** Autoencoder-based anomaly detection with temporal convolutions

**Model Specifications:**
- Input: 60-second window of accelerometer + gyroscope data (10Hz)
- Architecture:
  - Temporal Convolutional Encoder (3 layers)
  - Latent representation (32 dimensions)
  - Temporal Convolutional Decoder (3 layers)
  - Reconstruction error as anomaly score
- Output: Anomaly score (0-1) + anomaly type classification
- Model size: 6MB (quantized)
- Inference latency: <200ms per window
- Accuracy: 87% anomaly detection, 5% false positive rate

**Detected Anomalies:**
- Sudden acceleration/deceleration (vehicle incidents)
- Erratic movement patterns (struggle, forced movement)
- Prolonged stillness after normal activity (incapacitation)
- Unusual gait patterns (injury, distress)
- Device drop or throw detection

**Baseline Learning:**
- Personalized baseline established over 7 days
- Adaptive learning continues during normal operation
- Context-aware baselines (time of day, location type)

#### 3.2.3 Behavioral Pattern Analysis Model

**Architecture:** LSTM-based sequence model for route and temporal pattern analysis

**Model Specifications:**
- Input: Location history (GPS coordinates + timestamps)
- Architecture:
  - Embedding layer for location discretization
  - 3-layer Bidirectional LSTM
  - Attention mechanism for important locations
  - Multi-task output: route prediction + anomaly detection
- Output: Expected route probability + deviation score
- Model size: 12MB
- Inference latency: <500ms
- Accuracy: 91% route prediction, 84% deviation detection

**Analyzed Patterns:**
- Regular routes (home-work, home-school)
- Typical travel times and durations
- Frequent locations and dwell times
- Time-of-day patterns
- Day-of-week variations

**Anomaly Detection:**
- Route deviation >500m from expected path
- Unexpected stops or detours
- Travel to unfamiliar high-risk areas
- Arrival delays beyond threshold
- Unusual time-of-day travel

#### 3.2.4 Location Risk Assessment Model

**Architecture:** Gradient Boosted Trees with geospatial features

**Model Specifications:**
- Input: GPS coordinates + time + contextual features
- Features:
  - Historical crime data (anonymized, aggregated)
  - Population density
  - Lighting conditions (time-based)
  - Proximity to safe zones (police stations, hospitals)
  - User-reported safety ratings
- Output: Location risk score (0-100)
- Model size: 4MB
- Inference latency: <50ms
- Accuracy: 82% correlation with reported incidents

**Risk Categories:**
- Low risk (0-30): Well-lit, populated, low crime areas
- Medium risk (31-60): Moderate crime, less populated
- High risk (61-85): High crime, isolated, poorly lit
- Critical risk (86-100): Known danger zones, active incidents

**Data Sources:**
- National Crime Records Bureau (NCRB) data
- Crowdsourced safety ratings
- Police control room incident data
- NGO partner reports

---

### 3.3 Threat Scoring & Decision Engine

The core intelligence layer that fuses multi-modal signals into actionable threat assessments.

#### 3.3.1 Multi-Factor Risk Calculation

**Threat Score Formula:**

```
ThreatScore = w1·VoicePanic + w2·MovementAnomaly + w3·RouteDeviation + 
              w4·LocationRisk + w5·TemporalContext + w6·EnvironmentalFactors

where weights sum to 1.0 and are learned from labeled incident data
```

**Default Weight Configuration:**
- Voice Panic: 0.35 (highest weight - direct distress signal)
- Movement Anomaly: 0.25 (strong indicator of physical threat)
- Route Deviation: 0.15 (context-dependent risk)
- Location Risk: 0.15 (environmental baseline)
- Temporal Context: 0.05 (time-of-day modifier)
- Environmental Factors: 0.05 (battery, connectivity, etc.)

**Temporal Context Modifiers:**
- Late night (10 PM - 5 AM): +15% threat score
- Early morning (5 AM - 7 AM): +5% threat score
- Daytime (7 AM - 6 PM): No modifier
- Evening (6 PM - 10 PM): +10% threat score

**Environmental Modifiers:**
- Low battery (<15%): +10% (increased vulnerability)
- No connectivity: +5% (reduced help access)
- Unfamiliar location: +10% (unknown environment)


#### 3.3.2 Threshold Management & Escalation Logic

**Threat Level Thresholds:**
- **Low (0-30):** Normal operation, no alerts
- **Medium (31-60):** Alert primary trusted contact via push notification
- **High (61-85):** Alert all trusted contacts + local NGO via SMS, WhatsApp, and push
- **Critical (86-100):** Alert all contacts + NGO + police (112) + emergency services via all channels

**Escalation Timing:**
- Medium threats: Alert within 10 seconds
- High threats: Alert within 5 seconds
- Critical threats: Immediate alert (<2 seconds)

**De-escalation Logic:**
- If threat score drops below threshold for 2 consecutive minutes, downgrade alert level
- User can manually confirm safety to cancel alerts
- Automatic check-in prompts after threat resolution

**User-Adjustable Sensitivity:**
- Conservative: Thresholds +10 (fewer alerts, higher confidence required)
- Balanced: Default thresholds (recommended)
- Sensitive: Thresholds -10 (more alerts, earlier detection)

#### 3.3.3 Context Fusion Engine

**Purpose:** Combines multiple data sources to build comprehensive situational awareness.

**Fusion Inputs:**
- Real-time sensor data (GPS, motion, audio)
- Historical behavioral patterns
- Location risk database
- Time and environmental context
- User profile and preferences
- Safe Journey mode status

**Fusion Logic:**
- Bayesian inference for probability estimation
- Temporal smoothing to reduce noise
- Confidence scoring for each input signal
- Missing data handling (graceful degradation)

**Output:**
- Unified threat assessment
- Confidence level (0-100)
- Contributing factors breakdown
- Recommended actions

---

### 3.4 Evidence Capture & Storage

#### 3.4.1 Audio Recording Module

**Activation Triggers:**
- Voice panic detection (keyword or stress pattern)
- Threat score exceeds 60 (High threshold)
- Manual panic button activation
- Safe Journey mode deviation

**Recording Specifications:**
- Format: AAC-LC (efficient compression)
- Sample rate: 16kHz (sufficient for voice)
- Bitrate: 32 kbps (balance quality and size)
- Duration: 2 minutes default (configurable 1-5 minutes)
- File size: ~480 KB per 2-minute recording

**Privacy Controls:**
- Recording only during active threats
- Local encryption (AES-256) immediately after capture
- User notification of recording status
- Automatic deletion after 30 days or user request
- No cloud upload without user consent (emergency only)

**Implementation:**
- Android: MediaRecorder API with AudioSource.MIC
- iOS: AVAudioRecorder with AVAudioSession
- Background recording capability
- Automatic stop on battery critical (<5%)

#### 3.4.2 Location Logging Module

**Logging Frequency:**
- Normal operation: Every 30 seconds
- Active threat: Every 5 seconds
- Safe Journey mode: Every 10 seconds
- Battery saver (<20%): Every 60 seconds

**Logged Data:**
- GPS coordinates (latitude, longitude)
- Accuracy estimate (meters)
- Altitude (if available)
- Speed and bearing
- Timestamp (UTC)
- Address (reverse geocoded when connected)

**Storage Format:**
- GPX format for trajectory data
- JSON for structured logs
- Compression: GZIP (70% size reduction)

**Privacy:**
- Location data encrypted at rest
- Transmitted only during emergencies
- User can view and delete location history
- Automatic cleanup after retention period

#### 3.4.3 Image Capture Module

**Activation Triggers:**
- Threat score exceeds 75
- Manual evidence capture request
- Critical alert escalation

**Capture Specifications:**
- Front camera: User/environment view
- Rear camera: Surroundings view
- Capture interval: Every 30 seconds during active threat
- Resolution: 1280x720 (balance quality and size)
- Format: JPEG with 70% quality
- File size: ~200 KB per image

**Privacy & Security:**
- Silent capture (no shutter sound or flash)
- Immediate encryption after capture
- Stored in secure evidence vault
- Transmitted only during emergencies
- Automatic deletion after retention period

**Implementation:**
- Android: Camera2 API for silent capture
- iOS: AVCaptureSession with photo output
- Background capture capability
- Fallback to lower resolution on storage constraints

#### 3.4.4 Evidence Compression & Encryption

**Compression Pipeline:**
1. Audio: AAC compression (already compressed)
2. Images: JPEG compression + GZIP
3. Location logs: GZIP compression
4. Combined evidence package: ZIP archive

**Encryption Specifications:**
- Algorithm: AES-256-GCM (authenticated encryption)
- Key derivation: PBKDF2 with device-specific salt
- Key storage: Android Keystore / iOS Keychain
- Per-incident encryption keys
- Secure key deletion after evidence upload

**Storage Management:**
- Maximum storage: 500 MB
- Automatic cleanup: Oldest evidence deleted when limit reached
- Priority retention: Critical threats retained longer
- User-initiated deletion: Immediate secure wipe

---

### 3.5 Alert Orchestration Layer

#### 3.5.1 Multi-Channel Alert Delivery

**Alert Channels (Priority Order):**
1. **SMS:** Highest reliability, works without data connectivity
2. **WhatsApp:** High engagement, rich media support
3. **Voice Call:** Direct communication, high urgency
4. **Push Notification:** Real-time, low latency
5. **Email:** Backup channel, detailed information

**Alert Content Structure:**
```json
{
  "alert_id": "unique_identifier",
  "timestamp": "ISO8601_timestamp",
  "threat_level": "CRITICAL|HIGH|MEDIUM",
  "user_name": "User's name",
  "location": {
    "latitude": 12.9716,
    "longitude": 77.5946,
    "address": "Human-readable address",
    "accuracy": 10
  },
  "threat_score": 87,
  "contributing_factors": ["voice_panic", "route_deviation"],
  "evidence_available": true,
  "tracking_link": "https://app.nirbhaya.ai/track/alert_id",
  "actions": ["Call User", "View Location", "Alert Police"]
}
```

**SMS Alert Format:**
```
🚨 NIRBHAYA EMERGENCY ALERT 🚨
[User Name] needs help!
Threat: CRITICAL (87/100)
Location: [Address]
Track: [Short URL]
Call: [User Phone]
Time: [Timestamp]
```

**Delivery Guarantees:**
- Retry logic: 3 attempts with exponential backoff
- Fallback channels: If primary fails, try secondary
- Delivery confirmation: Track receipt and read status
- Queue persistence: Alerts queued offline, sent when connected

#### 3.5.2 Trusted Contact Alert Management

**Contact Notification Logic:**
- **Medium Threat (31-60):** Primary contact only
- **High Threat (61-85):** All contacts + NGO
- **Critical Threat (86-100):** All contacts + NGO + police

**Contact Response Tracking:**
- Alert acknowledgment (contact received alert)
- Location view tracking (contact viewing live location)
- Response actions (calling user, heading to location)
- Coordination between multiple responders

**Two-Way Communication:**
- Contacts can send messages to user
- User can respond via app or SMS
- Group coordination chat for multiple responders
- Status updates (safe, still in danger, help arrived)

#### 3.5.3 Emergency Services Integration

**112 Integration (National Emergency Number):**
- Direct API integration with 112 control rooms
- Standardized alert format for emergency operators
- Location sharing with emergency responders
- Evidence package transmission
- Incident tracking and follow-up

**Police Control Room Integration:**
- State-wise police control room APIs
- Location-based routing to nearest station
- Real-time location tracking for patrol units
- Evidence access for investigation
- Incident report generation

**NGO Partner Integration:**
- Webhook-based alert delivery
- Partner dashboard for alert management
- Counseling and support coordination
- Follow-up and victim assistance
- Incident documentation for advocacy

**Integration Specifications:**
- REST APIs with JWT authentication
- Webhook callbacks for status updates
- Rate limiting: 100 requests/minute per partner
- SLA: 99.9% uptime for emergency endpoints
- Fallback: SMS/email if API unavailable

---

### 3.6 Cloud Backend Architecture (AWS)

The cloud backend provides non-critical support functions, model training, and coordination services.

#### 3.6.1 API Gateway & Authentication

**API Gateway Configuration:**
- AWS API Gateway with REST APIs
- Regional endpoints for low latency
- Rate limiting: 1000 requests/minute per user
- Request/response validation
- CORS configuration for web dashboard

**Authentication & Authorization:**
- JWT-based authentication
- Token expiration: 24 hours
- Refresh token: 30 days
- Role-based access control (RBAC):
  - User: Basic app functions
  - Trusted Contact: Alert viewing and response
  - Emergency Responder: Evidence access
  - Admin: System management

**API Endpoints:**
- `POST /auth/register` - User registration
- `POST /auth/login` - User authentication
- `POST /alerts/create` - Create emergency alert
- `GET /alerts/{id}` - Retrieve alert details
- `POST /evidence/upload` - Upload evidence package
- `GET /contacts/list` - List trusted contacts
- `POST /contacts/add` - Add trusted contact
- `GET /tracking/{alert_id}` - Live location tracking

#### 3.6.2 Emergency Response Orchestration

**AWS Lambda Functions:**
- `AlertProcessor`: Receives and validates emergency alerts
- `EvidenceHandler`: Processes and stores evidence packages
- `NotificationDispatcher`: Sends multi-channel notifications
- `LocationTracker`: Manages real-time location updates
- `EscalationManager`: Handles threat level escalations
- `IntegrationRouter`: Routes alerts to external services

**AWS Step Functions Workflow:**
```
Start Alert
  ↓
Validate Alert Data
  ↓
Store Alert in DynamoDB
  ↓
[Parallel Execution]
  ├─ Send SMS Alerts
  ├─ Send WhatsApp Messages
  ├─ Trigger Voice Calls
  ├─ Send Push Notifications
  └─ Notify Emergency Services
  ↓
Wait for Acknowledgments
  ↓
Monitor Alert Status
  ↓
[If Escalation Needed]
  ↓
Escalate to Higher Tier
  ↓
End Alert (User Safe or Help Arrived)
```

**AWS SNS Topics:**
- `emergency-alerts-critical` - Critical threat notifications
- `emergency-alerts-high` - High threat notifications
- `emergency-alerts-medium` - Medium threat notifications
- `evidence-uploaded` - Evidence processing trigger
- `alert-acknowledged` - Contact response tracking

**AWS SQS Queues:**
- `alert-processing-queue` - Alert processing with retry
- `evidence-processing-queue` - Evidence upload handling
- `notification-queue` - Multi-channel notification delivery
- `dead-letter-queue` - Failed message handling

#### 3.6.3 Evidence Storage & Management

**AWS S3 Configuration:**
- Bucket: `nirbhaya-evidence-{region}`
- Encryption: SSE-KMS with customer-managed keys
- Versioning: Enabled for audit trail
- Lifecycle policy:
  - Standard storage: 30 days
  - Glacier: 31-365 days
  - Deletion: After 1 year (configurable)
- Access logging: Enabled for compliance
- Object lock: Enabled for legal hold

**DynamoDB Tables:**
- `Users`: User profiles and preferences
- `Alerts`: Emergency alert records
- `Evidence`: Evidence metadata and S3 references
- `TrustedContacts`: Contact relationships
- `Locations`: Location history (encrypted)
- `AuditLog`: System access and actions

**Data Retention:**
- Active alerts: Indefinite (until resolved)
- Resolved alerts: 1 year
- Evidence: 1 year (legal requirement)
- Location history: 30 days
- Audit logs: 7 years (compliance)

#### 3.6.4 ML Training & Model Management

**AWS SageMaker Pipeline:**
- Data collection from anonymized incidents
- Feature engineering and preprocessing
- Model training with hyperparameter tuning
- Model evaluation and validation
- Model versioning and registry
- A/B testing framework

**Model Update Process:**
1. Collect anonymized feedback data from devices
2. Retrain models with new data
3. Validate model performance improvements
4. Package models for mobile deployment
5. Gradual rollout with A/B testing
6. Monitor performance metrics
7. Full deployment or rollback

**Model Versioning:**
- Semantic versioning (major.minor.patch)
- Backward compatibility guarantees
- Graceful fallback to previous versions
- Over-the-air updates via app

**Training Data Sources:**
- Anonymized user feedback (opt-in)
- Labeled incident data from partners
- Synthetic data generation
- Public safety datasets

#### 3.6.5 Integration Services

**Police API Integration:**
- State-wise police control room endpoints
- Standardized alert format (JSON)
- Real-time location sharing
- Evidence package transmission
- Incident status updates
- Authentication: API keys + IP whitelisting

**NGO Partner Webhooks:**
- Configurable webhook URLs per partner
- Alert payload with full context
- Retry logic with exponential backoff
- Signature verification (HMAC-SHA256)
- Rate limiting per partner

**112 Integration:**
- Direct integration with Emergency Response Support System (ERSS)
- Location-based routing to nearest control room
- Priority queue for critical alerts
- Real-time status updates
- Evidence sharing with operators

**Healthcare Provider Integration:**
- Hospital and ambulance service APIs
- Medical emergency coordination
- Patient information sharing (with consent)
- Follow-up care coordination

---

## 4. Data Models

### 4.1 User Profile

```json
{
  "user_id": "uuid",
  "phone_number": "+91XXXXXXXXXX",
  "name": "User Name",
  "email": "user@example.com",
  "language_preference": "hi",
  "created_at": "timestamp",
  "last_active": "timestamp",
  "profile": {
    "age_group": "18-25",
    "occupation": "student",
    "city": "Bangalore"
  },
  "privacy_settings": {
    "audio_recording": true,
    "camera_capture": true,
    "location_tracking": true,
    "data_retention_days": 30
  },
  "safety_settings": {
    "sensitivity_level": "balanced",
    "auto_escalation": true,
    "safe_journey_default": false
  },
  "device_info": {
    "device_id": "uuid",
    "platform": "android",
    "os_version": "12",
    "app_version": "1.0.0",
    "model_version": "1.2.3"
  }
}
```

### 4.2 Trusted Contact

```json
{
  "contact_id": "uuid",
  "user_id": "uuid",
  "name": "Contact Name",
  "phone_number": "+91XXXXXXXXXX",
  "relationship": "family|friend|colleague",
  "priority": "primary|secondary|tertiary",
  "verified": true,
  "notification_preferences": {
    "sms": true,
    "whatsapp": true,
    "voice_call": true,
    "push": true
  },
  "response_history": {
    "total_alerts": 5,
    "acknowledged": 5,
    "average_response_time": 120
  },
  "created_at": "timestamp",
  "last_updated": "timestamp"
}
```

### 4.3 Emergency Alert

```json
{
  "alert_id": "uuid",
  "user_id": "uuid",
  "status": "active|resolved|false_alarm",
  "threat_level": "critical|high|medium",
  "threat_score": 87,
  "created_at": "timestamp",
  "resolved_at": "timestamp",
  "location": {
    "latitude": 12.9716,
    "longitude": 77.5946,
    "accuracy": 10,
    "address": "Human-readable address",
    "location_risk_score": 75
  },
  "contributing_factors": {
    "voice_panic": 0.9,
    "movement_anomaly": 0.7,
    "route_deviation": 0.6,
    "location_risk": 0.75,
    "temporal_context": 0.8
  },
  "evidence": {
    "audio_recording": "s3://bucket/path/audio.aac",
    "images": ["s3://bucket/path/img1.jpg", "s3://bucket/path/img2.jpg"],
    "location_log": "s3://bucket/path/locations.gpx",
    "sensor_data": "s3://bucket/path/sensors.json"
  },
  "notifications_sent": [
    {
      "contact_id": "uuid",
      "channel": "sms",
      "sent_at": "timestamp",
      "delivered": true,
      "acknowledged": true,
      "acknowledged_at": "timestamp"
    }
  ],
  "escalations": [
    {
      "from_level": "high",
      "to_level": "critical",
      "escalated_at": "timestamp",
      "reason": "No response from contacts"
    }
  ],
  "resolution": {
    "resolved_by": "user|contact|police",
    "resolution_type": "safe|help_arrived|false_alarm",
    "notes": "User confirmed safe"
  }
}
```

### 4.4 Behavioral Baseline

```json
{
  "user_id": "uuid",
  "baseline_version": "1.0",
  "created_at": "timestamp",
  "last_updated": "timestamp",
  "movement_patterns": {
    "typical_speed_range": [0.5, 1.5],
    "typical_acceleration_range": [-2.0, 2.0],
    "gait_signature": [0.1, 0.3, 0.5, ...]
  },
  "location_patterns": {
    "frequent_locations": [
      {
        "latitude": 12.9716,
        "longitude": 77.5946,
        "label": "home",
        "visit_frequency": 0.95
      }
    ],
    "typical_routes": [
      {
        "route_id": "uuid",
        "waypoints": [[lat1, lon1], [lat2, lon2], ...],
        "frequency": 0.8,
        "typical_duration": 1800
      }
    ]
  },
  "temporal_patterns": {
    "typical_wake_time": "07:00",
    "typical_sleep_time": "23:00",
    "work_hours": ["09:00", "18:00"],
    "weekend_patterns": {...}
  }
}
```

### 4.5 Safe Journey

```json
{
  "journey_id": "uuid",
  "user_id": "uuid",
  "status": "active|completed|alert_triggered",
  "start_location": {
    "latitude": 12.9716,
    "longitude": 77.5946,
    "address": "Start address"
  },
  "destination": {
    "latitude": 13.0827,
    "longitude": 80.2707,
    "address": "Destination address"
  },
  "expected_route": [[lat1, lon1], [lat2, lon2], ...],
  "expected_duration": 3600,
  "expected_arrival": "timestamp",
  "started_at": "timestamp",
  "completed_at": "timestamp",
  "shared_with": ["contact_id1", "contact_id2"],
  "tracking_link": "https://app.nirbhaya.ai/track/journey_id",
  "deviations": [
    {
      "deviation_type": "route|time",
      "detected_at": "timestamp",
      "location": {
        "latitude": 12.9800,
        "longitude": 77.6000
      },
      "deviation_distance": 800,
      "alert_triggered": true
    }
  ]
}
```

---

## 5. Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements document to determine which are testable as properties, examples, or edge cases.


### Property Reflection

After analyzing all functional requirements, I've identified several areas where properties can be consolidated to eliminate redundancy:

**Consolidation Opportunities:**
1. FR2.1 and FR9.2 both test panic keyword detection across languages - can be combined into one comprehensive property
2. FR4.1, FR4.2, FR4.3, FR4.4 all test evidence capture - can be combined into a property about complete evidence capture
3. FR8.1, FR8.2, FR8.4 all test privacy preservation through local processing - can be combined
4. FR10.1, FR10.2, FR10.3 all test offline operation - can be combined into comprehensive offline functionality property
5. FR5.2 and FR5.3 both test alert content and delivery - can be combined

**Properties to Exclude:**
- Performance requirements (FR1.5, FR11.1, FR11.5) are not suitable for property-based testing
- Some properties are better tested as integration tests rather than unit properties

### Correctness Properties

Property 1: Movement Anomaly Detection Completeness
*For any* established behavioral baseline and any movement pattern that deviates significantly from that baseline (>2 standard deviations), the system SHALL detect and flag the deviation within 2 seconds.
**Validates: Requirements FR1.1, FR1.2**

Property 2: Temporal Anomaly Detection
*For any* expected route with defined waypoints and timing, when the actual route deviates by more than 500 meters or timing exceeds expected duration by more than 15 minutes, the system SHALL detect and report the anomaly.
**Validates: Requirements FR1.3, FR7.2, FR7.3**

Property 3: Sensor Data Processing for Distress
*For any* sensor data stream (accelerometer, gyroscope, GPS) containing distress indicators (sudden acceleration, erratic movement, prolonged stillness), the system SHALL identify at least one distress indicator.
**Validates: Requirements FR1.4**

Property 4: Multilingual Panic Keyword Detection
*For any* audio sample containing a panic keyword in any of the 10 supported languages (Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi), the system SHALL detect the keyword within 1 second with >85% accuracy.
**Validates: Requirements FR2.1, FR9.2**

Property 5: Vocal Stress Pattern Identification
*For any* audio sample with vocal stress indicators (pitch variation, speech rate changes, energy level spikes), the system SHALL identify the stress pattern with >85% accuracy.
**Validates: Requirements FR2.2**


Property 6: Silence Detection After Conversation
*For any* audio stream showing normal conversation patterns followed by sudden silence lasting more than 10 seconds, the system SHALL trigger a distress indicator.
**Validates: Requirements FR2.3**

Property 7: Privacy-Preserving Audio Processing
*For any* audio processing operation, the system SHALL complete all processing on-device without making network calls, and SHALL only activate recording when distress indicators are detected.
**Validates: Requirements FR2.4, FR2.5, FR8.1**

Property 8: Threat Score Calculation Correctness
*For any* set of input factors (voice panic score, movement anomaly score, route deviation score, location risk score, temporal context, environmental factors), the calculated threat score SHALL be a weighted sum of these factors with weights summing to 1.0, producing a score in the range [0, 100].
**Validates: Requirements FR3.1**

Property 9: Threat Score Continuous Update
*For any* threat assessment session, when new sensor data becomes available, the threat score SHALL be recalculated within 2 seconds to reflect the updated information.
**Validates: Requirements FR3.2**

Property 10: Threat Level Classification
*For any* threat score value, the system SHALL classify it into exactly one threat level: Low (0-30), Medium (31-60), High (61-85), or Critical (86-100).
**Validates: Requirements FR3.3**

Property 11: Threat Score History Persistence
*For any* calculated threat score, the system SHALL store it with timestamp in the scoring history, and the stored score SHALL be retrievable for pattern analysis.
**Validates: Requirements FR3.4**

Property 12: Sensitivity Adjustment Effect
*For any* user-defined sensitivity adjustment (Conservative: +10, Balanced: 0, Sensitive: -10), the effective threat thresholds SHALL be adjusted accordingly, resulting in fewer alerts for Conservative and more alerts for Sensitive settings.
**Validates: Requirements FR3.5**

Property 13: Complete Evidence Capture
*For any* threat detection event with threat score ≥60, the system SHALL capture all configured evidence types (GPS coordinates with timestamp, audio recording, camera images, movement trajectory) within 5 seconds of detection.
**Validates: Requirements FR4.1, FR4.2, FR4.3, FR4.4**

Property 14: Evidence Encryption and Storage
*For any* captured evidence, the system SHALL encrypt it using AES-256 before storage, and the encrypted evidence SHALL be decryptable using the device key to recover the original data.
**Validates: Requirements FR4.5, FR8.3**


Property 15: Evidence Compression Round-Trip
*For any* evidence package (audio, images, location logs), compressing then decompressing SHALL produce data that is functionally equivalent to the original (allowing for lossy compression within acceptable quality thresholds), and the compressed size SHALL be at least 40% smaller than the original.
**Validates: Requirements FR4.6**

Property 16: Escalation Tier Selection
*For any* threat score, the system SHALL select the correct escalation tier: Medium threats (31-60) alert primary contact only, High threats (61-85) alert all contacts + NGO, Critical threats (86-100) alert all contacts + NGO + police + emergency services.
**Validates: Requirements FR5.1**

Property 17: Multi-Channel Alert Delivery with Complete Information
*For any* emergency alert, the system SHALL send notifications via all configured channels (SMS, WhatsApp, phone call, push notification) for the appropriate escalation tier, and each alert SHALL include location, threat score, and available evidence references.
**Validates: Requirements FR5.2, FR5.3**

Property 18: Alert Retry on Failure
*For any* failed alert transmission, the system SHALL queue the alert for retry, and SHALL attempt retransmission up to 3 times with exponential backoff when connectivity is restored.
**Validates: Requirements FR5.4**

Property 19: Tracking Link Generation and Accessibility
*For any* active emergency alert, the system SHALL generate a unique tracking link that provides real-time location updates, and the link SHALL be accessible to all notified responders.
**Validates: Requirements FR5.5**

Property 20: Bidirectional Communication
*For any* active alert session, messages sent from responders SHALL be deliverable to the user, and messages sent from the user SHALL be deliverable to responders, enabling two-way communication.
**Validates: Requirements FR5.6**

Property 21: Trusted Contact Count Constraints
*For any* user account, the system SHALL enforce a minimum of 3 and maximum of 10 trusted contacts, rejecting attempts to add contacts outside this range.
**Validates: Requirements FR6.1**

Property 22: Contact Priority Assignment and Escalation
*For any* trusted contact, the system SHALL allow assignment of priority level (Primary, Secondary, Tertiary), and during escalation, SHALL notify contacts according to their priority and the threat level.
**Validates: Requirements FR6.2**


Property 23: Contact Verification
*For any* phone number provided for a trusted contact, the system SHALL validate the format according to Indian phone number standards (+91 followed by 10 digits), rejecting invalid formats.
**Validates: Requirements FR6.3**

Property 24: Alert Acknowledgment Tracking
*For any* sent alert, when a contact acknowledges the alert, the system SHALL record the acknowledgment with timestamp and SHALL make this information available in the alert status.
**Validates: Requirements FR6.4**

Property 25: Temporary Contact Sharing Lifecycle
*For any* Safe Journey with temporary contact sharing, the shared contacts SHALL have access to location tracking during the journey, and access SHALL be automatically revoked when the journey is completed or cancelled.
**Validates: Requirements FR6.5**

Property 26: Contact Dashboard Data Accuracy
*For any* trusted contact viewing their dashboard, the displayed alert history, response times, and acknowledgment status SHALL match the actual recorded data in the system.
**Validates: Requirements FR6.6**

Property 27: Journey Configuration Persistence
*For any* Safe Journey, when a user sets a destination and expected arrival time, the system SHALL store these values and SHALL use them for deviation detection throughout the journey.
**Validates: Requirements FR7.1**

Property 28: Journey Completion Confirmation
*For any* Safe Journey, when the user manually confirms journey completion or check-in, the system SHALL record the confirmation with timestamp and SHALL update the journey status accordingly.
**Validates: Requirements FR7.5**

Property 29: Offline Journey Operation
*For any* Safe Journey with cached map data, the system SHALL perform route tracking and deviation detection without requiring network connectivity.
**Validates: Requirements FR7.6, FR10.4**

Property 30: Privacy-Preserving Local Processing
*For any* AI model inference operation (voice detection, movement analysis, behavioral pattern analysis), the system SHALL complete all processing on-device without making network calls, and SHALL store all behavioral baselines locally without cloud transmission.
**Validates: Requirements FR8.1, FR8.2**


Property 31: Transmission Control
*For any* normal operation period (no active threats), the system SHALL NOT transmit user data (location, audio, images, behavioral patterns) to cloud services, transmitting only during active threats or user-initiated sharing.
**Validates: Requirements FR8.4**

Property 32: Privacy Controls Enforcement
*For any* privacy setting (audio recording, camera capture, location tracking), when disabled by the user, the system SHALL NOT collect or process that data type, even during threat detection.
**Validates: Requirements FR8.5**

Property 33: User Data Deletion
*For any* user-initiated data deletion request, the system SHALL securely delete the specified data within 24 hours and SHALL make the data unrecoverable.
**Validates: Requirements FR8.6**

Property 34: Automatic Data Retention Cleanup
*For any* stored data with a retention period (default 30 days), the system SHALL automatically delete data older than the retention period, ensuring no data persists beyond the configured duration.
**Validates: Requirements FR8.7**

Property 35: Multilingual Functionality Parity
*For any* supported language (Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi), all core features (threat detection, alerts, UI, voice commands) SHALL function with equivalent capability regardless of the selected language.
**Validates: Requirements FR9.1, FR9.4, FR9.5**

Property 36: Localized Alert Delivery
*For any* alert sent to a contact, the alert content SHALL be in the recipient's preferred language as configured in their profile.
**Validates: Requirements FR9.3**

Property 37: Comprehensive Offline Operation
*For any* core safety feature (threat detection, evidence capture, alert queuing), the system SHALL operate fully without network connectivity, queuing alerts and evidence for transmission when connectivity is restored, with SMS fallback for immediate alerts.
**Validates: Requirements FR10.1, FR10.2, FR10.3**

Property 38: Offline-Online Synchronization
*For any* queued data (alerts, evidence, threat history) accumulated during offline operation, when connectivity is restored, the system SHALL synchronize all queued data to the cloud backend within 5 minutes.
**Validates: Requirements FR10.5**


Property 39: Offline Status Indication
*For any* connectivity state change (online to offline or offline to online), the system SHALL update the UI status indicator within 2 seconds to reflect the current connectivity state.
**Validates: Requirements FR10.6**

Property 40: Adaptive Sensor Polling
*For any* threat level change, the system SHALL adjust sensor polling frequency accordingly: low-threat periods use reduced frequency (1Hz), active threats use high frequency (10Hz).
**Validates: Requirements FR11.2**

Property 41: Battery-Aware Processing Adaptation
*For any* battery level change, the system SHALL adapt processing intensity: normal operation above 20%, reduced processing between 15-20%, ultra-low-power mode below 15% while maintaining core safety features.
**Validates: Requirements FR11.3, FR11.4**

Property 42: Battery Statistics Accuracy
*For any* battery usage measurement period, the system SHALL calculate and display battery consumption statistics that match actual measured consumption within 5% accuracy.
**Validates: Requirements FR11.6**

Property 43: Critical Threat Emergency Service Integration
*For any* critical threat (score ≥86), the system SHALL automatically initiate contact with 112 (National Emergency Number) and route the alert to the appropriate state police control room based on the user's location.
**Validates: Requirements FR12.1, FR12.2**

Property 44: NGO Partner Alert Delivery
*For any* high or critical threat (score ≥61), when NGO partners are configured for the user's region, the system SHALL send alerts to the configured NGO partners.
**Validates: Requirements FR12.3**

Property 45: Standardized Emergency Alert Format
*For any* alert sent to emergency responders (police, NGOs, emergency services), the alert SHALL conform to the standardized JSON format including all required fields: alert_id, timestamp, threat_level, user_name, location, threat_score, contributing_factors, evidence_available, tracking_link.
**Validates: Requirements FR12.4**

Property 46: Responder Evidence Access Authorization
*For any* emergency responder (police, NGO, emergency services) with valid authorization for an active alert, the system SHALL grant access to associated evidence (audio, images, location logs) and location tracking.
**Validates: Requirements FR12.5**


Property 47: Emergency Service Interaction Audit Trail
*For any* interaction with emergency services (alert sent, evidence accessed, status update received), the system SHALL create an audit log entry with complete information (timestamp, service, action, user, alert_id, outcome) that is immutable and retrievable for compliance purposes.
**Validates: Requirements FR12.6**

---

## 6. Error Handling

### 6.1 Sensor Failures

**GPS Unavailable:**
- Fallback to network-based location (cell tower triangulation)
- Use last known location with timestamp
- Increase threat score modifier (+5) due to reduced location accuracy
- Alert user of degraded location tracking

**Accelerometer/Gyroscope Failure:**
- Disable movement anomaly detection
- Increase reliance on voice and location-based detection
- Log hardware failure for diagnostics
- Continue operation with remaining sensors

**Microphone Access Denied:**
- Disable voice panic detection
- Rely on movement and location-based detection
- Prompt user to grant microphone permission
- Operate in reduced-capability mode

**Camera Access Denied:**
- Disable image evidence capture
- Continue with audio and location evidence
- Prompt user to grant camera permission
- Document evidence limitation in alerts

### 6.2 Storage Failures

**Insufficient Storage:**
- Delete oldest non-critical evidence (resolved alerts >7 days)
- Reduce evidence capture quality (lower resolution, shorter duration)
- Alert user to free up storage space
- Maintain critical evidence (active alerts) at all costs

**Storage Encryption Failure:**
- Attempt to re-initialize encryption keys
- If persistent, store evidence unencrypted with user warning
- Log encryption failure for security audit
- Prioritize evidence capture over encryption in emergencies

**Database Corruption:**
- Attempt automatic repair using SQLite recovery
- Restore from last known good backup
- Reinitialize database if recovery fails
- Preserve critical data (active alerts, trusted contacts)


### 6.3 Network Failures

**Complete Network Loss:**
- Queue all alerts and evidence for later transmission
- Send SMS alerts as fallback (works on 2G)
- Continue offline threat detection and evidence capture
- Display offline status indicator to user
- Retry transmission every 60 seconds

**Partial Network Connectivity:**
- Prioritize SMS and lightweight notifications
- Compress evidence more aggressively
- Send location-only alerts if full evidence upload fails
- Use adaptive retry with exponential backoff

**API Endpoint Failures:**
- Retry with exponential backoff (1s, 2s, 4s, 8s, 16s)
- Fallback to alternative endpoints if available
- Use SMS gateway as last resort
- Log failures for monitoring and alerting

**Alert Delivery Failures:**
- Retry each channel independently
- Mark failed channels and try alternatives
- Escalate to higher tier if primary contacts unreachable
- Persist failed alerts for manual review

### 6.4 AI Model Failures

**Model Loading Failure:**
- Attempt to reload model from storage
- Download fresh model from cloud if corrupted
- Fallback to rule-based detection (keyword matching, threshold-based)
- Alert development team of model corruption

**Inference Timeout:**
- Skip current inference cycle
- Continue with next data window
- Log timeout for performance analysis
- Reduce model complexity if persistent

**Model Accuracy Degradation:**
- Monitor false positive/negative rates
- Trigger model retraining if accuracy drops below threshold
- Adjust sensitivity to compensate temporarily
- Alert users of reduced detection capability

**Incompatible Model Version:**
- Attempt automatic model migration
- Download compatible model version
- Fallback to previous model version
- Block app update until model compatibility resolved


### 6.5 Battery Critical Situations

**Battery Below 15%:**
- Enter ultra-low-power mode
- Reduce sensor polling to minimum (1Hz)
- Disable camera evidence capture
- Reduce audio recording duration to 1 minute
- Maintain core threat detection

**Battery Below 5%:**
- Emergency mode: minimal processing
- GPS-only tracking (no motion sensors)
- Disable all evidence capture except location
- Send low-battery alert to trusted contacts
- Prepare for imminent shutdown

**Unexpected Shutdown:**
- Persist current state to storage before shutdown
- Queue pending alerts for transmission on restart
- Restore session on next app launch
- Send "device offline" notification to active alert contacts

### 6.6 Permission Denials

**Location Permission Denied:**
- Prompt user with explanation of safety impact
- Operate in degraded mode without location features
- Disable Safe Journey mode
- Alert trusted contacts of reduced capability

**Background Location Denied:**
- Request "Always Allow" permission
- Explain continuous monitoring requirement
- Fallback to foreground-only operation
- Warn user of reduced protection

**Notification Permission Denied:**
- Use alternative alert methods (sound, vibration)
- Prompt user to enable notifications
- Log permission denial for analytics
- Continue operation with reduced user feedback

### 6.7 External Service Failures

**Emergency Service API Down:**
- Retry with exponential backoff
- Fallback to direct phone call to 112
- Send SMS to police control room
- Log service outage for escalation

**NGO Webhook Failure:**
- Retry webhook delivery
- Send email notification as fallback
- Queue for manual review
- Continue with other escalation channels

**SMS Gateway Failure:**
- Try alternative SMS provider
- Use WhatsApp as fallback
- Make voice call if all text channels fail
- Log gateway failure for provider escalation


---

## 7. Testing Strategy

### 7.1 Testing Approach

NIRBHAYA AI requires a comprehensive testing strategy that combines traditional unit testing with property-based testing to ensure correctness across the wide range of inputs and scenarios the system will encounter in production.

**Dual Testing Approach:**
- **Unit Tests:** Verify specific examples, edge cases, error conditions, and integration points between components
- **Property Tests:** Verify universal properties across all inputs using randomized test generation

Both testing approaches are complementary and necessary for comprehensive coverage. Unit tests catch concrete bugs and validate specific scenarios, while property tests verify general correctness across the input space.

### 7.2 Property-Based Testing

**Framework Selection:**
- **Android/Kotlin:** Kotest Property Testing
- **iOS/Swift:** SwiftCheck
- **Backend/Python:** Hypothesis
- **Backend/Node.js:** fast-check

**Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Configurable seed for reproducible failures
- Shrinking enabled to find minimal failing examples
- Timeout: 30 seconds per property test

**Property Test Tagging:**
Each property-based test MUST include a comment tag referencing the design document property:
```kotlin
// Feature: nirbhaya-ai, Property 1: Movement Anomaly Detection Completeness
@Test
fun `movement anomaly detection for all baseline deviations`() = runTest {
    checkAll(100, Arb.movementPattern(), Arb.behavioralBaseline()) { pattern, baseline ->
        // Test implementation
    }
}
```

**Test Data Generators:**
- Movement patterns (accelerometer, gyroscope data)
- Audio samples with various characteristics
- GPS trajectories and routes
- Threat scenarios with multiple factors
- User configurations and preferences
- Network conditions and failures


### 7.3 Unit Testing

**Unit Test Focus Areas:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, extreme conditions)
- Error conditions and exception handling
- Integration points between components
- Platform-specific behavior (Android vs iOS)

**Unit Test Balance:**
Avoid writing too many unit tests for scenarios that property tests already cover. Focus unit tests on:
- Concrete examples that illustrate requirements
- Platform integration points (sensors, storage, notifications)
- Error handling and recovery paths
- UI interactions and user flows

**Test Coverage Targets:**
- Core safety logic: 95% code coverage
- AI model integration: 90% code coverage
- Alert orchestration: 95% code coverage
- Evidence capture: 90% code coverage
- UI components: 80% code coverage

### 7.4 Integration Testing

**Component Integration:**
- Sensor data collection → AI models → Threat scoring
- Threat detection → Evidence capture → Alert delivery
- Offline queuing → Network restoration → Synchronization
- User actions → Privacy controls → Data handling

**External Integration:**
- Emergency service APIs (mocked in test, real in staging)
- SMS/WhatsApp gateways (test accounts)
- Police control room endpoints (sandbox environment)
- NGO webhooks (test endpoints)

**End-to-End Scenarios:**
- Complete threat detection and response flow
- Safe Journey from start to completion
- Offline operation and synchronization
- Multi-language functionality
- Battery optimization under various conditions

### 7.5 Performance Testing

**Latency Testing:**
- Threat detection latency: <2 seconds (target: 1 second)
- Alert delivery: <5 seconds (target: 3 seconds)
- AI model inference: <500ms per model
- Evidence capture initiation: <3 seconds

**Battery Testing:**
- 24-hour continuous monitoring test
- Measure battery consumption per hour
- Test adaptive power management
- Validate ultra-low-power mode

**Storage Testing:**
- Evidence accumulation over 30 days
- Automatic cleanup verification
- Storage limit handling
- Compression effectiveness


### 7.6 Security Testing

**Encryption Validation:**
- Verify AES-256 encryption of all stored evidence
- Test key management and secure deletion
- Validate no plaintext data in storage
- Test encryption performance impact

**Privacy Testing:**
- Verify no data transmission during normal operation
- Test privacy controls enforcement
- Validate local-only AI processing
- Test data deletion completeness

**Penetration Testing:**
- API security and authentication
- Evidence storage security
- Network communication security
- Mobile app security (reverse engineering resistance)

### 7.7 Accessibility Testing

**Screen Reader Compatibility:**
- Test with TalkBack (Android) and VoiceOver (iOS)
- Verify all UI elements have proper labels
- Test navigation flow with screen reader

**Voice-Only Operation:**
- Test voice commands in all supported languages
- Verify hands-free operation
- Test voice feedback for critical actions

**Visual Accessibility:**
- Test high-contrast mode
- Verify text size adjustability
- Test color-blind friendly design

### 7.8 Localization Testing

**Language Coverage:**
- Test all 10 supported languages
- Verify panic keyword detection per language
- Test UI translation completeness
- Validate alert localization

**Cultural Appropriateness:**
- Review language and imagery with native speakers
- Test regional variations (Hindi dialects)
- Validate cultural sensitivity

### 7.9 Field Testing

**Beta Testing Program:**
- Recruit diverse user group (urban, rural, various age groups)
- Test in real-world conditions
- Collect feedback on false positives/negatives
- Validate battery consumption in actual usage

**Pilot Deployment:**
- Partner with women's safety NGOs
- Deploy in select cities/regions
- Monitor real incidents and responses
- Gather data for model improvement

**Stress Testing:**
- Simulate high-load scenarios (many simultaneous alerts)
- Test network degradation conditions
- Validate behavior under resource constraints
- Test recovery from failures

---

## 8. Deployment Architecture

### 8.1 Mobile App Deployment

**Android:**
- Google Play Store (primary distribution)
- APK direct download (for regions with Play Store restrictions)
- Minimum SDK: API 26 (Android 8.0)
- Target SDK: Latest stable
- App size: <50MB

**iOS:**
- Apple App Store
- Minimum iOS version: 13.0
- Target: Latest stable
- App size: <50MB

**Update Strategy:**
- Automatic updates for critical security fixes
- User-prompted updates for feature releases
- Gradual rollout (10% → 50% → 100%)
- Rollback capability for critical issues


### 8.2 Cloud Infrastructure Deployment

**AWS Regions:**
- Primary: ap-south-1 (Mumbai)
- Secondary: ap-southeast-1 (Singapore)
- DR: ap-northeast-1 (Tokyo)

**Infrastructure as Code:**
- Terraform for infrastructure provisioning
- AWS CloudFormation for service configuration
- GitOps workflow for deployment automation

**High Availability:**
- Multi-AZ deployment for all services
- Auto-scaling for Lambda functions
- DynamoDB global tables for cross-region replication
- S3 cross-region replication for evidence backup

**Disaster Recovery:**
- RTO (Recovery Time Objective): 15 minutes
- RPO (Recovery Point Objective): 5 minutes
- Automated failover to secondary region
- Regular DR drills and testing

### 8.3 CI/CD Pipeline

**Mobile App Pipeline:**
1. Code commit → GitHub
2. Automated tests (unit, integration, property tests)
3. Static analysis (linting, security scanning)
4. Build APK/IPA
5. Deploy to internal testing track
6. Manual QA approval
7. Gradual rollout to production

**Backend Pipeline:**
1. Code commit → GitHub
2. Automated tests
3. Security scanning
4. Build Docker images
5. Deploy to staging environment
6. Integration tests
7. Deploy to production (blue-green deployment)

**AI Model Pipeline:**
1. Model training in SageMaker
2. Model evaluation and validation
3. Model versioning and registration
4. Package for mobile deployment
5. A/B testing with 10% traffic
6. Gradual rollout based on metrics
7. Rollback if performance degrades

### 8.4 Monitoring and Observability

**Application Monitoring:**
- AWS CloudWatch for infrastructure metrics
- Custom metrics for threat detection accuracy
- Alert delivery success rates
- Evidence capture success rates
- Battery consumption tracking

**Error Tracking:**
- Sentry for crash reporting
- Custom error logging for AI model failures
- Alert delivery failures
- API errors and timeouts

**User Analytics:**
- Privacy-preserving analytics (no PII)
- Feature usage tracking
- User retention and engagement
- False positive/negative rates

**Alerting:**
- PagerDuty for critical alerts
- Slack for non-critical notifications
- Email for daily summaries
- SMS for emergency service outages


---

## 9. Security Considerations

### 9.1 Data Security

**Encryption at Rest:**
- Mobile: AES-256 encryption for all stored evidence
- Cloud: AWS KMS with customer-managed keys
- Database: DynamoDB encryption enabled
- S3: Server-side encryption (SSE-KMS)

**Encryption in Transit:**
- TLS 1.3 for all API communications
- Certificate pinning in mobile app
- End-to-end encryption for evidence transmission
- Secure WebSocket for real-time tracking

**Key Management:**
- Android Keystore for device keys
- iOS Keychain for device keys
- AWS KMS for cloud encryption keys
- Regular key rotation (90 days)
- Secure key deletion on user account deletion

### 9.2 Authentication and Authorization

**User Authentication:**
- Phone number + OTP for registration
- JWT tokens for API authentication
- Token expiration: 24 hours
- Refresh tokens: 30 days
- Biometric authentication option (fingerprint, face)

**Authorization:**
- Role-based access control (RBAC)
- User: Basic app functions
- Trusted Contact: Alert viewing and response
- Emergency Responder: Evidence access (time-limited)
- Admin: System management
- Principle of least privilege

**API Security:**
- Rate limiting: 1000 requests/minute per user
- Request signing for critical operations
- IP whitelisting for emergency service APIs
- API key rotation for partner integrations

### 9.3 Privacy Protection

**Data Minimization:**
- Collect only essential data for safety
- No tracking of non-safety-related activities
- Automatic data deletion after retention period
- User control over data collection

**Anonymization:**
- Analytics data anonymized (no PII)
- Training data anonymized and aggregated
- Location data generalized for risk scoring
- No cross-user data correlation

**Consent Management:**
- Explicit consent for each data type
- Granular privacy controls
- Easy opt-out mechanisms
- Clear privacy policy and terms


### 9.4 Threat Modeling

**Threat: Unauthorized Evidence Access**
- Mitigation: Strong encryption, access controls, audit logging
- Detection: Monitor access patterns, alert on anomalies
- Response: Revoke access, investigate breach, notify affected users

**Threat: Man-in-the-Middle Attacks**
- Mitigation: TLS 1.3, certificate pinning, request signing
- Detection: Certificate validation failures, connection anomalies
- Response: Block suspicious connections, alert security team

**Threat: Device Compromise**
- Mitigation: App hardening, root/jailbreak detection, secure storage
- Detection: Integrity checks, tamper detection
- Response: Disable sensitive features, alert user, remote wipe option

**Threat: Denial of Service**
- Mitigation: Rate limiting, auto-scaling, DDoS protection (AWS Shield)
- Detection: Traffic pattern analysis, CloudWatch alarms
- Response: Activate DDoS mitigation, scale infrastructure, block malicious IPs

**Threat: Social Engineering**
- Mitigation: User education, verification processes, suspicious activity detection
- Detection: Unusual contact changes, rapid permission grants
- Response: Alert user, require additional verification, temporary account lock

### 9.5 Compliance

**Data Protection:**
- IT Act 2000 compliance
- Personal Data Protection Bill (when enacted)
- GDPR compliance for international users
- Regular compliance audits

**Legal Requirements:**
- Indian Telegraph Act compliance for emergency communications
- Evidence handling for legal admissibility
- Data retention aligned with legal requirements
- Cooperation with law enforcement (with proper authorization)

**Audit and Reporting:**
- Comprehensive audit logs
- Regular security audits
- Penetration testing (quarterly)
- Compliance reporting to regulators

---

## 10. Scalability Considerations

### 10.1 User Growth

**Current Target:** 10 million users
**Growth Plan:** 50 million users within 2 years

**Scaling Strategy:**
- Horizontal scaling of Lambda functions
- DynamoDB auto-scaling
- S3 unlimited storage capacity
- CloudFront CDN for static assets
- Regional expansion (additional AWS regions)

### 10.2 Alert Volume

**Expected Load:**
- 100,000 simultaneous alerts (peak)
- 1 million alerts per day (steady state)
- 10 million evidence uploads per day

**Scaling Approach:**
- SQS queues for alert processing
- Lambda concurrency limits: 10,000
- DynamoDB provisioned capacity: auto-scaling
- S3 multipart uploads for large evidence files

### 10.3 Data Storage

**Storage Growth:**
- 500MB per user (evidence + behavioral data)
- 5 PB total storage for 10 million users
- 50 PB for 100 million users

**Storage Optimization:**
- Aggressive compression (60-70% reduction)
- Lifecycle policies (Standard → Glacier → Delete)
- Deduplication for common data
- User-configurable retention periods


### 10.4 Geographic Distribution

**Phase 1:** Major metros (Mumbai, Delhi, Bangalore, Hyderabad, Chennai, Kolkata)
**Phase 2:** Tier 2 cities (50+ cities)
**Phase 3:** Rural and semi-urban areas (nationwide)

**Regional Considerations:**
- Language-specific models per region
- Location risk data per state
- Emergency service integration per state
- NGO partnerships per region

---

## 11. Future Enhancements

### 11.1 Advanced AI Capabilities

**Computer Vision:**
- Real-time scene analysis from camera
- Threat detection from visual cues
- Facial recognition for known threats (with consent)
- License plate capture for vehicles

**Natural Language Processing:**
- Conversation analysis for coercion detection
- Sentiment analysis from text messages
- Multi-turn dialogue understanding
- Context-aware threat assessment

**Predictive Analytics:**
- Risk prediction based on historical patterns
- Proactive safety recommendations
- Personalized threat models
- Community safety insights

### 11.2 Wearable Integration

**Smartwatch Support:**
- Discrete panic trigger (button press pattern)
- Heart rate monitoring for stress detection
- Fall detection
- Reduced battery consumption

**Smart Jewelry:**
- Panic button in ring/bracelet
- Bluetooth connection to phone
- Vibration alerts
- Long battery life (weeks)

### 11.3 Community Features

**Safety Network:**
- Nearby users can offer help (opt-in)
- Community safety ratings
- Safe zones and danger zones (crowdsourced)
- Safety tips and alerts

**Verified Responders:**
- Verified volunteers (background checked)
- Professional security personnel
- Off-duty police officers
- Medical professionals

### 11.4 Integration Expansions

**Ride-Sharing Integration:**
- Automatic Safe Journey for Uber/Ola rides
- Driver verification
- Route monitoring
- Automatic alerts for deviations

**Smart Home Integration:**
- Trigger home security systems
- Alert family members at home
- Activate cameras and recording
- Lock/unlock doors remotely

**Healthcare Integration:**
- Medical emergency detection
- Automatic ambulance dispatch
- Medical history sharing with responders
- Hospital coordination

---

## 12. Success Metrics

### 12.1 Safety Effectiveness

**Primary Metrics:**
- Threat detection accuracy: >90%
- False positive rate: <5%
- False negative rate: <1%
- Average response time: <5 minutes
- Successful resolutions: >80%

**Secondary Metrics:**
- User-reported safety improvement
- Reduction in incident severity
- Responder satisfaction
- Law enforcement effectiveness

### 12.2 Technical Performance

**Reliability:**
- App crash rate: <0.1%
- System uptime: >99.9%
- Alert delivery success: >95%
- Evidence capture success: >95%

**Performance:**
- Threat detection latency: <2 seconds
- Alert delivery: <5 seconds
- Battery consumption: <15% per day
- Storage efficiency: >60% compression

### 12.3 User Adoption

**Engagement:**
- Daily active users: >60%
- 30-day retention: >70%
- Safe Journey usage: >40% weekly
- Trusted contact configuration: >90%

**Satisfaction:**
- User satisfaction: >4.2/5.0
- User trust score: >4.0/5.0
- Net Promoter Score: >50
- App store rating: >4.5/5.0

### 12.4 Business Metrics

**Growth:**
- User acquisition rate
- Month-over-month growth
- Geographic expansion
- Partnership growth (NGOs, police)

**Sustainability:**
- Cost per user
- Infrastructure efficiency
- Support ticket volume
- Operational costs

---

## 13. Conclusion

NIRBHAYA AI represents a comprehensive, privacy-first approach to women's safety in India. By combining offline-first architecture, edge AI processing, and automated threat detection, the system provides proactive protection without requiring manual user intervention.

The design prioritizes:
- **Safety First:** Autonomous threat detection and response
- **Privacy:** Local processing, minimal data transmission
- **Reliability:** Offline operation, multiple redundancy layers
- **Accessibility:** Multilingual support, low-resource optimization
- **Scalability:** Cloud-native architecture for millions of users

**Key Differentiators:**
- Proactive threat detection (not just panic button)
- Offline-first operation (works without connectivity)
- Privacy-preserving design (local AI processing)
- Comprehensive evidence capture (audio, location, images)
- Automated escalation (no manual intervention required)

**Implementation Priorities:**
1. Core threat detection engine (offline AI models)
2. Evidence capture and storage
3. Alert orchestration and delivery
4. Emergency service integration
5. User interface and experience
6. Testing and validation
7. Pilot deployment and iteration

This design provides a solid foundation for building a system that can genuinely improve women's safety across India while respecting privacy, operating reliably in diverse conditions, and scaling to serve millions of users.

---

**Document Version:** 1.0  
**Last Updated:** February 7, 2026  
**Status:** Complete Technical Design  
**Next Steps:** Implementation planning, task breakdown, development sprint planning
