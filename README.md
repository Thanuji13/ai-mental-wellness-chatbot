**# AI-Powered Bilingual Mental Wellness Chatbot**



**This project is an AI-powered mental wellness chatbot that supports English and Sinhala users. It uses a FastAPI backend, React frontend, Google Cloud Translation for Sinhala-English translation, a RoBERTa GoEmotions model for emotion recognition, and a fine-tuned Qwen2.5-based local LLM served through Ollama for supportive response generation.**



**## Key Features**



**- Sinhala and English chat support**

**- Emotion recognition from text**

**- Risk-aware crisis handling**

**- Deterministic high-risk response with Sri Lanka helpline 1926**

**- Fine-tuned Qwen2.5-based local LLM through Ollama**

**- Google Cloud Translation integration**

**- React + TypeScript frontend**

**- SQLite emotion logging**



**## Project Structure**



**```text**

**backend/      FastAPI API, ML services, translation, emotion/risk detection**

**frontend/     React TypeScript chat interface**

**training/     QLoRA fine-tuning scripts and Ollama Modelfile**

