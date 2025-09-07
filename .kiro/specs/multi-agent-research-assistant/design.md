# Design Document

## Overview

The Multi-Agent Research Assistant is architected as a modern full-stack application with a Next.js frontend and Python FastAPI backend. The system employs a microservices-inspired approach with specialized AI agents coordinated through LangGraph workflows. The architecture prioritizes scalability, real-time interaction, and intelligent document processing.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Frontend (Next.js)"
        UI[User Interface]
        WS[WebSocket Client]
        API_CLIENT[API Client]
    end
    
    subgraph "Backend (FastAPI)"
        GATEWAY[API Gateway]
        ORCHESTRATOR[Agent Orchestrator]
        
        subgraph "Agents"
            RESEARCH[Research Agent]
            TEACHING[Teaching Agent]
            QA[QA Agent]
            CONCEPT[Concept Map Agent]
        end
        
        subgraph "Services"
            PDF_SVC[PDF Service]
            VECTOR_SVC[Vector Service]
            LLM_SVC[LLM Service]
            AUTH_SVC[Auth Service]
        end
    end
    
    subgraph "Data Layer"
        POSTGRES[(PostgreSQL)]
        VECTOR_DB[(Vector DB)]
        REDIS[(Redis Cache)]
        STORAGE[File Storage]
    end
    
    UI --> API_CLIENT
    UI --> WS
    API_CLIENT --> GATEWAY
    WS --> GATEWAY
    GATEWAY --> ORCHESTRATOR
    ORCHESTRATOR --> RESEARCH
    ORCHESTRATOR --> TEACHING
    ORCHESTRATOR --> QA
    ORCHESTRATOR --> CONCEPT
    
    RESEARCH --> VECTOR_SVC
    TEACHING --> LLM_SVC
    QA --> LLM_SVC
    CONCEPT --> LLM_SVC
    
    PDF_SVC --> STORAGE
    VECTOR_SVC --> VECTOR_DB
    AUTH_SVC --> POSTGRES
    GATEWAY --> REDIS
```

### Technology Stack

**Frontend:**
- Next.js 14 with App Router for modern React development
- Zustand for lightweight state management
- TanStack Query for server state and caching
- Socket.io for real-time communication
- React Flow for interactive concept mapping
- Tailwind CSS + shadcn/ui for consistent design system

**Backend:**
- FastAPI for high-performance async API development
- LangGraph for agent orchestration and workflow management
- SQLAlchemy with PostgreSQL for relational data
- FAISS/Pinecone for vector similarity search
- Redis for session management and caching
- WebSocket support for real-time features

## Components and Interfaces

### Frontend Components

#### 1. Document Upload Interface
```typescript
interface DocumentUploadProps {
  onUploadComplete: (document: Document) => void;
  maxFileSize: number;
  acceptedTypes: string[];
}

interface UploadProgress {
  fileName: string;
  progress: number;
  status: 'uploading' | 'processing' | 'complete' | 'error';
}
```

**Features:**
- Drag-and-drop file handling with visual feedback
- Progress tracking with real-time status updates
- File validation (type, size, format)
- Batch upload support for multiple documents
- Preview generation with metadata extraction

#### 2. Chat Interface
```typescript
interface ChatMessage {
  id: string;
  type: 'user' | 'agent';
  content: string;
  timestamp: Date;
  sources?: DocumentSource[];
  agentType?: 'research' | 'teaching' | 'qa' | 'concept';
}

interface ChatSession {
  id: string;
  documentId: string;
  messages: ChatMessage[];
  isActive: boolean;
}
```

**Features:**
- Real-time message streaming with typing indicators
- Source citation display with document highlighting
- Agent status indicators showing current processing stage
- Message history with infinite scroll and search
- Rich text rendering for formatted responses

#### 3. Concept Map Visualization
```typescript
interface ConceptNode {
  id: string;
  label: string;
  type: 'concept' | 'entity' | 'relationship';
  position: { x: number; y: number };
  data: {
    description: string;
    sources: DocumentSource[];
    connections: string[];
  };
}

