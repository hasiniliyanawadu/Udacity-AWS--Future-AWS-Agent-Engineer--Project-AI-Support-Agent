# Udacity AWS AI ML Scholarship Program <br> Future AWS Agent Engineer Nanodegree
# Project: AI Support Agent

AI support agent built with Amazon Bedrock AgentCore for the Udacity Future AWS Agent Engineer Nanodegree, including agent code, container config, reflection notes, and test screenshots.

## Project Structure

Based on the contents of `Project_AI_Support_Agent/` in the repository:

```text
Project_AI_Support_Agent/
├── .bedrock_agentcore.yaml
├── main.py
├── Task8_reflection.docx
├── Test01_Order_Tracking.png
├── Test02_Refund_Processing.png
├── Test03_Knowledge Base(RAG).png
├── Test05_Loyalty_Discount_Calculation.png
├── Test06_Browser_Tool.png
├── Test_4_Long_Term_Memory(First session).png
├── Test_4_Long_Term_Memory(Second session).png
└── .bedrock_agentcore/
    └── customer_support_agent/
        └── Dockerfile
```

## Included Deliverables

- **Agent Implementation & Config**: `main.py` and `.bedrock_agentcore.yaml`
- **Containerization**: `.bedrock_agentcore/customer_support_agent/Dockerfile`
- **Reflection**: `Task8_reflection.docx`
- **Verification Screenshots**:
  - Order tracking (`Test01_Order_Tracking.png`)
  - Refund processing (`Test02_Refund_Processing.png`)
  - Knowledge base / RAG (`Test03_Knowledge Base(RAG).png`)
  - Long-term memory across sessions (`Test_4_Long_Term_Memory(First session).png`, `Test_4_Long_Term_Memory(Second session).png`)
  - Loyalty discount calculation (`Test05_Loyalty_Discount_Calculation.png`)
  - Browser tool execution (`Test06_Browser_Tool.png`)

## Getting Started

1. **Access the project folder in the repository**
   Browse or clone the repository and open `Project_AI_Support_Agent`:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-AI-Support-Agent.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-AI-Support-Agent.git)
   cd Udacity-AWS--Future-AWS-Agent-Engineer--Project-AI-Support-Agent/Project_AI_Support_Agent
   ```

2. **Review the code, config, and test evidence**
   Inspect `main.py`, `.bedrock_agentcore.yaml`, the `Dockerfile`, `Task8_reflection.docx`, and the test captures.

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add AI Support Agent project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-AI-Support-Agent.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-AI-Support-Agent.git)
git push -u origin main
```

*(Note: Make sure hidden files like `.bedrock_agentcore.yaml` and `.bedrock_agentcore/` are included when staging, and avoid committing any secrets or API keys if present.)*

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*Future AWS Agent Engineer Nanodegree*) for the project requirements and AgentCore framework.
