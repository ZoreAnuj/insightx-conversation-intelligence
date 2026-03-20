# InsightX - Conversation Intelligence API

Multimodal conversation intelligence system that analyzes customer interactions and extracts structured enterprise insights. Supports domain-specific analysis across banking, healthcare, insurance, and telecom with configurable rule engines.

## Architecture

- **Analysis Service** (`app/services/analysis_service.py`) - Core pipeline: ingests transcripts, runs sentiment tracking, intent detection, and compliance scoring
- **AI Service** (`app/services/ai_service.py`) - Google Generative AI integration for semantic analysis and insight extraction
- **Rule Engine** (`app/services/rule_engine.py`) - Domain-specific compliance rules with configurable thresholds per industry
- **Risk Scorer** (`app/services/risk_scorer.py`) - Multi-factor risk assessment combining sentiment, compliance, and behavioral signals

## Stack

Python 3.11+ / FastAPI / Google GenAI / ElevenLabs / Pydantic

## Setup

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Key Features

- Real-time sentiment and intent classification across conversation turns
- Industry-specific config profiles (banking, healthcare, insurance, telecom)
- Webhook integration for real-time alerting on compliance violations
- Risk scoring with explainable factor breakdown
