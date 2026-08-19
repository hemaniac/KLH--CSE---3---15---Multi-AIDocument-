Multi-AI Document Intelligence System
# Multi-AI Document Intelligence System

An intelligent, privacy-focused document analysis platform that uses RAG, NLP, LLMs, and a multi-agent architecture to read, understand, analyze, and generate information from documents.

---

## Project Overview

The **Multi-AI Document Intelligence System** is designed to automate the process of understanding and interacting with digital documents.

Users can upload documents such as **PDF, DOCX, and TXT files** and interact with them using natural-language queries.

The system combines **Retrieval-Augmented Generation (RAG)**, **Natural Language Processing (NLP)**, **Large Language Models (LLMs)**, and a **multi-agent architecture** to provide relevant and task-specific responses.

The system also supports **local AI processing**, improving privacy by keeping sensitive document data within the local environment.

---

## Key Features

* Upload and process PDF, DOCX, and TXT documents
* Ask questions using natural language
* Generate concise document summaries
* Extract important information
* Analyze patterns and insights
* Generate structured reports and professional content
* Maintain query history
* Display AI agent execution status
* Export user sessions
* Local AI processing for improved privacy

---

## Multi-Agent Architecture

The system uses a central **Orchestrator Agent** that understands the user's request and routes it to the appropriate specialized AI agent.

### Orchestrator Agent

Acts as the central decision-making component. It analyzes the user's request and determines which specialized agent should handle the task.

### Reader Agent

Extracts and retrieves relevant information from uploaded documents.

### Summarizer Agent

Generates concise and meaningful summaries of document content.

### Analyzer Agent

Identifies patterns, important insights, relationships, and relevant information.

### Q&A Agent

Answers specific user questions using information retrieved from the uploaded documents.

### Writer Agent

Generates structured reports, professional content, and other document-based outputs.

---

## System Workflow

```text
                 +-----------------+
                 |  User Uploads   |
                 |    Document     |
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 | Document Text   |
                 |    Extraction   |
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 | Text Chunking   |
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 | Vector-Based    |
                 |    Retrieval    |
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 |   User Query    |
                 +--------+--------+
                          |
                          v
                 +-----------------+
                 |  Orchestrator   |
                 |      Agent      |
                 +--------+--------+
                          |
             +------------+------------+
             |            |            |
             v            v            v
          Reader      Summarizer   Analyzer
             |            |            |
             +------------+------------+
                          |
                          v
                    Q&A / Writer
                          |
                          v
                 +-----------------+
                 |   Final AI      |
                 |    Response     |
                 +-----------------+
```

### Workflow Steps

1. User uploads a document.
2. The system extracts the document content.
3. The content is divided into meaningful chunks.
4. The chunks are stored in a vector-based retrieval system.
5. The user submits a natural-language query.
6. Relevant document chunks are retrieved.
7. The Orchestrator Agent identifies the requested task.
8. The query is routed to the appropriate specialized agent.
9. The selected agent processes the retrieved information.
10. The final response is displayed to the user.

---

## Technologies Used

| Technology               | Purpose                                       |
| ------------------------ | --------------------------------------------- |
| Python                   | Core application development                  |
| Streamlit                | Interactive web interface                     |
| Ollama                   | Local LLM execution                           |
| Local LLMs               | Natural-language understanding and generation |
| RAG                      | Document-grounded question answering          |
| NLP                      | Text processing and understanding             |
| Multi-Agent Architecture | Task-specific AI processing                   |
| Vector Retrieval         | Efficient document information retrieval      |

---

## Project Structure

```text
Multi-AI-Document-Intelligence-System/
│
├── src/                    # Source code
├── docs/                   # Project documentation
├── data/                   # Sample documents and data
├── results/                # Output and evaluation results
├── reports/                # Project reports
├── README.md               # Project documentation
└── requirements.txt        # Python dependencies
```

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Multi-AI-Document-Intelligence-System
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install and Run Ollama

Install Ollama and download the required local LLM.

Make sure the Ollama service is running before launching the application.

### 4. Start the Application

```bash
streamlit run app.py
```

---

## Applications

The system can be used for:

* Research and education
* Legal document analysis
* Business reporting
* Financial document processing
* Knowledge management

---

## Future Improvements

* Support for additional document formats
* Improved retrieval accuracy
* Advanced document comparison
* Multi-document analysis
* Improved answer-faithfulness evaluation
* Response latency optimization
* Enhanced user interface and data visualization
* Advanced agent collaboration
* Improved document citation and source tracking

---

## Team Members

| Name           | University ID |
| -------------- | ------------- |
| Madhu Praveena | 2420030321    |
| M. Pranusree   | 2420030658    |
| Ranan Magdala  | 2420030744    |
| Hema Thulasi   | 2420030699    |

---

## Academic Information

**Academic Year:** 2026–2027
**Department:** Computer Science and Engineering

---

## License

This project is developed for academic and educational purposes.

