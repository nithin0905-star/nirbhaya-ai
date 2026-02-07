# NIRBHAYA AI - Requirements Document

## 1. Project Overview

NIRBHAYA AI is an offline-first, predictive safety copilot designed to protect girls and women across India through proactive threat detection and automated emergency response. The system operates autonomously by continuously analyzing behavioral patterns, environmental context, movement anomalies, and voice-based panic indicators to identify potential danger situations before they escalate.

Unlike conventional panic-button applications that require manual user intervention, NIRBHAYA AI functions as an intelligent safety layer that detects distress signals even when the user is unable to manually trigger help. The platform is engineered for India's diverse connectivity landscape, operating reliably in low-network, low-battery conditions while maintaining strict privacy standards and multilingual accessibility.

**Core Differentiators:**
- Proactive threat detection without manual trigger requirement
- Offline-first architecture with edge AI processing
- Automated threat scoring and escalation
- Silent evidence capture and secure transmission
- Privacy-preserving design with local data processing

## 2. Problem Statement

Women's safety in India faces critical challenges that existing solutions fail to address:

**Current Gap Analysis:**
- Traditional SOS apps require conscious user action, which is often impossible during actual emergencies
- Panic buttons are ineffective when users are incapacitated, threatened, or under surveillance
- Most solutions require stable internet connectivity, failing in rural and semi-urban areas
- Existing apps lack contextual intelligence to differentiate genuine threats from false alarms
- Privacy concerns prevent adoption due to continuous location tracking and data sharing
- Language barriers exclude non-English speaking users from accessing safety features

**Target Problem:**
Women traveling alone, working late hours, or navigating unfamiliar areas need an intelligent safety system that can detect danger autonomously, operate without connectivity, preserve privacy, and escalate help automatically with verified contextual evidence.

## 3. Objectives

**Primary Objectives:**
1. Reduce response time to genuine safety threats through proactive detection
2. Enable safety protection for users unable to manually trigger emergency alerts
3. Provide reliable safety coverage in low-connectivity and resource-constrained environments
4. Minimize false positives through intelligent threat scoring and contextual analysis
5. Ensure privacy-first operation with local processing and minimal data transmission

**Secondary Objectives:**
1. Build trust with verified evidence capture for law enforcement and support networks
2. Enable multilingual accessibility across India's linguistic diversity
3. Integrate with existing emergency response infrastructure (police, NGOs, helplines)
4. Provide actionable safety insights without creating surveillance anxiety
5. Maintain operational efficiency under battery and network constraints

## 4. User Personas

### Persona 1: Urban Working Professional
**Profile:** Priya, 28, Software Engineer, Bangalore
- Works late hours, commutes via public transport and ride-sharing
- Travels alone frequently, often in unfamiliar areas
- Has smartphone with intermittent connectivity during commute
- Concerned about privacy but needs safety assurance
- Comfortable with technology, prefers automated solutions

**Needs:**
- Silent monitoring during late-night commutes
- Automatic detection if route deviates unexpectedly
- Evidence capture without manual intervention
- Battery-efficient operation for all-day use

### Persona 2: College Student
**Profile:** Anjali, 20, Undergraduate Student, Lucknow
- Attends evening classes, uses public transport
- Lives in hostel, travels between campus and home
- Limited smartphone storage and battery capacity
- Prefers Hindi language interface
- Needs parental peace of mind without constant surveillance

**Needs:**
- Offline operation during connectivity gaps
- Automatic alert if detained beyond expected time
- Voice-based panic detection during distress
- Minimal battery drain for extended use

### Persona 3: Rural/Semi-Urban Traveler
**Profile:** Meera, 35, Teacher, Rural Maharashtra
- Travels between villages for work
- Limited network coverage in travel areas
- Basic smartphone with storage constraints
- Prefers Marathi language interface
- Needs reliable safety without internet dependency

**Needs:**
- Fully offline threat detection
- Low storage footprint
- Simple, non-intrusive operation
- Automatic escalation to local contacts and authorities

### Persona 4: Night Shift Worker
**Profile:** Kavita, 32, Nurse, Delhi
- Works night shifts at hospital
- Walks through poorly lit areas during odd hours
- Needs discreet safety monitoring
- Cannot manually interact with phone during emergencies
- Requires quick response from trusted contacts

