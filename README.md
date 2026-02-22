# AI Pricing and Market Intelligence Engine

An AI-powered pricing system that combines agent-based reasoning with large language model (LLM) price prediction to simulate intelligent deal evaluation and market analysis.

This project explores how autonomous agents and fine-tuned language models can work together to estimate product prices and support pricing intelligence workflows.

---

## Project Purpose

The goal of this system is to:

* Estimate product prices from text descriptions using a fine-tuned LLM
* Structure pricing logic as modular services
* Experiment with agent-driven reasoning for deal evaluation
* Build a foundation for scalable AI-powered pricing systems

This is a research and experimentation framework — not a production pricing engine.

---

## Repository Structure

```
AI-Pricing-and-Market-Intelligence-Engine/
│
├── agents/                      # Agent implementations (planning logic)
|
│   (Helper scripts)
├── deal_agent_framework.py      # Agent orchestration and execution loop
├── pricer_service.py            # Modal-based pricing service
├── pricer_service2.py           # Class-based pricing engine
├── pricer_ephemeral.py          # Experimental pricing runner
|
├── price_is_right.py            # Pricing logic script (Main running script)
├── llama.py                     # LLM loading and inference utilities
├── log_utils.py                 # Logging helpers
│
├── requirements.txt             # Python dependencies
├── environment.yml              # Conda environment config
```

---

## How the System Works

### 1. Pricing Inference (Core Component)

The pricing engine uses a fine-tuned Llama model to estimate prices.

Process:

1. A product description is passed to the model.
2. The system constructs a structured pricing prompt.
3. The model generates a completion containing a price.
4. The numeric value is extracted and returned as a float.
5. Deals agent than scraps the deals from maketplace website.
6. Discounted prices is notified to uses mobile phone bya push notification.

This enables **text → price prediction**.

---

### 2. Pricing Services
* **`price_is_right.py`** — This is the main entry point of the project. It executes the complete pricing and agent framework, orchestrating the full workflow from initialization to final pricing output.
  
* `pricer_service.py`
  Designed for deployment using Modal. It loads the model and exposes a callable pricing function.

* `pricer_service2.py`
  Provides a reusable class-based pricing interface that can be imported into other scripts.

These files form the backbone of the pricing API layer.

---

### 3. Agent Framework

`deal_agent_framework.py` coordinates agent execution.

The framework:

* Initializes agents from the `agents/` directory
* Runs planning or deal-evaluation logic
* Connects pricing inference with higher-level reasoning
* Notify users for best deals 

This is where experimentation with autonomous decision logic happens.

---

### 4. Experimental & Utility Scripts

* `pricer_ephemeral.py` — quick-run experimentation script
* `llama.py` — handles LLM model loading and inference abstraction
* `log_utils.py` — structured logging utilities

---

## Installation

### Using pip

```bash
pip install -r requirements.txt
```

### Using conda

```bash
conda env create -f environment.yml
conda activate <env_name>
```

### Run Agent Framework

```bash
python price_is_right.py 
```

This executes the agent logic and integrates it with pricing inference.

---

## Technologies Used

* Python
* Fine-tuned Llama LLM
* Modal (serverless deployment)
* Vector and ML utilities
* scikit-learn (for experimentation/analysis components)

---

## Current Status

This project is a prototype for AI-driven pricing experimentation.

It does not currently include:

* A REST API layer
* Frontend interface
* Live external market data integration
* Production deployment pipeline

It is intended as a foundation for further development in intelligent pricing systems.

---

## Future Improvements

* Add FastAPI service layer
* Integrate real-time product data feeds
* Improve prompt engineering and model evaluation
* Add benchmarking and performance tracking
* Expand multi-agent negotiation simulation

---

## Author

Harry
