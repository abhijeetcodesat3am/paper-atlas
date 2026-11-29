# Learning log

**Current episode:** Ep 1 · Search 500 papers with 20 lines of NumPy
**Stage:** learn → spike → clean → outline → record → ship
**Now at:** learn

## The final exam (build guide, page 27)
Can I explain these without notes? Tick one only after explaining it out loud to Claude and
passing its follow-up questions.

- [ ] Cosine similarity, and why a dot product of normalised vectors *is* cosine
- [ ] BPE
- [ ] Attention, with the Q/K/V shapes at every step
- [ ] Temperature
- [ ] KV cache
- [ ] HNSW
- [ ] Precision@k vs recall@k

---

## Ep 1 · Search 500 papers with 20 lines of NumPy · `ep01-numpy-search`

### Learn before building
- [ ] Scalars, vectors, matrices and their shapes
- [ ] Dot product, L1/L2 norm, normalisation
- [ ] Cosine vs Euclidean vs dot product, and when they agree
- [ ] One-hot, bag of words, TF-IDF
- [ ] Word2Vec idea → contextual → sentence embeddings
- [ ] Brute-force nearest-neighbour cost, O(N·d)

### Build checklist
- [ ] Fetch 500 abstracts in one small API call, save them as JSONL
- [ ] `cosine(a, b)` from scratch in NumPy, then the vectorised version for a whole matrix
- [ ] TF-IDF search with scikit-learn
- [ ] Embedding search with MiniLM
- [ ] Side-by-side results for 8 test queries
- [ ] Time both methods

### Done when
- [ ] My cosine matches scikit-learn's to within 1e-6
- [ ] At least 3 queries where embeddings clearly win, and 1 where TF-IDF wins
- [ ] Cliffhanger written: "500 papers in RAM. What about 10,000 that won't fit?"

### Log
| Date | What confused me | What fixed it |
|---|---|---|
| | | |

### Questions I still can't answer
-

---

## Template for the next episode (copy this block)

```markdown
## Ep N · <title> · `<tag>`

### Learn before building
- [ ] ...   (copy from docs/build-guide.txt)

### Build checklist
- [ ] ...

### Done when
- [ ] ...

### Log
| Date | What confused me | What fixed it |
|---|---|---|

### Questions I still can't answer
-
```