**Needs:**
- Continuous background monitoring
- Silent evidence capture
- Automatic escalation without phone interaction
- Integration with local police and emergency services

## 5. Functional Requirements

### FR1: Offline Threat Detection Engine
The system shall continuously analyze user behavior, movement patterns, and environmental context using on-device AI models to detect potential safety threats without requiring internet connectivity.

**Sub-requirements:**
- FR1.1: Detect movement pattern deviations from established behavioral baselines
- FR1.2: Identify sudden changes in movement speed, direction, or location patterns
- FR1.3: Analyze temporal anomalies (unexpected stops, route deviations, time delays)
- FR1.4: Process sensor data (accelerometer, gyroscope, GPS) for distress indicators
- FR1.5: Operate continuously with minimal battery consumption (<5% per hour)

### FR2: Voice-Based Panic Detection
The system shall analyze ambient audio for distress indicators, panic keywords, and vocal stress patterns in multiple Indian languages without continuous recording.

**Sub-requirements:**
- FR2.1: Detect predefined panic keywords in Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi
- FR2.2: Identify vocal stress patterns indicating fear or distress
- FR2.3: Trigger on sudden silence after normal conversation patterns
- FR2.4: Process audio locally without cloud transmission
- FR2.5: Activate recording only upon detection of distress indicators

### FR3: Automated Threat Scoring Model
The system shall assign real-time threat scores (0-100) based on multi-factor analysis to differentiate genuine emergencies from routine situations.

**Sub-requirements:**
- FR3.1: Calculate threat scores using weighted factors: location risk, time of day, movement anomalies, voice distress, environmental context
- FR3.2: Update threat scores continuously as new data becomes available
- FR3.3: Define threshold levels: Low (0-30), Medium (31-60), High (61-85), Critical (86-100)
- FR3.4: Maintain scoring history for pattern analysis and model improvement
- FR3.5: Allow user-defined sensitivity adjustments for personalized threat detection

### FR4: Silent Evidence Capture
The system shall automatically capture and securely store contextual evidence when threat levels exceed defined thresholds, without requiring user interaction.

**Sub-requirements:**
- FR4.1: Capture GPS coordinates with timestamp at threat detection
- FR4.2: Record ambient audio for configurable duration (default: 2 minutes)
- FR4.3: Capture front and rear camera images at intervals
- FR4.4: Log movement trajectory and speed data
- FR4.5: Store evidence locally with encryption until transmission is possible
- FR4.6: Compress and optimize evidence for low-bandwidth transmission

### FR5: Automated Escalation System
The system shall automatically escalate safety alerts to trusted contacts, authorities, and support networks based on threat severity without requiring manual user action.

**Sub-requirements:**
- FR5.1: Define escalation tiers based on threat scores:
  - Medium (31-60): Alert primary trusted contact
  - High (61-85): Alert all trusted contacts + local NGO
  - Critical (86-100): Alert contacts + police + emergency services
- FR5.2: Send alerts via multiple channels: SMS, WhatsApp, phone call, app notification
- FR5.3: Include location, threat score, and available evidence in alerts
- FR5.4: Retry failed transmissions when connectivity is restored
- FR5.5: Provide real-time location tracking link to responders
- FR5.6: Enable two-way communication between user and responders

### FR6: Trusted Contact Management
The system shall allow users to configure and manage a network of trusted contacts with role-based escalation priorities.

**Sub-requirements:**
- FR6.1: Support minimum 3, maximum 10 trusted contacts
- FR6.2: Assign priority levels (Primary, Secondary, Tertiary)
- FR6.3: Verify contact phone numbers and communication channels
- FR6.4: Allow contacts to acknowledge alerts and coordinate response
- FR6.5: Enable temporary contact sharing for specific journeys
- FR6.6: Provide contact dashboard showing alert history and response times

### FR7: Safe Journey Mode
The system shall provide a dedicated mode for planned journeys with route tracking, expected arrival time, and automatic deviation alerts.

