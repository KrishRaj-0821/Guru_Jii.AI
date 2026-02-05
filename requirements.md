# Requirements Document

## Introduction

The Guru Jii Learning Platform is a full-stack AI-powered educational application that provides personalized learning experiences in multiple languages. The system leverages Google Gemini AI to generate structured educational content including simplified explanations, detailed deep dives, visual analogies, and curated resources for any given topic.

## Glossary

- **Guru_Jii_Platform**: The complete Spring Boot learning application system
- **Teacher_Controller**: The REST controller handling teaching requests
- **Chat_Client**: The Spring AI component interfacing with Google Gemini
- **Language_Selector**: UI component for choosing output language
- **Content_Generator**: Service component that processes AI responses into structured format
- **Visual_Analogy**: English text description used for AI image generation
- **Bento_Grid**: CSS Grid layout displaying content in card-based format
- **Glassmorphism**: UI design style with translucent elements and blur effects
- **User_Profile**: Stored user preferences and learning behavior patterns
- **Learning_Analytics**: Component that tracks and analyzes user interaction patterns
- **Adaptive_Engine**: Service that personalizes content based on user behavior

## Requirements

### Requirement 1: Multi-Language Content Generation

**User Story:** As a learner, I want to receive educational content in my preferred language (English IN, Hindi, or Hinglish), so that I can understand concepts in the language I'm most comfortable with.

#### Acceptance Criteria

1. WHEN a user selects a language from the dropdown, THE Guru_Jii_Platform SHALL store the selection for the current session
2. WHEN a teaching request is submitted, THE Content_Generator SHALL include the selected language in the Gemini API prompt
3. WHEN Gemini returns content, THE Guru_Jii_Platform SHALL validate that the response contains content in the requested language
4. WHERE language is "English (IN)", THE Content_Generator SHALL request Indian English with local context and examples
5. WHERE language is "Hindi", THE Content_Generator SHALL request pure Hindi content with Devanagari script
6. WHERE language is "Hinglish", THE Content_Generator SHALL request mixed Hindi-English content typical of Indian conversations

### Requirement 2: Structured Educational Content

**User Story:** As a learner, I want educational content presented in multiple formats (simple summary, detailed explanation, visual analogy, and resources), so that I can learn through different approaches that suit my learning style.

#### Acceptance Criteria

1. WHEN a topic is submitted for teaching, THE Content_Generator SHALL request structured JSON from Gemini with exactly four fields
2. THE Content_Generator SHALL validate that the response contains an 'EL15' field with a simple 15-year-old level explanation
3. THE Content_Generator SHALL validate that the response contains a 'Deep Dive' field with detailed Markdown-formatted content
4. THE Content_Generator SHALL validate that the response contains a 'Visual Analogy' field with English text suitable for image generation
5. THE Content_Generator SHALL validate that the response contains a 'Resources' field with a list of books and links
6. WHEN any required field is missing from the AI response, THE Guru_Jii_Platform SHALL return an error message to the user

### Requirement 3: REST API Integration

**User Story:** As a frontend application, I want to communicate with the backend through a well-defined REST API, so that I can send teaching requests and receive structured responses.

#### Acceptance Criteria

1. THE Teacher_Controller SHALL expose a POST endpoint at "/api/teach"
2. WHEN a POST request is received at "/api/teach", THE Teacher_Controller SHALL accept a JSON payload with topic and language fields
3. WHEN the topic field is empty or null, THE Teacher_Controller SHALL return a 400 Bad Request response
4. WHEN the language field contains an invalid value, THE Teacher_Controller SHALL return a 400 Bad Request response
5. WHEN processing is successful, THE Teacher_Controller SHALL return a 200 OK response with structured educational content
6. WHEN the Gemini API is unavailable, THE Teacher_Controller SHALL return a 503 Service Unavailable response

### Requirement 4: Google Gemini AI Integration

**User Story:** As the system, I want to integrate with Google Gemini AI to generate high-quality educational content, so that users receive accurate and comprehensive learning materials.

#### Acceptance Criteria

1. THE Chat_Client SHALL be configured using spring-ai-gemini-spring-boot-starter dependency
2. WHEN making requests to Gemini, THE Chat_Client SHALL include properly formatted prompts with topic and language specifications
3. WHEN Gemini returns a response, THE Chat_Client SHALL parse the JSON structure and validate required fields
4. THE Chat_Client SHALL handle API rate limiting gracefully with appropriate retry mechanisms
5. WHEN Gemini API calls fail, THE Chat_Client SHALL log the error and return a meaningful error message
6. THE Chat_Client SHALL timeout requests after 30 seconds to prevent hanging requests

### Requirement 5: Modern Frontend Interface

**User Story:** As a user, I want an intuitive and visually appealing interface to interact with the learning platform, so that I can easily request and consume educational content.

#### Acceptance Criteria