interface ConceptMap {
  nodes: ConceptNode[];
  edges: ConceptEdge[];
  metadata: {
    documentId: string;
    generatedAt: Date;
    version: number;
  };
}
```

**Features:**
- Interactive graph with zoom, pan, and selection
- Node expansion/collapse with lazy loading
- Search and filtering capabilities
- Export functionality (PNG, SVG, PDF)
- Collaborative editing with real-time updates

### Backend Services

#### 1. Agent Orchestrator (LangGraph)
```python
from langgraph import StateGraph
from typing import Dict, Any, List

class AgentState:
    user_query: str
    document_context: List[str]
    agent_responses: Dict[str, Any]
    current_step: str
    conversation_history: List[Dict]
    routing_decision: str

def create_orchestration_workflow():
    workflow = StateGraph(AgentState)
    
    # Agent nodes
    workflow.add_node("analyze_query", analyze_user_intent)
    workflow.add_node("research", research_agent_handler)
    workflow.add_node("teaching", teaching_agent_handler)
    workflow.add_node("qa", qa_agent_handler)
    workflow.add_node("concept_mapping", concept_agent_handler)
    workflow.add_node("synthesize", synthesize_responses)
    
    # Routing logic
    workflow.add_conditional_edges(
        "analyze_query",
        route_to_agents,
        {
            "research_only": "research",
            "teaching_focus": "teaching", 
            "direct_qa": "qa",
            "concept_generation": "concept_mapping",
            "multi_agent": "research"
        }
    )
    
    return workflow.compile()
```

#### 2. Document Processing Pipeline
```python
class DocumentProcessor:
    def __init__(self, pdf_service, vector_service):
        self.pdf_service = pdf_service
        self.vector_service = vector_service
    
    async def process_document(self, file_path: str, user_id: str):
        # Extract text and metadata
        content = await self.pdf_service.extract_text(file_path)
        metadata = await self.pdf_service.extract_metadata(file_path)
        
        # Chunk content for processing
        chunks = self.chunk_content(content)
        
        # Generate embeddings
        embeddings = await self.vector_service.generate_embeddings(chunks)
        
        # Store in vector database
        await self.vector_service.store_embeddings(
            embeddings, chunks, metadata, user_id
        )
        
        return ProcessingResult(status="complete", chunks_count=len(chunks))
```

#### 3. Real-time Communication Handler
```python
class ChatWebSocketManager:
    def __init__(self):
        self.active_connections: Dict[str, WebSocket] = {}
        self.session_agents: Dict[str, AgentOrchestrator] = {}
    
    async def handle_message(self, session_id: str, message: str):
        # Get or create agent orchestrator for session
        orchestrator = self.get_session_orchestrator(session_id)
        
        # Stream agent responses in real-time
        async for response_chunk in orchestrator.process_query(message):
            await self.send_to_client(session_id, response_chunk)
```

## Data Models

### Database Schema Design

#### Core Entities
```sql
-- Users and Authentication
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    last_login TIMESTAMP,
    preferences JSONB DEFAULT '{}'
);

-- Documents with processing metadata
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    filename VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_size INTEGER NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    upload_date TIMESTAMP DEFAULT NOW(),
    processing_status VARCHAR(50) DEFAULT 'pending',
    processing_metadata JSONB DEFAULT '{}',
    content_hash VARCHAR(64) UNIQUE -- For deduplication
);

-- Document chunks for vector storage
CREATE TABLE document_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    chunk_text TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    page_number INTEGER,
    start_char INTEGER,
    end_char INTEGER,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Chat sessions with document context
CREATE TABLE chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    title VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    last_activity TIMESTAMP DEFAULT NOW(),
    session_metadata JSONB DEFAULT '{}'
);

-- Chat messages with agent attribution
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES chat_sessions(id) ON DELETE CASCADE,
    message_type VARCHAR(20) NOT NULL CHECK (message_type IN ('user', 'agent')),
    content TEXT NOT NULL,
    agent_type VARCHAR(50), -- 'research', 'teaching', 'qa', 'concept'
    sources JSONB DEFAULT '[]', -- Referenced document chunks
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Concept maps with versioning
CREATE TABLE concept_maps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255),
    map_data JSONB NOT NULL, -- Nodes and edges
    version INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Vector Database Schema