**Sub-requirements:**
- FR7.1: Allow users to set destination and expected arrival time
- FR7.2: Track route adherence and detect significant deviations
- FR7.3: Send automatic alerts if arrival time is exceeded by threshold (default: 15 minutes)
- FR7.4: Provide real-time journey tracking to selected contacts
- FR7.5: Enable manual check-in and journey completion confirmation
- FR7.6: Operate fully offline with cached map data

### FR8: Privacy-Preserving Architecture
The system shall process all sensitive data locally on-device and transmit only essential information during emergencies, with user consent and control.

**Sub-requirements:**
- FR8.1: Process AI models entirely on-device without cloud dependency
- FR8.2: Store behavioral baselines and patterns locally
- FR8.3: Encrypt all stored evidence using device-level encryption
- FR8.4: Transmit data only during active threats or user-initiated sharing
- FR8.5: Provide granular privacy controls for audio, camera, and location access
- FR8.6: Allow users to review and delete stored data
- FR8.7: Implement automatic data deletion after configurable retention period (default: 30 days)

### FR9: Multilingual Interface
The system shall provide full functionality in 10+ Indian languages with voice and text support.

**Sub-requirements:**
- FR9.1: Support Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi
- FR9.2: Provide language-specific panic keyword detection
- FR9.3: Send alerts and notifications in recipient's preferred language
- FR9.4: Support voice commands in all supported languages
- FR9.5: Maintain consistent functionality across all language modes

### FR10: Low-Connectivity Operation
The system shall maintain full threat detection and evidence capture capabilities without internet connectivity, with automatic synchronization when connection is restored.

**Sub-requirements:**
- FR10.1: Operate all AI models offline using on-device inference
- FR10.2: Queue alerts and evidence for transmission when offline
- FR10.3: Send SMS-based alerts as fallback when data connectivity is unavailable
- FR10.4: Cache map data for offline route tracking
- FR10.5: Synchronize threat history and model updates when connectivity is restored
- FR10.6: Provide clear offline status indicators to users

### FR11: Battery Optimization
The system shall implement aggressive power management to enable all-day operation on a single charge.

**Sub-requirements:**
- FR11.1: Limit background processing to <5% battery consumption per hour
- FR11.2: Reduce sensor polling frequency during low-threat periods
- FR11.3: Implement adaptive processing based on battery level
- FR11.4: Enter ultra-low-power mode below 15% battery while maintaining core safety features
- FR11.5: Optimize AI model inference for energy efficiency
- FR11.6: Provide battery usage statistics and optimization recommendations

### FR12: Integration with Emergency Services
The system shall integrate with national and local emergency response infrastructure for coordinated safety response.

**Sub-requirements:**
- FR12.1: Connect with 112 (National Emergency Number) for critical threats
- FR12.2: Integrate with state police control rooms for location-based routing
- FR12.3: Partner with women's safety NGOs for support and counseling
- FR12.4: Provide standardized alert format for emergency responders
- FR12.5: Enable responder access to evidence and location tracking
- FR12.6: Maintain audit trail of all emergency service interactions

## 6. Non-Functional Requirements

### NFR1: Latency and Response Time
- Threat detection latency: <2 seconds from anomaly occurrence
- Alert transmission: <5 seconds when connectivity is available
- Voice panic detection: <1 second from keyword utterance
- Evidence capture initiation: <3 seconds from threat detection
- UI responsiveness: <100ms for all user interactions

### NFR2: Reliability and Availability
- System uptime: 99.9% excluding device-level failures
- Offline operation: 100% of core safety features available without connectivity
- Alert delivery success rate: >95% within 60 seconds
- False positive rate: <5% of total threat detections
- False negative rate: <1% of genuine threat situations

### NFR3: Performance and Scalability
- Support 10 million concurrent active users
- Process sensor data at 10Hz frequency minimum
- Handle 100,000 simultaneous emergency alerts
- Store minimum 7 days of behavioral data locally
- Compress evidence to <5MB per incident for transmission

### NFR4: Battery Efficiency
- Background operation: <5% battery drain per hour
- Active monitoring: <8% battery drain per hour
- Evidence capture: <2% battery consumption per incident
- Total daily consumption: <15% for typical usage patterns
- Ultra-low-power mode: <2% per hour below 15% battery

