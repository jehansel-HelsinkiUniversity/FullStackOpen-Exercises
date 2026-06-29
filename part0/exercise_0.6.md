# Exercise 0.6: New note in single page app sequence diagram

Sequence diagram describing what happens when the user creates a new note using the single page app version at https://studies.cs.helsinki.fi/exampleapp/spa

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: The user types a note and clicks Save. JavaScript intercepts the submit event with e.preventDefault(), immediately adds the note to the DOM and re-renders the list.

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    Note right of browser: Request body is JSON: { "content": "...", "date": "..." }. Header: Content-Type: application/json
    activate server
    server-->>browser: 201 Created
    deactivate server

    Note right of browser: No redirect, no page reload, no further HTTP requests. The note is already visible in the DOM.
```
