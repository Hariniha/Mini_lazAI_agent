
## mini lazai_agent


This project is a lightweight “Hello World” demo using LazAI Inference. It connects to the LazAI API, sends a simple chat message, and prints the model’s reply.

How it Works?

API Setup – The script connects to LazAI’s API endpoint for chat completions.

Authentication – An API key is included in the request headers so LazAI knows who is making the call.

Message Payload – The script sends a small JSON payload containing:

The AI model to use (openai/gpt-oss-120b).

A conversation history with one user message: “Hello LazAI, what can you do?”

A temperature setting that controls how creative the response should be.

API Request – The script makes a POST request to LazAI with this payload.

Response Handling –If the request succeeds, the script extracts and prints the AI’s response.
If there’s an error (e.g., wrong model or invalid key), it prints the error details.


## steps to run the code
Step 1: Install dependencies

## requests is a Python HTTP library that lets your script send requests to the LazAI API.
```bash
pip install requests
```
Step 2: Save the script as mini_lazai.py

Step 3: Add your LazAI API key (.env or directly in code for demo)

Step 4: Run the script

```bash
python mini_lazai.py
```
Step 5: See the AI respond 