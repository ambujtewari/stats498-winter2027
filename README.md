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
- **Canvas:** [Course Canvas site](https://umich.instructure.com/courses/910137/).

## Textbooks and prerequisites

- **Lectures:** Daniel Jurafsky and James H. Martin, [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), 3rd ed. (JM). Since the textbook is under construction, the [version of record for this course (August 19, 2026)](https://umich.instructure.com/courses/910137/files?preview=49541450) has been saved on Canvas.
- **Labs:** Sebastian Raschka, [*Build a Large Language Model (From Scratch)*](https://www.manning.com/books/build-a-large-language-model-from-scratch) (R). [Companion GitHub repository](https://github.com/rasbt/LLMs-from-scratch).
- **Prerequisites:** An undergraduate deep learning course; familiarity with Python, PyTorch, probability, and linear algebra.

Lectures emphasize concepts and mathematical foundations using JM. Labs follow R to build, train, test, and adapt a language model. Labs generally reinforce material introduced in preceding lectures.

## Learning outcomes

By the end of the course, students should be able to explain language-model objectives and evaluation; implement tokenization, attention, and a decoder-only transformer; train and evaluate small language models; load and verify pretrained GPT-2 weights; and perform basic fine-tuning and instruction tuning.

## Grading

| Component | Weight | Details |
| --- | --- | --- |
| Lab-based homework | 25% | Approximately 6–7 individual programming assignments, roughly every other week. |
| Canvas quizzes | 25% | Quizzes administered roughly weekly to reinforce lecture material and prepare students for exams. |
| Exam I | 25% | Proctored, closed resource; date/time TBD. |
| Exam II | 25% | Proctored, closed resource; date/time TBD. |

Late submissions are not accepted except for documented emergencies. Additional assignment, quiz, and exam instructions will be posted on Canvas.

## Use of AI

- **Programming homework:** Generative AI tools may be used, but students must understand, test, and take responsibility for all submitted work.
- **Canvas quizzes:** Generative AI assistance is permitted but discouraged. Students are encouraged to complete quizzes independently, as they are intended to help students prepare for exams.
- **Exams:** AI assistance is prohibited.

Assignment-specific restrictions, if any, take precedence.

## Course outline

| Unit | Lecture topics / JM readings | Lab topics / Raschka readings |
| --- | --- | --- |
| 1 | Introduction to LLMs (JM 1) | Environment and PyTorch setup |
| 2 | Words, tokens and corpora (JM 2.1–2.5) | Text preparation and tokenization (R 2) |
| 3 | N-gram language models (JM 3.1–3.6) | N-gram experiments and evaluation |
| 4 | Embeddings (JM 5.1–5.5) | Token and position embeddings (R 2) |
| 5 | Attention (JM 7.1) | Attention and Q/K/V (R 3) |
| 6 | Transformer blocks and parallel computation (JM 7.2–7.3) | Causal and multi-head attention (R 3) |
| 7 | Token and positional embeddings (JM 7.4) | LayerNorm, MLP, residuals (R 4) |
| 8 | Language modeling head (JM 7.5) | Assemble GPT model (R 4) |
| 9 | Decoding (JM 7.6) | Training loop and loss curves (R 5) |
| 10 | Pretraining (JM 7.7) | Sampling and checkpoints (R 5) |
| 11 | Contemporary LLMs (JM 7.8) | GPT-2 weight loading and verification (R 5) |
| 12 | Instruction tuning (JM 8.1) | Classification fine-tuning (R 6) |
| 13 | Parameter-efficient fine-tuning (JM 8.2) | Instruction tuning and LoRA (R 7, App. E) |
| 14 | Preference learning and alignment (JM 8.3–8.4) | Post-training demonstrations |

Units represent conceptual topics rather than calendar weeks. Detailed lecture and lab schedules, assigned readings, slides, and assessment dates will be available on Canvas.

Spring break: March 6–14. The first Wednesday (January 13) may be used for lab orientation; substantive labs begin January 20.

## Academic integrity

Students are expected to follow University of Michigan academic integrity policies. Suspected misconduct may be referred to the LSA Office of the Assistant Dean for Undergraduate Education. See [LSA academic integrity](https://lsa.umich.edu/lsa/academics/academic-integrity.html).

## Accessibility and well-being

Students seeking disability accommodations should contact the instructor and [Services for Students with Disabilities (SSD)](https://ssd.umich.edu/) early in the semester. Students experiencing academic or personal difficulties are encouraged to contact the instructor and consult University of Michigan student well-being resources.
