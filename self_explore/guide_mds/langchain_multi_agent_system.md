# LangChain Multi-Agent System Architecture

## 🌳 System Overview
```
Multi-Agent System with LangChain + Google Generative AI
├── Core Model: gemini-2.5-flash
├── Framework: LangChain
└── Pattern: Coordinator + Specialized Handlers
```

## 🧠 Core Components Mind Map

### 1. 🤖 Language Model Setup
```
LLM Initialization
├── Model: ChatGoogleGenerativeAI
│   ├── Version: gemini-2.5-flash
│   ├── Temperature: 0 (deterministic)
│   └── API Key: GOOGLE_API_KEY
└── Error Handling
    ├── Try-Catch Block
    └── Fallback: llm = None
```

### 2. 🎯 Sub-Agent Handlers
```
Specialized Handlers
├── 📅 booking_handler(request: str)
│   ├── Purpose: Flight/Hotel bookings
│   ├── Output: Simulated booking action
│   └── Pattern: Print delegation + Return result
│
├── ℹ️ info_handler(request: str)
│   ├── Purpose: General information queries
│   ├── Output: Simulated information retrieval
│   └── Pattern: Print delegation + Return result
│
└── ❓ unclear_handler(request: str)
    ├── Purpose: Ambiguous/unclear requests
    ├── Output: Request clarification
    └── Pattern: Return clarification message
```

### 3. 🎛️ Coordinator Router System
```
coordinator_router_chain
├── 📝 ChatPromptTemplate
│   ├── System Message:
│   │   ├── "booker" → Booking requests
│   │   ├── "info" → Information requests
│   │   └── "unclear" → Ambiguous requests
│   └── User Message: "{request}"
│
├── 🔗 Chain Components
│   ├── coordinator_router_prompt
│   ├── │ (pipe)
│   ├── llm
│   ├── │ (pipe)
│   └── StrOutputParser()
│
└── 🎯 Output: Single keyword decision
```

### 4. 🌿 RunnableBranch Logic
```
Request Routing Logic
├── Branch 1: route == "booker"
│   └── Execute: booking_handler
│
├── Branch 2: route == "info"
│   └── Execute: info_handler
│
├── Branch 3: route == "unclear"
│   └── Execute: unclear_handler
│
└── Default: unclear_handler (fallback)
```

### 5. 🏗️ coordinator_agent Architecture
```
Main Coordinator Agent
├── Input Processing
│   ├── RunnablePassthrough.assign()
│   └── route = coordinator_router_chain
│
├── Request Delegation
│   ├── RunnableBranch
│   ├── Condition Checking
│   └── Handler Selection
│
└── Output Processing
    ├── Handler Execution
    └── StrOutputParser()
```

## 🔄 Data Flow Diagram

```
User Request
    ↓
coordinator_agent
    ↓
coordinator_router_chain
    ↓
LLM Analysis (gemini-2.5-flash)
    ↓
Route Decision ("booker"/"info"/"unclear")
    ↓
RunnableBranch
    ↓
┌─────────────────┬─────────────────┬─────────────────┐
│  booking_handler │  info_handler   │ unclear_handler │
└─────────────────┴─────────────────┴─────────────────┘
    ↓
Final Response
```

## 🛠️ Technical Implementation Details

### Chain Composition Pattern
```
LangChain Runnable Chain
├── RunnablePassthrough.assign()
│   └── Adds 'route' field to input
├── RunnableBranch()
│   └── Conditional execution based on route
└── StrOutputParser()
    └── Extracts final string output
```

### Error Handling Strategy
```
Robustness Measures
├── LLM Initialization
│   ├── Try-catch for API errors
│   └── Graceful degradation
├── Handler Functions
│   ├── Simple string operations
│   └── No external dependencies
└── Default Routing
    ├── Fallback to unclear_handler
    └── User guidance for clarification
```

### Example Usage Patterns
```
main() Function Demonstration
├── Request 1: "Book a flight to Paris"
│   └── Route: booker → booking_handler
├── Request 2: "What's the weather like?"
│   └── Route: info → info_handler
└── Request 3: "Random unclear input"
    └── Route: unclear → unclear_handler
```

## 🎯 Key Design Principles

### 🔸 Separation of Concerns
- **Coordinator**: Routing and delegation logic
- **Handlers**: Specialized task execution
- **Router**: Intent classification

### 🔸 Modularity
- Each handler is independent
- Easy to add new handlers
- Clean interface contracts

### 🔸 Scalability
- Template-based approach
- Configurable prompt templates
- Extensible branch conditions

### 🔸 Maintainability
- Clear function signatures
- Descriptive naming conventions
- Separation of routing and execution logic

## 🚀 Extension Points

```
Future Enhancements
├── Additional Handlers
│   ├── payment_handler
│   ├── support_handler
│   └── analytics_handler
│
├── Advanced Routing
│   ├── Multi-label classification
│   ├── Confidence scoring
│   └── Fallback hierarchies
│
└── Integration Capabilities
    ├── External API calls
    ├── Database operations
    └── Real-time processing
```

---
*This mind map represents the architectural components of a LangChain-based multi-agent system using Google's Gemini model for intelligent request routing and delegation.*