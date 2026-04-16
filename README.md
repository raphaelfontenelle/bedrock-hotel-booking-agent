# Bedrock Hotel Booking Agent

A production-ready hotel booking AI agent built on AWS Bedrock, featuring RAG over a knowledge base, Lambda-backed tool calling, DynamoDB persistence, comprehensive guardrails, and a Streamlit chat UI.

## Architecture

- **AWS Bedrock Agent** orchestrates multi-step conversations using Claude Haiku 4.5
- **Knowledge Base** (S3 Vectors + Titan Text Embeddings v2) provides contextual hotel information
- **Action Groups** invoke two Lambda functions for:
  - Room availability lookup (DynamoDB query)
  - Booking creation (DynamoDB insert with UUID)
- **Guardrails** with multiple layers:
  - Denied topics for PII protection
  - Sensitive information filters (credit cards, SSN, emails)
  - Word filters against prompt injection
  - Contextual grounding and relevance checks
- **Streamlit UI** for end-user interaction with trace visualization

## Prerequisites

- AWS account with access to Bedrock, Lambda, DynamoDB, and S3
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured with appropriate IAM permissions
- [Python 3.13](https://www.python.org/downloads/) or higher
- [Conda](https://docs.conda.io/) (recommended for environment management)

## Setup

### 1. Clone and configure environment

```bash
git clone https://github.com/raphaelfontenelle/bedrock-hotel-booking-agent.git
cd bedrock-hotel-booking-agent

conda create -n bedrock-hotel python=3.13
conda activate bedrock-hotel

pip install -r requirements.txt
```

### 2. AWS infrastructure setup

This project assumes the following AWS resources are already provisioned:

- Bedrock Agent with Hotel Booking instructions
- Two Lambda functions (availability + booking) with appropriate IAM roles
- Two DynamoDB tables (`hotelRoomAvailabilityTable`, `hotelRoomBookingTable`)
- Knowledge Base with hotel documentation in S3

### 3. Configure environment variables

Copy the example file and fill in your agent IDs:

```bash
cp .env.example .env
```

Edit `.env`:

BEDROCK_AGENT_ID=your_agent_id_here
BEDROCK_AGENT_ALIAS_ID=your_alias_id_here

### 4. Run the Streamlit app

```bash
streamlit run app.py
```

The app will be available at `http://localhost:8501`.

## Key Engineering Decisions

- **S3 Vectors over OpenSearch Serverless** for the Knowledge Base — avoids the $345/month idle floor of OpenSearch, paying only per query instead
- **Least-privilege IAM** for Lambda execution roles (scoped to specific DynamoDB tables)
- **Defensive programming in Lambda handlers** — input validation, graceful error messages, descriptive error responses that enable agent self-correction
- **Environment-based configuration** — no hardcoded resource IDs in source code
- **Guardrails as defense-in-depth** — five distinct layers covering different threat categories

## Credits

Streamlit UI adapted from the [Agents for Amazon Bedrock Test UI](https://blog.avangards.io/developing-a-generic-streamlit-ui-to-test-amazon-bedrock-agents) with significant modifications including environment-based configuration, refactored agent runtime, and improved error handling.

Architecture and implementation inspired by an AWS Bedrock Udemy course, with production-grade refactoring across all components.

## License

MIT — see [LICENSE](LICENSE) file for details.