### NFR5: Storage Efficiency
- App installation size: <50MB
- Offline AI models: <30MB total
- Cached map data: <100MB for typical coverage area
- Evidence storage: <500MB maximum with automatic cleanup
- Behavioral data: <10MB for 30-day history

### NFR6: Privacy and Security
- End-to-end encryption for all transmitted data (AES-256)
- Local data encryption using device security features
- Zero-knowledge architecture: no user data stored on servers
- Compliance with IT Act 2000 and Personal Data Protection Bill
- Regular security audits and penetration testing
- No third-party data sharing without explicit user consent
- Secure evidence chain of custody for legal proceedings

### NFR7: Accessibility
- Support for screen readers and accessibility features
- High-contrast mode for visual impairments
- Voice-only operation mode for hands-free use
- Simple UI suitable for users with limited technical literacy
- Offline help documentation in all supported languages

### NFR8: Compatibility
- Android 8.0 (API level 26) and above
- iOS 13.0 and above
- Support for devices with 2GB RAM minimum
- Compatible with low-end and mid-range smartphones
- Graceful degradation on older hardware

### NFR9: Maintainability
- Modular architecture for independent component updates
- Over-the-air AI model updates without app reinstallation
- Comprehensive logging for debugging and improvement
- A/B testing framework for feature optimization
- Automated crash reporting and error tracking

### NFR10: Compliance and Legal
- Compliance with Indian Telegraph Act for emergency communications
- Adherence to Supreme Court guidelines on women's safety
- Integration with CCTNS (Crime and Criminal Tracking Network & Systems)
- Evidence admissibility in legal proceedings
- Data retention policies aligned with legal requirements
- Transparent terms of service and privacy policy

## 7. Assumptions & Constraints

### Assumptions
1. Users have smartphones with GPS, accelerometer, gyroscope, microphone, and camera
2. Users grant necessary permissions for location, audio, and camera access
3. Users configure at least one trusted contact for emergency alerts
4. Basic cellular connectivity (2G/3G) is available for SMS-based alerts in most areas
5. Users understand and consent to automated evidence capture during emergencies
6. Emergency services and NGO partners have capacity to respond to alerts
7. Users maintain device battery above critical levels during high-risk periods

### Constraints
1. **Technical Constraints:**
   - On-device AI model accuracy limited by mobile hardware capabilities
   - GPS accuracy varies based on device quality and environmental factors
   - Audio processing must balance detection accuracy with privacy concerns
   - Storage limitations on low-end devices restrict evidence retention

2. **Regulatory Constraints:**
   - Audio recording regulations vary by state jurisdiction
   - Emergency service integration requires government approvals
   - Data protection laws limit cloud storage and processing options
   - Legal admissibility requirements for evidence capture

3. **Operational Constraints:**
   - Battery consumption must not interfere with normal device usage
   - Background processing limited by Android/iOS restrictions
   - Network bandwidth limitations in rural areas
   - Emergency service response capacity varies by location

4. **User Constraints:**
   - Adoption requires user trust in automated systems
   - Privacy concerns may limit feature acceptance
   - Technical literacy varies across user demographics
   - Language diversity requires extensive localization

5. **Resource Constraints:**
   - Development timeline for hackathon demonstration
   - Integration complexity with existing emergency infrastructure
   - Testing coverage for diverse threat scenarios
   - Partnership establishment with NGOs and authorities

## 8. Acceptance Criteria / Success Metrics

### Primary Success Metrics

**Safety Effectiveness:**
- Threat detection accuracy: >90% for genuine emergencies
- False positive rate: <5% of total detections
- Alert delivery success: >95% within 60 seconds
- Average response time from trusted contacts: <5 minutes
- Successful emergency resolutions: >80% of critical alerts

**System Performance:**
- Offline operation reliability: 100% of core features
- Battery consumption: <15% per day for typical usage
- App crash rate: <0.1% of sessions
- System uptime: >99.9%
- Evidence capture success rate: >95% when triggered

**User Adoption:**
- Daily active users: >60% of installed base
- User retention (30-day): >70%
- Trusted contact configuration: >90% of users
- Safe Journey mode usage: >40% of users weekly
- User satisfaction score: >4.2/5.0

**Privacy Compliance:**
- Zero unauthorized data access incidents
- User privacy control adoption: >80%
- Data deletion requests processed: <24 hours
- Security audit compliance: 100%
- User trust score: >4.0/5.0

