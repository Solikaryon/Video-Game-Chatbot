# Video Game Chatbot

An intelligent conversational chatbot designed to provide video game recommendations and information based on user preferences and genres. This system integrates natural language processing with fuzzy logic inference to deliver personalized gaming suggestions.

## Overview

This chatbot leverages conversational AI to understand user interests and recommend video games across multiple genres. The system processes natural language inputs to identify user preferences and provide relevant game recommendations with detailed information.

## Features

- **Multi-Genre Support**: Covers various gaming genres including:
  - Graphic Adventures
  - Sports Games
  - And more...

- **Natural Language Understanding**: Processes user inputs in Spanish to extract gaming preferences and interests

- **Intelligent Responses**: Provides contextual and personalized recommendations based on user conversations

- **Fuzzy Logic Integration**: Incorporates fuzzy inference systems for more nuanced recommendation logic

## Project Structure

```
├── agent.json                    # Chatbot configuration and metadata
├── package.json                  # Project version information
├── entities/                     # Entity definitions for NLP
│   ├── Videojuegos.json         # Game entity configurations
│   ├── Videojuegos_entries_es.json    # Spanish game entries
│   ├── Generos.json              # Genre entity configurations
│   └── Generos_entries_es.json   # Spanish genre entries
├── intents/                      # Intent definitions for conversation flows
│   ├── Default Welcome Intent    # Initial greeting
│   ├── Default Fallback Intent   # Fallback responses
│   ├── ComoEstas                 # Status inquiry intents
│   ├── Desarrollar               # Development-related intents
│   ├── GeneralKenobi             # Special greeting intents
│   └── Generos - [Genre]         # Genre-specific recommendation intents
└── [FIS Configuration File]      # Fuzzy Inference System configuration
```

## Technologies Used

- **Conversational AI Framework**: Dialogue flow and intent recognition
- **Natural Language Processing**: Spanish language support
- **Fuzzy Logic**: Business rule processing and game matching logic
- **JSON Configuration**: Intent and entity management

## Intents

The chatbot recognizes and responds to various intents:

- **Welcome Intent**: Initial greeting and user engagement
- **Genre Intents**: Specific intents for each gaming genre
- **Game Recommendations**: Detailed suggestions for individual games within genres
- **Conversational Intents**: Casual conversation and status checking

## Entities

The system identifies and extracts key information:

- **Videojuegos (Video Games)**: Individual game titles across different genres
- **Generos (Genres)**: Gaming categories and classifications

## Configuration

The chatbot is configured with:
- Language: Spanish
- Default Timezone: America/Chicago
- ML Confidence Threshold: 0.3
- Platform: Google Conversational API compatible

## Usage

Users can interact with the chatbot by:
1. Starting a conversation with a greeting
2. Expressing interest in specific game genres
3. Asking for recommendations within favorite genres
4. Getting detailed information about specific games

## Author

**Luis Fernando Monjaraz Briseño**

## License

This project is private and proprietary.

---

For more information about chatbot configuration and customization, please refer to the agent configuration files.
