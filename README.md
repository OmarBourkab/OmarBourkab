# Omar Bourkab

**AI Engineer | Research in RAG, Generative AI and Agentic AI**

I research and build retrieval-augmented, generative and agentic AI systems, and I care about taking research ideas all the way to working systems. AI Engineering student at Bahçeşehir University, Istanbul.

- **Currently:** OmniStream RAG (capstone), a RAG platform for companies, and new research
- **Open to:** research internships and collaborations, Jan–Mar 2027

---

### Research

**[Floor Plan Assistant: Generative AI for Architectural Design](https://github.com/OmarBourkab/floorplan-assistant)**
Can a generative pipeline return only structurally valid floor plans from a plain-text brief? A fine-tuned small language model (Qwen2.5-0.5B + LoRA) parses the brief, Stable Diffusion 1.5 + LoRA + ControlNet generates candidate plans, and a rule engine checks spans, room sizes, load paths and egress inside a closed generate–validate–regenerate loop. Validated plans become 3D models and DXF, OBJ and IFC files.
- Filtering the training data and adding the closed loop raised validated plans from **0% to 80%**.
- The fine-tuned parser handles **3.6× more unseen phrasings** than keyword rules (16.5% → 59.5%).
- Training and inference fit in 8 GB of VRAM on a laptop GPU.

`LLMs` `Diffusion` `ControlNet` `LoRA` `3D / BIM` `FastAPI`

**[OmniStream RAG: Real-Time Multi-Graph Retrieval](https://github.com/mohammedelmejrab/omnistream)** · *capstone, team of 3*
Continuously ingests RSS feeds, APIs and documents into temporal knowledge graphs, one per domain ("bubbles"). An orchestrator routes each question to the relevant bubbles, runs a subagent per bubble, and merges the findings into one cited answer. Retrieval combines dense, sparse and graph search with a custom PageRank-based graph retriever.
- On multi-hop QA benchmarks (MuSiQue, 2WikiMultiHopQA, HotpotQA), retrieval with subagents beats the published HippoRAG 1 by **19–25 F1 points** on all three datasets.
- My part: the knowledge-graph layer (Graphiti/Neo4j stores, grounding, entity linking).

`RAG` `Knowledge Graphs` `Neo4j` `Agentic AI` `FastAPI`

**Micro Vision Transformers for Data-Efficient Face Recognition**
Lightweight "micro" ViTs that each focus on a key facial region (eyes, cheekbones), to reduce Vision Transformers' dependence on large datasets. The design performs well when trained on small datasets.
`PyTorch` `Vision Transformers` `Computer Vision` · [repo](https://github.com/OmarBourkab/face-recognirton-vit)

### Projects

| Project | What it is | Stack |
|---|---|---|
| [NLI-MLops](https://github.com/OmarBourkab/NLI-MLops) | Fact-checking NLI model lifecycle: experiment tracking, Bayesian tuning, model registry, REST serving and drift monitoring | `MLflow` `Hyperopt` `FastAPI` `scikit-learn` |
| [Custom RAG](#) | A RAG assistant that answers employees' questions from internal company documents, with cited sources | `Python` `RAG` `Vector DB` `...` |

**Coursework:** [Advanced Python](#) · [Machine Learning](#) · [Deep Learning](#) · [MLOps](#)
**Web development:** [Portfolio](https://github.com/OmarBourkab/my-portfolio) · [Admin Dashboard](https://github.com/OmarBourkab/Admin_Dashboard) · [Todo List](https://github.com/OmarBourkab/Todo-List)

### Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,mongodb,postgres,docker,aws,react,nodejs,git&theme=light" alt="Tech stack" />
</p>

**AI & research:** PyTorch · RAG · LLMs · Agentic AI · Diffusion models · Vector databases · Knowledge graphs
**MLOps & data:** MLflow · Apache Airflow · SQL · MongoDB · Cloud
**Web:** MERN (MongoDB, Express, React, Node.js) · REST APIs

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Omar%20Bourkab-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omar-bourkab-rei/)
[![Email](https://img.shields.io/badge/Email-omar.bourkab1%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:omar.bourkab1@gmail.com)
