AI Conversation Workflow with Graph Streaming

This project demonstrates an interactive AI conversation workflow using a graph-based execution system. It allows you to start a conversational thread, stream AI responses step-by-step, pause execution for human feedback, update the graph state, and continue the workflow seamlessly.

It is designed as a simple example of a human-in-the-loop AI assistant, ideal for conversational tools, reasoning agents, and multi-step workflows.
Features:-
Stream AI Outputs
The graph streams partial responses in real time, letting you inspect each event.

Human Feedback Integration:-
Execution pauses and waits for user input, enabling correction or new instructions.

State Updates:-
Uses graph.update_state() to modify conversation state during runtime.

Resume Execution:-
After updating the state, the graph continues naturally from where it stopped.

Simple, Readable Notebook:-
The workflow is built inside a clean Jupyter Notebook for easy understanding.

Project Structure
personal_assistant.ipynb   # Main notebook containing the entire workflow
README.md                  # Project documentation (this file)

Requirements
Python 3.10+
Jupyter Notebook /VS Code
langchain
python-dotenv
langchain-openai
langchain-core
langchain-community
langchain_groq
langgraph

Running the Notebook:-
Clone your repo
Open the notebook:
jupyter notebook personal_assistant.ipynb
Run cells in order
Interact with the graph when prompted.

