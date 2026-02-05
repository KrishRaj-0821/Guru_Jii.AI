# Implementation Plan: Guru Jii Learning Platform

## Overview

This implementation plan breaks down the Spring Boot AI-powered learning platform into discrete, manageable coding tasks. Each task builds incrementally toward a fully functional system that integrates Google Gemini AI with a modern web interface. The approach prioritizes core functionality first, followed by personalization features and comprehensive testing.

**Current Status**: No existing codebase found - starting from scratch

## Tasks

- [ ] 1. Set up project structure and core configuration
  - [x] 1.1 Create Spring Boot 3.3+ project with Java 21
    - Initialize Maven project with Spring Boot parent
    - Set up basic directory structure (src/main/java, src/main/resources, src/test/java)
    - _Requirements: 7.1, 7.2_
  
  - [x] 1.2 Configure pom.xml with required dependencies
    - Add spring-boot-starter-web for REST API functionality
    - Add spring-ai-gemini-spring-boot-starter for AI integration
    - Add spring-boot-starter-thymeleaf for frontend templates
    - Add spring-boot-starter-validation for request validation
    - Add jqwik for property-based testing
    - _Requirements: 7.3, 7.4, 7.5_
  
  - [x] 1.3 Set up application.properties with basic configuration
    - Configure server port (8080)
    - Disable Spring Security auto-configuration
    - Set up Gemini API configuration placeholders
    - _Requirements: 7.6, 7.7_

- [ ] 2. Implement core data models and DTOs
  - [-] 2.1 Create Language enum with display names
    - Define ENGLISH_IN, HINDI, HINGLISH values with proper display names
    - _Requirements: 1.1, 1.4, 1.5, 1.6_
  
  - [ ] 2.2 Create TeachingRequest record class
    - Include topic, language, and sessionId fields with validation annotations
    - Add @NotBlank for topic, @NotNull for language
    - _Requirements: 3.2, 3.3, 3.4_
  
  - [ ] 2.3 Create EducationalContent record class
    - Define el15, deepDive, visualAnalogy, resources, imageUrl, and metadata fields
    - Create Resource record for resources list
    - _Requirements: 2.2, 2.3, 2.4, 2.5_
  
  - [ ] 2.4 Create UserProfile and supporting classes
    - Define ContentType, ContentComplexity enums
    - Create UserProfile record with preferences and interaction history
    - Create supporting classes for analytics (InteractionData, EngagementMetrics)
    - _Requirements: 8.1, 8.2, 9.1, 9.3_

- [ ] 3. Implement Google Gemini AI integration
  - [ ] 3.1 Configure ChatClient with Gemini integration
    - Create @Configuration class for Spring AI setup
    - Configure ChatClient bean with proper timeout settings (30 seconds)
    - Set up retry mechanisms with exponential backoff
    - _Requirements: 4.1, 4.6, 10.3_
  
  - [ ] 3.2 Create PromptEngine service
    - Implement prompt construction logic with language-specific context
    - Include structured JSON response format specification in prompts
    - Add methods for different content types and languages
    - _Requirements: 1.2, 1.4, 1.5, 1.6, 2.1, 4.2_
  
  - [ ] 3.3 Implement response parsing and validation
    - Create JSON parsing logic for Gemini responses
    - Validate required fields (EL15, Deep Dive, Visual Analogy, Resources)
    - Handle malformed responses with appropriate error messages
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 2.6, 4.3, 10.4_
  
  - [ ] 3.4 Write property test for prompt construction
    - **Property 3: Prompt Construction Consistency**
    - **Validates: Requirements 1.2, 4.2**
  
  - [ ] 3.5 Write property test for structured response validation
    - **Property 1: Structured Response Validation**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