### Acceptance Criteria by Requirement

**FR1 (Offline Threat Detection):**
- System detects route deviation >500m from expected path within 30 seconds
- Movement anomalies (sudden stops, speed changes) detected within 2 seconds
- Behavioral baseline established within 7 days of usage
- Operates continuously for 8+ hours on single charge

**FR2 (Voice Panic Detection):**
- Panic keywords detected in <1 second across all supported languages
- Vocal stress patterns identified with >85% accuracy
- Audio processing consumes <3% battery per hour
- No false triggers during normal conversation (>95% specificity)

**FR3 (Threat Scoring):**
- Threat scores calculated within 2 seconds of new data
- Score accuracy validated against expert-labeled scenarios: >88%
- Critical threats (86-100) trigger immediate escalation: 100%
- User-adjustable sensitivity reduces false positives by >30%

**FR4 (Evidence Capture):**
- GPS coordinates captured with <10m accuracy (when available)
- Audio recording initiated within 3 seconds of trigger
- Camera images captured every 30 seconds during active threat
- Evidence encrypted and stored within 5 seconds
- Compression reduces file size by >60% without quality loss

**FR5 (Automated Escalation):**
- Primary contact alerted within 5 seconds for high threats
- All escalation tiers activated within 30 seconds for critical threats
- SMS fallback successful when data unavailable: >90%
- Alert delivery confirmation received: >95%
- Location tracking link accessible to responders: 100%

**FR6 (Trusted Contacts):**
- Contact verification completed within 24 hours
- Alert acknowledgment by at least one contact: >85%
- Contact dashboard accessible during active alerts: 100%
- Contact response coordination enabled: >90% satisfaction

**FR7 (Safe Journey Mode):**
- Route deviation detected within 1 minute of occurrence
- Arrival delay alerts sent within 5 minutes of threshold
- Journey completion confirmation: >80% of trips
- Offline route tracking accuracy: >90%

**FR8 (Privacy):**
- All AI processing completed on-device: 100%
- Data transmission only during emergencies: 100%
- User data deletion completed within 24 hours of request
- Privacy controls accessible and functional: 100%
- No unauthorized data access: 100%

**FR9 (Multilingual):**
- All 10 languages fully functional: 100%
- Language-specific panic detection accuracy: >85%
- UI translation completeness: 100%
- Voice command recognition: >80% accuracy per language

**FR10 (Low-Connectivity):**
- Core features operational without internet: 100%
- Alert queue synchronization upon reconnection: >98%
- SMS fallback delivery: >90% success rate
- Offline map coverage for user's typical areas: >95%

**FR11 (Battery Optimization):**
- Background consumption: <5% per hour measured
- Ultra-low-power mode maintains safety features: 100%
- Battery optimization recommendations reduce consumption: >20%
- All-day operation on single charge: >90% of users

**FR12 (Emergency Services Integration):**
- 112 integration functional in pilot regions: 100%
- Police control room alert routing: >95% accuracy
- NGO partner response coordination: >80% engagement
- Evidence access for responders: <2 minutes
- Audit trail completeness: 100%

## 9. Ethical, Safety & Bias Considerations

### Ethical Considerations

**Consent and Autonomy:**
- Users must provide explicit informed consent for automated monitoring and evidence capture
- Clear explanation of what data is collected, when, and how it is used
- Ability to disable features or delete data at any time without penalty
- Transparent communication about system limitations and potential failure modes
- No coercive pressure to use the system from family, employers, or institutions

**Surveillance and Control:**
- System designed for user safety, not for surveillance by others
- Trusted contacts cannot access location or data without active emergency
- No backdoor access for third parties, including family members or partners
- Protection against misuse for stalking, harassment, or controlling behavior
- Clear boundaries between safety monitoring and invasive surveillance

**Vulnerable Populations:**
- Special consideration for minors, requiring parental consent with privacy protections
- Protection for users in abusive relationships where phone access may be monitored
- Accessibility for users with disabilities or limited technical literacy
- Cultural sensitivity in design and communication across diverse communities
- Economic accessibility for users unable to afford premium smartphones

### Safety Considerations

