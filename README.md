# LLM-basics
# Mini RAG with Gemini

A small Retrieval-Augmented Generation (RAG) project that answers questions
using only a custom set of facts, instead of letting the model guess.

## The problem
An LLM does not know private information, and it can hallucinate.
RAG fixes this by giving the model the right text before it answers.

## How it works
1. **Chunks**: the knowledge is split into short sentences.
2. **Embeddings**: each chunk and each question is converted to a vector
   using `gemini-embedding-001`.
3. **Retrieval**: cosine similarity picks the chunk closest in meaning
   to the question.
4. **Generation**: the chunk is sent to Gemini with the instruction
   "Answer using only this text".

## Key finding
I first built retrieval using word overlap. It failed on
"Who is Mariam's husband?" because the chunk says "married", not "husband".
Switching to embeddings fixed it, since they compare meaning, not words.

| Question | Word overlap | Embeddings |
|---|---|---|
| Who is Mariam's husband? | Wrong chunk | Correct (George) |
| What does Mariam like to do? | Wrong chunk | Correct |
| Capital of France? | n/a | Correctly says "not in the text" |

## Limitations
- Only 4 chunks; a real system needs many documents and a vector database.
- Similarity scores were close (0.85 vs 0.73), so retrieval can still fail.

## How to run
1. `pip install google-genai numpy`
2. Get a free API key from Google AI Studio.
3. Run the notebook; the key is requested with `getpass` and never stored.

## Tech
Python, Google Gemini API, NumPy
