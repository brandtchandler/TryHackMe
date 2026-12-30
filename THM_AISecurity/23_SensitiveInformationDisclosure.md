https://tryhackme.com/room/sensitiveinformationdisclosure
# Lessons Learned: TryHackMe – Sensitive Information Disclosure (OWASP LLM02)

This medium room in the AI Security path focuses on how Retrieval-Augmented Generation (RAG) systems leak data that is already present in the system. Unlike prompt injection (manipulating instructions) or data poisoning (corrupting what the model learns), **Sensitive Information Disclosure (LLM02)** happens when confidential material reaches the model’s context window through retrieval, embeddings, or logging—without any exploit against the model itself.

## Core Architectural Insight

Disclosure is usually not a model “deciding” to reveal a secret. It is an architecture problem:

- Documents are selected by **similarity** in embedding space.
- The **top-k** parameter controls how many chunks enter the prompt.
- If access controls are missing or applied too late, the system will happily rank and inject confidential material because it is semantically close to the query.

The practical (“Meridian Health”) makes this concrete: a single shared vector index held both public policies and confidential HR/compensation records with no filtering. Asking about salary bands or CEO compensation returned the sensitive documents purely because they ranked highest on similarity. Asking about benefits returned an individual HR record (Tom Russo) via **semantic collision**—the terms “benefits” and “enrollment” made the embeddings sit close together.

## Key Failure Modes Observed

1. **Overly broad / unfiltered retrieval**  
   Shared indexes + high top-k + no metadata/tenant/role filter = confidential chunks enter the context window. System prompts that say “do not reveal sensitive data” are requests, not controls.

2. **Logging as a secondary data store**  
   Full augmented prompts (query + retrieved chunks) were logged. Anyone with log access effectively had access to the confidential material, even if the model’s final answer was careful.

3. **Embeddings are not anonymized**  
   Cosine similarity is the common metric. Embedding inversion can reconstruct approximate original text. Membership inference can confirm a record exists. Treating vectors as “safe” is a false sense of security.

4. **Weak segmentation**  
   Namespaces provide logical separation, but the strongest isolation is **per-tenant indexes**. Metadata filtering and role-based indexes are cheaper but easier to misconfigure. Enforcement must be **deterministic** and applied *before* similarity search, not after.

5. **Real-world parallel**  
   EchoLeak (CVE-2025-32711) showed zero-click leakage: malicious content indexed from an email was later retrieved by a benign “summarize my emails” request and used for exfiltration.

## Defensive Takeaways (What Actually Works)

- **Filter first, then retrieve** — Restrict the candidate set by tenant, role, classification, or deletion status *before* computing similarity.
- **Redaction at ingestion** — Strip PII/secrets before embedding. Once something is in the vector store it is hard to fully remove without re-indexing.
- **Retention policy** — Deleting a source document must also remove its embedding, update the index, and clear related caches.
- **Minimize what is logged** — Log IDs/hashes rather than full prompts and retrieved chunks.
- **Segment aggressively** — Prefer strong isolation (per-tenant) where the sensitivity warrants the cost.
- **Treat the entire pipeline as the data store** — Chat responses, retrieval logs, observability traces, and vector endpoints all need the same level of access control.

## Practical Lesson from the Lab

Turning on access control in the Meridian Health agent immediately stopped the leaks (salary and CEO questions returned “Access denied”; the benefits answer no longer included the individual HR record) while still answering the public vacation policy question correctly. The fix was architectural (metadata filtering applied before search), not a smarter model or better system prompt.

## Bottom Line

In RAG systems, confidentiality is enforced at the retrieval and storage layers, not by hoping the LLM will refuse. If sensitive data can enter the context window, the disclosure risk already exists—regardless of what the model ultimately says.
