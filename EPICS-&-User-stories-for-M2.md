## Epic 1 : As an EPFL student, I want to use Voice Mode to interact with Euler hands-free, so that I can speak naturally and still send and receive messages.

### User Stories : 

- As an EPFL student, I want the application to convert what I say into text so that I do not need to type my question manually.
- As an EPFL student, I want the input field to show a microphone icon when empty and a send icon when typing, so I clearly understand the available action.
- As an EPFL student, I want to speak to Euler and hear its response so I can use the app hands-free while walking or studying.

### Tasks : 

- Integrate Android Speech-to-Text and handle transcription results.
- Implement microphone button logic (start, stop, and error states).
- Display the transcribed text inside the input field before sending.
- Connect STT output to the existing “send message” pipeline.
- Integrate Android Text-To-Speech for reading assistant responses aloud.
- Add UI toggle between microphone icon and send icon in the input bar.
- Write UI tests for transcription flow, icon switch, and TTS playback.


## Epic 2 : As an EPFL student, I want a clear and intuitive chat interface, so that I can easily read my messages, understand Euler's responses, and interact smoothly with the assistant.

### Description : 
Provide the essential chat experience where an EPFL student can send messages, see assistant replies, and interact with a clear and readable UI.

### User Stories :
- As an EPFL student, I want my messages and the assistant’s messages to have different visual styles so that I can clearly follow the conversation.
- As an EPFL student, I want to clearly see both my messages and the assistant’s messages in the chat.
- As an EPFL student, I want to see a horizontally scrollable list of suggested prompts so I can quickly send common questions.

### Tasks :
- Implement distinct UI styling for user messages and assistant messages.
- Build the chat screen with proper message rendering and spacing.
- Add suggested prompts above the input field with horizontal scrolling.
- Implement message-sending flow and assistant-response rendering.
- Ensure chat state persists during navigation or configuration changes.
- Add tests for UI rendering, prompts scrolling, and message flow.

## Epic 3 : As an EPFL student, I want Euler to save and restore my conversations, so that I can reopen past discussions and continue where I left off.

### User Stories
- As an EPFL student, I want my previous chat messages to be stored securely so that I can return to my past questions without re-asking everything.
- As an EPFL student, I want to see a list of all my previous conversation threads so I can quickly reopen one.
- As an EPFL student, I want Euler to preserve both user messages and assistant responses so the context is fully restored.

### Tasks
- Store chat messages in Firestore (content, timestamp, sender type).
- Implement a conversation history collection per authenticated or guest user.
- Retrieve and display all stored messages when reopening the app.
- Build a thread list showing previous conversation sessions.
- Load full conversation context when selecting a past thread.
- Ensure guest users have isolated, local-only chat history.
- Write backend and frontend tests for chat persistence and retrieval.
