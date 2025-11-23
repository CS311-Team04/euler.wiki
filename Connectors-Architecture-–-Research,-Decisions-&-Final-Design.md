This page documents all the research, experiments, and design decisions that led to the final implementation of the ED Discussion and Moodle connectors for our Euler mobile app.

It explains our initial ideas (MCP, sandbox, external tools), why they were abandoned, and what architecture we built instead (Firebase Functions, per-user connectors, encrypted tokens, wrapper functions).

***
## 1. Initial Research
### 1.1 Goal of the “Connector” system
We needed a way for the Euler app’s users to “connect” external services:
- ED Discussion
- Moodle 

The connector must allow:
- Connecting / authenticating
- Storing configuration securely
- Validating credentials
- Testing connection
- Disconnecting
- Exposing functions that Apertus (our LLM) can call like “tools”

The challenge:
Each connector interacts with different APIs, with different authentication methods.

## 2. First Idea: Use MCP (Model Context Protocol)

At first, we thought about using MCP (Model Context Protocol):

**Why MCP seemed like a good candidate:**
- Creates a tool-like interface for LLMs
- Standard way to expose “resources” and “actions”
- Could make ED + Moodle appear as “tools” to Apertus

**BUT…**

Why MCP was NOT possible:
- Apertus does NOT support MCP clients.
- Moodle does NOT expose an MCP server.
- Implementing our own MCP server for both connectors was unnecessary overhead.
- MCP would require a long-lived server and a compatible LLM interface.

Conclusion:
We decided not to use MCP.
Instead, we would implement “MCP-style” callable functions through Firebase Functions.

## 3. Experimenting With Moodle Sandbox

Our initial plan was to test everything using Moodle’s public sandbox:
`sandbox.moodledemo.net`

It seemed ideal at first because it already has courses, users, and activities.
But quickly we discovered a critical issue:
The sandbox resets every hour.
This means:
- all settings revert
- all tokens disappear
- connected users are logged out
- web services get disabled again

This made it impossible to build a stable connector:
- tokens stored in our app became invalid constantly
- tests would work one minute and fail the next
- we couldn’t rely on consistent data
- teammates couldn’t test independently

Conclusion:
The sandbox was great for learning, but unusable for proper development.

## 4. Switching to MoodleCloud: A Reliable Environment

We finally moved to our own MoodleCloud instance, and this solved everything:
- permanent data
- stable accounts
- no automatic resets
- full admin access
- ability to enable web services once and keep them enabled
- tokens stay valid
- teammates can have their own accounts

This gave us a realistic and durable “test organization” where our connector could finally behave the way it should.
This was a turning point in the project.

## 5. ED Discussion Connector

In parallel, we studied how to connect to ED Discussion.
Here the challenges were different:
- no OAuth flow or user-facing login
- ED exposes API tokens that users can generate
- documentation is not very extensive
- behavior differs between courses
- we needed to make sure we could test the connection reliably

Despite these constraints, ED is simpler than Moodle because the API is straightforward and does not reset or expire.
Both ED and Moodle ended up sharing the same high-level connector lifecycle:
1- User provides their credentials (ED token, Moodle token)
2- Our backend verifies them
3- A “connected / not connected / error” status is displayed
4- The app can use this connection to perform actions later
Even though the details of the APIs differ, the connector pattern is identical.

## 6. How the LLM knows which functions to call, this is the main core of the logic
Using the LLM “tools / function calling” API (Apertus supports it)

Flow would be:
- In your backend, when you call the model, you also send a tools array describing each action:
- name: "moodle_get_last_lecture"
- description: "Given a course name, fetch the last lecture the user has access to on Moodle."
- parameters: JSON schema with { "courseName": "string" }

When the user asks “fetch me the last lecture of my course Probability and Statistics”, the model sees:
- the message
- the list of tools it can use

The model responds with either:
- a normal answer (no tool, just use rag), or
- a tool call, e.g. "tool": "moodle_get_last_lecture", "arguments": {"courseName": "Probability and Statistics"}

Your backend:
- sees “the model wants to call moodle_get_last_lecture”
- calls your Firebase callable function that wraps Moodle (connectorsMoodle...)
- gets the data (lecture info)
- sends it back to the model as a follow-up message (tool result)
- asks the model “now answer the user using this result”

This is the cleanest if Apertus supports tools; it’s exactly what MCP would give you, just done via the LLM API instead of the MCP protocol.

Yassine Babbah, S6