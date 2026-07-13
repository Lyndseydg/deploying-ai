# Cosmo — Space Exploration AI Assistant

## Overview
Cosmo is a space-themed conversational AI assistant built using the OpenAI 
SDK and Gradio. It allows users to explore NASA data, search through a 
real NASA astronaut database, and learn fascinating space facts through 
natural conversation. The assistant has a distinct personality — enthusiastic, 
warm, and passionate about space — making complex topics accessible to everyone.

Link to nasa database: https://www.kaggle.com/datasets/nasa/astronaut-yearbook 

## Services

### Service 1: NASA Astronomy Picture of the Day (API Call)
Cosmo connects to NASA's free APOD (Astronomy Picture of the Day) API to 
fetch the latest space image and its explanation. The raw API response is 
never returned verbatim to the user. Instead, it is passed to GPT-4o-mini 
which rephrases it into an exciting 3-sentence summary, along with a link 
to the image.

- **API Used:** NASA APOD — https://api.nasa.gov/planetary/apod
- **Free API key obtained from:** https://api.nasa.gov
- **Transformation:** Raw JSON data rephrased by LLM into natural language

**Trigger phrases:** "picture of the day", "apod", "nasa photo", "nasa picture"

### Service 2: NASA Astronaut Semantic Search (Semantic Query)
Cosmo allows users to search a database of 357 real NASA astronauts using 
semantic similarity. Each astronaut is converted into a rich text description 
and embedded using the sentence-transformers library. These embeddings are 
stored in a ChromaDB persistent vector database. When a user asks a question, 
their query is embedded and the 3 most semantically similar astronauts are 
retrieved. The results are then rephrased naturally by GPT-4o-mini.

- **Dataset:** astronauts.csv (357 NASA astronauts)(https://www.kaggle.com/datasets/nasa/astronaut-yearbook)
- **Embedding model:** all-MiniLM-L6-v2 (sentence-transformers)
- **Vector database:** ChromaDB with file persistence (chroma_db/)

**Trigger phrases:** "astronaut", "spacewalk", "who flew", "mission", 
"space flight", "crew"

### Service 3: Space Facts via Function Calling (Your Choice)
Cosmo uses OpenAI function calling to generate structured space facts based 
on the user's question. A function schema is defined with three fields: 
topic, fact, and fun_comparison. The LLM fills in these fields based on 
the user's query and the result is formatted into a clean, readable response.

- **Method:** OpenAI function calling with a defined JSON schema
- **Output fields:** topic, fact, fun_comparison
- **Model:** GPT-4o-mini

**Trigger phrases:** "fact", "tell me about", "what is", "how big", 
"explain", "black hole", "planet", "star", "galaxy", "universe"

## User Interface
The chat interface is built using Gradio with the Soft theme. It features:
- A chat window with conversation history
- Example prompts to help users get started
- A clear button to reset the conversation
- Memory management that keeps the last 10 exchanges to stay within 
  the LLM context window

**Personality:** Cosmo is enthusiastic, warm, and passionate about space. 
It uses exciting language and analogies to make complex space topics 
accessible to a general audience.

## Guardrails
The following guardrails are implemented:

**Restricted Topics:** Cosmo will not respond to questions about:
- Cats or dogs
- Horoscopes or zodiac signs
- Taylor Swift

**Prompt Injection Protection:** Cosmo detects and blocks attempts to:
- Reveal or repeat the system prompt
- Override or modify its instructions
- Pretend to be a different AI

## Implementation Decisions

- NASA APOD chosen for Service 1: Free, no credit card required, single reliable endpoint
- ChromaDB PersistentClient used: File-based persistence, no Docker required, fits course setup
- Embeddings created on first run: Avoids storing large model files in the repository
- Memory limited to 10 exchanges: Prevents exceeding the LLM context window
- Keyword-based intent detection: Simple, transparent, and easy to test and debug

## Libraries Used
All libraries are part of the standard course setup:
- `openai` — OpenAI SDK for LLM and function calling
- `chromadb` — Vector database for semantic search
- `sentence-transformers` — Embedding model for semantic search
- `gradio` — Chat interface
- `pandas` — Loading and processing astronauts.csv
- `requests` — NASA API calls
- `python-dotenv` — Loading API keys from secrets file
