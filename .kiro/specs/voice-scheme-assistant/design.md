# Design Document: Voice Scheme Assistant

## Overview

The Voice Scheme Assistant is a serverless, cloud-native application built on AWS that provides voice-first access to Indian government scheme information. The system uses a conversational AI approach to collect user eligibility information through natural language interactions and provides personalized scheme recommendations in the user's preferred language.

The architecture leverages AWS managed services for speech processing, translation, and serverless compute to ensure scalability, reliability, and cost-effectiveness. The system is designed to handle multiple concurrent users while maintaining low latency for voice interactions.

## Architecture

The system follows a microservices architecture with the following high-level components:

```mermaid
graph TB
    User[User Voice Input] --> API[API Gateway]
    API --> Lambda[Lambda Functions]
    Lambda --> STT[Amazon Transcribe]
    Lambda --> Translate[Amazon Translate]
    Lambda --> TTS[Amazon Polly]
    Lambda --> DB[(DynamoDB)]
    Lambda --> Rules[Eligibility Engine]
    
    subgraph "AWS Services"
        STT
        Translate
        TTS
        DB
    end
    
    subgraph "Core Logic"
        Lambda
        Rules
    end
```

The architecture is event-driven and stateless, with each user interaction processed independently. Session state is maintained in DynamoDB to support multi-turn conversations.

## Components and Interfaces

### 1. Voice Processing Layer

**Amazon Transcribe Integration**
- Converts user speech to text in real-time
- Supports Hindi (hi-IN) and English (en-IN) with streaming capabilities
- Handles audio input from web browsers and mobile applications
- Provides confidence scores for transcription quality

**Amazon Polly Integration**
- Converts system responses to natural speech
- Uses neural voices for higher quality output:
  - Hindi: Aditi (bilingual Hindi/English)
  - English (Indian): Kajal (generative voice)
- Supports SSML for controlling speech pace and emphasis

**Amazon Translate Integration**
- Handles translation between supported languages
- Supports Hindi, English, and one regional language (Tamil/Telugu)
- Maintains context across conversation turns
- Provides translation confidence scores

### 2. Conversation Management

**Session Manager**
- Maintains conversation state in DynamoDB
- Tracks user responses and conversation flow
- Handles conversation timeouts and recovery
- Supports conversation resumption

**Dialog Flow Controller**
- Manages the question-answer sequence for eligibility assessment
- Implements conversation logic for different user paths
- Handles clarification requests and error recovery
- Supports dynamic question ordering based on user responses

### 3. Eligibility Engine

**Rule Engine**
- Processes user profile against scheme eligibility criteria
- Implements business rules for 3-5 government schemes:
  - PM-KISAN (farmer income support)
  - Ayushman Bharat (health insurance)
  - MGNREGA (employment guarantee)
  - PM Awas Yojana (housing)
  - Sukanya Samriddhi Yojana (girl child savings)

**Profile Matcher**
- Matches user attributes to scheme requirements
- Handles complex eligibility logic (age ranges, income brackets, occupation categories)
- Provides confidence scores for matches
- Supports partial matches and recommendations

### 4. Data Layer

**Scheme Database (DynamoDB)**
- Stores complete scheme information in multiple languages
- Partitioned by scheme ID for efficient retrieval
- Includes eligibility criteria, benefits, application steps
- Supports versioning for scheme updates

**User Session Store (DynamoDB)**
- Temporary storage for conversation state
- TTL-enabled for automatic cleanup
- Stores user profile and conversation history
- Supports concurrent sessions per user

## Data Models

### User Profile
```json
{
  "sessionId": "string",
  "age": "number",
  "state": "string",
  "incomeRange": "string", // "below-2lakh", "2-5lakh", "5-10lakh", "above-10lakh"
  "gender": "string", // "male", "female", "other"
  "occupation": "string", // "farmer", "laborer", "self-employed", "salaried", "unemployed"
  "language": "string", // "hi", "en", "ta"
  "completedFields": ["string"],
  "timestamp": "ISO8601"
}
```

### Scheme Definition
```json
{
  "schemeId": "string",
  "name": {
    "en": "string",
    "hi": "string",
    "ta": "string"
  },
  "description": {
    "en": "string",
    "hi": "string", 
    "ta": "string"
  },
  "eligibilityCriteria": {
    "age": {"min": "number", "max": "number"},
    "income": ["string"],
    "occupation": ["string"],
    "gender": ["string"],
    "state": ["string"]
  },
  "benefits": {
    "en": "string",
    "hi": "string",
    "ta": "string"
  },
  "applicationSteps": {
    "en": ["string"],
    "hi": ["string"],
    "ta": ["string"]
  },
  "requiredDocuments": {
    "en": ["string"],
    "hi": ["string"],
    "ta": ["string"]
  }
}
```

