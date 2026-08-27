# Agentic AI Exam — Code to Memorize

> Goal: memorize the **skeleton**, not every prompt, key, comment, or model name.
> Replace all API keys with `YOUR_KEY`.

## 0. The universal skeleton

```text
IMPORTS
  ↓
MODEL / CLIENT
  ↓
STATE / INPUT / TOOLS
  ↓
FUNCTIONS / AGENTS / CHAIN
  ↓
WORKFLOW
  ↓
RUN / INVOKE / KICKOFF
```

---

# MODULE 1 — DESIGN PATTERNS

## 1. Agno + YFinance Stock Agent

```python
import os
from agno.agent import Agent
from agno.models.groq import Groq
from agno.tools.yfinance import YFinanceTools

os.environ["GROQ_API_KEY"] = "YOUR_KEY"

agent = Agent(
    model=Groq(id="MODEL"),
    tools=[
        YFinanceTools(
            enable_stock_price=True,
            enable_company_info=True,
            enable_analyst_recommendations=True,
            enable_company_news=True,
        )
    ],
    instructions=[
        "Use tables whenever possible.",
        "Generate a professional financial report.",
        "Include current stock price.",
        "Give a concise summary."
    ],
    markdown=True
)

agent.print_response(
    "Generate a detailed report on NVIDIA (NVDA)",
    stream=True
)
```

**Memorize:** `Agent + Model + Tools + Instructions + print_response`

---

## 2. Reflection Pattern

```python
from groq import Groq

client = Groq(api_key="YOUR_KEY")

answer = client.chat.completions.create(
    model="MODEL",
    messages=[{"role": "user", "content": question}]
)

first_response = answer.choices[0].message.content

reflection = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": f"Review and improve this answer:\n\n{first_response}"
    }]
)

print(reflection.choices[0].message.content)
```

**Memorize:** `Answer → Review → Improve`

---

## 3. Planning Pattern

```python
from groq import Groq

client = Groq(api_key="YOUR_KEY")

response = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": "Goal: ...\nCreate a detailed step-by-step plan."
    }]
)

print(response.choices[0].message.content)
```

**Memorize:** `Goal → Plan`

---

## 4. ReAct Pattern

```python
from groq import Groq

client = Groq(api_key="YOUR_KEY")

response = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": """
Question: What is 25 × 18?

Show:
Thought
Action
Observation
Final Answer
"""
    }]
)

print(response.choices[0].message.content)
```

**Memorize:** `Thought → Action → Observation → Final`

---

## 5. Multi-Agent Pattern

```python
from groq import Groq

client = Groq(api_key="YOUR_KEY")

researcher = client.chat.completions.create(
    model="MODEL",
    messages=[{"role": "user", "content": "Research Agent: Explain ..."}]
)

writer = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": f"Writer Agent:\nCreate a report from:\n{researcher.choices[0].message.content}"
    }]
)

reviewer = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": f"Reviewer Agent:\nImprove this report:\n{writer.choices[0].message.content}"
    }]
)

print(reviewer.choices[0].message.content)
```

**Memorize:** `Researcher → Writer → Reviewer`

---

## 6. ReWOO Pattern

```python
from groq import Groq

client = Groq(api_key="YOUR_KEY")

planner = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": f"You are a Planner Agent.\nTask: {user_query}\nCreate a step-by-step plan.\nDo NOT execute."
    }]
)

plan = planner.choices[0].message.content

executor = client.chat.completions.create(
    model="MODEL",
    messages=[{
        "role": "user",
        "content": f"Execute the following plan:\n\n{plan}\n\nGenerate the final report."
    }]
)

result = executor.choices[0].message.content
print(result)
```

**Memorize:** `Plan first → Execute later`

---

# MODULE 2 — LANGCHAIN

## 7. LangChain WITHOUT LCEL

```python
from langchain_groq import ChatGroq

llm = ChatGroq(model="MODEL")

topic = "Artificial Intelligence"
prompt = f"Explain {topic} in simple language for beginners."

response = llm.invoke(prompt)
print(response.content)
```

**Memorize:** `Prompt → LLM → invoke`

---

## 8. LangChain WITH LCEL

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_groq import ChatGroq

prompt = ChatPromptTemplate.from_template(
    "Explain {topic} in simple language for beginners."
)

model = ChatGroq(model="MODEL")
parser = StrOutputParser()

chain = prompt | model | parser

