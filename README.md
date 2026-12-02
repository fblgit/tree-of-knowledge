# Tree of Knowledge (ToK)

ToK is a small instruction dataset, built in May 2023, in which every answer is written in a condensed, operator-based notation instead of prose. A concept is expressed as a chain of relations (`X AS ... && part==... && ...`) using natural-language words, uppercase relational keywords and a handful of symbols.

The dataset was created to explore one question: can a language model be taught, with very little data, to emit and consume knowledge in a compact relational form that sits between free text and a knowledge graph?

> **Status.** This is a 2023 research artifact. It is kept available as-is and is not under active development. The notes below separate what is in the repository, what was observed at the time, and what has been published by others since.

## The notation

```json
{
  "instruction": "Describe energy",
  "input": "",
  "output": "Energy AS ability TO do work OR cause change WITHIN system && forms of energy==[kinetic, potential, thermal, chemical, ... [TYPES]] && conservation of energy==law STATING energy CANNOT be created OR destroyed ONLY transformed BETWEEN forms && energy sources==[fossil fuels, nuclear, solar, wind, ... [EXAMPLES]] USED TO power human activities"
}
```

| Element | Form | Role |
|---|---|---|
| Statement separator | `&&` | Splits an answer into independent relational statements. |
| Definition / grouping | `==` | Binds a term to its definition or to a list of members. |
| Relational keywords | `AS`, `AND`, `OR`, `TO`, `IN`, `OF`, `WITH`, `BETWEEN`, `USED TO`, ... | Uppercase words that mark the relation between two spans. |
| Elision with hint | `... [TYPES]` | Marks a list as deliberately truncated and names the category of what was left out. Most frequent hints: `EXAMPLES`, `VARIETIES`, `TYPES`, `TECHNIQUES`, `CHARACTERISTICS`. |
| Consequence | `=>` | Rare; present in a few early entries only. |

The notation was never formalised. There is no grammar and no parser, the keyword vocabulary is open, and usage is not fully consistent across entries.

## Repository contents

All files are JSON arrays of Alpaca-style records (`instruction`, `input`, `output`).

| File | Entries | Description |
|---|---:|---|
| `data-foundation.json` | 147 | The hand-curated seed set that defined the notation and was used to fine-tune the first extraction model. |
| `sample.json` | 587 | A sample of `data/data-230521.json`. |
| `data/data-230521.json` | 3,000 | First generated release. Single-concept `Explain <term>` prompts. |
| `data/data-230522.json` | 1,754 | Second generation, produced by a model fine-tuned on ToK. 1,197 of its prompts also appear in `data-230521.json`, with different outputs. |
| `data/data-230522_and_conala.json` | 23,213 | Training mixture: the 3,000 entries of `data-230521.json` plus 20,213 code and general instruction records (10,302 with a non-empty `input`). |

The ToK entries are model-generated and have not been fact-checked, deduplicated or validated.

```python
import json

with open("data/data-230521.json") as f:
    records = json.load(f)
```

## What was observed in 2023

These are informal notes from LoRA fine-tunes of 4-bit LLaMA models (7B, 13B, 30B). No benchmark was run and no results were published; treat them as anecdotes.

- Roughly 100 examples were enough for a 30B model to reproduce the notation.
- A 30B model fine-tuned on 3,000 ToK entries produced better-formed ToK than the seed model, which is how `data-230522.json` was generated.
- A 13B model trained on the ToK and code mixture could hold a conversation, write code and emit ToK on request.
- A 7B model trained on ToK alone was poor at arithmetic; additional training on GSM8K improved it.
- Adding more instruction datasets (CoT, SuperCoT, CoNaLa, AlpacaCode, GSM8K) did not reliably help. Curation mattered more than volume, in line with LIMA [5].

## Hypotheses that were not tested

The original README proposed the following. None of them was evaluated here.

- A small model trained mostly on ToK plus natural language can be comparatively strong at reasoning.
- ToK is an efficient format for injecting new knowledge through fine-tuning.
- A ToK-trained model can serve as a compact memory or context summariser for another model.
- ToK can serve as the exchange format between the steps of multi-call methods such as Tree of Thoughts [2] or Chain-of-Knowledge [3].

The stated goals of the notation (size efficiency, faster reasoning, higher accuracy) were likewise never measured against a natural-language baseline.

## Related work

ToK was written in the weeks when the following papers appeared, and was a reaction to them:

