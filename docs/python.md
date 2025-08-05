# Python API Reference

## Overview

The Python API Reference provides you with a clear, practical guide to interact with the Harmony rendering system through Python. It exists to enable seamless message and conversation management, token rendering, and parsing workflows within Python applications. This API addresses common needs such as building chatbots, processing conversational data, and integrating Harmony's powerful rendering engine into Python projects without dealing with low-level Rust code.

## Quick-Start

Get started quickly with the Python API by following these steps:

- Install the Python package:
  ```bash
  pip install harmony-python
  ```
- Import necessary classes in your script:
  ```python
  from harmony import Message, Conversation
  ```
- Create a message and conversation:
  ```python
  msg = Message(role="user", content="Hello, Harmony!")
  conv = Conversation(messages=[msg])
  ```
- Render the conversation to tokens:
  ```python
  tokens = conv.render()
  ```
- Parse tokens back into message content:
  ```python
  parsed = Conversation.parse(tokens)
  ```

## Key Concepts / Responsibilities

- **Message**: Represents a single chat message with attributes like role and content.  
  *Example*: `Message(role="assistant", content="Hi there!")`

- **Conversation**: Holds a sequence of `Message` objects and manages rendering and parsing workflows.

- **Content Types**: Supports multiple content formats (e.g., text, images, code blocks) within messages to enable rich conversations.

- **HarmonyEncoding**: Handles the encoding and decoding of messages to and from token streams, bridging human-readable content and tokenized data.

- **StreamableParser**: Parses streamed token data incrementally, enabling real-time processing of generated content.

## Usage Examples

### Creating Messages and Conversations
```python
from harmony import Message, Conversation

user_msg = Message(role="user", content="How are you?")
assistant_msg = Message(role="assistant", content="I'm doing well, thanks!")
conv = Conversation(messages=[user_msg, assistant_msg])
```

### Rendering to Tokens
```python
tokens = conv.render()
print(tokens)  # List of tokens representing the conversation
```

### Parsing Tokens
```python
parsed_conv = Conversation.parse(tokens)
print(parsed_conv.messages)
```

### Handling Parsing Errors
```python
try:
    Conversation.parse(invalid_tokens)
except ValueError as e:
    print(f"Parsing error: {e}")
```

## Dependencies & Interactions

- The Python bindings use [PyO3](https://pyo3.rs/) to interface with the Rust Harmony renderer, providing high-performance compiled extensions.
- The main Python module re-exports various components from the Rust library, offering a Pythonic API surface while leveraging the Rust core.
- This design allows you to work naturally in Python while benefiting from Rust's speed and safety.
- The Python API interacts closely with other regions such as the rendering engine and token management, facilitating end-to-end message processing workflows.

## Further Reading / Related Docs

- [Harmony Format Specification](docs/format.md) — Understand the message and token format standards.
- [Rust API Reference](docs/rust.md) — Deep dive into the core Harmony rendering logic.
- [Project README](README.md) — General overview and setup instructions.
- Explore the `python/` directory for source code and examples.

---

Start exploring and integrating Harmony in your Python projects today!