response = chain.invoke({"topic": "Artificial Intelligence"})
print(response)
```

**MOST IMPORTANT LINE:**

```python
chain = prompt | model | parser
```

---

## 9. PDF Loader + LCEL

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_groq import ChatGroq

loader = PyPDFLoader("PDF_URL")
documents = loader.load()

context = "\n\n".join(doc.page_content for doc in documents[:3])

prompt = PromptTemplate(
    template="""
Use the following context to answer:

Context:
{context}

Question:
{question}
""",
    input_variables=["context", "question"]
)

llm = ChatGroq(model="MODEL")
parser = StrOutputParser()
chain = prompt | llm | parser

response = chain.invoke({
    "context": context,
    "question": "What is RAG?"
})

print(response)
```

**Memorize:** `PDF → documents → context → prompt → LLM → parser`

---

## 10. LangServe

```python
from fastapi import FastAPI
from langserve import add_routes
from langchain_groq import ChatGroq
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
import uvicorn

app = FastAPI()

llm = ChatGroq(model="MODEL")
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are an assistant"),
    ("user", "{question}")
])

chain = prompt | llm | StrOutputParser()

add_routes(app, chain, path="/chat")

uvicorn.run(app, host="localhost", port=8000)
```

**Memorize:** `FastAPI → Chain → add_routes → Uvicorn`

---

## 11. Self-Correcting Coding Assistant

```python
def clean_code(code):
    return code.replace("```python", "").replace("```", "").strip()


def run_python_code(code):
    # execute code and return success/output or error
    with open("example.py", "w", encoding="utf-8") as file:
    	file.write(cod)
    
	result = subprocess.run(
        ["python ","expample.py"],
        text = True,
        capture_output = True,
        timeout = 10s
           )
	if 0 == result.returncode:
        return True, result.stdout
    else:
        return False, result.stderr

def self_correcting_coding_assistant(task, max_attempts=3):
    code = clean_code(code_chain.invoke({"task": task}))

    for attempt in range(max_attempts):
        success, output = run_python_code(code)

        if success:
            return code

        code = clean_code(
            fix_chain.invoke({
                "task": task,
                "code": code,
                "error": output
            })
        )

    return code
```

**Memorize:** `Generate → Run → Error → Fix → Retry`

---

# MODULE 2 — LANGGRAPH

## 12. Generic LangGraph Workflow

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    input: str
    result: str


def node1(state):
    return {"result": "some result"}


def node2(state):
    return {"result": "final result"}


graph = StateGraph(State)

graph.add_node("node1", node1)
graph.add_node("node2", node2)

graph.add_edge(START, "node1")
graph.add_edge("node1", "node2")
graph.add_edge("node2", END)

app = graph.compile()
result = app.invoke({"input": "something"})
print(result["result"])
```

**Memorize:** `State → Nodes → Edges → Compile → Invoke`

---

## 13. Multi-Agent LangGraph

```python
class AgentState(TypedDict):
    topic: str
    research: str
    analysis: str
    final_report: str


def research_agent(state):
    response = llm.invoke(f"Collect key points about: {state['topic']}")
    return {"research": response.content}


def analysis_agent(state):
    response = llm.invoke(f"Analyze:\n{state['research']}")
    return {"analysis": response.content}


def writer_agent(state):
    response = llm.invoke(f"Write report:\n{state['analysis']}")
    return {"final_report": response.content}

workflow = StateGraph(AgentState)
workflow.add_node("Research_Agent", research_agent)
workflow.add_node("Analysis_Agent", analysis_agent)
workflow.add_node("Writer_Agent", writer_agent)

workflow.set_entry_point("Research_Agent")
workflow.add_edge("Research_Agent", "Analysis_Agent")
workflow.add_edge("Analysis_Agent", "Writer_Agent")
workflow.add_edge("Writer_Agent", END)

app = workflow.compile()
result = app.invoke({"topic": "Agentic AI"})
print(result["final_report"])
```

**Memorize:** `Research → Analysis → Writer`

---

## 14. Conditional LangGraph — Customer Support

```python
class ChatState(TypedDict):
    query: str
    category: str
    response: str


def router_agent(state):
    # classify query as faq / order / complaint
    return {"category": "faq"}


def faq_agent(state):
    return {"response": "FAQ answer"}


def order_agent(state):
    return {"response": "Order answer"}


def complaint_agent(state):
    return {"response": "Complaint answer"}


def route(state):
    if state["category"] == "order":
        return "Order_Agent"
    elif state["category"] == "complaint":
        return "Complaint_Agent"
    return "FAQ_Agent"

