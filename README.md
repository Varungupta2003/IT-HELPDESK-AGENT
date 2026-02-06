# IT-HELPDESK-AGENT
An intelligent multi-agent IT helpdesk system that classifies support tickets using machine learning and generates structured troubleshooting and escalation summaries. Built in Python with a TF-IDF + SVM classifier and modular agent-based design for scalable, interpretable IT support automation.
IT Helpdesk Multi-Agent Troubleshooting System

An intelligent multi-agent IT helpdesk system that automates ticket classification, troubleshooting guidance, and escalation support using machine learning and agent-based design.

This project demonstrates how classical NLP + ML can be combined with agentic workflows to improve IT service desk efficiency, reduce response time, and support human technicians with consistent, structured insights.

🚀 Overview

Modern IT helpdesks handle large volumes of unstructured support tickets. This system automatically:

Classifies incoming tickets using NLP and supervised ML

Routes issues to specialised agents

Generates structured troubleshooting steps

Produces concise escalation summaries for human IT teams

The focus is on interpretability, modularity, and real-world usability, rather than black-box automation.

🧠 System Architecture

The solution is designed as a multi-agent pipeline:

Intake Agent – Receives and preprocesses raw helpdesk tickets

Classification Agent – Uses a trained ML model to categorise issues

Troubleshooting Agent – Provides rule-based diagnostic steps

Escalation Agent – Generates summaries for unresolved or critical issues

Each agent operates independently but cooperates within a structured workflow.

🔍 Machine Learning Approach

Text Vectorisation: TF-IDF

Classifier: Linear Support Vector Machine (LinearSVC)

Training Data: Historical IT helpdesk tickets

Output: Ticket category + confidence-driven routing

This approach was chosen for its speed, transparency, and strong performance on text classification tasks.

🛠️ Technologies Used

Python

pandas

scikit-learn

TF-IDF Vectorizer

LinearSVC

joblib (model persistence)

📂 Project Structure
├── data/
│   └── tickets.csv
├── models/
│   └── svm_classifier.joblib
├── agents/
│   ├── intake_agent.py
│   ├── classification_agent.py
│   ├── troubleshooting_agent.py
│   └── escalation_agent.py
├── train_model.py
├── main.py
└── README.md

▶️ How to Run

Install dependencies:

pip install -r requirements.txt


Train the model:

python train_model.py


Run the system:

python main.py

📈 Example Use Cases

Automated IT ticket triage

First-level troubleshooting support

Faster escalation with structured summaries

Decision-support for IT service desk teams

🎯 Key Learnings

Combining traditional ML with agent-based design improves system clarity and maintainability

Interpretability is critical for enterprise IT applications

Modular agents make systems easier to extend and debug

🔮 Future Improvements

Confidence-based fallback to human agents

LLM-powered troubleshooting explanations

Integration with ticketing systems (e.g. ServiceNow, Jira)

Model monitoring and retraining pipeline

👤 Author

Varun Gupta
MSc Artificial Intelligence
University of East London

📧 Email: varungupta.ml@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/varun-gupta-6311202a7

💻 GitHub: https://github.com/Varungupta2003
