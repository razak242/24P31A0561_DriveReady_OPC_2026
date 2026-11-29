Day 6 – Workflows, Planning & LangGraph

Sweet Crumbs Home Bakery – Intelligent Workflow System

📌 Project Overview

This project demonstrates how to build an intelligent workflow system using LangGraph and LLM-powered agents.

The system is designed for Sweet Crumbs Home Bakery. It analyzes customer messages, identifies their intent, and routes them to the appropriate workflow:

- FAQ: Handles questions about delivery, pricing, timings, and bakery policies.
- Order: Handles cake booking requests and order processing.
- Other: Responds to greetings and unrelated messages.

The project demonstrates how multiple AI components can work together in a structured workflow.

🎯 Objectives

- Understand the difference between workflows and AI agents.
- Learn basic AI planning techniques.
- Implement intent classification using structured LLM output.
- Understand LangGraph state management.
- Build nodes, edges, and conditional routing.
- Integrate AI agents and tools into a workflow.
- Visualize and monitor graph execution.

🛠️ Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- LangGraph
- Pydantic
- ChromaDB
- TypedDict

⚙️ Workflow Architecture

The application follows this execution flow:

1. START: Receives a customer message.
2. Classify: An LLM identifies the customer's intent.
3. Conditional Routing: Directs the message to the appropriate node.
4. FAQ Node: Uses the FAQ agent and relevant tools to answer questions.
5. Order Node: Uses pricing and order-management tools to process bookings.
6. Other Node: Provides a predefined response for greetings or unrelated messages.
7. END: Returns the final response.

🔀 Workflow Diagram

             START
                |
                v
          Classify Intent
                |
                v
        Conditional Routing
          /      |      \
         /       |       \
        v        v        v
       FAQ     ORDER    OTHER
        |        |        |
        v        v        v
      Answer   Process   Direct
      Query     Order    Reply
         \       |       /
          \      |      /
                v
               END

🧠 Key Concepts Implemented

1. Intent Classification

Used Pydantic structured output with three possible intents:

- "faq"
- "order"
- "other"

2. State Management

Created a "BakeryState" using "TypedDict" to manage:

- Customer message
- Detected intent
- Generated reply

3. LangGraph Nodes

Implemented separate functions for classification, FAQ handling, order processing, and other messages.

4. Conditional Edges

Used conditional routing to direct customer messages based on the detected intent.

5. AI Agents and Tools

Integrated bakery tools into specialized agents:

- FAQ agent: "search_faq", "get_price", "is_open"
- Order agent: "get_price", "log_order"

6. Graph Visualization and Streaming

Visualized the workflow using Mermaid and monitored execution using LangGraph's streaming updates.

🧪 Testing and Results

Tested the workflow with different customer messages.

Customer Message| Detected Intent| Result
Do you deliver to my area?| FAQ| Delivery information returned
Book 2 eggless plum cakes for 24 Dec| Order| Order successfully saved
Good morning!| Other| Greeting response returned
Is the plum cake nut-free?| FAQ| FAQ agent handles the question

Testing Result: All three workflow branches were successfully tested.

📚 Learning Outcomes

Through this project, I gained practical experience with:

- Building structured AI workflows.
- Using LangGraph for stateful execution.
- Designing conditional routing systems.
- Integrating LLM-powered agents with tools.
- Managing workflow state and execution.
- Debugging and testing multi-branch AI applications.

🚀 Future Improvements

- Add human approval before confirming orders.
- Introduce persistent conversation memory.
- Improve FAQ retrieval accuracy.
- Add order-status tracking.
- Build a user-friendly chatbot interface.

▶️ How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Configure the Groq API key securely using Colab Secrets.
4. Execute the notebook cells in order.
5. Test the workflow using different customer messages.


👨‍💻 Project Information

Project: Sweet Crumbs Home Bakery – Intelligent Workflow System
Workshop: Agentic AI – Day 6
Topic: Workflows, Planning and LangGraph
Environment: Google Colab

---

This project was developed as part of a hands-on Agentic AI learning journey.