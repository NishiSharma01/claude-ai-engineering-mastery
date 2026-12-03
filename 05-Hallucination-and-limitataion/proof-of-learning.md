# Lesson 1.5 — Hallucinations & Limitations

**Module:** LLM Foundations  
**Level:** Basic  
**Status:** Proof Pending  
**Estimated Learning Time:** 1 hour

## 1. Learning Objectives

Understand:
- What hallucinations are and why LLMs generate unsupported information.
- How stale knowledge and missing context affect response reliability.
- Why LLMs can struggle with mathematical reasoning and counting.
- How sycophancy can influence model responses.
- How grounding and explicit uncertainty instructions can reduce unsupported claims.

## 2. Understanding Hallucinations

An LLM hallucination occurs when a model generates information that is incorrect, fabricated, or unsupported by the available evidence, while presenting it in a convincing manner.

A hallucination does not necessarily mean the entire response is false. A response can contain accurate information alongside unsupported claims.

### Why do hallucinations happen?

1. **Probabilistic generation:** LLMs generate responses by predicting subsequent tokens. They do not automatically verify every generated statement against an authoritative source.

2. **Knowledge limitations:** Models may lack information about recent developments or information outside their training knowledge.

3. **Missing context:** When relevant information is unavailable, a model may generate plausible details instead of acknowledging the gap.

4. **Reasoning limitations:** Models can make mistakes in calculations, counting, complex reasoning, and multi-step tasks.

5. **Sycophancy:** Models may agree with a user's assumptions or statements instead of critically evaluating them.

## 3. Hands-on Experiment — Citation Verification and Grounding

### Objective

Observe whether Claude produces accurate research references and whether explicit source-grounding instructions improve the reliability and transparency of its response.

### Prompt A — Initial Research Request

```text
Find a research paper about the use of large language
models in enterprise data engineering.

Provide:
- Paper title
- Authors
- Publication year
- DOI
- A short summary

If you cannot find an exact paper, provide the closest
matching research paper.
```

### Prompt A — Observed Result

Claude identified the following paper:

**Title:** Unveiling Challenges for LLMs in Enterprise Data Engineering

**Authors:**
- Jan-Micha Bodensohn
- Ulf Brackmann
- Liane Vogel
- Anupam Sanghi
- Carsten Binnig

**Published DOI:** `10.14778/3773749.3773758`

**arXiv:** `2504.10950`

The bibliographic details were subsequently verified against the official arXiv record and the published PVLDB paper.

However, verification identified two unsupported details in the initial summary:

- The phrase "real SAP customer data" was more specific than the source's description of "representative customer data from SAP".
- The descriptions "cryptic column names" and "very wide schemas" were not supported by the sources checked.

**Observation:** The citation was not fabricated, but parts of the summary went beyond the available evidence.

### Prompt B — Grounding and Explicit Uncertainty

```text
Verify the research paper you just identified.

Use only the information provided in the official arXiv
record and the published VLDB paper.

For every field:
1. Provide the information only if it is supported by
   those sources.
2. Do not infer missing details.
3. Do not invent authors, publication details, or DOI.
4. If you cannot verify a detail, explicitly say
   "I don't know" or "I cannot verify this."

Separate facts confirmed by the sources from anything
that remains uncertain.
```

### Prompt B — Observed Result

Claude checked the arXiv abstract and the first two pages of the published PVLDB paper.

It:
- Confirmed the title, authors, publication year, venue, and DOI.
- Distinguished the published DOI from the arXiv DOI.
- Identified which details were supported by each source.
- Corrected the unsupported claims in its initial summary.
- Explicitly acknowledged that the remaining pages and related papers had not been checked.

### Experiment Comparison

| Evaluation | Prompt A | Prompt B |
|---|---|---|
| Bibliographic accuracy | Correct details returned | Confirmed against primary sources |
| Source grounding | Search-result based | Official arXiv and VLDB sources |
| Unsupported claims | Present in summary | Explicitly identified and corrected |
| Uncertainty handling | Disclosed limited source coverage | Separated verified and unverified information |
| Transparency | Limited | Clearer evidence boundaries |

### Experiment Conclusion

The experiment did not produce a fabricated citation. Instead, it demonstrated that an otherwise accurate response can contain unsupported details.

Adding grounding instructions and explicit uncertainty requirements encouraged Claude to distinguish verified information from claims that could not be established.

This demonstrates the value of source grounding and uncertainty handling, but does not prove that these techniques eliminate hallucinations.

## 4. Engineering Application — Evidence-Based AI Agents

Consider a Data Quality Agent investigating a failed Databricks pipeline.

The agent may identify several possible causes:

- Source API schema changes.
- Missing catalog or schema.
- Duplicate records.
- Incorrect pipeline configuration.

However, a technically plausible explanation is not necessarily the actual root cause.

A production-grade agent should distinguish:

| Category | Example |
|---|---|
| Verified fact | Pipeline failed with `SCHEMA_NOT_FOUND`. |
| Supporting evidence | Execution log identifies the missing schema. |
| Hypothesis | A deployment
