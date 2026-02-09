# Feedback-TinySim

Portfolio example from the graduate course **Algorithms in Data Science**. This repository contains a class project that builds an AI persona panel simulator on top of TinyTroupe, with a focus on algorithmic orchestration, validation, and analysis.

**Project location**: `project2/P2 Deliverable 3/`

## Highlights
- Multi-agent conversation simulation with structured personas
- Persona validation pipeline (consistency, role alignment, realism, depth, tone)
- Conversation analytics and visualizations (participation, sentiment, agreement)
- Streamlit UI for configuration, execution, and export

## Screenshots
![Interaction heatmap](project2/P2%20Deliverable%203/outputs/visualizations/interaction_heatmap.png)
![Message length trends](project2/P2%20Deliverable%203/outputs/visualizations/message_length_trends.png)
![Messages per speaker](project2/P2%20Deliverable%203/outputs/visualizations/messages_per_speaker.png)

## Quick Start
1. `cd "project2/P2 Deliverable 3"`
2. `pip install -r requirements.txt`
3. Add your OpenAI API key in `config/config.ini` (or set it in your environment)
4. `streamlit run app_updated.py`

## Notes
- Requires an OpenAI API key and internet access.
- Outputs vary by model and temperature settings.

## Acknowledgments
- Microsoft TinyTroupe
- Streamlit
- OpenAI
