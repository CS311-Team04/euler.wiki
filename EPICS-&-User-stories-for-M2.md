## EPIC 1 : Voice Mode

### Description
Implement a hands-free interaction mode allowing users to record voice input, convert it to text, send it to the assistant, and optionally listen to the assistant’s response.

### User Stories
- As an EPFL student, I want to convert what I say into text so I do not need to type manually.
- As a user, I want the chat input to show a microphone icon when empty and a send icon when typing.
- As an EPFL student, I want to speak to the assistant and hear its responses for a hands-free experience.
- As a user, I want to listen to the assistant’s responses through Text-To-Speech.

### Tasks
- Integrate Android Speech-to-Text API.
- Implement voice recording UI and state management.
- Display transcription in the text input field.
- Send transcribed text to backend through existing message pipeline.
- Integrate Android Text-To-Speech module.
- Add microphone/send icon toggle in the chat input.
- Write tests for STT/TTS behavior and UI transitions.


## EPIC 2 : Chat Core

## Description
Provide the main chat experience, including message sending, rendering user and assistant messages, and improving readability and usability of the conversation screen.

### User Stories
- As a user, I want my messages and the assistant’s messages to have distinct visual styles.
- As a user, I want the chat screen to clearly show both my messages and the assistant’s.
- As a user, I want to see a horizontally scrollable list of suggested prompts to send quick questions.

### Tasks
- Implement message rendering with separate visual styles.
- Build the chat message list with stable scrolling behavior.
- Add suggested prompts (horizontally scrollable) above input.
- Handle message submission and assistant response display.
- Ensure chat state persists when navigating the app.
- Write tests for rendering, scrolling, and message flow.
