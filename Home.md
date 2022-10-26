Here we will discuss a bit about the whole gist of text summarization and its different approaches to achieving this goal.

# Extractive summarization & Abstractive summarization
In extractive summarization, we create the summary from phrases or sentences in the source document(s). While in the abstractive approach we express the ideas in the source documents using (at least in part) different words.

# Approaches

1. **Position-based**
    Claim: Important sentences occur at the beginning (and/or end) of texts.
2. **Optimum Position Policy (OPP)**
    Claim: Important sentences are located at positions that are genre-dependent; these positions can be determined automatically through training (Lin and Hovy, 97).
3. **Title-Based Method**
    Claim: Words in titles and headings are positively relevant to summarization.
4. **Cue-Phrase method**
    Claim 1: Important sentences contain ‘bonus phrases’, such as significantly, In this paper we show, and In conclusion, while non-important sentences contain ‘stigma phrases’ such as hard and impossible.
    Claim 2: These phrases can be detected automatically (Kupiec et al. 95; Teufel and Moens 97).
5. **Word-frequency-based method** Claim: Important sentences contain words that occur “somewhat” frequently.
6. **Cohesion-based methods** Claim: Important sentences/paragraphs are the highest connected entities in more or less elaborate semantic structures.
7. **Cohesion: Coreference method** Build co-reference chains (noun/event identity, part- whole relations). Important sentences are those traversed by a large number of chains.

# Summarization: Three Stages
1. content selection: choose sentences to extract from the document.
2. information ordering: choose an order to place them in the summary (may keep the same ordering as in doc)
3. sentence realization: clean up the sentences (may keep the same sentences)

# Evaluation
## ROUGE
ROUGE stands for *Recall Oriented Understudy for Gisting Evaluation* and is a set of metrics and a software package used for evaluating automatic summarization and machine translation software in natural language processing.

Pros and cons of ROUGE:
**Pros:** it correlates positively with human evaluation, it’s inexpensive to compute, and language-independent.
**Cons:** ROUGE does not manage different words that have the same meaning, as it measures syntactical matches rather than semantics.

More details about the ROUGE from [here](https://medium.com/nlplanet/two-minutes-nlp-learn-the-rouge-metric-by-examples-f179cc285499).

[Python implementation of ROUGE](https://github.com/pltrdy/rouge)

## BLEU
[here](https://medium.com/nlplanet/two-minutes-nlp-learn-the-bleu-metric-by-examples-df015ca73a86)