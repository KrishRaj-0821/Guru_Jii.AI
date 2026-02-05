# Design Document: Guru Jii Learning Platform

## Overview

The Guru Jii Learning Platform is a modern, AI-powered educational application built with Spring Boot 3.3+, leveraging Google Gemini AI for content generation. The platform provides personalized, multi-language learning experiences through a sophisticated web interface that combines server-side rendering with dynamic client interactions.

The system architecture follows a layered approach with clear separation between presentation, business logic, and AI integration layers. The frontend utilizes Thymeleaf templates enhanced with HTMX for seamless user interactions, while the backend implements a robust service layer that interfaces with Google Gemini AI through Spring AI's ChatClient.

Key architectural decisions include:
- **Stateless AI Integration**: Each request to Gemini is independent, with user context maintained through session storage
- **Adaptive Learning Engine**: Client-side analytics track user behavior to personalize future content generation
- **Structured Content Format**: All AI responses follow a consistent JSON schema for reliable parsing and display
- **Modern UI Framework**: Glassmorphism design with Tailwind CSS and DaisyUI for contemporary aesthetics

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Thymeleaf Templates + HTMX]
        CSS[Tailwind CSS + DaisyUI]
        JS[Client-side Analytics]
    end
    
    subgraph "Controller Layer"
        TC[TeacherController]
        EC[ErrorController]
    end
    
    subgraph "Service Layer"
        CG[ContentGenerator]
        AE[AdaptiveEngine]
        LA[LearningAnalytics]
    end
    
    subgraph "Integration Layer"
        CC[ChatClient]
        PE[PromptEngine]
    end
    
    subgraph "External Services"
        GA[Google Gemini API]
        PA[Pollinations AI]
    end
    
    subgraph "Storage"
        LS[Local Storage]
        SS[Session Storage]
    end
    
    UI --> TC
    TC --> CG
    CG --> CC
    CC --> GA
    CG --> AE
    AE --> LA
    LA --> LS
    UI --> PA
    UI --> SS
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Controller
    participant Service
    participant ChatClient
    participant Gemini
    participant Analytics
    
    User->>Frontend: Submit topic + language
    Frontend->>Controller: POST /api/teach
    Controller->>Service: generateContent(topic, language, userProfile)
    Service->>Analytics: getUserPreferences(sessionId)
    Analytics-->>Service: UserProfile
    Service->>ChatClient: prompt with context
    ChatClient->>Gemini: API request
    Gemini-->>ChatClient: Structured JSON response
    ChatClient-->>Service: Parsed content
    Service->>Analytics: trackInteraction(content, response)
    Service-->>Controller: EducationalContent
    Controller-->>Frontend: JSON response
    Frontend->>User: Render Bento grid layout
    Frontend->>Analytics: Track user engagement
```

## Components and Interfaces

### Core Components

#### TeacherController
**Responsibility**: Handle HTTP requests for educational content generation
**Key Methods**:
- `POST /api/teach`: Accept teaching requests and return structured content
- `GET /`: Serve the main application page

```java
@RestController
@RequestMapping("/api")
public class TeacherController {
    
    @PostMapping("/teach")
    public ResponseEntity<EducationalContent> teach(
        @RequestBody TeachingRequest request,
        HttpServletRequest httpRequest
    );
    
    @ExceptionHandler(ContentGenerationException.class)
    public ResponseEntity<ErrorResponse> handleContentError(ContentGenerationException ex);
}
```

#### ContentGenerator Service
**Responsibility**: Orchestrate AI content generation with user personalization
**Key Methods**:
- `generateContent()`: Create structured educational content
- `personalizePrompt()`: Adapt prompts based on user preferences

```java
@Service
public class ContentGenerator {
    
    public EducationalContent generateContent(
        String topic, 
        Language language, 
        UserProfile userProfile
    );
    