workflow = StateGraph(ChatState)
workflow.add_node("Router_Agent", router_agent)
workflow.add_node("FAQ_Agent", faq_agent)
workflow.add_node("Order_Agent", order_agent)
workflow.add_node("Complaint_Agent", complaint_agent)

workflow.set_entry_point("Router_Agent")

workflow.add_conditional_edges(
    "Router_Agent",
    route,
    {
        "FAQ_Agent": "FAQ_Agent",
        "Order_Agent": "Order_Agent",
        "Complaint_Agent": "Complaint_Agent"
    }
)

workflow.add_edge("FAQ_Agent", END)
workflow.add_edge("Order_Agent", END)
workflow.add_edge("Complaint_Agent", END)

app = workflow.compile()
```

**KEY LINE:** `workflow.add_conditional_edges(...)`

---

## 15. Agentic RAG with LangGraph

```python
from langchain_core.documents import Document
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_community.vectorstores import FAISS

# Documents → embeddings → vector DB → retriever
docs = [
    Document(page_content="Traditional RAG retrieves documents."),
    Document(page_content="Agentic RAG evaluates retrieval and can rewrite queries.")
]

embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

vectorstore = FAISS.from_documents(docs, embeddings)
retriever = vectorstore.as_retriever(search_kwargs={"k": 2})

class AgentState(TypedDict):
    question: str
    documents: list
    answer: str
    decision: str


def retrieve(state):
    docs = retriever.invoke(state["question"])
    return {"documents": docs}


def grade_documents(state):
    # LLM decides whether retrieved docs are useful
    return {"decision": "YES"}


def rewrite_query(state):
    response = llm.invoke(f"Rewrite: {state['question']}")
    return {"question": response.content}


def generate_answer(state):
    # Generate answer from documents
    return {"answer": "final answer"}


def route_decision(state):
    return "answer" if "YES" in state["decision"] else "rewrite"


graph = StateGraph(AgentState)
graph.add_node("retrieve", retrieve)
graph.add_node("grade", grade_documents)
graph.add_node("rewrite", rewrite_query)
graph.add_node("answer", generate_answer)

graph.set_entry_point("retrieve")
graph.add_edge("retrieve", "grade")
graph.add_conditional_edges(
    "grade",
    route_decision,
    {"answer": "answer", "rewrite": "rewrite"}
)
graph.add_edge("rewrite", "retrieve")
graph.add_edge("answer", END)

app = graph.compile()
```

**Memorize:** `Retrieve → Grade → Answer OR Rewrite → Retrieve`

---

# MODULE 3 — DATA / RAG AGENTS

## 16. LlamaIndex Sales Analyzer

```python
import pandas as pd
from llama_index.core import Document, VectorStoreIndex, Settings
from llama_index.core.embeddings import MockEmbedding
from llama_index.llms.openai_like import OpenAILike

Settings.llm = OpenAILike(
    model="MODEL",
    api_base="https://api.groq.com/openai/v1",
    api_key="YOUR_KEY",
    is_chat_model=True
)

Settings.embed_model = MockEmbedding(embed_dim=384)

sales_df = pd.DataFrame({
    "Month": ["Jan", "Feb", "Mar"],
    "Product": ["Laptop", "Mobile", "Tablet"],
    "Revenue": [50000, 40000, 25000]
})

document = Document(text=f"Sales Report:\n{sales_df.to_string(index=False)}")
index = VectorStoreIndex.from_documents([document])
query_engine = index.as_query_engine()

response = query_engine.query(
    "Which product generated highest revenue?"
)
print(response)
```

**Memorize:** `Document → Index → QueryEngine → query()`

---

## 17. Phidata Data Analysis Agent

```python
import pandas as pd
from phi.agent import Agent
from phi.model.groq import Groq

df = pd.DataFrame({
    "Product": ["Laptop", "Mobile", "Tablet"],
    "Revenue": [50000, 40000, 25000]
})

data_agent = Agent(
    name="Data Analysis Agent",
    model=Groq(id="MODEL"),
    instructions=[
        "Analyze the sales data.",
        "Show calculations.",
        "Give business insights."
    ],
    markdown=True
)

response = data_agent.run(
    df.to_string(index=False)
)
print(response.content)
```

**Memorize:** `Agent + Model + Instructions + run()`

---

## 18. Cohere RAG + Reranking

```python
import cohere
import numpy as np

co = cohere.ClientV2(api_key="YOUR_KEY")

documents = [
    "EV market is growing.",
    "Charging infrastructure is a challenge.",
    "Battery cost is a challenge."
]

