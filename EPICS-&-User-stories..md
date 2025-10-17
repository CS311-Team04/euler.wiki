
##  Epic 1 - As an EPFL student, I want to ask the chatbot general EPFL questions, So that I quickly get the official information, rules and link without having to manually browse all EPFL subapges.

# User Stories
- As an epfl student, I want to ask questions in natural language (e.g., “When is my next class?”) and receive precise answers.
- As an epfl student, I want Euler to display information retrieved from connected EPFL systems like IS-Academia, Moodle, and Ed.
- As an epfl student, I want to see the source of Euler’s answer (e.g., “Moodle,” “IS-Academia”) for reliability.
- As an epfl student, I want Euler to summarize long documents or course notes.
# Tasks
- ✅ Connect frontend to Firebase Function (answerWithRagHttp).
- ✅ Implement UI for message exchange (user + bot responses).
- ✅ Display data source (API name or document title) below each answer.
- ✅ Implement fallback messages for unrecognized questions.
- ✅ Add loading indicator for pending answers.

## Epic 2 - As an EPFL student, I want to interact naturally with Euler to retrieve academic information easily, instead of navigating systems.

# User Stories
- As an epfl student, I want to connect my EPFL account to allow Euler to access my academic information.
- As an epfl student, I want to link my Moodle and EPFL Campus accounts securely.
- As an epfl student, I want to see which systems (IS-Academia, Moodle, Drive, etc.) are currently connected.
- As an epfl student, I want to disconnect any linked system at any time.
# Tasks
- ✅ Implement OAuth2-based authentication with EPFL SSO.
- ✅ Set up MCP connectors for Moodle and EPFL Campus APIs.
- ✅ Create a settings screen to view and manage connected systems.
- ✅ Encrypt and store connection tokens securely on device.
- ✅ Implement a “Reconnect” option when a token expires.

## Epic 3 – As an epfl student, I want Euler to work even when I am offline or temporarily disconnected.

# User Stories
- As an epfl student, I want to view my previously received messages and results offline.
- As an epfl student, I want Euler to store my last queries locally.
- As an epfl student, I want to queue questions to send automatically when I reconnect.
- As an epfl student, I want cached data (e.g., timetable, deadlines) to display offline.

# Tasks
- ✅ Implement local persistence (Room or DataStore).
- ✅ Add offline cache for chat messages and responses.
- ✅ Implement a background retry mechanism for pending queries.
- ✅ Display an offline mode banner in the UI.
- ✅ Sync once reconnected.