    private String personalizePrompt(String baseTopic, Language language, UserProfile profile);
    private EducationalContent parseAndValidateResponse(String aiResponse);
}
```

#### AdaptiveEngine Service
**Responsibility**: Learn from user behavior and adapt content generation
**Key Methods**:
- `updateUserProfile()`: Modify user preferences based on interactions
- `getPersonalizationContext()`: Provide context for content generation

```java
@Service
public class AdaptiveEngine {
    
    public void updateUserProfile(String sessionId, InteractionData interaction);
    public PersonalizationContext getPersonalizationContext(String sessionId);
    public void trackContentPreference(String sessionId, ContentType type, double engagement);
}
```

#### LearningAnalytics Service
**Responsibility**: Track and analyze user learning patterns
**Key Methods**:
- `recordInteraction()`: Store user interaction data
- `analyzeEngagementPatterns()`: Identify user learning preferences

```java
@Service
public class LearningAnalytics {
    
    public void recordInteraction(String sessionId, String topic, EducationalContent content);
    public EngagementMetrics analyzeEngagementPatterns(String sessionId);
    public List<ContentPreference> identifyPreferences(String sessionId);
}
```

### Data Transfer Objects

#### TeachingRequest
```java
public record TeachingRequest(
    @NotBlank String topic,
    @NotNull Language language,
    String sessionId
) {}
```

#### EducationalContent
```java
public record EducationalContent(
    String el15,           // Simple explanation for 15-year-olds
    String deepDive,       // Detailed markdown content
    String visualAnalogy,  // English text for image generation
    List<Resource> resources, // Books and links
    String imageUrl,       // Generated image URL
    ContentMetadata metadata
) {}
```

#### UserProfile
```java
public record UserProfile(
    String sessionId,
    Language preferredLanguage,
    ContentComplexity preferredComplexity,
    Map<ContentType, Double> contentTypePreferences,
    List<String> recentTopics,
    LocalDateTime lastUpdated
) {}
```

### Enums and Constants

#### Language
```java
public enum Language {
    ENGLISH_IN("English (IN)"),
    HINDI("Hindi"),
    HINGLISH("Hinglish");
    
    private final String displayName;
}
```

#### ContentType
```java
public enum ContentType {
    SIMPLE_EXPLANATION,
    DETAILED_ANALYSIS,
    VISUAL_ANALOGY,
    RESOURCE_LIST
}
```

## Data Models

### Session-Based User Profiles

The application maintains user profiles in browser local storage to enable personalization without requiring user registration. The profile structure adapts based on user interactions:

```javascript
// Client-side UserProfile structure
const userProfile = {
    sessionId: "uuid-v4-string",
    preferences: {
        language: "ENGLISH_IN",
        complexity: "INTERMEDIATE",
        contentTypes: {
            "SIMPLE_EXPLANATION": 0.8,
            "DETAILED_ANALYSIS": 0.6,
            "VISUAL_ANALOGY": 0.9,
            "RESOURCE_LIST": 0.4
        }
    },
    interactions: {
        totalRequests: 15,
        averageEngagementTime: 120, // seconds
        topicHistory: ["machine learning", "quantum physics"],
        lastActive: "2024-01-15T10:30:00Z"
    }
};
```

### AI Response Schema

All Gemini API responses must conform to this JSON structure:

```json
{
    "EL15": "Simple explanation suitable for a 15-year-old",
    "Deep Dive": "# Detailed Markdown Content\n\nComprehensive explanation...",
    "Visual Analogy": "A clear English description for image generation",
    "Resources": [
        {
            "title": "Book or Article Title",
            "type": "book|article|video|website",
            "url": "https://example.com",
            "description": "Brief description"
        }
    ]
}
```

### Content Metadata

Each generated content piece includes metadata for analytics and personalization:

```java
public record ContentMetadata(
    String requestId,
    Language language,
    Instant generatedAt,
    Duration processingTime,
    String geminiModel,
    Map<String, Object> promptParameters
) {}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following properties ensure system correctness:

