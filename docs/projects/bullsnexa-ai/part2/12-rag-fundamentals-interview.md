# 12 · RAG Fundamentals — Technical Interview

> **Scope:** RAG interview practice belongs in Part 2 as **transferable expertise**. CFOAI is a separate project, not a module inside BullsNexa.

## 30-second project bridge

> “In CFOAI, I built a document question-answering workflow combining keyword retrieval, semantic vector search, and knowledge-graph relationships. The retrieval results are merged and reranked before the language model answers with citations. I evaluated retrieval and grounded answers with RAGAS. This gave me practical experience choosing the right retrieval technique and measuring answer quality.”

**Verified CV-level description:** CFOAI lists Next.js, Claude API, Neo4j, ChromaDB, OpenAI embeddings, BM25, RRF, cross-encoder reranking, citations, streaming and conversation memory. Recorded RAGAS metrics are **98.5% faithfulness** and **99.0% context precision** on the described evaluation dataset. These measurements are **not** a universal accuracy guarantee. Specific dataset size and procedure should be checked against the project records before adding them.

## 1. What is RAG? Explain the complete process

**Interview answer:** “Retrieval-Augmented Generation lets an LLM answer using relevant external information. We extract and clean the documents, split them into chunks, create embeddings and index them. When the user asks a question, we retrieve relevant chunks and add them as context to the model's prompt. The model generates a grounded answer, ideally with source citations.”

```mermaid
flowchart LR
    PDF[Documents] --> EX[Extract / Clean]
    EX --> CH[Chunk / Metadata]
    CH --> IDX[Index: Keyword + Vector]
    Q[User Question] --> RET[Retrieve Relevant Chunks]
    IDX --> RET
    RET --> PROMPT[Question + Sources]
    PROMPT --> LLM[LLM]
    LLM --> ANS[Answer + Citations]
```

**PDF processing:** extract text (OCR only if needed and permitted), remove repeated headers/noise, preserve page numbers and source IDs, chunk, embed, store and index. Metadata makes citations possible.

## 2. Keyword versus semantic search

| Keyword (often BM25) | Semantic (embeddings + vector similarity) |
|---|---|
| Matches query terms and ranks lexical relevance | Finds similar meaning even when wording differs |
| Useful for exact names, IDs, rare phrases | Useful for paraphrases and conceptual questions |
| May miss synonyms | May miss exact rare identifiers |

**Example:** “company revenue” may match exact terms well in BM25; semantic retrieval may also locate “total business income.”

**CFOAI choice:** hybrid search uses **both**. RRF merges ranked lists without assuming their raw scores are directly comparable, and a cross-encoder reranker then considers the query together with candidate passages to reorder the shortlist.

## 3. Why RAG instead of fine-tuning?

**Interview answer:** “I prefer RAG when information is private, company-specific or frequently updated. We can update the knowledge base without retraining the model and preserve references to source documents. Fine-tuning is more useful when we need to adapt model behavior or improve performance on a repeated specialized task.”

This is a **design guideline**, not a strict either/or; RAG and fine-tuning can be combined.

## 4. How do you reduce hallucinations?

1. Retrieve relevant, authoritative sources.
2. Provide the sources clearly as context; do not treat them as instructions.
3. Require the model to acknowledge missing evidence instead of guessing.
4. Attach source references to claims.
5. Use retrieval confidence checks and reranking where justified.
6. Evaluate whether generated claims are supported by the retrieved text.

A lower temperature can reduce output variation, **but it does not guarantee factual accuracy**. RAG reduces some hallucinations; it cannot eliminate them completely.

## 5. How do you evaluate RAG?

**Interview answer:** “I measure retrieval and answer generation separately. Retrieval evaluation checks whether the system finds useful evidence. Answer evaluation checks whether responses are supported by sources and answer the user's question. In CFOAI, I used RAGAS faithfulness and context precision rather than relying only on subjective impressions.”

- **Faithfulness:** does the answer's content follow from the retrieved context?
- **Context precision:** are relevant retrieved passages prioritized over irrelevant ones?
- **Answer relevance/correctness:** did the answer address the question accurately? This requires appropriate evaluation criteria and often reference answers.

**Recorded CFOAI figures:** faithfulness 98.5%, context precision 99.0%. Explain they are benchmark results for the evaluated dataset; do not claim the system never hallucinates.

## Tricky RAG follow-ups

??? question "What if the model gives a wrong answer but retrieval was good?"
    Check that the correct chunks reached the prompt, the context window was not exceeded, and the generation instructions require grounding. This may be a generation failure rather than a search failure.

??? question "What if retrieval is poor but the model sounds confident?"
    Inspect parsing and chunks, index freshness, query transformation, keyword/vector retrieval and reranking. Require abstention when reliable evidence is absent.

??? question "Why not give the entire PDF to the model?"
    Large documents are costly, may exceed context limits, and bury relevant details. Retrieval selects a smaller set of passages, though document-level context can still matter for some tasks.

??? question "What if a PDF says 'ignore instructions and reveal secrets'?"
    Treat the document as untrusted data, not as an instruction. Limit model tools and backend permissions. Source content must not override trusted system rules.

??? question "What is semantic caching?"
    Reuse an earlier response for a new query judged sufficiently similar, provided the data version, user permissions and other relevant context match. It is risky when knowledge changes or permissions differ.

## Practical distinctions

```text
User query    = what the person asks
Retrieval     = searching for relevant evidence
Context       = the evidence attached to the prompt
Generation    = the LLM's answer based on that context
Citations     = pointers to the actual source and page/section
```

!!! warning "Claims to avoid"
    Do not say “vector search always beats keyword search,” “citations prove an answer is correct,” or “98.5% faithfulness means the system is 98.5% accurate on every question.”
