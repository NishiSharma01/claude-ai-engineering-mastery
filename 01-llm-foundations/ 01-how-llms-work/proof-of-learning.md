# Lesson 1.1 — How LLMs Work

## Learning Objectives

Understand the fundamental mechanics of Large Language Models (LLMs), including:

- Next-token prediction
- Autoregressive generation
- Training vs. inference
- Probabilistic output generation
- Why the same prompt can produce different responses
- Knowledge cutoff
- How previously generated tokens influence subsequent generation

---

## 1. How LLMs Generate Responses

LLMs generate responses by predicting the next token based on the context available to them.

The context consists of:
- The user's prompt
- Previous conversation messages
- Tokens generated earlier in the current response

The model processes this context and predicts the probability of possible next tokens. A token is selected, appended to the existing context, and the process repeats until the response is completed.

This is known as **autoregressive generation**.

### Generation Flow

```text
User Prompt
    ↓
Context Processing
    ↓
Predict Next Token
    ↓
Select Token
    ↓
Append Token to Context
    ↓
Predict Next Token
    ↓
Repeat Until Response Completes
```

---

## 2. Training vs. Inference

### Training

Training is the phase in which a model learns patterns from enormous amounts of data.

During training:

1. The model processes training data.
2. It makes predictions.
3. Its predictions are compared against expected tokens.
4. A loss is calculated.
5. Model weights are adjusted to improve predictions.

This learning process gradually enables the model to recognize patterns in language, information, code, and other training data.

### Inference

Inference is the phase in which the trained model uses the patterns it has learned to generate responses.

During inference:

- The model processes the prompt and available context.
- It generates tokens sequentially.
- Its learned weights ordinarily remain unchanged.

### Fundamental Difference

| Training | Inference |
|---|---|
| Model learns patterns | Model uses learned patterns |
| Weights are adjusted | Weights ordinarily remain unchanged |
| Uses training data | Uses prompt and available context |
| Learning phase | Response-generation phase |

---

## 3. Why LLM Output Is Probabilistic

For a given context, the model produces scores representing how likely different next tokens are.

These scores are converted into probabilities, forming a probability distribution over possible tokens.

For example:

| Possible Token | Illustrative Probability |
|---|---:|
| Token A | 60% |
| Token B | 25% |
| Token C | 15% |

Depending on the decoding strategy, the model may select the highest-probability token or sample from the distribution.

Therefore, the same prompt can produce different responses across multiple attempts.

The output is not random word generation without structure. The probabilities are influenced by:

- The prompt and context
- Previously generated tokens
- Learned model parameters
- Decoding strategy and configuration

---

## 4. Output Variability Experiment

### Objective

Observe whether an LLM produces identical responses when given the same prompt multiple times.

### Prompt Used

> Explain why data engineering is important in modern organizations. Give me a clear explanation with an example.

### Experiment

The same prompt was submitted to Claude three times in separate chats.

### Observations

- The core meaning remained consistent.
- The explanations differed in wording and structure.
- Some responses were more detailed or refined than others.
- The examples and emphasis varied between responses.

### Conclusion

The experiment demonstrated that the same prompt can produce different responses while retaining the same underlying meaning.

This is consistent with probabilistic generation, where different token selections can lead to different response paths.

---

## 5. Autoregressive Generation and Token Dependency

LLMs generate responses sequentially.

Each newly generated token becomes part of the context used to predict the next token.

Therefore, earlier generated tokens can significantly influence subsequent predictions.

If the model generates an incorrect token or begins following an incorrect reasoning path, later tokens may build upon it. This can cause the response to drift away from the expected answer and potentially produce an incorrect but confident response.

### Example

```text
Prompt
  ↓
Token 1
  ↓
Token 2 (influenced by Token 1)
  ↓
Token 3 (influenced by Tokens 1 and 2)
  ↓
Token 4
  ↓
Continued Generation
```

This dependency is a fundamental characteristic of autoregressive generation.

---

## 6. Knowledge Cutoff

A model's knowledge cutoff refers to the approximate point in time up to which its training knowledge extends.

The model may not inherently know information about events or developments that occurred after its training-data window.

### Example

If a model's training knowledge extends only until June 2025, it may not inherently know about developments from October 2026.

It may:

- Provide outdated information
- Not know the answer
- Generate an incorrect answer
- Produce a plausible-sounding response without reliable factual knowledge

### Accessing Newer Information

A model can still answer questions about newer information when that information is supplied through its current context or retrieved using external sources, such as:

- Web search
- APIs
- Databases
- Retrieval systems
- User-provided information

The model's training cutoff does not necessarily limit the information available during a particular inference session.

---

## 7. My Understanding

LLMs generate responses by predicting the next token based on the context provided in the prompt and the tokens generated previously. Since token prediction can involve probabilistic sampling, the same prompt may produce different outputs across multiple attempts, while the underlying learned knowledge of the model remains unchanged.

The generation process is autoregressive, meaning each newly generated token becomes part of the context used to predict subsequent tokens. Therefore, an earlier token can significantly influence the direction of the rest of the response. If the model generates an incorrect token or starts down an incorrect reasoning path, subsequent tokens may build upon it, causing the response to drift further away from the expected answer and potentially produce a confident but incorrect result.

Training is the phase in which a model learns patterns from enormous amounts of data by adjusting its weights and parameters. Inference is the phase in which the trained model uses those learned patterns, along with the context provided in the prompt, to generate responses without ordinarily updating its weights.

A model's knowledge cutoff refers to the approximate point in time up to which its training knowledge extends. It may not inherently know newer information, but it can answer questions about recent developments if that information is provided through the prompt or retrieved from external sources.

---

## 8. Key Takeaways

- LLMs generate responses through next-token prediction.
- Generation is autoregressive.
- Training changes the model's weights to learn patterns.
- Inference uses the trained model to generate responses.
- Probabilistic token selection can result in different responses to the same prompt.
- Earlier generated tokens influence subsequent predictions.
- Incorrect token paths can lead to response drift.
- Knowledge cutoff represents the approximate temporal limit of training knowledge.
- External information can supplement the model's learned knowledge during inference.