- [ ] 4. Implement ContentGenerator service
  - [ ] 4.1 Create ContentGenerator service class
    - Implement main generateContent method orchestrating AI calls
    - Include error handling for API failures and timeouts
    - Integrate with PromptEngine and response parsing
    - _Requirements: 2.1, 4.4, 4.5, 10.1_
  
  - [ ] 4.2 Implement language-appropriate content generation
    - Ensure content matches language characteristics (script, context, style)
    - Add language-specific prompt modifications
    - _Requirements: 1.3, 1.4, 1.5, 1.6_
  
  - [ ] 4.3 Implement visual content URL generation
    - Generate properly formatted Pollinations AI URLs with URL encoding
    - Handle special characters and spaces in visual analogy text
    - _Requirements: 6.1, 6.2, 6.5_
  
  - [ ] 4.4 Write property test for language-appropriate content
    - **Property 2: Language-Appropriate Content Generation**
    - **Validates: Requirements 1.4, 1.5, 1.6**
  
  - [ ] 4.5 Write property test for URL generation
    - **Property 11: Visual Content URL Generation**
    - **Validates: Requirements 6.1, 6.2, 6.5**

- [ ] 5. Implement REST API layer
  - [ ] 5.1 Create TeacherController with /api/teach endpoint
    - Implement POST endpoint accepting TeachingRequest
    - Add request validation and error handling
    - Integrate with ContentGenerator service
    - _Requirements: 3.1, 3.2, 3.5_
  
  - [ ] 5.2 Create main page controller
    - Implement GET "/" endpoint to serve main application page
    - Set up basic Thymeleaf template rendering
    - _Requirements: 5.1_
  
  - [ ] 5.3 Implement request validation and error responses
    - Return 400 for invalid inputs with specific error messages
    - Return 503 for AI service unavailability
    - Create proper error response DTOs
    - _Requirements: 3.3, 3.4, 3.6_
  
  - [ ] 5.4 Create GlobalExceptionHandler
    - Implement comprehensive error handling for all exception types
    - Ensure application stability during errors
    - Handle ContentGenerationException, ValidationException, and general exceptions
    - _Requirements: 10.5, 10.6_
  
  - [ ] 5.5 Write property test for request validation
    - **Property 4: Request Validation**
    - **Validates: Requirements 3.3, 3.4, 10.2**
  
  - [ ] 5.6 Write property test for successful request processing
    - **Property 5: Successful Request Processing**
    - **Validates: Requirements 3.5**
  
  - [ ] 5.7 Write property test for error response handling
    - **Property 6: Error Response Handling**
    - **Validates: Requirements 3.6, 10.1, 10.4, 10.6**

- [ ] 6. Implement user session and analytics
  - [ ] 6.1 Create LearningAnalytics service
    - Implement interaction tracking with timing data
    - Store engagement patterns and content preferences
    - Create methods for recording and analyzing user interactions
    - _Requirements: 8.1, 8.5, 8.7, 9.5_
  
  - [ ] 6.2 Create AdaptiveEngine service
    - Implement preference learning from user interactions
    - Apply learned preferences to content generation
    - Create algorithms for preference scoring and adaptation
    - _Requirements: 8.2, 8.4, 8.6, 9.4_
  
  - [ ] 6.3 Implement session management
    - Generate unique session IDs for anonymous users
    - Persist session state throughout user interactions
    - Create session-based storage mechanisms
    - _Requirements: 1.1, 9.1, 9.2_
  
  - [ ] 6.4 Write property test for session state persistence
    - **Property 7: Session State Persistence**
    - **Validates: Requirements 1.1, 9.2**
  
  - [ ] 6.5 Write property test for interaction tracking
    - **Property 8: Comprehensive Interaction Tracking**
    - **Validates: Requirements 8.1, 8.5, 8.7, 9.5**
  
  - [ ] 6.6 Write property test for preference learning
    - **Property 9: Preference Learning and Application**
    - **Validates: Requirements 8.2, 8.4, 8.6, 9.4**

- [ ] 7. Implement frontend templates and styling
  - [ ] 7.1 Create main Thymeleaf template with Glassmorphism design
    - Set up HTML structure with Tailwind CSS and DaisyUI CDN links
    - Implement indigo-to-purple gradient background
    - Create responsive layout structure
    - _Requirements: 5.1, 5.4_
  
  - [ ] 7.2 Create language selector dropdown
    - Display three language options (English IN, Hindi, Hinglish)
    - Style with DaisyUI components
    - Add proper form binding
    - _Requirements: 5.2_
  
  - [ ] 7.3 Create topic search input field
    - Implement search input with proper styling
    - Add validation and user feedback
    - _Requirements: 5.3_
  
  - [ ] 7.4 Implement Bento-grid layout for content display
    - Create distinct cards for each content type (EL15, Deep Dive, Visual Analogy, Resources)
    - Include image display with loading states and error handling
    - Style with Glassmorphism effects
    - _Requirements: 5.6, 6.3, 6.4, 6.6_
  
  - [ ] 7.5 Write property test for UI content rendering
    - **Property 12: UI Content Rendering**
    - **Validates: Requirements 5.6, 6.3, 6.4, 6.6**

