# AI Chat Application

## Overview

This project is a simple AI Chat Application built using Python and an LLM API. It allows users to send prompts and receive AI-generated responses in a conversational format.

## Features

* Send prompts to an AI model
* Receive AI-generated responses
* Maintain conversation history
* Safe JSON response parsing
* Error handling for API responses

## Technologies Used

* Python
* Requests
* JSON
* OpenRouter API (or the API provider used)

## Project Structure

* `call_llm()` – Sends requests to the LLM API
* `ask()` – Handles user prompts and displays responses
* `safe_parse_json()` – Safely parses JSON outputs
* `conversation_history` – Stores chat history

## How to Run

1. Clone the repository
2. Install required packages
3. Add your API key
4. Run the Python script

## Example

User: What is Machine Learning?

Assistant: Machine Learning is a subset of Artificial Intelligence that enables systems to learn patterns from data and make predictions without being explicitly programmed.

## Future Improvements

* Streamlit Web Interface
* Multiple Model Support
* Chat History Storage
* Function Calling Support
* RAG Integration

## Author

Arun Kumar T
