# Injamul Haque

AI Engineer at [Ajentica](https://www.ajentica.ai/). I build production LLM applications, multi-agent systems, and computer-vision models, and I publish the work in public repositories.

Previously an AI Engineer at [Interactive Cares](https://www.interactivecares.com/) and an ML Engineer at DevTechGuru. B.Sc. in Computer Science and Engineering, Daffodil International University (2020–2024), CGPA 3.74. Based in Dhaka, Bangladesh.

[Portfolio](https://injamul-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/injamul-haque98/) · [ResearchGate](https://www.researchgate.net/lab/Md-Injamul-Haque-Lab) · [Email](mailto:injamulhaque9117@gmail.com)

## Combined GitHub Contributions

Personal and professional accounts, added by day. GitHub's own counter on this profile stays the personal account only.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/injamul3798/github-contribution-aggregator/main/assets/contributions-dark.svg?v=2" />
  <img alt="Combined GitHub contribution heatmap" src="https://raw.githubusercontent.com/injamul3798/github-contribution-aggregator/main/assets/contributions-light.svg?v=2" width="100%" />
</picture>

## What I work on

- Multi-agent RAG, voice agents, and LLM applications in production
- Fine-tuning and post-training, including LoRA, PPO, and GRPO
- Medical computer vision, especially ultrasound object detection
- FastAPI, Django, and Docker, with CI/CD on AWS and Google Cloud

## Experience

**AI Engineer (L2), [Ajentica](https://www.ajentica.ai/)** · July 2026–present

- Built an AI-driven development workflow where LLM agents take a ticket from requirements through design, code, and verification, and a person approves each stage. It runs on 29 agent rules and 9 skills. The team has made about 16,400 commits through it since 21 July 2026.
- Designed multi-agent orchestration: a coordinating agent splits the work, runs worker agents in separate environments, and passes questions and answers through shared state files.
- Connected those agents to issue tracking, source control, and a browser through the Model Context Protocol, so they can run UI checks and update tickets.
- Keep one canonical set of agent rules and skills, synced to Cursor, Claude Code, and GitHub Copilot.

Also building LLM, agent, and RAG product features with the team. Agents have to verify a claim before stating it, fixed mistakes go into a ledger of about 4,600 entries and become rules or checks, and lint and test gates run before merge.

**AI Engineer, [Interactive Cares](https://www.interactivecares.com/)** · July 2025–2026

- Built a multi-agent interview system for concurrent sessions on GPT-5, GPT-4o-mini, and Gemini 2.5 Flash.
- Built an enterprise chatbot with LangChain, Redis, and async processing.
- Improved speech-to-text and text-to-speech with Faster-Whisper and Google TTS.

**ML Engineer, DevTechGuru** · January 2024–July 2025  
Hip-surgery imaging, number-plate detection, and a Django parking system.

**Research, Health Informatics Research Lab, DIU**  
Bangla news classification, graph neural networks for gallbladder cancer, and medical imaging.

## Open source

Public projects from [injamul3798](https://github.com/injamul3798). Descriptions are taken from the repositories.

### Agents and LLM systems

| Project | What it is |
| --- | --- |
| [AI Voice Sales Agent](https://github.com/injamul3798/ai-voice-sales-agent) | FastAPI voice agent for course sales, lead qualification, and objection handling |
| [Multi-agent Research Assistant](https://github.com/injamul3798/Multi-agent-research-assistant-LangGraph) | Six agents for search, summarization, and RAG claim checks, with human review. LangGraph, FastAPI, ChromaDB |
| [Coding Research Agent](https://github.com/injamul3798/Coding-research-agent) | Django app that answers technical questions about public GitHub repos and local code with grounded evidence |
| [AI Email Reading Agent](https://github.com/injamul3798/AI-Email-Reading-Agent) | Real-time email triage with a React dashboard. FastAPI, SQLite, Docker |
| [Practical Agent Engineering](https://github.com/injamul3798/Practical-agent-engineering) | Hands-on notes for agents, browser automation, and multi-agent workflows |
| [LLM Fine-tuning Lab](https://github.com/injamul3798/LLM-Fine-tuning-RL-Hands-on-Lab-code-Intro-to-Post-training) | Notes and code for LLM fine-tuning and post-training, including PPO and GRPO |
| [EdTech Support LoRA](https://github.com/injamul3798/edtech-support-llm-lora-finetuning) | LoRA fine-tune for an ed-tech customer-support assistant |
| [Inventory MCP SQL Agent](https://github.com/injamul3798/inventory-mcp-sql-agent) | Read-only SQL assistant using the OpenAI Responses API and MCP tools |
| [Lead Intake Pipeline](https://github.com/injamul3798/n8n-fastapi-ai-lead-pipeline) | Lead extraction and intent classification with FastAPI, n8n, and OpenAI |

### Medical AI and computer vision

| Project | What it is |
| --- | --- |
| [GB-YOLOv7](https://github.com/injamul3798/GB-YOLOv7) | Official code for the gallbladder ultrasound paper. Enhanced YOLOv7 with NAM, GAM, and Grad-CAM |
| [Bilingual Medical RAG API](https://github.com/injamul3798/bilingual-medical-rag-api) | English/Japanese medical RAG with FastAPI, FAISS, and multilingual embeddings |
| [Bengali RAG QA](https://github.com/injamul3798/BengaliRAG-QA) | English and Bengali RAG over PDFs, with short-term and long-term memory |
| [Doctor Finder](https://github.com/injamul3798/agentic-doctor-finder) | Symptom-based search for doctors and hospitals |
| [Hospital Appointment Agent](https://github.com/injamul3798/Agentic-AI-LLM-based-hospital-appointment) | Gemini chat for symptom analysis, doctor recommendations, and booking |
| [Jersey Number Recognition](https://github.com/injamul3798/Jersey_Number_Recognition) | Hybrid number recognition with transfer learning and a BiLSTM |

### Tools

| Project | What it is |
| --- | --- |
| [App Lock](https://github.com/injamul3798/app-lock) | Offline Android app locker with pattern, PIN, and biometrics |
| [Ad Guard Remover](https://github.com/injamul3798/Ad-Guard-Remover) | Chrome extension that blocks YouTube ads |
| [Resume Analyzer](https://github.com/injamul3798/ai-based-resume-making) | Resume-to-job-description keyword suggestions |
| [SpeakUp AI](https://github.com/injamul3798/Speakup-ai-realtime-coach) | Real-time English speaking coach with Gemini |

Earlier public work includes [BERT fine-tuning for e-commerce text](https://github.com/injamul3798/Fine-Tuning-BERT-for-E-commerce-Text-Classification-A-Multi-category-Approach), Bangla news classification, and machine-learning course projects.

## Research

1. **Attention-driven deep object detection for improved gallbladder cancer diagnosis from ultrasound images.** *Engineering Applications of Artificial Intelligence*, 2026. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0952197626010390)
2. **A region-of-interest embedded graph neural architecture for gallbladder cancer detection.** *Results in Engineering*, 2025. [ResearchGate](https://www.researchgate.net/publication/389864226_A_region-of-interest_embedded_graph_neural_architecture_for_gallbladder_cancer_detection)
3. **NewsNet: A Comprehensive Neural Network Hybrid Model for Efficient Bangla News Categorization.** Conference paper, 2024. [ResearchGate](https://www.researchgate.net/publication/385534601_NewsNet_A_Comprehensive_Neural_Network_Hybrid_Model_for_Efficient_Bangla_News_Categorization)
4. **Integrating Explainable AI and Machine Learning for Superior Brain Tumor MRI Classification.** 2025. [ResearchGate](https://www.researchgate.net/publication/395990558_Integrating_Explainable_AI_and_Machine_Learning_for_Superior_Brain_Tumor_MRI_Classification)
5. **An Efficient Framework for Transliteration Sentence Identification of Low Resource Languages Using Hybrid BERT-BiGRU.** Conference paper, 2024. [ResearchGate](https://www.researchgate.net/publication/385548116_An_Efficient_Framework_for_Transliteration_Sentence_Identification_of_Low_Resource_Languages_Using_Hybrid_BERT-BiGRU)
6. **Impact of Lifestyle on Career: A Review.** Book chapter, 2023. [ResearchGate](https://www.researchgate.net/publication/376642430_Impact_of_Lifestyle_on_Career_A_Review)

## Skills

**Languages:** Python, C++, Java, JavaScript, SQL  
**AI:** LangChain, LlamaIndex, LangGraph, PyTorch, TensorFlow, scikit-learn, Hugging Face, OpenAI, Gemini  
**Backend:** FastAPI, Django, Flask, Redis, MySQL, PostgreSQL  
**Vision and NLP:** YOLOv8, OpenCV, medical imaging, transformers, Bengali NLP  
**Delivery:** Docker, GitHub Actions, AWS, Google Cloud Run

## More

Competitive programming in C++, Python, and Java. [HackerRank](https://www.hackerrank.com/profile/injamul_3798) · [CodeChef](https://www.codechef.com/users/injamul01_3798)

Looking for Master's or Ph.D. opportunities in computer science and artificial intelligence.

**Email:** injamulhaque9117@gmail.com  
**Phone:** +88-01745-449117  
**Location:** Dhaka, Bangladesh
