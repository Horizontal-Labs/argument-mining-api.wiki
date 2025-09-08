# Argument Mining API - Documentation

## Table of Contents
1. [Overview](#overview)
   - [What is this project?](#what-is-this-project)
   - [Key Features](#key-features)
2. [Quick Start](#quick-start)
   - [Prerequisites](#prerequisites)
   - [Running with Docker (Recommended)](#running-with-docker-recommended)
     - [Development Mode](#development-mode)
     - [Production Mode](#production-mode)
     - [Manual Production Setup](#manual-production-setup)
   - [Running Locally (Development)](#running-locally-development)
3. [Architecture](#architecture)
   - [Processing Pipeline](#processing-pipeline)
   - [Three-Stage Processing](#three-stage-processing)
   - [Components](#components)
4. [Models](#models)
5. [Deployment](#deployment)
   - [Using the Setup Script (Recommended)](#using-the-setup-script-recommended)
   - [Manual Docker Deployment](#manual-docker-deployment)
   - [Automatic Updates with Watchtower](#automatic-updates-with-watchtower)
   - [CI/CD Pipeline](#cicd-pipeline)
6. [Development](#development)
   - [Project Structure](#project-structure)
   - [Adding New Features](#adding-new-features)
   - [Docker Commands](#docker-commands)
7. [Troubleshooting](#troubleshooting)
   - [Common Issues](#common-issues)
8. [Environment Variables](#environment-variables)
9. [API Documentation](#api-documentation)
10. [Support](#support)
11. [LLM Prompts](#llm-prompts)
    - [ADU Classification](#adu-classification)
    - [Stance Classification](#stance-classification)
12. [Few-Shot (Optional)](#few-shot-optional)

---

## Overview

### What is this project?
An API service that automatically extracts argumentative structures from text using multiple AI models. It identifies claims and premises, links them together, and determines whether premises support or oppose claims.

### Key Features
- **9 Model Options**: ModernBERT, DeBERTa, TinyLlama, Qwen, OpenAI GPTs
- **Flexible Pipeline**: Choose different models for different tasks
- **Production Ready**: Docker support with CI/CD build pipeline.
- **Auto-updates**: Automatic deployment with Watchtower

---

## Quick Start

### Prerequisites
- Python 3.12 or Docker and Docker Compose
- Git
- OpenAI API key (if using OpenAI model)
- Hugging Face token (required for Tiny Llama model – you must [accept the terms](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) before use)  

### Running with Docker (Recommended)

#### Development Mode

```bash
# Clone repository
git clone https://github.com/Horizontal-Labs/argument-mining-api.git
cd argument-mining-api

# Create .env file
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY and HF_TOKEN

# Run with Docker Compose
docker-compose up --build
```

The API will be available at `http://localhost:8000`

#### Production Mode

```bash
# Use the automated setup script
cd scripts
sudo bash setup-server.sh
```

The setup script will:
1. Authenticate with GitHub Container Registry
2. Configure environment variables
3. Pull the latest Docker image
4. Start services with docker-compose

The API will be available at `http://localhost:10234`
> **⚠️ Attention:** This differs from the development port `8000`. So you might have to consider that in the Frontend Configuration!

**Manual Production Setup:**
```bash
# Create .env file
echo "OPENAI_API_KEY=your_key" > .env
echo "HF_TOKEN=your_token" >> .env

# Start services
docker-compose -f docker-compose.prod.yml up -d
```

### Running Locally (Development)

```bash
# Clone repository
git clone https://github.com/Horizontal-Labs/argument-mining-api.git
cd argument-mining-api

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install package in development mode
pip install -e .
pip install -r requirements.txt

# Set environment variables
export OPENAI_API_KEY=your_key
export HF_TOKEN=your_token

# Run server (Has to be executed from Project Root)
python -m app.main 
```
---

## Architecture

### Processing Pipeline
```
Text Input → ADU Classification → Claim-Premise Linking → Stance Classification → JSON Output
```

### Three-Stage Processing

1. **ADU Classification**: Identifies claims and premises in text
2. **Claim-Premise Linking**: Links premises to their related claims (uses OpenAI)
3. **Stance Classification**: Determines if premises support or oppose claims

### Components
- **FastAPI Server**: Handles HTTP requests
- **Model Implementations**: Different AI models for classification
- **Docker Container**: Isolated deployment environment
- **GitHub Actions**: Automated CI/CD pipeline

---

## Models

| Model                     | HF/OpenAI ID                         | Notes                                                                                                                                |
|----------------------------|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| ModernBERT (PEFT)          | answerdotai/ModernBERT-base           | Encoder backbone with three PEFT adapters (local): adu_identification (checkpoint-9822, token classification), adu_classification (checkpoint-9822, sequence classification), stance_classification (checkpoint-4911, sequence classification). |
| DeBERTa (Finetuning didn't finish because of hardware constraints)                   | microsoft/deberta-v3-base                 | Two encoder heads loaded from subfolders: deberta-type-checkpoints (claim/premise) and deberta-stance-checkpoints (pro/con).          |
| TinyLlama-Finetuned (PEFT) | Base: TinyLlama/TinyLlama-1.1B-Chat-v1.0 + adapter: TinyLlama-1.1B-Chat-v1.0_finetuned (local) | Chat-tuned LLM with our PEFT adapter for ADU/stance prompts.                                                                          |
| TinyLlama (Base)           | TinyLlama/TinyLlama-1.1B-Chat-v1.0    | No adapter, same prompts and decoding constraints.                                                                                    |
| Qwen 2.5 1.5B Instruct     | Qwen/Qwen2.5-1.5B-Instruct            | Public chat-tuned LLM, supports our constrained one-word outputs.                                                                     |
| Llama 3.2 3B Instruct      | meta-llama/Llama-3.2-3B-Instruct      | Gated on HF (requires access + HF_TOKEN).                                                                                             |
| OpenAI GPT-4.1             | gpt-4.1                               | Previous flagship model.                                                                                                              |
| OpenAI GPT-5               | gpt-5                                 | OpenAIs current high-end model.                                                                                                               |
| OpenAI GPT-5 Mini          | gpt-5-mini                            | Faster, lower latency variant.                                                                                                        |

## Deployment

### Using the Setup Script (Recommended)

The repository includes `scripts/setup-server.sh` which automates the entire deployment:

```bash
cd scripts
sudo bash setup-server.sh
```

The script handles:
- GitHub Container Registry authentication
- Environment configuration
- Docker image pulling
- Service startup with health checks

### Manual Docker Deployment

```bash
# Pull latest image
docker pull ghcr.io/horizontal-labs/argument-mining-api:latest

# Create .env file
nano .env
# Add: OPENAI_API_KEY=your_key
# Add: HF_TOKEN=your_token

# Start with docker-compose
docker-compose -f docker-compose.prod.yml up -d

# Verify deployment
docker ps
docker logs argument-mining-api
curl http://localhost:10234/health
```

### Automatic Updates with Watchtower

The production setup includes Watchtower which:
- Checks for new images every minute
- Automatically updates containers
- Cleans up old images
- Maintains service availability

### CI/CD Pipeline

GitHub Actions workflow triggers on:
- Push to `main` branch
- Pull requests
- Version tags (`v*`)

Pipeline steps:
1. Build Docker image (AMD64 only)
2. Push to GitHub Container Registry
3. Tag as `latest` and with SHA
4. Watchtower pulls and deploys automatically

---

## Development

### Project Structure
```
argument-mining-api/
├── app/
│   ├── api/                 # API endpoints
│   │   ├── routes/         # HTTP routes
│   │   ├── schemas/        # Pydantic models
│   │   └── services/       # Business logic
│   ├── argmining/          # Core ML functionality
│   │   ├── implementations/# Model implementations
│   │   ├── interfaces/     # Abstract interfaces
│   │   └── models/         # Data models
│   └── main.py            # FastAPI application
├── scripts/
│   └── setup-server.sh    # Script that sets up environment variables
├── Dockerfile             # Multi-stage build
├── docker-compose.yml     # Development setup
├── docker-compose.prod.yml# Production setup
├── setup.py              # Package configuration
└── requirements*.txt     # Dependencies
```

### Adding New Features

1. **New Model**: 
   - Implement `AduAndStanceClassifier` interface
   - Add to `MODEL_CLASSES` in `model_client.py`
   - Update `ALLOWED_MODELS` in `chat.py`

2. **Development Workflow**:
   ```bash
   # Install in development mode
   pip install -e .
   
   # Run with auto-reload
   python -m app.main
   
   # Test your changes
   curl -X POST http://localhost:8000/chat/send ...
   ```

### Docker Commands

```bash
# Build image locally
docker build -t argument-mining-api .

# View logs
docker logs -f argument-mining-api
# Stop services
docker-compose down

# Update and restart
docker-compose pull && docker-compose up -d
```

---

## Troubleshooting

### Common Issues


**ModernBERT Import Error**
- Ensure transformers>=4.48.0
- Check Python version (3.11, 3.12 recommended)
- Verify TORCH_COMPILE_DISABLE=1 is set

**TinyLlama Authentication Failed**
- Check HF_TOKEN is set correctly
- Verify token has read permissions
- Token must be passed to Docker container
- Llama 3.2 3B Instruct is a gated Hugging Face model; requires accepting the license and setting HF_TOKEN.

**Port Already in Use**
```bash
# Change port mapping in docker-compose.yml
ports:
  - "8080:10234"  # Use different host port
```

**Out of Memory**
- Use smaller models
- Limit concurrent requests
- Use CPU-optimized PyTorch builds

**Watchtower Not Updating**
- Check Docker credentials: `docker login ghcr.io`
- Verify container label: `watchtower.enable=true`
- Check logs: `docker logs watchtower`

---

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `OPENAI_API_KEY` | OpenAI API key | For OpenAI models | - |
| `HF_TOKEN` | HuggingFace token | Yes [accept the terms](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | - |
| `PORT` | API server port | No | 10234 |
| `TORCH_COMPILE_DISABLE` | Disable torch compilation | No | 1 (in Docker) |
| `TOKENIZERS_PARALLELISM` | Tokenizer parallelism | No | false |

---

## API Documentation

- **Interactive Docs (Swagger)**: `/docs`
- **Alternative Docs (ReDoc)**: `/redoc`
- **OpenAPI Schema**: `/openapi.json`
- **Health Check**: `/health`

---

## Support

- **Issues**: [GitHub Issues](https://github.com/your-repo/argument-mining-api/issues)
- **Documentation**: This wiki
- **API Testing**: Use the `/docs` endpoint for interactive testing

---

## LLM Prompts

- Models: TinyLlama‑Finetuned, TinyLlama (Base), Qwen 2.5 1.5B Instruct, Llama 3.2 3B Instruct, and OpenAI GPT models.
(Encoders like ModernBERT/DeBERTa don’t use prompts.)
- Format: Chat-style (system + user). If a chat template exists, we use it.
- Decoding: Deterministic, constrained to one-word labels:
    - ADU → claim or premise
    - Stance → pro or con

### ADU Classification

- System: Define “claim” vs “premise”; ask for exactly one lowercase word.
- User (template):
  Context before: "<before>"
  TARGET sentence: "<target>"
  Context after: "<after>"

  Is the TARGET sentence a claim or a premise? Respond with exactly one word: claim or premise.
### Stance Classification

- System: Decide if the evidence supports (pro) or refutes (con) the claim; answer with one word.
- User (template, with context):
  Claim with context: <claim_context>
  Evidence with context: <premise_context>

  Focus on this specific claim: "<claim>"
  Focus on this specific evidence: "<premise>"

  Stance:
(If no context: use Claim: ..., Evidence: ..., then Stance:)

## Few‑Shot (Optional)

- Toggle separately per stage via API:
    - use_few_shot_adu (for ADU)
    - use_few_shot_stance (for Stance)
    - Legacy use_few_shot applies to both if specific flags are not set.
- ADU few‑shot (prepended):
  Examples:
  Context before: "Many cities invest in public transit."
  TARGET sentence: "Subsidizing buses reduces traffic congestion."
  Context after: "This policy also lowers emissions."
  Answer: premise

  Context before: "A new tax was proposed last year."
  TARGET sentence: "The tax should be implemented immediately."
  Context after: "Opponents argue it harms small businesses."
  Answer: claim
- Stance few‑shot (prepended):
  Examples:
  Claim with context: Banning plastic bags will protect the environment.
  Evidence with context: Studies show a reduction in litter after bans.
  Stance: pro

  Claim with context: The new speed cameras are unnecessary.
  Evidence with context: Data indicates accidents decreased without cameras.
  Stance: con
Notes: Outputs are always a single word; anything else is rejected by decoding constraints. Context windows are built
from nearby sentences to improve decisions.

---

**Repository**: https://github.com/Horizontal-Labs/argument-mining-api

**Frontend**: https://github.com/Horizontal-Labs/armin-app

*Developed as part of a university project on Argument Mining and Natural Language Processing.*