doc_embed_response = co.embed(
    model="embed-v4.0",
    texts=documents,
    input_type="search_document",
    embedding_types=["float"]
)

doc_embeddings = np.array(doc_embed_response.embeddings.float)


def cosine_similarity(a, b):
    return np.dot(a, b) / (
        np.linalg.norm(a) * np.linalg.norm(b)
    )


def retrieve_documents(query, top_k=5):
    response = co.embed(
        model="embed-v4.0",
        texts=[query],
        input_type="search_query",
        embedding_types=["float"]
    )

    query_embedding = np.array(response.embeddings.float[0])

    scores = [
        cosine_similarity(query_embedding, doc_embedding)
        for doc_embedding in doc_embeddings
    ]

    ranked = sorted(
        zip(documents, scores),
        key=lambda x: x[1],
        reverse=True
    )

    return ranked[:top_k]


def rerank_documents(query, retrieved_docs, top_n=3):
    docs_only = [doc for doc, score in retrieved_docs]

    rerank_response = co.rerank(
        model="rerank-v3.5",
        query=query,
        documents=docs_only,
        top_n=top_n
    )

    return [
        docs_only[result.index]
        for result in rerank_response.results
    ]
```

**Memorize:** `Embed → Retrieve → Rerank → Chat`

---

# MODULE 4 — CREWAI / AUTOGEN / REST

## 19. CrewAI Stock Analysis

```python
from crewai import Agent, Task, Crew, Process, LLM

llm = LLM(model="MODEL", api_key="YOUR_KEY")

analyst = Agent(
    role="Stock Analyst",
    goal="Analyze stock data",
    backstory="You are a financial analyst.",
    llm=llm
)

writer = Agent(
    role="Report Writer",
    goal="Write a stock report",
    backstory="You write financial reports.",
    llm=llm
)

analysis_task = Task(
    description="Analyze stock data.",
    expected_output="Short analysis.",
    agent=analyst
)

report_task = Task(
    description="Write final report.",
    expected_output="Structured report.",
    agent=writer
)

crew = Crew(
    agents=[analyst, writer],
    tasks=[analysis_task, report_task],
    process=Process.sequential
)

result = crew.kickoff()
print(result)
```

**Memorize:** `Agents → Tasks → Crew → Process → Kickoff`

---

## 20. AutoGen — Assistant + User Proxy

```python
from autogen import AssistantAgent, UserProxyAgent

llm_config = {
    "config_list": [{
        "model": "MODEL",
        "api_key": "YOUR_KEY",
        "base_url": "https://api.groq.com/openai/v1"
    }]
}

assistant = AssistantAgent(
    name="assistant",
    llm_config=llm_config
)

user_proxy = UserProxyAgent(
    name="user_proxy",
    human_input_mode="NEVER",
    code_execution_config={
        "work_dir": "coding",
        "use_docker": False
    }
)

user_proxy.initiate_chat(
    assistant,
    message="Tell me a joke."
)
```

**Memorize:** `AssistantAgent + UserProxyAgent → initiate_chat()`

---

## 21. AutoGen Research Agent

```python
research_agent = AssistantAgent(
    name="Research_Agent",
    system_message="""
You are an AI Research Agent.
Study the topic, identify important concepts,
discuss applications, advantages and limitations,
and produce a clear research report.
""",
    llm_config=llm_config
)

user_proxy.initiate_chat(
    research_agent,
    message="Research Generative AI in Healthcare."
)
```

**Shortcut:** same AutoGen skeleton; only `system_message` and the user `message` change.

---

## 22. REST API

```python
import requests

def get_joke():
    url = "https://official-joke-api.appspot.com/random_joke"
    response = requests.get(url)
    joke = response.json()
    print(joke["setup"])
    print(joke["punchline"])

get_joke()
```

**Memorize:** `URL → requests.get() → response.json() → data["field"]`

---

# MODULE 5 — LANGSMITH

## 23. LangSmith Observability

```python
import os
from langchain_groq import ChatGroq

os.environ["GROQ_API_KEY"] = "YOUR_GROQ_API_KEY"
os.environ["LANGSMITH_API_KEY"] = "YOUR_LANGSMITH_API_KEY"
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "AI-Observability-Demo"

llm = ChatGroq(model="MODEL")

response = llm.invoke(
    "Explain Artificial Intelligence in two sentences."
)

print(response.content)
```

**KEY LINE:** `LANGSMITH_TRACING = "true"`