- [ ] 8. Implement HTMX integration
  - [ ] 8.1 Add HTMX library and configure form submission
    - Include HTMX CDN in template
    - Set up HTMX to make asynchronous POST requests to /api/teach
    - Handle response rendering without page refresh
    - _Requirements: 5.5_
  
  - [ ] 8.2 Implement client-side session management
    - Create JavaScript for storing user profiles in browser local storage
    - Handle profile data expiration (30+ days)
    - Implement session ID generation and management
    - _Requirements: 9.6, 9.7_
  
  - [ ] 8.3 Add loading states and user feedback
    - Implement loading indicators during AI processing
    - Add success/error message display
    - Handle network connectivity issues
    - _Requirements: 5.5, 10.1_
  
  - [ ] 8.4 Write property test for HTMX integration
    - **Property 13: HTMX Integration**
    - **Validates: Requirements 5.5**
  
  - [ ] 8.5 Write property test for profile data management
    - **Property 10: Profile Data Management**
    - **Validates: Requirements 9.3, 9.6, 9.7**

- [ ] 9. Implement resilience and error handling
  - [ ] 9.1 Add timeout and retry mechanisms
    - Implement 30-second timeouts for external API calls
    - Add exponential backoff retry logic (max 3 attempts)
    - Create circuit breaker pattern for AI service
    - _Requirements: 4.6, 10.3_
  
  - [ ] 9.2 Implement rate limiting handling
    - Detect and handle API rate limiting responses gracefully
    - Add appropriate delays and user notifications
    - _Requirements: 4.4_
  
  - [ ] 9.3 Write property test for timeout and retry behavior
    - **Property 14: Timeout and Retry Behavior**
    - **Validates: Requirements 4.6, 10.3**
  
  - [ ] 9.4 Write property test for rate limiting resilience
    - **Property 15: Rate Limiting Resilience**
    - **Validates: Requirements 4.4**
  
  - [ ] 9.5 Write property test for comprehensive error handling
    - **Property 16: Comprehensive Error Handling**
    - **Validates: Requirements 10.5**

- [ ] 10. Integration and final wiring
  - [ ] 10.1 Wire all components together
    - Connect controllers, services, and AI integration
    - Ensure proper dependency injection and configuration
    - Test component interactions
    - _Requirements: All requirements integration_
  
  - [ ] 10.2 Add application startup configuration
    - Create main Application class with @SpringBootApplication
    - Configure application to run on port 8080
    - Verify all beans are properly initialized
    - _Requirements: 7.7_
  
  - [ ] 10.3 Write integration tests
    - Test end-to-end flows from HTTP request to AI response
    - Test error scenarios and edge cases
    - Use MockMvc for controller testing
    - _Requirements: All requirements validation_
  
  - [ ] 10.4 Create application documentation
    - Add README with setup and running instructions
    - Document API endpoints and request/response formats
    - Include environment variable configuration guide
    - _Requirements: 7.1, 7.2, 7.3_

- [ ] 11. Final validation and deployment preparation
  - [ ] 11.1 Run comprehensive test suite
    - Execute all unit tests and property-based tests
    - Verify all 16 correctness properties pass
    - Check test coverage and quality
    - _Requirements: All requirements validation_
  
  - [ ] 11.2 Performance and load testing
    - Test application under typical load scenarios
    - Verify AI integration performance and timeouts
    - Test frontend responsiveness and user experience
    - _Requirements: 4.6, 10.3_
  
  - [ ] 11.3 Final system validation
    - Verify all requirements are met and functional
    - Test complete user workflows end-to-end
    - Ensure error handling works in all scenarios
    - _Requirements: All requirements_

## Notes

- Each task references specific requirements for traceability
- Property tests validate universal correctness properties with minimum 100 iterations
- Integration tests ensure all components work together correctly
- The implementation follows Spring Boot best practices with proper separation of concerns
- All tasks start from scratch as no existing codebase was found