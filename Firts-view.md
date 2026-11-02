# Keylogger Auditory

Keyboard Event Auditor

## 1. Project Description

Keylogger Auditory is a keyboard event auditing tool developed using HTML, CSS, and JavaScript.

The application captures, analyzes, and displays keyboard events in real time within the browser. It provides technical information about key presses, key releases, modifier keys, and keyboard interactions.

The project is designed for educational, experimental, and cybersecurity research purposes.

## 2. Main Objectives

- Capture and analyze keyboard events.
- Distinguish between keydown and keyup events.
- Identify physical and interpreted key values.
- Detect modifier keys and key combinations.
- Analyze keyboard event sequences.
- Provide a real-time event monitoring interface.
- Maintain a structured event history.

## 3. Core Features

### 3.1. Keyboard Event Capture

The application uses native JavaScript KeyboardEvent listeners:

- keydown: Triggered when a key is pressed.
- keyup: Triggered when a key is released.

Each event can contain the following information:

- key: The interpreted value of the pressed key.
- code: The physical key identifier.
- type: The event type.
- timestamp: The event timestamp.
- repeat: Indicates whether the key is being held down.
- altKey: Alt modifier state.
- ctrlKey: Ctrl modifier state.
- shiftKey: Shift modifier state.
- metaKey: Meta modifier state.

### 3.2. Session Management

The application provides session management controls:

- Start: Begin a new monitoring session.
- Pause: Temporarily suspend event capture.
- Resume: Continue an existing session.
- Stop: End the current session.
- Reset: Clear the
