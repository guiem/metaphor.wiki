Words or phrases from the vocabulary are mapped to vectors of real numbers.
In this simple approximation we replace all the NOUNS, ADJECTIVES and ADVERBS present in the original sentence by similar words according to the word embedding distribution.

Different ways to compute the distance between words can be applied:

# Cosine Similarity

Every time we want to substitute a word by its neighbor in the vector space we compute the cosine similarity of all words against the one we want to change.

# Cosine Similarity optimized

When sentences are long it can take quite a while to process them. With this strategy distances are precomputed so it should take less time.

It comes out of a cost though: only the most common words (80/20 Rule) in the current language are chosen. This is because storing the matrix with all distances is unfeasible (400,000 x 400,000, for example). The system will be lexically limited since it will be able to find similar words only in a smaller vocabulary.

# Approximate nearest neighbor
Vectorized cosine distance still may be too slow. This is where [approximate nearest neighbors](https://arxiv.org/abs/1603.09320) shines: returning approximate results but blazingly quickly. Many times you don't need exact optimal results, given we are trying to build metaphors space for ambiguity is more than welcome.

This strategy runs **~700x** faster than the original strategy 😮 