```python
# FAISS/Pinecone vector storage structure
class VectorMetadata:
    document_id: str
    chunk_id: str
    user_id: str
    page_number: int
    chunk_index: int
    content_type: str  # 'text', 'table', 'figure'
    semantic_tags: List[str]
```

## Error Handling

### Frontend Error Boundaries
```typescript
class ChatErrorBoundary extends React.Component {
  handleError(error: Error, errorInfo: ErrorInfo) {
    // Log error to monitoring service
    logger.error('Chat component error', { error, errorInfo });
    
    // Show user-friendly error message
    this.setState({ hasError: true, errorMessage: 'Chat temporarily unavailable' });
  }
}
```

### Backend Error Handling Strategy
```python
class APIErrorHandler:
    @staticmethod
    async def handle_agent_error(error: Exception, context: Dict):
        if isinstance(error, LLMRateLimitError):
            return ErrorResponse(
                code="RATE_LIMIT_EXCEEDED",
                message="Please wait before sending another message",
                retry_after=60
            )
        elif isinstance(error, DocumentProcessingError):
            return ErrorResponse(
                code="PROCESSING_FAILED", 
                message="Unable to process document",
                details=str(error)
            )
        else:
            # Log unexpected errors
            logger.exception("Unexpected agent error", extra=context)
            return ErrorResponse(
                code="INTERNAL_ERROR",
                message="An unexpected error occurred"
            )
```

### Graceful Degradation
- **Agent Failures:** If one agent fails, others continue processing
- **Vector Search Issues:** Fallback to keyword search
- **WebSocket Disconnection:** Automatic reconnection with state recovery
- **File Processing Errors:** Partial processing with user notification

## Testing Strategy

### Frontend Testing Approach
```typescript
// Component testing with React Testing Library
describe('ChatInterface', () => {
  test('sends message and displays response', async () => {
    const mockWebSocket = new MockWebSocket();
    render(<ChatInterface websocket={mockWebSocket} />);
    
    const input = screen.getByPlaceholderText('Ask a question...');
    fireEvent.change(input, { target: { value: 'What is this document about?' } });
    fireEvent.click(screen.getByText('Send'));
    
    expect(mockWebSocket.send).toHaveBeenCalledWith(
      expect.objectContaining({ message: 'What is this document about?' })
    );
  });
});

// Integration testing for real-time features
describe('WebSocket Integration', () => {
  test('handles agent responses correctly', async () => {
    const { websocket, component } = setupWebSocketTest();
    
    websocket.simulateMessage({
      type: 'agent_response',
      agent: 'research',
      content: 'Based on the document...'
    });
    
    await waitFor(() => {
      expect(screen.getByText('Based on the document...')).toBeInTheDocument();
    });
  });
});
```

### Backend Testing Strategy
```python
# Agent workflow testing
@pytest.mark.asyncio
async def test_agent_orchestration():
    orchestrator = AgentOrchestrator()
    
    # Mock document context
    context = DocumentContext(
        document_id="test-doc",
        chunks=["Sample content chunk 1", "Sample content chunk 2"]
    )
    
    # Test query routing
    result = await orchestrator.process_query(
        "Explain the main concepts in this document",
        context
    )
    
    assert result.agent_used == "teaching"
    assert "main concepts" in result.response.lower()
    assert len(result.sources) > 0

# Vector search testing
def test_semantic_search():
    vector_service = VectorService()
    
    # Test similarity search
    results = vector_service.search(
        query="machine learning algorithms",
        document_id="test-doc",
        top_k=5
    )
    
    assert len(results) <= 5
    assert all(result.similarity_score > 0.7 for result in results)
```

### End-to-End Testing
- **Document Upload Flow:** Complete PDF processing pipeline
- **Multi-Agent Conversations:** Full chat interactions with all agent types
- **Concept Map Generation:** Document analysis to visualization
- **Real-time Features:** WebSocket communication under load
- **Authentication Flow:** Registration, login, and session management

### Performance Testing
- **Load Testing:** Concurrent user sessions and document processing
- **Vector Search Performance:** Query response times with large document sets
- **Memory Usage:** Agent orchestration and document chunking efficiency
- **WebSocket Scalability:** Real-time connection limits and message throughput