# Projects

Seven portfolio projects are organised here. The tree below places each project inside the AI branch that best represents its verified technical focus.

## AI Complete Tree Map — Project Placement

!!! info "How to read the tree"
    Project names appear **in parentheses** beside the relevant concept. A project may appear in more than one branch because real AI systems combine models, agents, automation, and engineering.

```mermaid
flowchart TB
    AI["Artificial Intelligence — AI"]

    AI --> SYM["Symbolic AI / Rule-Based Systems"]
    SYM --> SYM1["Expert Systems"]
    SYM --> SYM2["IF–THEN Rules"]
    SYM --> SYM3["Logic & Reasoning"]
    SYM --> SYM4["Search & Planning"]

    AI --> ML["Machine Learning — ML"]
    ML --> TML["Traditional Machine Learning"]
    TML --> SL["Supervised Learning"]
    SL --> SLA["Linear Regression · Logistic Regression<br/>Decision Trees · Random Forest<br/>XGBoost · SVM"]
    TML --> UL["Unsupervised Learning"]
    UL --> ULA["K-Means · DBSCAN · PCA"]
    ML --> RL["Reinforcement Learning"]
    RL --> RLA["Q-Learning · Deep Reinforcement Learning"]

    ML --> DL["Deep Learning — DL"]
    DL --> ANN["Neural Networks — ANN"]
    DL --> CNN["CNN (Auralis)"]
    CNN --> IC["Image Classification"]
    CNN --> OD["Object Detection — YOLO<br/>(Earthquake Building Detection)"]
    DL --> SEQ["RNN / LSTM / GRU"]
    SEQ --> SD["Sequential Data (NeuralBTC)"]
    DL --> AE["Autoencoders"]
    DL --> DM["Diffusion Models"]
    DL --> TR["Transformers"]
    TR --> BERT["Encoder Models — BERT"]
    TR --> T5["Encoder–Decoder Models — T5"]
    TR --> LLM["Large Language Models — LLMs"]
    LLM --> LLMS["GPT · Claude · Gemini · Llama"]

    AI --> APP["AI Applications & Architectures"]
    APP --> GEN["Generative AI — GenAI"]
    GEN --> TEXT["Text Generation<br/>(BullsNexa AI, ARCHON, CFOAI)"]
    GEN --> IMAGE["Image Generation"]
    GEN --> CODE["Code Generation"]

    APP --> RAG["RAG Systems (CFOAI)"]
    RAG --> RAG1["Document Processing · Chunking · Embeddings"]
    RAG --> RAG2["Vector Databases · Keyword Search — BM25"]
    RAG --> RAG3["Semantic Search · Hybrid Search · GraphRAG"]

    APP --> AG["AI Agents<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AG --> PLAN["Planning & Reasoning (PILOT AI)"]
    AG --> TOOL["Tool Calling (BullsNexa AI, PILOT AI)"]
    AG --> ORCH["Orchestration<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AG --> STATE["State Management<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AG --> HITL["Human-in-the-Loop<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AG --> MULTI["Multi-Agent Systems<br/>(ARCHON, PILOT AI)"]

    APP --> AUTO["AI Automation<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AUTO --> BIZ["Business Workflows<br/>(BullsNexa AI, ARCHON)"]
    AUTO --> API["API Integrations<br/>(BullsNexa AI, ARCHON, PILOT AI)"]
    AUTO --> IDP["Intelligent Document Processing (CFOAI)"]

    AI --> ENG["AI Engineering"]
    ENG --> SWE["Software Engineering"]
    ENG --> BACK["Backend & APIs"]
    ENG --> DB["Databases"]
    ENG --> MODEL["Model Integration"]
    ENG --> TEST["Evaluation & Testing"]
    ENG --> SEC["Security & Guardrails"]
    ENG --> CICD["Docker & CI/CD"]
    ENG --> CLOUD["Cloud Deployment"]
    ENG --> OBS["Monitoring & Observability"]
    ENG --> OPS["MLOps / LLMOps"]

    classDef root fill:#3157d5,color:#fff,stroke:#1e3a8a,stroke-width:2px;
    classDef branch fill:#e8eefc,color:#172554,stroke:#3157d5,stroke-width:1.5px;
    classDef project fill:#f3e8ff,color:#4c1d95,stroke:#8b5cf6,stroke-width:2px;
    class AI root;
    class SYM,ML,DL,APP,ENG branch;
    class CNN,OD,SD,TEXT,RAG,AG,PLAN,TOOL,ORCH,STATE,HITL,MULTI,AUTO,BIZ,API,IDP project;
```

### Project-to-branch summary

| Project | Primary AI branches |
| --- | --- |
| **BullsNexa AI** | Generative AI, AI Agents, Tool Calling, Orchestration, HITL, AI Automation |
| **ARCHON** | Generative AI, AI Agents, Orchestration, Multi-Agent Systems, AI Automation |
| **PILOT AI** | AI Agents, Planning & Reasoning, Tool Calling, Orchestration, State, HITL |
| **CFOAI** | RAG Systems, Generative AI, Intelligent Document Processing |
| **Earthquake Building Detection** | Deep Learning, CNN, Object Detection — YOLO |
| **NeuralBTC** | Deep Learning, Sequential Data, NLP-based sentiment analysis |
| **Auralis** | Deep Learning, CNN, acoustic signal classification |

!!! note "Classification scope"
    The highlighted nodes describe the principal concepts demonstrated by each project. They do not imply that every subtopic in a parent branch is implemented.

## Project pages

| Project | Page | Detailed explanation |
| --- | --- | --- |
| BullsNexa AI | Ready | Parts 1–2 prepared — 24 chapters |
| ARCHON | Ready | Pending |
| CFOAI | Ready | Pending |
| Earthquake Building Detection | Ready | Pending |
| NeuralBTC | Ready | Pending |
| Auralis | Ready | Pending |
| Pilot Flight Agent | Ready | AI Developer guide — 13 chapters + overview |
