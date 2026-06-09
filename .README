# Azure AI Foundry Text Generation App

## Overview

This project demonstrates how to build a simple text generation application using Azure AI Foundry, the Azure AI Inference SDK, Python, and Streamlit.

The application connects to a deployed Azure AI Foundry model and allows users to generate motivational quotes through both a command-line interface and a web-based user interface. The project focuses on prompt engineering, system messages, and controlling AI-generated output through structured prompts.

## Learning Objectives

This project demonstrates how to:

* Deploy and use a text generation model in Azure AI Foundry
* Connect to Azure AI Foundry using the Azure AI Inference Python SDK
* Configure system messages to define AI behavior
* Create effective prompts that produce targeted responses
* Control output formatting through prompt engineering
* Build a simple user interface using Streamlit
* Integrate backend AI services with a frontend application

## Project Scenario

In this project, the AI acts as the backend for a motivational quote application. Users can request quotes on topics such as:

* Perseverance
* Creativity
* Success
* Teamwork
* Personal growth

The AI is instructed to provide thoughtful and inspiring responses while avoiding generic or cliché content.

## Architecture

```text
User
  │
  ▼
Streamlit Interface
  │
  ▼
Azure AI Inference SDK
  │
  ▼
Azure AI Foundry
  │
  ▼
mistral-small-2503
```

## Project Structure

```text
.
├── text_gen.py          # Command line text generation example
├── user_interface.py    # Streamlit web application
├── requirements.txt     # Project dependencies
├── .env                 # Azure credentials and endpoint
└── foundryenv/          # Python virtual environment
```

## Prerequisites

Before running this application, ensure you have:

* Python 3.10 or newer
* Visual Studio Code
* Azure Subscription
* Azure AI Foundry Resource
* Azure AI Foundry Project
* Deployed Mistral Small model

## Azure AI Foundry Setup

### Create a Foundry Resource

1. Open the Azure Portal.
2. Select **Create a Resource**.
3. Search for **Azure AI Foundry**.
4. Create a new resource group.
5. Create a new Foundry Resource.
6. Create a Foundry Project.

### Deploy a Model

1. Open the Azure AI Foundry Portal.
2. Navigate to **Model Catalog**.
3. Filter by **Text Generation**.
4. Select **mistral-small-2503**.
5. Click **Use this model**.
6. Accept the terms.
7. Deploy using:

   * Deployment Type: Global Standard
8. Wait until the provisioning state shows **Succeeded**.

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd Text-Generation-App
```

### Create a Virtual Environment

```bash
python -m venv foundryenv
```

### Activate the Environment

#### Windows

```bash
foundryenv\Scripts\activate
```

#### Linux / macOS

```bash
source foundryenv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root.

```env
api_key=YOUR_AZURE_AI_API_KEY
endpoint=YOUR_AZURE_AI_ENDPOINT
```

### Important

When copying the endpoint from Azure AI Foundry, remove:

```text
/chat/completions?api-version=2024-05-01-preview
```

The API version is already specified within the application code.

## Core Prompt Engineering Concept

The application uses a **System Message** to define the AI's behavior.

Example:

```text
You are an AI assistant that provides insightful and inspiring motivational quotes. Your goal is to uplift and encourage users. You should always be positive and thoughtful. Do not generate quotes that are generic or cliché.
```

The system message acts as the AI's permanent role and influences every response generated during the conversation.

## Running the Command Line Application

Execute:

```bash
python text_gen.py
```

The script:

1. Loads Azure credentials from `.env`
2. Creates a ChatCompletionsClient
3. Sends a system message
4. Sends a user prompt
5. Displays the generated response

Example prompt:

```text
Tell me a quote about perseverance.
```

Example enhanced prompt:

```text
I'm an artist feeling discouraged with my work. Give me a powerful quote about perseverance for the creative field.
```

## Running the Streamlit Interface

Launch the web application:

```bash
streamlit run user_interface.py
```

If a browser window does not automatically open, navigate to:

```text
http://localhost:8501
```

## Streamlit Features

The user interface supports:

* Interactive conversations
* Custom system messages
* Adjustable model configuration
* Conversation history
* Chat export functionality
* Chat reset controls

## Output Formatting

Prompt engineering can be used to enforce structured output.

Example:

```text
Generate a quote about teamwork.

Format the output like this:

Quote: [The quote]
Author: [Author name]
```

Example response:

```text
Quote: "Talent wins games, but teamwork and intelligence win championships."

Author: Michael Jordan
```

## Example Prompt System

### System Message

```text
You are an AI assistant that provides insightful and inspiring motivational quotes. Your goal is to uplift and encourage users. You should always be positive and thoughtful. Do not generate quotes that are generic or cliché. Provide the Quote, Author, and Explanation.
```

### User Prompt

```text
I am a student struggling to study for a difficult exam. Give me a quote about success that comes from hard work, not just luck.
```

### Example Output

```text
Quote: "The secret of success is to do the common thing uncommonly well."

Author: John D. Rockefeller Jr.

Explanation: This quote reminds us that success is built through consistent effort and excellence in everyday actions.
```

## Key Concepts Demonstrated

### System Messages

Define the AI's role, behavior, and personality throughout a conversation.

### Prompt Engineering

Improve response quality by providing:

* Context
* Specific instructions
* Desired format
* Target audience

### Structured Output

Guide the AI to return information in formats suitable for application interfaces.

### Azure AI Inference SDK

Use Python to communicate with deployed Azure AI Foundry models.

## Dependencies

```text
azure-ai-inference
python-dotenv
streamlit
```

## Technologies Used

* Python
* Azure AI Foundry
* Azure AI Inference SDK
* Streamlit
* VS Code
* Mistral Small 2503

## Expected Outcomes

Upon completion, users should be able to:

* Deploy and consume Azure AI models
* Configure system prompts
* Create effective user prompts
* Generate structured AI responses
* Build a simple AI-powered application
* Connect backend AI services to a frontend interface

## References

* Azure AI Foundry
* Azure AI Inference SDK
* Streamlit Documentation
* Prompt Engineering Best Practices

## License

This project is intended for educational and demonstration purposes.
