# chart_generation_agent
Chart generation Agentic workflow


This project implements a reflection-based agentic workflow for automated data visualization using a multi-modal LLM.

The agent first generates an initial version (V1) of plotting code using an LLM and executes it to produce a chart. It then reflects on both the generated code and the resulting visualization—evaluating aspects such as chart type, labels, clarity, and design quality. Based on this reflection, the agent rewrites and improves the plotting code (V2), producing a more effective and refined visualization.

In short, the agent follows a Generate → Execute → Reflect → Improve loop to iteratively enhance data visualizations automatically.