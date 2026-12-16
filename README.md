## Enterprise Multi AI Agent
A multi-agent system with a Router which decides the agent.
It can answer queries using PDF documents, web search, and SQL databases.
## Features
- Router Agent-decides which agent to use
- PDF Agent-answers from your pdf documents
- WEB Agent-answers from internet search
- SQL Agent- answers from database
## Project structure
```
multi-agent\
-documents/    # Put your pdf/txt/docx here
 -src/
    __init__.py
    agents.py
    graph.py
    ingest.py
    logger.py
    state.py
    tools.py
.dockerignore   
.env
.gitignore
app.py
docker-compose.yml
Dockerfile
README.md
requirements.txt 
```   

## Tech stack
### Language
Python

### Tools
Docker
Git/GitHub

### Frameworks/Libraries
LangChain
LangGraph
FastAPI
ChromaDB
Groq(llama-3.3-70b-versatile)
 

 ## How to Run
 1. install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
2. Create `.env` file:
```env   
  TAVILY_API_KEY=your_key_here
  GROQ_API_KEY=your_key_here
  DATABASE_URL=your_database_url
  DB_HOST=your db host
  DB_PORT=5432
  DB_USER=postgres
  DATABASE=postgres
  DB_PASSWORD=your password
  REDIS_URL=redis://localhost:6379/0
  ```
3. place your PDF,DOCX and TXT files inside the 'documents/' folder    
4.ingest documents into chromaDB:
  'python -m src.ingest'
5.Run FastAPI:
  'uvicorn app:app'
6.Run with Docker:
   docker compose up --build  

## API Usage
run the server and open:
(http://localhost:8000/docs)
test your ai agent using the swagger ui