### Core Content Generation Properties

**Property 1: Structured Response Validation**
*For any* AI response from Gemini, the response must contain exactly four required fields: 'EL15', 'Deep Dive', 'Visual Analogy', and 'Resources', each with content appropriate to its purpose
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

**Property 2: Language-Appropriate Content Generation**
*For any* teaching request with a specified language, the generated content must match the language characteristics (Indian English context for English(IN), Devanagari script for Hindi, mixed Hindi-English for Hinglish)
**Validates: Requirements 1.4, 1.5, 1.6**

**Property 3: Prompt Construction Consistency**
*For any* teaching request, the prompt sent to Gemini must include both the topic and language specification in the correct format
**Validates: Requirements 1.2, 4.2**

### API and Validation Properties

**Property 4: Request Validation**
*For any* POST request to /api/teach, invalid inputs (empty topic, invalid language) must result in 400 Bad Request responses with specific error messages
**Validates: Requirements 3.3, 3.4, 10.2**

**Property 5: Successful Request Processing**
*For any* valid teaching request, the system must return a 200 OK response containing properly structured educational content
**Validates: Requirements 3.5**

**Property 6: Error Response Handling**
*For any* system error (API unavailability, parsing failures, timeouts), the system must return appropriate HTTP status codes and user-friendly error messages while maintaining stability
**Validates: Requirements 3.6, 10.1, 10.4, 10.6**

### Session and Personalization Properties

**Property 7: Session State Persistence**
*For any* user session, language selections and user preferences must persist throughout the session duration
**Validates: Requirements 1.1, 9.2**

**Property 8: Comprehensive Interaction Tracking**
*For any* user interaction with content, the system must record timing data, content preferences, and engagement patterns in the user profile
**Validates: Requirements 8.1, 8.5, 8.7, 9.5**

**Property 9: Preference Learning and Application**
*For any* returning user with sufficient interaction history, content generation must prioritize formats based on their learned preferences and reduce emphasis on consistently skipped content types
**Validates: Requirements 8.2, 8.4, 8.6, 9.4**

**Property 10: Profile Data Management**
*For any* user profile, it must contain learning preferences, interaction history, and content ratings, stored in browser local storage, with automatic reset after 30+ days of inactivity
**Validates: Requirements 9.3, 9.6, 9.7**

### Frontend and Integration Properties

**Property 11: Visual Content URL Generation**
*For any* visual analogy text, the system must generate properly formatted and URL-encoded Pollinations AI URLs following the exact format specification
**Validates: Requirements 6.1, 6.2, 6.5**

**Property 12: UI Content Rendering**
*For any* educational content response, the frontend must display it in a Bento-grid layout with distinct cards for each content type, including proper image handling with loading states and fallbacks
**Validates: Requirements 5.6, 6.3, 6.4, 6.6**

**Property 13: HTMX Integration**
*For any* topic submission, the frontend must use HTMX to make asynchronous POST requests to the correct API endpoint
**Validates: Requirements 5.5**

### System Resilience Properties

**Property 14: Timeout and Retry Behavior**
*For any* external API call, the system must implement 30-second timeouts and retry failed requests up to 3 times before returning an error
**Validates: Requirements 4.6, 10.3**

**Property 15: Rate Limiting Resilience**
*For any* API rate limiting response, the system must handle it gracefully with appropriate retry mechanisms
**Validates: Requirements 4.4**

**Property 16: Comprehensive Error Handling**
*For any* unhandled exception, the system must catch it through global exception handling and maintain application stability
**Validates: Requirements 10.5**

## Error Handling

The application implements a comprehensive error handling strategy across all layers:

