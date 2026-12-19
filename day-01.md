1. user taps send and flutter app sends the message and user's login token to FastAPI, as JSON over HTTPS.
2. FastAPI checks the token
3. FastAPI loads the chat history from the Postgres and saves the new message.
4. The agent loop sends the history to the LLM and runs any tools it asks for. It repeats until the LLM gives a final answer.
5. FastAPI saves the reply in Postgres and streams it back, and the app shows it word by word.