1. THE Guru_Jii_Platform SHALL serve a Thymeleaf-based frontend with modern styling using Tailwind CSS and DaisyUI
2. WHEN the main page loads, THE Guru_Jii_Platform SHALL display a language selector dropdown with three options
3. WHEN the main page loads, THE Guru_Jii_Platform SHALL display a search input field for topic entry
4. THE Guru_Jii_Platform SHALL implement Glassmorphism design with indigo-to-purple gradients
5. WHEN a user submits a topic, THE frontend SHALL use HTMX to make an asynchronous POST request to "/api/teach"
6. WHEN educational content is received, THE frontend SHALL display it in a Bento-grid layout with distinct cards for each content type

### Requirement 6: Visual Content Integration

**User Story:** As a learner, I want visual representations of concepts through AI-generated images, so that I can better understand abstract or complex topics through visual aids.

#### Acceptance Criteria

1. WHEN educational content includes a Visual Analogy, THE frontend SHALL generate an image URL using the Pollinations AI service
2. THE Guru_Jii_Platform SHALL construct image URLs in the format: "https://image.pollinations.ai/prompt/{visual_analogy}"
3. WHEN displaying the visual analogy card, THE frontend SHALL include both the text description and the generated image
4. WHEN the image fails to load, THE frontend SHALL display a placeholder or fallback image
5. THE Visual_Analogy text SHALL be URL-encoded before inclusion in the image generation URL
6. THE generated images SHALL be displayed with appropriate loading states and error handling

### Requirement 7: Application Configuration and Dependencies

**User Story:** As a developer, I want the application properly configured with all necessary dependencies and settings, so that the platform runs reliably in development and production environments.

#### Acceptance Criteria

1. THE Guru_Jii_Platform SHALL use Java 21 as the runtime version
2. THE Guru_Jii_Platform SHALL use Spring Boot version 3.3 or higher
3. THE pom.xml SHALL include spring-boot-starter-web for web functionality
4. THE pom.xml SHALL include spring-ai-gemini-spring-boot-starter for AI integration
5. THE pom.xml SHALL include spring-boot-starter-thymeleaf for template rendering
6. THE Guru_Jii_Platform SHALL disable Spring Security to allow unrestricted access
7. THE application SHALL run on port 8080 by default
8. THE Guru_Jii_Platform SHALL use Record classes for all DTO implementations

### Requirement 8: Adaptive Learning and User Behavior Analysis

**User Story:** As a learner, I want the platform to learn from my interactions and preferences, so that it can automatically adapt its teaching style and content format to match how I learn best.

#### Acceptance Criteria

1. WHEN a user interacts with different content sections, THE Learning_Analytics SHALL track which sections they spend the most time on
2. WHEN a user repeatedly selects certain content formats, THE User_Profile SHALL store these preferences
3. WHEN a user submits feedback or ratings on content quality, THE Adaptive_Engine SHALL incorporate this into their learning profile
4. WHEN generating content for returning users, THE Content_Generator SHALL prioritize content formats based on their historical preferences
5. THE User_Profile SHALL track preferred content complexity levels based on user engagement patterns
6. WHEN a user consistently skips certain content types, THE Adaptive_Engine SHALL reduce emphasis on those formats in future responses
7. THE Learning_Analytics SHALL identify optimal content length based on user reading/interaction patterns
8. WHEN sufficient behavioral data exists, THE Guru_Jii_Platform SHALL automatically adjust default content generation parameters

### Requirement 9: User Session and Profile Management

**User Story:** As a returning user, I want the platform to remember my learning preferences and history, so that I receive increasingly personalized educational experiences.

#### Acceptance Criteria

1. THE Guru_Jii_Platform SHALL create anonymous user sessions to track behavior without requiring registration
2. WHEN a user visits the platform, THE Guru_Jii_Platform SHALL generate or retrieve a unique session identifier
3. THE User_Profile SHALL store learning preferences, interaction history, and content ratings
4. WHEN a user returns to the platform, THE Adaptive_Engine SHALL load their profile and apply learned preferences
5. THE Learning_Analytics SHALL maintain interaction logs including time spent on each content section
6. THE User_Profile SHALL be stored locally using browser storage for privacy and simplicity
7. WHEN user data becomes stale (30+ days), THE Guru_Jii_Platform SHALL reset the profile to default settings

### Requirement 10: Error Handling and Resilience

**User Story:** As a user, I want the application to handle errors gracefully and provide meaningful feedback, so that I understand what went wrong and how to proceed.

#### Acceptance Criteria

1. WHEN the Gemini API is unavailable, THE Guru_Jii_Platform SHALL display a user-friendly error message
2. WHEN invalid input is provided, THE Guru_Jii_Platform SHALL display specific validation error messages
3. WHEN network timeouts occur, THE Guru_Jii_Platform SHALL retry the request up to 3 times before failing
4. WHEN JSON parsing fails, THE Guru_Jii_Platform SHALL log the error and return a generic error message to the user
5. THE Guru_Jii_Platform SHALL implement global exception handling for all unhandled exceptions
6. WHEN errors occur, THE Guru_Jii_Platform SHALL maintain application stability and not crash or become unresponsive