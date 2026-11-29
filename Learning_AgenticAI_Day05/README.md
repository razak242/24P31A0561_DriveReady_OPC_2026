🍰 Sweet Crumbs – Agentic AI with Memory & RAG

📌 Project Overview

This project demonstrates how to build an intelligent AI-powered bakery assistant using Retrieval-Augmented Generation (RAG) and conversational memory.

The assistant helps customers get accurate information about bakery policies by retrieving relevant facts from a ChromaDB vector database. It also maintains conversation context using LangChain and LangGraph memory capabilities.

The project is part of my Agentic AI – Day 5: Memory and RAG practical learning task.

🎯 Objectives

- Understand Retrieval-Augmented Generation (RAG).
- Store business information in a vector database.
- Retrieve relevant information using semantic search.
- Integrate retrieval functionality as an AI agent tool.
- Maintain conversation context across multiple interactions.
- Reduce hallucinations by grounding answers in stored information.

🛠️ Technologies Used

Technology| Purpose
Python| Core programming language
Google Colab| Development environment
Groq API| LLM inference
LangChain| AI agent and tool integration
LangGraph| Agent memory and checkpointing
ChromaDB| Vector database
RAG| Knowledge retrieval

⚙️ Key Features

1. ChromaDB Knowledge Base

Created a ChromaDB collection named "sweet_crumbs_faq" to store 12 bakery-related facts.

The knowledge base covers:

- Delivery policies
- Payment methods
- Cancellation policies
- Photo cake requirements
- Order notice periods
- Eggless cake availability
- Allergens
- Cake storage
- Cake messages
- Candles
- Discounts
- Pickup timings

2. Semantic Search

Implemented vector-based retrieval to find relevant information based on customer questions.

Example:

Customer: What is your delivery policy and delivery charge?

Retrieved information: We deliver within 5 km of the bakery. Delivery is Rs 50, free for orders above Rs 1,000.

3. Custom FAQ Search Tool

Created a custom "search_faq" tool that allows the AI agent to search the ChromaDB knowledge base whenever customers ask policy-related questions.

4. Conversational Memory

Used checkpoint-based memory to maintain conversation context across interactions.

The implementation uses separate thread IDs to keep different customers' conversations independent.

5. Reliable Responses

Configured the agent to use retrieved information for policy questions and avoid inventing answers when information is unavailable.

🧪 Testing

The project includes tests for:

- Delivery policy retrieval
- Allergen information
- Photo cake notice period
- UPI payment availability
- Questions outside the bakery's knowledge base
- Conversation context across different customers


▶️ How to Run

1. Open the notebook using Google Colab.
2. Install the required Python dependencies.
3. Configure the Groq API key securely.
4. Run the Day 4 setup and agent-tool cells.
5. Create the ChromaDB FAQ collection.
6. Add the "search_faq" tool.
7. Configure the agent with conversational memory.
8. Run the customer conversation and retrieval tests.

📚 What I Learned

- Fundamentals of RAG architecture.
- Vector databases and semantic search.
- Storing and retrieving business knowledge.
- Integrating custom tools into AI agents.
- Conversation memory and thread-based checkpointing.
- Building more reliable AI assistants.

🚀 Future Improvements

- Expand the knowledge base with more business information.
- Improve retrieval accuracy.
- Add a web-based chatbot interface.
- Integrate order tracking and customer support features.
- Explore advanced RAG techniques.

👨‍💻 Author

Abdul Razak Shaik

B.Tech – Computer Science and Engineering

---

⭐ This project is part of my hands-on journey toward building practical AI agents and intelligent applications.