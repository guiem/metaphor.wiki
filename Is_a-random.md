Detects **nouns** in your sentence using NLP [PoS tagging](https://en.wikipedia.org/wiki/Part-of-speech_tagging) and generates a metaphor following this structure: 

"`your_noun` IS A `random_adjective` + `random_noun`"

The resultant metaphor is _somehow_ related to the original input in the sense that it uses the nouns that appear in the input, but the metaphor won't make any sense due to its randomness.

If the input sentence contains more than one noun, the IS A strategy will chain different metaphors using random connectors ('and', 'whereas', 'on the other hand', 'yet').

It was originally created to test the noun PoS tagging using NLP.

## Examples

| Input sentence | Metaphor |
| -------------- | -------- |
| *The house is big* | *House is a foresighted hink* |
| *Her house was big with beautiful blue walls* | *House is an unappliable fatherlessness . In other words, Blue is a fibrillose recency yet Walls is an accelerando air* |

