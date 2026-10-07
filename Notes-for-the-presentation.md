# Define the problem:

=> how to make onboarding more efficient ?

=> how to keep track with what has been done before ?

=> how to make sure that the guidelines are made accessible ?

-> documentation problem !


# AI solution : RAG !

=> retrieves the information

=> mitigates hallucinations

=> keeps track of the sources

# RAG schema:

=> schema of a hybrid RAG pipeline


## Ingestion & Extraction

   => metadata

## Chunking

   => need to be experimented with to work properly

   => should follow the structure of the document

   => place where everything goes wrong

   => hard to evaluate

## Embeddings + vector storage

   => much easier than I thought

   => language specific

   => statistician jargon

## [Lexical search]

   => specific terms (codes, topics...)

   => important for NSIs

## Ranking / reranking

   => enough chunks, but not too many chunks

## Build the system architecture:

  1) general instructions

       => harness of the RAG

       => avoid prompt injection !

  2) model choice

       => Temperature

       => cost-efficiency compromise

## Prompt

## Evaluation

   => human based for the moment

   => more robust ways to be determined (LLM-as-a-judge, gold standard, scoring metrics...)

## UI & Deploy

   => packaging part


## Risks: where does liability remains with this ?
## Practical value: proper use of the corpus
## Next steps: getting real