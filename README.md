# SwiftVisa – AI-Based Visa Eligibility Screening Agent

An AI-powered visa eligibility screening application that uses Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) to help users understand visa eligibility based on their personal and professional profiles and relevant immigration policy documents.

## Overview

Understanding visa eligibility can be complicated due to country-specific immigration policies, documentation requirements, and changing eligibility criteria.

**SwiftVisa** aims to simplify the initial screening process by allowing users to provide structured personal and professional information and receive an AI-generated eligibility assessment.

The application uses an LLM grounded in a curated immigration-policy knowledge base to generate contextual responses and explain eligibility considerations.

## Key Features

- **AI-Powered Screening:** Evaluates applicant information using an LLM.
- **RAG-Based Knowledge Retrieval:** Retrieves relevant information from a curated visa-policy knowledge base before generating responses.
- **Structured User Inputs:** Collects relevant applicant information such as age, nationality, education, employment, income, and visa category.
- **Contextual Assessment:** Generates personalized eligibility insights based on the provided information and retrieved policy context.
- **Interactive Interface:** Provides a user-friendly interface for submitting applicant details and viewing screening results.
- **Policy-Grounded Responses:** Uses retrieved immigration guidelines to support the generated assessment.

## How It Works

SwiftVisa follows a Retrieval-Augmented Generation workflow:

1. **User Input:** The applicant enters relevant personal and professional details through the application interface.
2. **Knowledge Base:** Curated immigration-policy documents are processed and stored for retrieval.
3. **Embedding Generation:** Policy documents are converted into vector representations for semantic retrieval.
4. **Relevant Context Retrieval:** Relevant policy information is retrieved based on the applicant's profile and screening request.
5. **LLM Processing:** The retrieved context and applicant information are provided to the language model.
6. **Eligibility Assessment:** The model generates an explanatory screening response based on the available information.
7. **Result Presentation:** The assessment is displayed through the application interface.

## System Architecture

```text
        User
         |
         v
  Applicant Information
         |
         v
   Streamlit Interface
         |
         v
   RAG Processing Pipeline
         |
         +----------------------+
         |                      |
         v                      v
   User Profile          Visa Policy
                         Knowledge Base
                              |
                              v
                       Text Processing
                              |
                              v
                       Embeddings
                              |
                              v
                       Vector Store
                              |
                              v
                       Relevant Context
                              |
         +--------------------+
         |
         v
    LLM Processing
         |
         v
  Eligibility Assessment
         |
         v
   Results & Explanation
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| AI Model | Llama-based LLM |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Embeddings | To be confirmed from implementation |
| Vector Database | To be confirmed from implementation |

## Project Structure

```text
SwiftVisa/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   └── visa policy documents
│
├── embeddings/
│   └── vector store
│
└── modules/
    └── RAG and screening logic
```

*Note: Update this structure to match the actual repository.*

## Getting Started

### Prerequisites

- Python 3.9 or above
- pip
- Access to the configured LLM
- Required project dependencies

### Installation

1. Clone the repository:

```bash
git clone https://github.com/saikasai-0909/SwiftVisa-AI-Based-Visa-Eligibility-Screening-Agent.git
```

2. Navigate to the project directory:

```bash
cd SwiftVisa-AI-Based-Visa-Eligibility-Screening-Agent
```

3. Switch to the project branch:

```bash
git checkout yashika-raj
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Configure the required model and environment settings.

6. Run the application (assuming the entry point is `app.py`):

```bash
streamlit run app.py
```

## Potential Applications

- Initial visa eligibility screening.
- Understanding immigration-policy requirements.
- Identifying relevant eligibility considerations.
- Providing preliminary guidance before consulting immigration professionals.

## Limitations

- AI-generated assessments are informational and should not be treated as official immigration decisions.
- Immigration policies can change, so the knowledge base needs regular updates.
- Final visa eligibility and approval are determined by the relevant immigration authorities.
- Users should verify requirements through official government sources.

## Future Improvements

- Expand support for additional countries and visa categories.
- Implement automated updates from official immigration sources.
- Improve source citations and traceability in generated assessments.
- Add document-based applicant information extraction.
- Introduce assessment history and downloadable reports.

## Disclaimer

SwiftVisa is an informational screening tool and does not provide legal or professional immigration advice. Its assessments do not guarantee visa eligibility or approval. Applicants should always verify current requirements through official immigration authorities.

---

**Built with Python, Streamlit, and LLM-powered Retrieval-Augmented Generation.**