1. Wei et al., *Symbol Tuning Improves In-Context Learning in Language Models*, EMNLP 2023. [arXiv:2305.08298](https://arxiv.org/abs/2305.08298). Fine-tunes on in-context examples whose labels are replaced by arbitrary symbols, forcing the model to learn input-label mappings from context.
2. Yao et al., *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*, NeurIPS 2023. [arXiv:2305.10601](https://arxiv.org/abs/2305.10601).
3. Li et al., *Chain-of-Knowledge: Grounding Large Language Models via Dynamic Knowledge Adapting over Heterogeneous Sources*, ICLR 2024. [arXiv:2305.13269](https://arxiv.org/abs/2305.13269).
4. Huang et al., *PRODIGY: Enabling In-context Learning Over Graphs*, NeurIPS 2023. [arXiv:2305.12600](https://arxiv.org/abs/2305.12600).
5. Zhou et al., *LIMA: Less Is More for Alignment*, NeurIPS 2023. [arXiv:2305.11206](https://arxiv.org/abs/2305.11206).

A correction to earlier versions of this README: they described PRODIGY as a validation of ToK. PRODIGY pretrains graph models for in-context learning over graph-structured data; it does not involve a textual notation, and the connection to ToK is thematic only. Similarly, the "symbols" of symbol tuning are arbitrary label substitutes, not a knowledge notation.

Later work that addresses the same questions with actual evaluation:

**Symbolic and condensed representations in language models**

6. Hu et al., *Chain-of-Symbol Prompting for Spatial Reasoning in Large Language Models*. [arXiv:2305.10276](https://arxiv.org/abs/2305.10276). Replaces natural-language descriptions in intermediate reasoning steps with condensed symbols, improving accuracy on spatial tasks while using fewer tokens.
7. Xu et al., *Symbol-LLM: Towards Foundational Symbol-centric Interface for Large Language Models*, ACL 2024. [arXiv:2311.09278](https://arxiv.org/abs/2311.09278). Trains on 34 tasks across about 20 symbolic families with a two-stage procedure that preserves natural-language ability. The closest published treatment of the "mix symbolic and natural-language training data" idea.
8. Xu et al., *Faithful Logical Reasoning via Symbolic Chain-of-Thought*, ACL 2024. [arXiv:2405.18357](https://arxiv.org/abs/2405.18357). Translates the context into a formal symbolic language, then plans, solves and verifies in it.

**Concise intermediate text**

9. Jiang et al., *LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models*, EMNLP 2023. [arXiv:2310.05736](https://arxiv.org/abs/2310.05736).
10. Xu et al., *Chain of Draft: Thinking Faster by Writing Less*. [arXiv:2502.18600](https://arxiv.org/abs/2502.18600). Minimal intermediate reasoning that matches chain-of-thought accuracy at a fraction of the tokens.

**Graph-structured reasoning and knowledge**

11. Besta et al., *Graph of Thoughts: Solving Elaborate Problems with Large Language Models*, AAAI 2024. [arXiv:2308.09687](https://arxiv.org/abs/2308.09687).
12. Sun et al., *Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph*, ICLR 2024. [arXiv:2307.07697](https://arxiv.org/abs/2307.07697).
13. Edge et al., *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*. [arXiv:2404.16130](https://arxiv.org/abs/2404.16130). Uses a language model to extract an entity graph from text and summarises it hierarchically.

### Timeline

Dates are the first arXiv submission (v1) of each paper and the commit dates of this repository.

| Date | Event |
|---|---|
| 2023-05-15 | Symbol tuning [1] |
| 2023-05-17 | Tree of Thoughts [2]; Chain-of-Symbol [6] |
| 2023-05-18 | LIMA [5] |
| **2023-05-20** | **ToK: first commit (README with the notation and examples)** |
| **2023-05-21** | **ToK: seed set and first 3,000 entries** |
| 2023-05-21 | PRODIGY [4] |
| 2023-05-22 | Chain-of-Knowledge [3] |
| **2023-05-22** | **ToK: second generation and code mixture** |
| 2023-07-15 | Think-on-Graph [12] |
| 2023-08-18 | Graph of Thoughts [11] |
| 2023-10-09 | LLMLingua [9] |
| 2023-11-15 | Symbol-LLM [7] |
| 2024-04-24 | GraphRAG [13] |
| 2024-05-28 | Symbolic Chain-of-Thought [8] |
| 2025-02-25 | Chain of Draft [10] |

Chain-of-Symbol [6] is concurrent work: its v1 was submitted on 2023-05-17 15:07 UTC, and the first commit of this repository is dated 2023-05-20 12:22 UTC, just under three days later. The original README carried the date 19.05.2023 in its heading, which predates the first commit by a day and cannot be verified from the git history. The other entries under "later work" follow ToK by two to twenty-one months. They are independent of this repository and use different notations and tasks; the timeline establishes ordering, not influence or validation.

## Limitations

- Model-generated content with no factual verification.
- No formal specification of the notation; outputs cannot be parsed or checked mechanically.
- No quantitative evaluation of any kind.
- Coverage is single-concept definitions; multi-concept prompts and the planned `LEAF` / `TREE` / `EXPAND` / `CONTEXT` variants were not built.
- File naming is date-based and the files overlap, as described above.

## History

- 2023-05-20: first release with illustrative examples.
- 2023-05-21: seed set (`data-foundation.json`) and first 3,000 generated entries.
- 2023-05-22: second generation and the combined code mixture.
- 2023-05-23 to 2023-05-27: dataset-mixture experiments on 7B, 13B and 30B models.
- 2023-06-19: last content update; generation paused.

## License

GPL-3.0. See [LICENSE](LICENSE).

## Citation

```bibtex
@misc{tree-of-knowledge,
  author = {Xavier Marcelo},
  title = {Tree of Knowledge: ToK aka Tree of Knowledge dataset for Large Language Models LLM},
  year = {2023},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/fblgit/tree-of-knowledge}},
}
```
