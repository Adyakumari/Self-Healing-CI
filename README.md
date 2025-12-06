# Self-Healing CI Agent

A Python-based intelligent CI/CD agent that automatically detects build failures in Jenkins and leverages Google's Generative AI (Gemini) to analyze errors and suggest fixes.

## Overview

This project implements a self-healing continuous integration system that:
- Triggers Jenkins CI builds automatically
- Captures build error logs when failures occur
- Uses Google Gemini AI to analyze error logs and understand the root cause
- Maintains conversation history with the AI for context-aware debugging
- Provides intelligent suggestions for fixing common CI/CD issues

## Features

✨ **Automated Error Analysis**: Integrates Jenkins with Google Gemini AI for intelligent error diagnosis
🔄 **Conversation History**: Maintains context across multiple interactions with the AI model
🚀 **Build Automation**: Trigger Jenkins jobs programmatically with full error capture
📊 **Real-time Feedback**: Get immediate insights into build failures
🔐 **Secure Configuration**: API keys managed through environment variables


## Prerequisites

- Python 3.8 or higher
- Jenkins server (local or remote) with API access enabled
- Google Generative AI API key
- pip (Python package manager)

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Self-healing-ci.git
   cd Self-healing-ci
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   # On Windows:
   # venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirement.txt
   ```

## Configuration

### Environment Variables

This project uses environment variables to securely manage sensitive credentials. Create a `.env` file or set environment variables in your shell:

```bash
# Jenkins Configuration
export JENKINS_URL="http://localhost:8080"
export JENKINS_USERNAME="admin"
export JENKINS_API_TOKEN="your_jenkins_api_token_here"
export JENKINS_JOB_NAME="self-healing-ci"
export JENKINS_BUILD_TOKEN="your_build_token_here"

# Google Generative AI Configuration
export GOOGLE_API_KEY="your_google_api_key_here"
```

### Getting API Keys

#### Jenkins API Token
1. Go to Jenkins Dashboard → Click your username (top right)
2. Select "Configure"
3. Under "API Token" section, click "Generate"
4. Copy the generated token

#### Google Generative AI API Key
1. Visit [Google AI Studio](https://aistudio.google.com/apikey)
2. Click "Create API Key"
3. Copy your API key and set it in the environment variable

### Jenkins Configuration

1. **Enable Build Trigger Token**: 
   - Go to your Jenkins job configuration
   - Enable "Trigger builds remotely (e.g., from scripts)"
   - Set your `BUILD_TOKEN` value

2. **Ensure CSRF Protection**: 
   - The script handles CSRF tokens automatically, but ensure Jenkins has CSRF protection enabled for security

## Usage

### Running the Main Agent

```bash
python agent-try.py
```

The agent will:
1. Continuously monitor for build triggers
2. Execute Jenkins jobs when conditions are met
3. Capture error logs if builds fail
4. Send error logs to Gemini AI for analysis
5. Provide intelligent insights and recommendations

### Interactive Gemini Chat (Standalone)

You can also use the Gemini chat module independently for debugging:

```python
from ask_gemini_with_history import ask_gemini_with_history

# First interaction
response = ask_gemini_with_history("What could cause a Maven build to fail?")
print(response)

# Follow-up maintains history
response = ask_gemini_with_history("How can I fix this?")
print(response)
```

## Dependencies

- **google-generativeai**: Google's Generative AI Python client
- **requests**: HTTP library for Jenkins API communication

See `requirement.txt` for full details.

## Troubleshooting

### "Error communicating with Gemini: 401"
- Verify `GOOGLE_API_KEY` environment variable is set correctly
- Check API key is active in [Google AI Studio](https://aistudio.google.com/apikey)

### "Failed to trigger build: 401"
- Verify `JENKINS_API_TOKEN` and `JENKINS_USERNAME` are correct
- Ensure the Jenkins user has permission to trigger jobs

### "Could not get queue location from response"
- Check if Jenkins Build Token is correctly configured on the job
- Verify Jenkins CSRF protection settings

### Build polling timeout
- Increase sleep durations in `agent-try.py` if your builds are slow
- Check Jenkins server connectivity

## Example Workflow

```
┌─────────────────────────┐
│  Trigger Jenkins Build  │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│   Build Executes        │
└────────┬────────────────┘
         │
    ┌────▼────┐
    │          │
    ▼          ▼
   PASS      FAIL
             │
             ▼
    ┌─────────────────────┐
    │ Capture Error Log   │
    └────────┬────────────┘
             │
             ▼
    ┌─────────────────────────────┐
    │ Send to Gemini AI           │
    │ (with chat history)         │
    └────────┬────────────────────┘
             │
             ▼
    ┌─────────────────────────────┐
    │ Get Analysis & Fix           │
    │ Recommendations             │
    └─────────────────────────────┘
```

## Disclaimer

This tool is designed to assist with CI/CD automation and debugging. Always review AI-generated suggestions carefully before implementing them in production environments. 