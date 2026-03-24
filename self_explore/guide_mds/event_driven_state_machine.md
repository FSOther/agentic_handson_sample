# Event-Driven Architecture State Machine - ADK Agent Framework

## Overview

Tài liệu này mô tả state machine cho Event-Driven Architecture trong Google ADK Agent Framework, dựa trên phân tích code từ Chapter 7.

## State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> LOOP_STARTING : Start Loop Agent
    LOOP_STARTING --> AGENT_EXECUTION : Initialize Sub-agents

    AGENT_EXECUTION --> PROCESSING_STEP : Execute ProcessingStep
    PROCESSING_STEP --> PROCESSING_COMPLETE : LLM completes task
    PROCESSING_COMPLETE --> CONDITION_CHECK : Move to ConditionChecker

    CONDITION_CHECK --> CHECKING_STATE : Read session.state
    CHECKING_STATE --> CONTINUE_LOOP : status != "completed"
    CHECKING_STATE --> ESCALATE_STOP : status == "completed"

    CONTINUE_LOOP --> NEXT_ITERATION : iteration < max_iterations
    CONTINUE_LOOP --> MAX_ITERATIONS_REACHED : iteration >= max_iterations

    NEXT_ITERATION --> AGENT_EXECUTION : Loop back

    ESCALATE_STOP --> LOOP_TERMINATED : Escalate event triggered
    MAX_ITERATIONS_REACHED --> LOOP_TERMINATED : Force stop

    LOOP_TERMINATED --> [*]
```

## State Definitions

### Core States

| State | Description | Trigger Events |
|-------|-------------|----------------|
| **IDLE** | Agent waiting for invocation | `InvocationContext` received |
| **LOOP_STARTING** | LoopAgent initializing | `max_iterations` set, sub-agents loaded |
| **AGENT_EXECUTION** | Sub-agents executing in sequence | Agent._run_async_impl() called |
| **PROCESSING_STEP** | LlmAgent processing task | LLM model execution |
| **CONDITION_CHECK** | ConditionChecker evaluating state | session.state read |
| **LOOP_TERMINATED** | Loop ended (success/failure) | Escalate event or max iterations |

### Event Types and Actions

```python
# Event Structure
Event(
    author: str,           # Agent name
    content: str,          # Event message
    actions: EventActions  # Control actions
)

# EventActions Types
EventActions(
    escalate: bool = False    # Terminate loop when True
)
```

## State Transitions and Events

### 1. Loop Initialization Flow
```
IDLE → LOOP_STARTING → AGENT_EXECUTION
```
**Triggers:**
- `LoopAgent.run()` called
- `InvocationContext` passed
- Sub-agents list populated

### 2. Normal Processing Cycle
```
AGENT_EXECUTION → PROCESSING_STEP → PROCESSING_COMPLETE → CONDITION_CHECK
```
**Events Generated:**
```python
# From ProcessingStep (LlmAgent)
yield Event(
    author="ProcessingStep",
    content="Task completed, updating session state"
)

# From ConditionChecker
yield Event(
    author="ConditionChecker",
    content="Condition not met, continuing loop."
)
```

### 3. Loop Continuation Decision
```python
# Continue Loop Path
if status != "completed" and iteration < max_iterations:
    CONDITION_CHECK → CONTINUE_LOOP → NEXT_ITERATION → AGENT_EXECUTION

# Termination Paths
if status == "completed":
    CONDITION_CHECK → ESCALATE_STOP → LOOP_TERMINATED

if iteration >= max_iterations:
    CONTINUE_LOOP → MAX_ITERATIONS_REACHED → LOOP_TERMINATED
```

## Implementation Patterns

### 1. Custom Agent Implementation
```python
class ConditionChecker(BaseAgent):
    async def _run_async_impl(
        self, context: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # State checking logic
        status = context.session.state.get("status", "pending")

        if status == "completed":
            # Trigger termination
            yield Event(
                author=self.name,
                actions=EventActions(escalate=True)
            )
        else:
            # Continue loop
            yield Event(
                author=self.name,
                content="Condition not met, continuing loop."
            )
```

### 2. State Management
```python
# Session State Structure
context.session.state = {
    "status": "pending" | "completed",
    "iteration": int,
    "data": any,
    # Custom application state
}
```

### 3. Loop Control Configuration
```python
poller = LoopAgent(
    name="StatusPoller",
    max_iterations=10,        # Maximum loop count
    sub_agents=[              # Sequential execution order
        process_step,         # LlmAgent
        ConditionChecker()    # Custom BaseAgent
    ]
)
```

## Best Practices

### 1. Event Design
- **Clear Authorship**: Always set meaningful `author` names
- **Descriptive Content**: Include helpful messages for debugging
- **Proper Actions**: Use `escalate=True` only for termination

### 2. State Management
- **Centralized State**: Use `context.session.state` for shared data
- **Clear Status Values**: Define explicit status enums/constants
- **State Validation**: Always check state existence with defaults

### 3. Error Handling
```python
async def _run_async_impl(self, context: InvocationContext) -> AsyncGenerator[Event, None]:
    try:
        # Agent logic here
        yield Event(author=self.name, content="Success")
    except Exception as e:
        yield Event(
            author=self.name,
            content=f"Error: {str(e)}",
            actions=EventActions(escalate=True)  # Stop on error
        )
```

### 4. Debugging and Monitoring
```python
# Add logging to track state transitions
import logging

async def _run_async_impl(self, context: InvocationContext) -> AsyncGenerator[Event, None]:
    status = context.session.state.get("status", "pending")
    logging.info(f"Agent {self.name}: Current status = {status}")

    # Generate event
    yield Event(author=self.name, content=f"Processed with status: {status}")
```

## Common Pitfalls

1. **Infinite Loops**: Always set reasonable `max_iterations`
2. **Missing Escalation**: Forget to set `escalate=True` for termination
3. **State Pollution**: Not cleaning up session state between runs
4. **Event Flooding**: Yielding too many events in tight loops

## Integration with Other Patterns

### Multi-Agent Collaboration
```python
# Agents can communicate via shared session state
agent_a_result = context.session.state.get("agent_a_output")
if agent_a_result:
    # Process based on previous agent's output
    yield Event(author=self.name, content="Building on Agent A's work")
```

### Workflow Orchestration
```python
# LoopAgent can be nested within larger workflows
workflow = SequentialAgent([
    preparation_agent,
    poller,  # Our LoopAgent
    cleanup_agent
])
```

## Conclusion

Event-Driven State Machine trong ADK cung cấp:
- **Flexibility**: Dễ dàng thêm/sửa states và transitions
- **Observability**: Mỗi event có thể được logged và monitored
- **Control**: Fine-grained control qua EventActions
- **Scalability**: Có thể nest và compose nhiều agents

Pattern này đặc biệt hiệu quả cho:
- Polling và monitoring tasks
- Multi-step workflows với conditional logic
- Collaborative agent systems
- Long-running processes với checkpoints