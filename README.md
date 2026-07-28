# NewsGenie---Agentic-AI-news-assistant-
An AI-powered news and information assistant that unifies real-time news delivery and general question-answering in a single conversational interface, built using a LangGraph-based agentic workflow.

**Overview**

NewsGenie goes beyond a simple chatbot. It uses an agentic workflow to intelligently classify every incoming message and route it through entirely different processing logic depending on what the user actually needs — real-time news or a general answer.

It remembers what it told you earlier in the conversation, can elaborate on specific articles you reference, and handles API failures gracefully without crashing or giving broken responses.

**The Problem**

Most news tools just show you headlines. Most AI assistants can't get you real-time information. NewsGenie combines both — a conversational assistant that can fetch live news, answer follow-up questions about specific articles, and handle general queries, all in one interface without the user needing to switch tools.

**How It Works**

User Message → Query Classification → News Path OR General Path → Response

Every incoming message is first passed to a classify_query node which uses the LLM to label it as either:

"news" — user is asking for headlines, updates, or wants to elaborate on a previously fetched article
"general" — any other question, including follow-ups on a general answer

This classification determines which downstream node handles the request, so news and general queries are processed through entirely different logic paths.

**Key Features
Conversation Memory**

The application maintains two forms of memory across turns stored in Streamlit's session state:

Conversation history — a running list of past messages so follow-up questions like "can you elaborate on that?" are interpreted with full context
Last fetched articles — actual article data (title, source, description, URL) kept separately from display text so users can reference specific articles by keyword or position ("the fourth one", "the one about Tesla")

**Real-Time News Integration**

News is retrieved from the GNews API based on a category selected in the Streamlit sidebar — technology, business, sports, health, science, or entertainment. Each response is supplemented with 1-2 links from an independent DuckDuckGo web search.

**Intelligent Article Reference Resolution**

When a user references a previously shown article ("tell me more about the second one"), the system resolves the reference using:

Keyword overlap with stored article titles
Positional and ordinal references ("first", "4th", "number 2")

This allows natural follow-up conversations about specific news items rather than requiring users to repeat themselves.

**Robust Error Handling**

The Scenario:
1. Missing API key at startup
2. News API call fails or times out
3. News API returns error payload
4. No articles found for category
5. Web search tool unavailable	               
6. Unexpected graph execution error

The Handling: 
1. Raises a clear configuration error before any user interaction
2. 3Returns friendly error message, does not crash
3. Surfaces real error message to user
4. Returns explicit "no news found" message
5. Returns empty list gracefully, rest of response still renders
6. Displays inline warning in chat, session continues

**Tech Stack**

Tools:
Python- Core language
LangGraph- Agentic workflow orchestration
OpenAI LLM- Query classification and general answers
GNews API- Real-time categorised news headlines
DuckDuckGo Search- Supplementary web search (no API key required)
LangChain- LLM integration
Streamlit- Conversational web interface and session state


**Why LangGraph?**
A standard single-call LLM approach would treat every message the same way. LangGraph enables a stateful multi-node workflow where:

Different types of queries follow different processing paths
State is shared and updated across nodes
The workflow can be extended with new nodes and branches easily
Errors in one node don't crash the entire system

This is the architecture pattern used in production agentic AI systems.

**Setup and Installation**

#Clone the repository
git clone https://github.com/yourusername/newsgenie-ai.git
cd newsgenie-ai
#Install dependencies
pip install -r requirements.txt
#Set your API keys
export OPENAI_API_KEY="your-openai-key"
export NEWS_API_KEY="your-gnews-api-key"
#Run the application
streamlit run app.py

**Requirements**

langchain
langchain-openai
langgraph
openai
streamlit
requests
duckduckgo-search

**Sample Interactions**

News query:
"What's happening in technology today?"
Follow-up reference:
"Tell me more about the third article"
Category switch:
"Show me health news instead"
General query:
"What is the difference between RAG and fine-tuning?"
Context-aware follow-up:
"Can you elaborate on each of those points?"

**What I Learned**

How LangGraph enables stateful multi-node agentic workflows beyond simple single-call LLM interactions,
The importance of query classification in routing different types of user intent through appropriate processing paths,
How to maintain conversation context and article references across turns without losing state,
How to combine multiple data sources (structured API + web search) into a single coherent response,
Designing robust fallback mechanisms so API failures degrade gracefully rather than breaking the user experience,
The difference between an AI chatbot and an AI agent — agents make decisions about what to do next, chatbots just respond.
