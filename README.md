Chat with Your Knowledge Base: Building a Powerful RAG Chatbot 🏥💬

Chat with Your Knowledge Base is a chatbot that answers questions using a collection of documents or reviews. It leverages retrieval-augmented generation (RAG) to find the most relevant information and generate accurate answers.

Features ✅

Converts documents or reviews into embeddings using Google Gemini Embeddings.

Stores embeddings in ChromaDB for fast similarity search.

Uses LangChain to create a pipeline for retrieving context and generating responses.

Interactive chat interface built with Gradio.

Can answer questions based on the content of your knowledge base accurately.

How It Works ⚡

Load reviews or documents from a CSV file.

Convert the text into vector embeddings.

Store embeddings in a persistent Chroma vector database.

Use a LangChain retriever to fetch relevant content for user queries.

Generate responses using Google Gemini Chat model.

Interact through a Gradio chat interface.

Installation 💻
!pip install langchain langchain-chroma langchain-google-genai gradio

Usage 🛠

Run the notebook to create the vector database from your CSV file.

Start the Gradio interface to chat with the bot:

interface.launch(debug=True)


Ask questions and get detailed answers from your knowledge base.

Technologies Used 🧰

LangChain – For building the retrieval and chat pipeline.

Google Gemini – For embeddings and chat model.

ChromaDB – For storing and searching vectors efficiently.

Gradio – For building an interactive chatbot interface.
