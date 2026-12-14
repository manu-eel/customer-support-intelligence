🎯 Customer Support Intelligence & Triage Engine

An automated AI pipeline that classifies incoming customer support tickets, detects sarcasm and churn risk using structured LLM outputs, and routes high-priority issues using Human-in-the-Loop (HITL) business guardrails.

🚀 Key Features

• Strict Structured Outputs: Uses Pydantic schemas with Google's gemini-3.5-flash-lite to guarantee reliable JSON extraction (Sentiment, Urgency, Category, Churn Risk, Summary, and Suggested Action).
• Sarcasm & Context Detection: Factors in customer tier (Free, Pro, Enterprise) and detects passive-aggressive or sarcastic complaints.
• Human-in-the-Loop (HITL) Escalation Rules:
	• 🚨 Escalate (15-min SLA): Critical outages or frustrated Enterprise customers routed directly to Senior Human Agents.
	• ⚠️ Priority Queue: Churn threats or high-urgency billing issues routed to Retention Specialists.
	• ✅ Standard Queue: Routine inquiries queued for automated draft responses.
• Batch Processing & Live Web UI: Processes CSV datasets into triaged reports and includes an interactive Gradio interface for real-time ticket testing.

🛠️ Tech Stack

• Language: Python
• LLM & Validation: Google GenAI SDK (gemini-3.5-flash-lite), Pydantic
• Data & UI: Pandas, Gradio

💻 How to Run (Zero-Install via Google Colab)

1. Open the .ipynb notebook in Google Colab.
2. Obtain a free API key from Google AI Studio.
3. Run the cells sequentially and enter your GEMINI_API_KEY when prompted.
4. Launch the final cell to generate a live interactive Gradio dashboard.
