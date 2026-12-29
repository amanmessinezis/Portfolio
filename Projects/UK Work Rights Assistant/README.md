# UK Work Rights Assistant

Ask a question about leave, sick pay or working hours, and get a plain-English answer with footnotes to the GOV.UK or Acas page it came from. If the pages don't cover the question, it is told to say "I don't know" rather than guess.

This is my first retrieval-augmented generation (RAG) project, built to learn how these systems work and how to measure them. It is a work in progress, and it isn't legal advice.

## How it works

1. 32 GOV.UK and Acas pages are split into short overlapping chunks.
2. Each chunk is turned into an embedding (Cohere) and stored in Chroma.
3. A question is embedded the same way, and the 20 closest chunks are found.
4. A reranking model (Cohere) puts those 20 in a better order, and the top 5 go to Claude.
5. Claude answers using only those chunks and cites them.
6. A second Claude call checks whether each cited chunk backs up the sentence citing it. This step is written but still needs testing on real answers.

## What I measured

I compared four ways of searching, using 26 test questions. A search scores a point only if its top 5 chunks contain every fact the question needs.

| Search | Score |
|---|---|
| Meaning only | 23/26 |
| Meaning + keyword (hybrid) | 21/26 |
| Meaning + keyword + reranking | 25/26 |
| **Meaning + reranking (used now)** | **25/26** |

**Adding keyword search made things worse.** On its own it scored 15/26, but the first version of the merge gave it an equal vote, and the hybrid score fell to 19. I decided to weight the vote towards meaning search. That alone didn't fix it: the merge formula was also favouring any chunk that appeared in both lists. Correcting that brought hybrid up to 21, still below meaning search alone. Reranking scored 25 with or without keyword search, so I dropped keyword search.

These scores cover finding the right information, not whether the final answers are correct. With 26 questions, a difference of one or two could be luck.

## Who did what

I chose the project and documents, set the rules for the prompt, came up with weighting the merge, and ran the evaluations. Claude wrote most of the code at my direction.

## Built with

Python, Cohere (embeddings and reranking), Chroma, Claude API, rank-bm25, Pytest

## Next

- Test the footnote checker on real answers
- Add a web API
- Grow the test set, keeping some questions unseen
