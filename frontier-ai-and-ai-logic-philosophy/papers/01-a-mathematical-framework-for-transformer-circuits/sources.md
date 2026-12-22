# Sources

## Paper

- Title: A Mathematical Framework for Transformer Circuits
- Authors: Nelson Elhage, Neel Nanda, Catherine Olsson, and colleagues
- Affiliation: Anthropic
- Date: 22 December 2021
- URL: https://transformer-circuits.pub/2021/framework/index.html
- Anthropic summary: https://www.anthropic.com/research/a-mathematical-framework-for-transformer-circuits

## Related speech

- Title: Vienna Godel Lecture 2026: Geoffrey Hinton, "Is AI Like Us and Will It Like Us?"
- Speaker: Geoffrey Hinton
- Channel: TU Wien Informatics
- Published: 24 October 2026
- URL: https://www.youtube.com/watch?v=TNffIt8eRb0
- Relation to the paper: thematic, not a walkthrough. The lecture explains word meaning as feature vectors, transformers as iterative fitting of those vectors, and the contrast between symbolic logic and neural networks. The paper gives a mechanistic account of small attention-only transformers.

## Translation

- Title: Hinton: AI like us? Will it like us?
- URL: https://mp.weixin.qq.com/s/De_OzKtJq6-E_DmkFaxhZQ
- Language: Chinese
- Notes: Translation and commentary of the Godel lecture. Used as a reading aid for the speech, not as a substitute for the video or the paper.

## Figures and examples used from the paper

- Residual stream as a communication channel
- Attention head split into QK and OV circuits
- Zero-layer model as a bigram table `W_U W_E`
- One-layer skip-trigram `A ... B -> C`
- Two-layer induction pattern `[a][b] ... [a] -> [b]`
- Harry Potter paragraph examples with repeated names such as Dursley and Potter
- Random repeated token sequences as a stress test for induction heads

## Follow-up paper, not required for this study

- In-context Learning and Induction Heads: https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html
