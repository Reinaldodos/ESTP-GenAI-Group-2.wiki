# 2) Data & privacy
not all documents are created equal:

   - confidential information might be present in some

   - WIP can be present and not "bullet proofed"

   - how can we be sure that there is no leakage inside the vector DB?

=> create several sub-RAGs ?

=> creating subgroups in the metadata

# 3) Transparency and explainability ?

that is the main goal of RAG:

- it is a chatbot

- sources are explicitly retrieved

- can be evaluated

# 4) reliability & quality

- more of a documentation project than a statistical project

- you can be misinformed BUT you're supposed to cross-check the answer via the retrieved sources

- "garbage in, garbage out"

# 5) non discrimination and bias

- biased answer to a unprecise question

- bias propagation in the embeddings and similarity matrix

# 6) Human oversight & accountability

- oversight : you have to (and you can) check the retrieved sources

- accountability is an open question 

7) Copyright & provenance

- Copyright is in itself a problem with LLMs

- But RAG's strong point is that you should not be able to retrieve copyrighted information unless it is in your corpus.

- 