# Argument Mining API - Documentation

## Table of Contents
1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [API Usage](#api-usage)
4. [Architecture](#architecture)
5. [Models](#models)
6. [Deployment](#deployment)
7. [Development](#development)

---

## Overview

### What is this project?
An API service that automatically extracts argumentative structures from text using multiple AI models. It identifies claims and premises, links them together, and determines whether premises support or oppose claims.

### Key Features
- **4 Model Options**: ModernBERT, DeBERTa, TinyLlama, OpenAI GPT4.1
- **Flexible Pipeline**: Choose different models for different tasks
- **Production Ready**: Docker support with CI/CD pipeline
- **Auto-updates**: Automatic deployment with Watchtower

---

## Quick Start

### Prerequisites
- Python 3.12 or Docker and Docker Compose
- Git
- OpenAI API key (if using OpenAI model)
- HuggingFace token

### Running with Docker (Recommended)

#### Development Mode

```bash
# Clone repository
git clone https://github.com/your-repo/argument-mining-api.git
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
git clone https://github.com/your-repo/argument-mining-api.git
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

# Run server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## API Usage

### Main Endpoint: `/chat/send`

**Request:**
```bash
curl -X POST "http://localhost:10234/chat/send" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "test-session",
    "adu_classifier_model": "modernbert",
    "stance_classifier_model": "modernbert",
    "message": "Climate change is real. Global temperatures have risen by 1.1 degrees Celsius since pre-industrial times."
  }'
```

**Response:**
```json
{
  "claims": [{
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "text": "Climate change is real",
    "type": "claim",
    "confidence": 0.95
  }],
  "premises": [{
    "uuid": "550e8400-e29b-41d4-a716-446655440001",
    "text": "Global temperatures have risen by 1.1 degrees",
    "type": "premise",
    "confidence": 0.92
  }],
  "stance_relations": [{
    "claim_id": "550e8400-e29b-41d4-a716-446655440000",
    "premise_id": "550e8400-e29b-41d4-a716-446655440001",
    "stance": "pro",
    "confidence": 0.88
  }],
  "adu_model_used": "modernbert",
  "stance_model_used": "modernbert"
}
```

### Available Models
- `modernbert` - Fast (PEFT adapters)
- `deberta` - Lightweight encoder model (Not so accurate, because we didn't have the resources to train it properly)
- `tinyllama` - Small language model (1.1B parameters)
- `openai` - GPT 4.1 based, (requires API key)

### Health Check: `/health`

```bash
curl http://localhost:10234/health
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

| Model | Speed | Accuracy | Memory | Best Use Case |
|-------|-------|----------|--------|---------------|
| **ModernBERT** | Fast | High | 2GB | Production, balanced performance |
| **DeBERTa** | Fast | Medium | 1GB | Low-resource environments |
| **TinyLlama** | Medium | Medium | 2GB | Edge deployment, offline use |
| **OpenAI** | Slow | Highest | Minimal | Maximum accuracy, research |

### Model Details

**ModernBERT**: Uses PEFT (Parameter-Efficient Fine-Tuning) adapters on ModernBERT-base
- ADU identification via token classification
- ADU classification via sequence classification
- Stance classification on linked pairs

**DeBERTa**: Pre-trained models from HuggingFace
- Sentence-level classification only
- Separate models for type and stance

**TinyLlama**: 1.1B parameter language model
- Context-aware processing
- Prompt-based classification
- PEFT adapter for fine-tuning

**OpenAI**: GPT-3.5/GPT-4 API
- Best accuracy
- Handles complex argumentative structures
- Requires API key and internet

---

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
│   └── setup-server.sh    # Deployment script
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
   uvicorn app.main:app --reload
   
   # Test your changes
   curl -X POST http://localhost:8000/chat/send ...
   ```

### Docker Commands

```bash
# Build image locally
docker build -t argument-mining-api .

# View logs
docker logs -f argument-mining-api

# Enter container
docker exec -it argument-mining-api /bin/bash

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
- Check Python version (3.11,3.12 recommended)
- Verify TORCH_COMPILE_DISABLE=1 is set

**TinyLlama Authentication Failed**
- Check HF_TOKEN is set correctly
- Verify token has read permissions
- Token must be passed to Docker container

**Port Already in Use**
```bash
# Change port mapping in docker-compose.yml
ports:
  - "8080:10234"  # Use different host port
```

**Out of Memory**
- Use smaller models (deberta)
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
| `OPENAI_API_KEY` | OpenAI API key | For OpenAI model | - |
| `HF_TOKEN` | HuggingFace token | Yes | - |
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

*Developed as part of a university project on Argument Mining and Natural Language Processing.*

**Repository**: https://github.com/Horizontal-Labs/argument-mining-api

**Frontend**: https://github.com/Horizontal-Labs/armin-app