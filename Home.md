Welcome to the argument-mining-api wiki!

Here you can find information about the functionalities of the Argument Mining Pipeline's API.

# 📘 Argument Mining API - Wiki

## 📂 Project Overview
The **Argument Mining API** is a FastAPI-based backend designed to extract argumentative discourse units (ADUs), classify them as claims or premises, determine their stances, and link them logically.  
The system is **model-agnostic**, supporting multiple LLM backends (OpenAI, TinyLlama, ModernBERT) through a standardized interface.

## 🏗 Project Structure
```plaintext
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
````

## 🚀 How It Works
The API exposes a `/chat` endpoint, which processes text as follows:

1. **Request** includes:  
   - `session_id` (string) – unique client session  
   - `model` (string) – specifies which model to use (`modernbert`, `openai`, `tinyllama`)  
   - `message` (string) – the raw text to analyze  

2. **Validation** ensures:
   - Model is in `ALLOWED_MODELS`
   - Message is not empty

3. **Pipeline Execution (`model_client.py → run_argument_mining`)**
   - **Step 1:** ADU extraction and classification (`claim` or `premise`) using the selected model
   - **Step 2:** Claims and premises are linked via `OpenAIClaimPremiseLinker`
   - **Step 3:** Stance classification is performed to determine relationships between ADUs

4. **Response** is returned as structured JSON containing:
   - Claims, premises, stance relations, and the original text.

## 📌 Request / Response Examples

### ✅ Request
```json
POST /chat
{
  "session_id": "user-123",
  "model": "openai",
  "message": "Climate change is caused by human activity."
}
```
### ✅ Response
```json
{
  "message": "Climate change is caused by human activity.",
  "session_id": "user-123",
  "model": "openai",
  "output": {
    "original_text": "Climate change is caused by human activity.",
    "claims": [
      { "id": "uuid-1", "text": "Climate change is caused by human activity" }
    ],
    "premises": [],
    "stance_relations": []
  }
}
```
## 🔥 Key Components
### **`model_client.py`**
- Core service orchestrating the argument mining pipeline.
- Uses `run_argument_mining(model_name, text)` to:
  - Load the requested model via `get_adu_classifier(model_name)`
  - Extract Argumentative Discourse Units (ADUs)
  - Link claims to premises
  - Classify stances
- Supports model backends:
  - `modernbert`
  - `openai`
  - `tinyllama`

### **Interfaces for Extensibility**
The API is **model-agnostic** thanks to abstract interfaces that define the contract for any model integration.  
This allows new models to be added without changing the pipeline.

#### `AduAndStanceClassifier` (for ADU extraction & stance classification)
```python
class AduAndStanceClassifier(ABC):
    @abstractmethod
    def classify_adus(self, text: str) -> List[ArgumentUnit]:
        """Extract argumentative units (claims/premises) from text."""
        pass

    @abstractmethod
    def classify_stance(self, linked_argument_units: LinkedArgumentUnits, originalText: str) -> LinkedArgumentUnitsWithStance:
        """Classify stance relationships between claims and premises."""
        pass
```    
#### `ClaimPremiseLinker` (for linking claims to premises)
```python
class ClaimPremiseLinker(ABC):
    @abstractmethod
    def link_claims_to_premises(self, unlinked_argument_units: UnlinkedArgumentUnits, max_retries: int) -> LinkedArgumentUnits:
        """Links claims to premises and returns relationships."""
        pass
```
## 📌 Available Endpoints
| Endpoint   | Method | Description |
|------------|--------|-------------|
| `/health`  | GET    | Returns API health status |
| `/chat`    | POST   | Processes text with the selected model and returns structured argument mining results |

## ⚙️ Installation & Setup
# Clone repository
git clone <repo_url>
cd argument-mining-api

# Create virtual environment & install dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run the API
uvicorn app.main:app --reload

## 🚀 Development Workflow

### Backend Development
1. **Start Backend Server:**
   ```bash
   cd argument-mining-api
   source venv/bin/activate
   export OPEN_AI_KEY="your_key"
   export HF_TOKEN="your_token"
   uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```

2. **Test API Endpoints:**
   ```bash
   curl -X GET http://127.0.0.1:8000/health/
   curl -X POST http://127.0.0.1:8000/chat/send -H "Content-Type: application/json" -d '{"session_id": "test", "model": "openai", "message": "test message"}'
   ```

### Frontend Integration
1. **Start Frontend Server:**
   ```bash
   cd armin-app
   npm run dev
   ```

2. **Access Application:**
   - Frontend: http://localhost:5173
   - Backend API: http://127.0.0.1:8000
   - API Docs: http://127.0.0.1:8000/docs