# AI Persona Panel Simulator

Academic project for the graduate course **Algorithms in Data Science**. This project implements a multi-agent simulation that generates panel-style discussions using structured personas. The emphasis is on algorithmic orchestration, validation, and analysis rather than productization.

## Summary
- Simulates panel discussions using persona definitions and configurable prompts
- Validates personas for consistency, realism, and depth before execution
- Orchestrates multi-turn conversations with optional parallel execution
- Analyzes outputs with agreement, sentiment, and participation metrics
- Provides a Streamlit UI for setup, execution, and export

## Algorithmic Focus
- Persona validation pipeline: trait consistency, role alignment, realism checks, depth analysis, tone consistency, and conversation-level validation
- Conversation orchestration: multi-turn scheduling, rate limiting, retries, and optional parallel agent actions
- Post-hoc analysis: agreement patterns, sentiment tracking, topic evolution, and participation balance
- Performance controls: caching and configurable limits for cost and latency

## Screenshots
![Interaction heatmap](outputs/visualizations/interaction_heatmap.png)
![Message length trends](outputs/visualizations/message_length_trends.png)
![Messages per speaker](outputs/visualizations/messages_per_speaker.png)

## Quick Start
**Prerequisites**: Python 3.10+, OpenAI API key

1. `pip install -r requirements.txt`
2. Add your API key to `config/config.ini`:
   ```ini
   [OpenAI]
   api_key = sk-your-api-key-here
   model = gpt-4o-mini
   ```
3. Run the app:
   ```bash
   streamlit run app_updated.py
   ```
4. Open `http://localhost:8501`

## Configuration
Key settings live in `config/config.ini`:
- Model and temperature
- Parallel execution and rate limiting
- Monitoring and output controls

## Project Structure
```
P2 Deliverable 3/
|-- app_updated.py
|-- config/
|-- data/
|-- outputs/
|   |-- visualizations/
|-- scripts/
|-- requirements.txt
```

## Notes and Limitations
- Requires an OpenAI API key and internet access.
- Outputs vary by model and temperature settings.
- Long runs can incur API costs; use caching and rate limits when iterating.

## Acknowledgments
- Microsoft TinyTroupe
- Streamlit
- OpenAI