### Controller Layer Error Handling

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ContentGenerationException.class)
    public ResponseEntity<ErrorResponse> handleContentGeneration(ContentGenerationException ex) {
        return ResponseEntity.status(503)
            .body(new ErrorResponse("CONTENT_GENERATION_FAILED", ex.getUserMessage()));
    }
    
    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex) {
        return ResponseEntity.badRequest()
            .body(new ErrorResponse("VALIDATION_FAILED", ex.getFieldErrors()));
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex) {
        log.error("Unhandled exception", ex);
        return ResponseEntity.status(500)
            .body(new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred"));
    }
}
```

### Service Layer Error Handling

- **AI API Failures**: Implement circuit breaker pattern with fallback responses
- **Timeout Handling**: 30-second timeout with exponential backoff retry (max 3 attempts)
- **Rate Limiting**: Detect rate limit responses and implement appropriate delays
- **JSON Parsing**: Graceful handling of malformed AI responses with user-friendly messages

### Frontend Error Handling

- **HTMX Error Responses**: Display error messages in dedicated UI components
- **Image Loading Failures**: Fallback to placeholder images for broken Pollinations URLs
- **Network Connectivity**: Offline detection with retry mechanisms
- **Session Expiry**: Automatic session renewal and state recovery

### Error Response Format

```java
public record ErrorResponse(
    String code,
    String message,
    Map<String, String> details,
    Instant timestamp
) {}
```

## Testing Strategy

The testing approach combines unit testing for specific scenarios with property-based testing for comprehensive validation of system behaviors.

### Property-Based Testing

**Framework**: [jqwik](https://jqwik.net/) for Java property-based testing
**Configuration**: Minimum 100 iterations per property test
**Coverage**: All 16 correctness properties must be implemented as property-based tests

**Example Property Test Structure**:
```java
@Property
@Label("Feature: guru-jii-learning-platform, Property 1: Structured Response Validation")
void structuredResponseValidation(@ForAll("validAIResponses") String aiResponse) {
    EducationalContent content = contentGenerator.parseResponse(aiResponse);
    
    assertThat(content.el15()).isNotBlank();
    assertThat(content.deepDive()).contains("#"); // Markdown content
    assertThat(content.visualAnalogy()).isNotBlank();
    assertThat(content.resources()).isNotEmpty();
}
```

### Unit Testing Strategy

**Focus Areas**:
- **Controller Integration**: Test HTTP request/response handling with MockMvc
- **Service Layer Logic**: Test business logic with mocked dependencies  
- **Error Scenarios**: Test specific error conditions and edge cases
- **Data Validation**: Test DTO validation rules and constraints

**Key Test Categories**:
- **Happy Path Tests**: Verify successful content generation flows
- **Edge Case Tests**: Empty inputs, malformed data, boundary conditions
- **Integration Tests**: End-to-end testing with TestContainers for external services
- **Frontend Tests**: Selenium tests for HTMX interactions and UI behavior

### Test Data Generation

**Property Test Generators**:
```java
@Provide
Arbitrary<TeachingRequest> validTeachingRequests() {
    return Combinators.combine(
        Arbitraries.strings().alpha().ofMinLength(3),
        Arbitraries.of(Language.class),
        Arbitraries.strings().numeric().ofLength(36)
    ).as(TeachingRequest::new);
}

@Provide  
Arbitrary<String> validAIResponses() {
    return Arbitraries.strings().withCharset("UTF-8")
        .filter(s -> isValidJSON(s) && hasRequiredFields(s));
}
```

### Testing Configuration

**Property Test Settings**:
- **Iterations**: 100 minimum per property
- **Shrinking**: Enabled for minimal failing examples
- **Seed**: Fixed seed for reproducible test runs
- **Timeout**: 30 seconds per property test

**Integration Test Setup**:
- **TestContainers**: Mock Gemini API responses
- **WireMock**: Simulate external service failures
- **Test Profiles**: Separate configurations for testing

<function_calls>
<invoke name="prework">
<parameter name="featureName">guru-jii-learning-platform