### Conversation Session
```json
{
  "sessionId": "string",
  "userProfile": "UserProfile",
  "conversationState": "string", // "greeting", "collecting-info", "recommending", "explaining"
  "currentQuestion": "string",
  "language": "string",
  "lastActivity": "ISO8601",
  "ttl": "number"
}
```

Now I need to use the prework tool to analyze the acceptance criteria before writing the Correctness Properties section:
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Speech-to-Text Accuracy
*For any* supported language and clear audio input, the speech-to-text conversion should achieve at least 90% accuracy when compared to the expected transcription.
**Validates: Requirements 1.1**

### Property 2: Language Consistency
*For any* user session, once a preferred language is established, all system responses should be generated in that same language unless explicitly changed by the user.
**Validates: Requirements 1.3, 5.2, 5.4**

### Property 3: Language Switching Adaptation
*For any* conversation where the user switches languages, the system should detect the change and continue the conversation in the new language within the next response.
**Validates: Requirements 1.5**

### Property 4: Complete Eligibility Assessment
*For any* user session, the system should collect all required profile information (age, state, income, occupation, and gender when needed) before processing scheme recommendations.
**Validates: Requirements 2.6**

### Property 5: Comprehensive Scheme Matching
*For any* user profile, the eligibility engine should return all government schemes that match the user's criteria, with no eligible schemes omitted.
**Validates: Requirements 3.1**

### Property 6: Complete Scheme Information
*For any* scheme recommendation, the response should include benefits, financial amounts, application steps, and required documents.
**Validates: Requirements 3.3, 4.3, 4.5**

### Property 7: Translation Quality Handling
*For any* translation with confidence below 80%, the system should request clarification from the user before proceeding.
**Validates: Requirements 5.3**

### Property 8: Graceful Error Recovery
*For any* user correction or mistake indication, the system should accept the correction and update the conversation state without losing previous context.
**Validates: Requirements 6.2**

### Property 9: Appropriate Timeout Behavior
*For any* user response delay up to 30 seconds, the system should wait without timing out or losing conversation context.
**Validates: Requirements 6.1**

### Property 10: Data Completeness
*For any* government scheme in the database, all required fields (eligibility criteria, benefits, application procedures) should be populated in all supported languages.
**Validates: Requirements 7.1, 7.2**

### Property 11: Response Time Performance
*For any* scheme information query, the system should return results within 3 seconds of receiving the request.
**Validates: Requirements 7.3**

### Property 12: Matching Accuracy
*For any* user profile with known eligibility status, the eligibility engine should correctly identify matching schemes with 100% accuracy.
**Validates: Requirements 7.4**

### Property 13: Cross-Language Data Consistency
*For any* scheme, the core information (benefits, eligibility criteria, application steps) should be semantically equivalent across all supported language versions.
**Validates: Requirements 7.5**

## Error Handling

The system implements comprehensive error handling across all components:

**Speech Processing Errors**
- Low audio quality: Request user to speak more clearly
- Unsupported language: Inform user of supported languages
- Network timeouts: Retry with exponential backoff
- Service unavailability: Graceful degradation to text input

**Translation Errors**
- Low confidence translations: Request clarification
- Unsupported language pairs: Fall back to English
- Service limits exceeded: Queue requests with retry logic

**Data Errors**
- Missing scheme information: Log error and exclude from recommendations
- Database connectivity issues: Retry with circuit breaker pattern
- Inconsistent data: Validate on write and flag for review

**Conversation Errors**
- Session timeouts: Offer to resume or restart
- Invalid user input: Ask for clarification with examples
- Context loss: Reconstruct from available session data

## Testing Strategy

The testing approach combines unit testing for specific functionality with property-based testing for universal correctness guarantees.

**Unit Testing**
- Test specific examples of speech processing with known inputs/outputs
- Verify conversation flow for standard user journeys
- Test error conditions and edge cases (empty input, network failures)
- Validate AWS service integration with mocked responses
- Test scheme matching logic with predefined user profiles

**Property-Based Testing**
- Generate random user profiles and verify complete scheme matching
- Test speech processing with varied audio quality and languages
- Verify conversation state consistency across language switches
- Test timeout behavior with random delay patterns
- Validate data completeness across all schemes and languages

**Testing Configuration**
- Property tests run with minimum 100 iterations per property
- Each property test references its design document property number
- Tag format: **Feature: voice-scheme-assistant, Property {number}: {property_text}**
- Use AWS SDK mocks for unit tests, real services for integration tests
- Implement custom generators for Indian names, states, and occupations

**Test Data Management**
- Maintain test schemes with known eligibility criteria
- Create test user profiles covering all demographic combinations
- Use synthetic audio samples for speech processing tests
- Implement data factories for generating valid test inputs

The dual testing approach ensures both concrete functionality (unit tests) and universal correctness (property tests) are validated, providing comprehensive coverage for this voice-first application.