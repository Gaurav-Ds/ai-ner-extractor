# AI-Powered Named Entity Recognition (NER)

## 🔥 Overview
An intelligent Named Entity Recognition (NER) application powered by DeepSeek-R1 (via Ollama) that extracts and identifies named entities such as persons, organizations, locations, and dates from unstructured text. Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for data analysts, researchers, and developers working with text mining, information extraction, and knowledge graph construction.

The application demonstrates advanced NLP capabilities for entity extraction, making it ideal for processing large volumes of text data, building knowledge bases, and automating information extraction workflows.

## 🎯 Key Features
- **Multi-Entity Extraction**: Identifies persons, organizations, locations, dates, and more
- **Contextual Understanding**: Uses DeepSeek-R1 to understand context and extract accurate entities
- **Structured Output**: Returns organized entity information for easy processing
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate entity extraction

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication

## 🏗️ Architecture / Flow
- User inputs text containing named entities via Gradio UI or POST request
- Application sends text to local Ollama instance running DeepSeek-R1 model
- LLM analyzes the text and extracts all named entities (persons, organizations, locations, dates)
- Extracted entities are returned in a structured format
- Error handling ensures graceful degradation if the LLM service is unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama

### 2️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 3️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-ner-extractor.git
cd ai-ner-extractor
```

### 4️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 5️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python ner_extractor.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 6️⃣ Usage Examples

**Gradio Interface:**
1. Launch `ner_extractor.py`
2. Paste text containing named entities
3. Click submit to extract all entities

**Example Input:**
```
Google was founded by Larry Page and Sergey Brin in September 1998 at Stanford University.
```

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── ner_extractor.py       # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **Entity Types**: Persons, Organizations, Locations, Dates

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

