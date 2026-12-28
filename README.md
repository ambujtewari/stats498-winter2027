---
layout: default
title: "Large Language Models: Principles and Practice"
permalink: /
---

# Large Language Models: Principles and Practice

**STATS 498 · Winter 2027 · University of Michigan**

*Syllabus*

An undergraduate course on the principles and practice of large language models. Students study language modeling, tokenization, embeddings, transformers, pretraining, decoding, and post-training, while progressively implementing a GPT-style language model in PyTorch.

## Course information

- **Instructor:** Ambuj Tewari · tewaria@umich.edu · Office hours: TBD
- **Lectures:** Tuesday and Thursday, 10–11:30, 2260 USB.
- **Labs:** Wednesday, 4–5:30, AUD D AH.
- **GSI:** Kevin Jin · kejin@umich.edu · Office hours: TBD.
- **Canvas:** TBD.

## Textbooks and prerequisites

- **Lectures:** Daniel Jurafsky and James H. Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), 3rd ed. (JM).
- **Labs:** Sebastian Raschka, [*Build a Large Language Model (From Scratch)*](https://www.manning.com/books/build-a-large-language-model-from-scratch) (R). [Companion GitHub repository](https://github.com/rasbt/LLMs-from-scratch).
- **Prerequisites:** An undergraduate deep learning course; familiarity with Python, PyTorch, probability, and linear algebra.

Lectures emphasize concepts and mathematical foundations using JM. Labs follow R to build, train, test, and adapt a language model. Labs generally reinforce material introduced in preceding lectures.

## Learning outcomes

By the end of the course, students should be able to explain language-model objectives and evaluation; implement tokenization, attention, and a decoder-only transformer; train and evaluate small language models; load and verify pretrained GPT-2 weights; and perform basic fine-tuning and instruction tuning.

## Grading

| Component | Weight | Details |
| --- | --- | --- |
| Lab-based homework | 25% | Approximately 6–7 individual programming assignments, roughly every other week. |
| Exam I | 25% | Proctored, closed resource; date/time TBD. |
| Exam II | 25% | Proctored, closed resource; date/time TBD. |
| Exam III | 25% | Proctored, closed resource; date/time TBD. |

Late submissions are not accepted except for documented emergencies. Additional assignment and exam instructions will be posted on Canvas.

## Use of AI

AI tools may be used on programming homework, but students must understand, test, and take responsibility for all submitted work. AI assistance is prohibited during exams. Assignment-specific restrictions, if any, take precedence.

## Tentative course schedule

| Unit | Lectures / JM reading | Wednesday lab / Raschka reading |
| --- | --- | --- |
| 1 | Introduction to LLMs (JM 1) | Environment and PyTorch setup |
| 2 | Words, tokens, BPE, corpora (JM 2) | Text preparation and tokenization (R 2) |
| 3 | N-gram LMs, likelihood, perplexity (JM 3) | N-gram experiments and evaluation |
| 4 | Embeddings (JM 5) | Token and position embeddings (R 2) |
| 5 | Self-attention (JM 7) | Attention and Q/K/V (R 3) |
| 6 | Causal and multi-head attention (JM 7) | Causal masking and multi-head attention (R 3) |
| 7 | Transformer blocks (JM 7) | LayerNorm, MLP, residuals (R 4) |
| 8 | GPT architecture; exam review (JM 7) | Assemble GPT model (R 4) |
| 9 | Pretraining and optimization (JM 7) | Training loop and loss curves (R 5) |
| 10 | Decoding and evaluation (JM 7) | Sampling, checkpoints, GPT-2 weights (R 5) |
| 11 | Pretrained model behavior and comparison | GPT-2 weight loading and logit verification |
| 12 | Fine-tuning and adaptation (JM 8) | Classification fine-tuning (R 6) |
| 13 | Instruction tuning and LoRA (JM 8) | Instruction tuning; LoRA (R 7, App. E) |
| 14 | Preference learning, alignment, synthesis (JM 8) | Post-training demonstrations and review |

Schedule is tentative. Spring break: March 6–14. The first Wednesday (January 13) may be used for lab orientation; substantive labs begin January 20. Exact assignment dates will be announced on Canvas.

## Academic integrity

Students are expected to follow University of Michigan academic integrity policies. Suspected misconduct may be referred to the LSA Office of the Assistant Dean for Undergraduate Education. See [LSA academic integrity](https://lsa.umich.edu/lsa/academics/academic-integrity.html).

## Accessibility and well-being

Students seeking disability accommodations should contact the instructor and [Services for Students with Disabilities (SSD)](https://ssd.umich.edu/) early in the semester. Students experiencing academic or personal difficulties are encouraged to contact the instructor and consult University of Michigan student well-being resources.
