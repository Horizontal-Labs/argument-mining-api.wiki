Welcome to the argument-mining-api wiki!

Here you can find information about the functionalities of the Argument Mining Pipeline's API.
# 📘 Argument Mining API - Wiki

## 📂 Project Overview
The **Argument Mining API** is a FastAPI-based backend designed to extract argumentative discourse units (ADUs), classify them as claims or premises, determine their stances, and link them logically.  
The system is **model-agnostic**, supporting multiple LLM backends (OpenAI, TinyLlama, ModernBERT) through a standardized interface.

## 🏗 Project Structure
argument-mining-api/
├── app/
│ ├── main.py # Application entry point
│ ├── log.py # Logging configuration
│ ├── api/
│ │ ├── routes/ # API endpoint definitions
│ │ │ ├── chat.py # /chat argument mining endpoint
│ │ │ └── health.py # /health endpoint
│ │ ├── schemas/ # Request/response Pydantic models
│ │ │ └── chat.py
│ │ ├── services/ # Core service logic
│ │ │ ├── model_client.py # Pipeline orchestration (run_argument_mining)
│ │ │ └── preprocessor.py # Input text cleaning
│ │ └── utils/ # Utility modules
│ │ ├── logger.py
│ │ └── session.py
│
├── argmining/
│ ├── config.py # Configuration/Secrets for models
│ ├── implementations/ # Implementations for different LLMs
│ │ ├── encoder_model_loader.py
│ │ ├── openai_claim_premise_linker.py
│ │ ├── openai_llm_classifier.py
│ │ └── tinyllama_llm_classifier.py
│ ├── interfaces/ # Abstract interfaces
│ │ ├── adu_and_stance_classifier.py # ADU & stance classification interface
│ │ └── claim_premise_linker.py # Claim-premise linker interface
│ └── models/ # Data models for argument units
│   └── argument_units.py
│
├── requirements.txt # Python dependencies
├── README.md # Project documentation
└── .gitignore # Git ignore rules

