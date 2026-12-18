# Enterprise Multi AI Agent
A multi-agent system with a Router which decides the agent.
It can answer queries using PDF documents, web search, and SQL databases.
## Features
- Router Agent-decides which agent to use
- PDF Agent-answers from your pdf documents
- WEB Agent-answers from internet search
- SQL Agent- answers from database

## Architecture
  ```mermaid
flowerchart TD  
A [User question] --> B[FastAPI /chat]
B --> C{Router}
C -->|documents| D [PDF Agent]
C -->|database| E [SQL Agent]
C -->|real -time info| F [Web Agent]
D -->G[(ChromaDB)]
E -->H[(PostgreSQL)]
F -->I[(Tavily)]
```
## Project structure
```
multi-agent\
-documents/    # Put your pdf/txt/docx here
-screenshots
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
Groq(openai/gpt-oss-120b)
 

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
  DB_NAME=postgres
  DB_PASSWORD=your password
```
3. place your PDF,DOCX and TXT files inside the 'documents/' folder    
4. ingest documents into chromaDB:
  'python -m src.ingest'
5.Run FastAPI:
  'uvicorn app:app'
6.Run with Docker:
   docker compose up --build  

## API Usage
run the server and open:
(http://localhost:8000/docs)
test your ai agent using the swagger ui

## screenshots
### PDF Agent
![PDF Agent](screenshots/PDF.png)
### SQL Agent
![SQL agent](screenshots/SQL.png)
### WEB agent
![Web Agent](screenshots/WEB.png)