# Lesson 1.1 — How LLMs Work

## Experiment: Same Prompt, Multiple Responses

### Objective
Observe how an LLM responds to the same prompt multiple times and understand the variability in its generated output.

### Prompt Used
> Explain why data engineering is important in modern organizations. Give me a clear explanation with an example.

### Experiment
I asked Claude the same prompt three times in separate chats without changing the prompt.

### Observations
- The core meaning of the responses remained consistent.
- The wording and structure varied across responses.
- Some responses provided more refined and detailed explanations than others.
- The examples and emphasis differed between responses.
- Although the explanations varied, the fundamental understanding of the topic remained similar.

### Conclusion
The experiment demonstrated output variability in LLMs. The same prompt can produce different responses while preserving the same underlying meaning. This helped me understand that an LLM's generated response is not necessarily fixed and that the output depends on the context and token-generation process.

---

## My Understanding

LLMs generate the next token based on the context provided in the prompt and the tokens generated previously. Since token prediction can involve probabilistic sampling, the same prompt may produce different outputs across multiple attempts, while the underlying learned knowledge of the model remains unchanged.

The generation process is autoregressive, meaning each newly generated token becomes part of the context used to predict subsequent tokens. Therefore, an earlier token can significantly influence the direction of the rest of the response. If the model generates an incorrect token or starts down an incorrect reasoning path, subsequent tokens may build upon it, causing the response to drift further away from the expected answer and potentially produce a confident but incorrect result.

---

## Key Concepts Learned

- LLMs generate output through next-token prediction.
- Token prediction depends on the available context.
- The same prompt can produce different outputs.
- Generated tokens become part of the context for subsequent predictions.
- Autoregressive generation creates dependencies between tokens.
- An incorrect earlier generation can influence the direction of later output.
- A plausible or confident response is not necessarily factually correct.

---

## Reflection

This experiment helped me understand that LLMs generate responses sequentially rather than producing an entire answer at once. The context influences token prediction, and each generated token affects what comes next. This explains both output variability and how a response can sometimes drift in an incorrect direction.
