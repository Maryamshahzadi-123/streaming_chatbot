# Streaming Chatbot

A chat agent that streams its replies as they are generated and remembers the conversation. It uses the OpenAI Agents SDK with Google's Gemini as the model.

## How it works

- **Chainlit** provides the chat interface and stores each session's history.
- **OpenAI Agents SDK** runs the agent and streams its response.
- **Gemini** answers through Google's OpenAI-compatible endpoint.

## Run it locally

You need Python 3.11 or later and a Gemini API key.

```bash
git clone https://github.com/Maryamshahzadi-123/streaming_chatbot.git
cd streaming_chatbot
pip install chainlit openai-agents python-dotenv
echo "GEMINI_API_KEY=your_key_here" > .env
chainlit run main.py -w
```

The model name is set in `main.py`. If Google has retired that version, change it to a current Gemini model.