**False Positives and Alert Fatigue:**
- Balance between sensitivity (catching real threats) and specificity (avoiding false alarms)
- Risk of trusted contacts ignoring alerts due to frequent false positives
- User anxiety from excessive threat notifications
- Mitigation: Adaptive learning, user-adjustable sensitivity, clear threat level communication

**False Negatives and Missed Threats:**
- System failure to detect genuine emergencies poses direct safety risk
- Over-reliance on technology may reduce personal vigilance
- Technical failures (battery, connectivity, hardware) create vulnerability windows
- Mitigation: Redundant detection methods, manual override options, clear system status indicators

**Escalation Risks:**
- Automatic police involvement may escalate situations in certain contexts
- Evidence capture could provoke aggressor if discovered
- Location sharing may compromise safety in domestic violence scenarios
- Mitigation: User-configurable escalation rules, silent operation mode, secure evidence storage

**Responder Safety:**
- Trusted contacts may put themselves at risk responding to alerts
- Incomplete or inaccurate information may endanger responders
- Coordination challenges with multiple responders
- Mitigation: Clear safety guidelines, professional responder integration, real-time information updates

### Bias Considerations

**Algorithmic Bias:**
- Threat detection models may exhibit bias based on training data demographics
- Voice panic detection accuracy may vary across accents, dialects, and languages
- Movement pattern analysis may not account for cultural differences in behavior
- Location risk scoring may perpetuate stereotypes about certain areas
- Mitigation: Diverse training data, regular bias audits, user feedback integration, transparent model limitations

**Socioeconomic Bias:**
- System requires smartphone access, excluding users without devices
- Battery and storage requirements may exclude low-end device users
- Data connectivity assumptions disadvantage rural and economically marginalized users
- Mitigation: Optimization for low-end devices, offline-first design, SMS fallback, subsidized access programs

**Geographic Bias:**
- Emergency service integration may be limited to urban areas
- Location risk data may be incomplete for rural regions
- Language support may not cover all regional languages and dialects
- Network infrastructure varies significantly across regions
- Mitigation: Offline operation, SMS-based alerts, community-based response networks, continuous language expansion

**Gender and Identity Bias:**
- System designed primarily for cisgender women may not address needs of transgender and non-binary individuals
- Threat models may not account for specific risks faced by LGBTQ+ individuals
- Cultural assumptions about gender roles may influence design decisions
- Mitigation: Inclusive design process, diverse user testing, adaptable threat models, community consultation

**Disability Bias:**
- Voice-based features may not work for users with speech impairments
- Visual interfaces may exclude users with visual impairments
- Movement-based detection may not account for mobility disabilities
- Mitigation: Alternative input methods, screen reader support, customizable detection parameters, accessibility testing

### Mitigation Strategies

1. **Diverse Development Team:** Include women, marginalized communities, and domain experts in design and testing
2. **Community Consultation:** Engage with women's safety organizations, NGOs, and target user communities throughout development
3. **Bias Audits:** Regular algorithmic audits for fairness across demographics, geographies, and languages
4. **Transparent Limitations:** Clear communication about system capabilities, limitations, and failure modes
5. **User Control:** Granular privacy controls, adjustable sensitivity, and ability to disable features
6. **Continuous Improvement:** Feedback mechanisms, incident analysis, and iterative model refinement
7. **Ethical Review Board:** Independent oversight for ethical implications and bias concerns
8. **Open Documentation:** Public documentation of design decisions, trade-offs, and known limitations
9. **Responsible Deployment:** Phased rollout with pilot testing in diverse communities
10. **Accountability Mechanisms:** Clear processes for reporting issues, requesting corrections, and seeking redress

### Legal and Regulatory Compliance

- Compliance with IT Act 2000 and amendments
- Adherence to Personal Data Protection Bill requirements
- Alignment with Supreme Court guidelines on women's safety and privacy
- Coordination with National Commission for Women
- Integration with Ministry of Home Affairs emergency response frameworks
- Evidence handling procedures for legal admissibility
- Regular legal audits and compliance reviews

---

**Document Version:** 1.0  
**Last Updated:** February 7, 2026  
**Status:** Draft for Review  
**Next Steps:** Design document development, technical architecture specification, implementation planning
