# Lesson 1.3 — Context Window Basics

## 1. Objective

Understand how an LLM's context window works, what information contributes to context consumption, what happens when context becomes full, and how context management affects response quality and efficiency.

## 2. Key Concepts Learned

### Context Window
A context window represents the amount of information, measured in tokens, that a model can process within a given interaction or request.

It acts as the model's working context and is different from the model's learned knowledge stored in its parameters.

### What Consumes Context?

The context window may contain:

- System instructions
- User prompts
- Conversation history
- Files and their contents
- Retrieved documents from RAG systems
- Tool definitions
- Tool outputs
- Multimodal inputs
- Generated responses

All these components contribute to context consumption, although the exact accounting depends on the model and application.

### Context Window vs. Maximum Output Tokens

The context window represents the total available context capacity, whereas the maximum output token limit represents the maximum number of tokens the model can generate in a response.

A large input consumes context capacity, leaving less available space for generation, subject to the model's separate output limits.

### What Happens When Context Becomes Full?

Depending on the model and application, the system may:

- Reject requests that exceed the context limit.
- Limit or stop response generation.
- Truncate older conversation content.
- Compact conversation history into a summary.
- Remove or compress information to make room for new context.

In Claude Code, context compaction can summarize previous conversation history to allow the interaction to continue.

However, summaries may not preserve every detail from the original conversation.

## 3. Context Limit vs. Context Rot

### Context Limit

A context limit is a capacity constraint. The model cannot process more information than the supported context capacity allows.

### Context Rot

Context rot refers to a decline in the model's ability to effectively use or retrieve information as the context becomes larger or more complex, even when the information technically fits within the context window.

This can result in:

- Missing important instructions.
- Forgetting previously discussed constraints.
- Inconsistent responses.
- Ignoring relevant information.
- Losing track of earlier decisions.

Therefore, increasing context capacity does not necessarily guarantee better performance.

## 4. Practical Engineering Example

Consider a Data Engineering Troubleshooting Agent that needs to analyze:

- Pipeline execution logs.
- Notebook code.
- Configuration files.
- Historical incidents.
- Architecture documentation.
- Error messages.
- Previous troubleshooting discussions.

Sending all available information to an LLM can increase token consumption, cost, and context usage while burying the most relevant information.

A more efficient architecture would be:

**User Query → Search Logs → Retrieve Relevant Code and Configurations → Filter and Rank Information → Construct Focused Context → LLM Analysis → RCA and Recommendations**

The objective should be to provide the model with the most relevant information rather than the maximum amount of information.

## 5. Context Management Techniques

To manage context effectively:

- Use chunking for large documents.
- Retrieve only relevant information.
- Apply filtering and ranking to retrieved results.
- Remove redundant context.
- Compress or summarize information where appropriate.
- Manage conversation history.
- Filter unnecessary tool outputs.
- Optimize prompts and instructions.

These techniques are particularly important when designing RAG systems and enterprise AI agents.

## 6. Hands-On Learning / Experiment

### Experiment Objective

Understand how an LLM retains information from earlier conversation context and how context management or compaction may affect that information.

### Experiment Approach

Instead of intentionally generating a large number of unnecessary tokens, use a controlled conversation with specific information introduced at the beginning.

A unique marker and project constraints can be introduced initially and tested later without repeating them.

### What to Observe

- Whether the model retains the initial information.
- Whether it can recall specific details when queried later.
- Whether conversation context grows.
- Whether context compaction occurs.
- Whether information is lost or summarized.
- Whether responses become inconsistent as context grows.

**Note:** Forgetting an earlier detail does not automatically prove that the context window is full. It could also result from context compaction, context rot, or the model failing to retrieve relevant information effectively.

## 7. Key Engineering Takeaways

1. Context is the model's working information, not its permanent memory.
2. System instructions, history, files, retrieved data, tools, and outputs all contribute to context consumption.
3. A larger context window does not guarantee better reasoning or information retrieval.
4. Context limits and context rot are different problems.
5. Context compaction helps extend conversations but may lose important details.
6. Efficient context engineering is about relevance, not volume.
7. In enterprise AI systems, retrieval optimization and context management directly affect cost, performance, and reliability.

## 8. My Understanding

A context window is the working capacity of an LLM that contains information required to generate a response. It includes instructions, conversation history, prompts, retrieved documents, tool outputs, and other contextual information.

As the context grows, it consumes more tokens and leaves less available capacity for further input and output. When the context reaches its limit, an application may reject additional information or manage the context through truncation or compaction.

Even when information fits within the context window, the model may not effectively use every piece of information. This phenomenon is associated with context rot.

From an engineering perspective, I should focus on providing relevant context through efficient retrieval, filtering, ranking, chunking, and summarization instead of passing unnecessary information to the model.

## 9. Status

- **Lesson:** 1.3 — Context Window Basics
- **Learning:** Completed
- **Hands-on:** Controlled experiment planned
- **Proof:** Documented
- **GitHub:** Pending save and commit
- **Notion Tracker:** Learning progress recorded; completion status pending final workflow confirmation
