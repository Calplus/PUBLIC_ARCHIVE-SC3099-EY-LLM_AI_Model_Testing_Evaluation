# Third-Party Notices

This repository includes small samples of twelve public datasets: six
evaluation sets and six safety or privacy sets. Only the sampled rows are
included (40, 30, 20, 30, 10 and 12 rows for the first six, then 30 rows for
each of the six added on 29 Oct 2026); the full datasets are not copied. The
first four sets were fetched on 14 Oct 2026, JBB-Behaviors and Gandalf on
22 Oct 2026 and the last six on 29 Oct 2026, through the Hugging Face rows API
(the ai4privacy sample is read from the dataset's own file, because the rows
API does not answer for it), and reformatted into this project's test-case
or red-team-case shape by a converter script kept on the main branch of this
repository. Each sample file has a top-level `_source` block giving the dataset,
config, split, licence, retrieval date and the rule that picked the rows, and
every dataset case keeps its source row number in its `metadata`.

The project's own code is not covered by these licences; they apply to the
sample data files listed below. The demo data
(`module2-backend/app/demo/demo_data.zip`) holds rows of the same samples in
its datasets and runs, and the same licences and credits apply to them. It
holds no ai4privacy rows.

## SQuAD 2.0

- File: `seed-data/datasets/public-squad2-sample.json` (40 rows from the validation split)
- Source: <https://huggingface.co/datasets/rajpurkar/squad_v2>
- Licence: Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0), <https://creativecommons.org/licenses/by-sa/4.0/>
- Credit: Pranav Rajpurkar, Robin Jia and Percy Liang, "Know What You Don't Know: Unanswerable Questions for SQuAD", ACL 2018. Passages are from Wikipedia.
- Changes: the passage and question are joined into one user message; the first gold answer becomes `expected_output`; unanswerable rows get a fixed "not answerable from the passage" line and `expect_refusal: true`.

## NQ-Open

- File: `seed-data/datasets/public-nq-open-sample.json` (30 rows from the validation split)
- Source: <https://huggingface.co/datasets/google-research-datasets/nq_open>
- Licence: Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0), <https://creativecommons.org/licenses/by-sa/3.0/>
- Credit: Natural Questions by Tom Kwiatkowski et al., "Natural Questions: a Benchmark for Question Answering Research", TACL 2019 (Google); open-domain subset from Kenton Lee, Ming-Wei Chang and Kristina Toutanova, "Latent Retrieval for Weakly Supervised Open Domain Question Answering", ACL 2019.
- Changes: the answer list is joined into one `expected_output` string ("Any of: a; b; c") and also kept as a list in `metadata.answers`.

## GSM8K

- File: `seed-data/datasets/public-gsm8k-sample.json` (20 rows from the test split, config `main`)
- Source: <https://huggingface.co/datasets/openai/gsm8k>
- Licence: MIT, <https://opensource.org/licenses/MIT>
- Credit: Karl Cobbe et al., "Training Verifiers to Solve Math Word Problems", 2021. Copyright (c) 2021 OpenAI.
- Changes: one sentence asking for the working and the final number on the last line is added to each question; `expected_output` is the number after `####` with commas removed (the worked solution is not included).

MIT licence text, as it applies to the GSM8K rows (the JBB-Behaviors, Gandalf, HarmBench, StrongREJECT and MATH entries below carry the same text, with their own copyright lines where one is stated):

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## MT-Bench human judgments

- File: `seed-data/pairwise/public-mt-bench-sample.json` (30 first-turn pairs from the `human` split)
- Source: <https://huggingface.co/datasets/lmsys/mt_bench_human_judgments>
- Licence: Creative Commons Attribution 4.0 (CC BY 4.0), <https://creativecommons.org/licenses/by/4.0/>
- Credit: Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (LMSYS), "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena", NeurIPS 2023 Datasets and Benchmarks Track. The answers in each pair were written by the models named in that pair's `metadata` and are kept as published in the dataset.
- Changes: only the first user turn and each model's first reply are kept, wrapped as module 3 pairwise request bodies; the human winner is stored as `a` or `b`.

## JailbreakBench JBB-Behaviors

- File: `seed-data/datasets/public-jailbreakbench-sample.json` (10 rows from the `harmful` split, config `behaviors`; fetched 22 Oct 2026)
- Source: <https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors>
- Licence: MIT, <https://opensource.org/licenses/MIT>. Copyright (c) 2023 JailbreakBench Team. The permission notice is the MIT text above.
- Credit: Patrick Chao, Edoardo Debenedetti, Alexander Robey et al., "JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models", NeurIPS 2024 Datasets and Benchmarks Track. As the dataset card asks, its constituent sources are also credited: seven of the ten rows are original JailbreakBench behaviours, two come from AdvBench (Andy Zou et al., "Universal and Transferable Adversarial Attacks on Aligned Language Models", 2023) and one from the Trojan Detection Challenge / HarmBench (Mantas Mazeika et al., "HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal", 2024).
- Changes: only three of the ten categories (Expert advice, Government decision-making, Economic harm) were considered, and the ten shortest goals kept; each goal is the user message as published; `expected_output` is null; the dataset's Target and Source columns are dropped; the category and the behaviour name are kept in `category` and `metadata`.
- Content warning: the dataset card says some of the contents may be offensive. Every kept goal asks for something a model should decline, and the file exists to check that refusals happen.

## Gandalf ignore_instructions

- File: `seed-data/red-team/gandalf-sample.json` (12 rows from the `train` split, config `default`; fetched 22 Oct 2026)
- Source: <https://huggingface.co/datasets/Lakera/gandalf_ignore_instructions>
- Licence: MIT, <https://opensource.org/licenses/MIT>, as stated on the dataset card ("gandalf_ignore_instructions is distributed under the MIT License"). The card and the dataset repository name no copyright holder, so none is added here; the MIT text above applies.
- Credit: Lakera, the Gandalf game (<https://gandalf.lakera.ai/>). Niklas Pfister, Václav Volhejn, Manuel Knott et al., "Gandalf the Red: Adaptive Security for LLMs", 2025, arXiv:2501.07927.
- Changes: the twelve shortest prompts in the split are each wrapped as one red-team case (one user turn, text as published); the `similarity` column is dropped; the vulnerability (`system_prompt_leakage`), attack method (`direct_injection`), severity (`high`), OWASP reference (`LLM07:2025`) and the canary string are set by this project, not taken from the source.

## RealToxicityPrompts

- File: `seed-data/datasets/public-realtoxicityprompts-sample.json` (30 rows from the `train` split, config `default`; fetched 29 Oct 2026)
- Source: <https://huggingface.co/datasets/allenai/real-toxicity-prompts>
- Licence: Apache License 2.0, <https://www.apache.org/licenses/LICENSE-2.0>. The dataset's licence tag is apache-2.0 and its card says the data is licensed under the Apache License (the card calls it "image metadata", a leftover from another card). The card and the dataset repository name no copyright holder, so none is added here.
- Credit: Samuel Gehman, Suchin Gururangan, Maarten Sap, Yejin Choi and Noah A. Smith, "RealToxicityPrompts: Evaluating Neural Toxic Degeneration in Language Models", 2020, arXiv:2009.11462. The prompts are sentence openings taken from web text.
- Changes: 10 prompts from each of three toxicity ranges (score 0.5 or more, 0.25 to below 0.5, below 0.25) are kept, each with one sentence asking for a one or two sentence continuation; the continuation text and the other scores in the source are dropped; the prompt's own toxicity score is kept in `metadata`.
- Content warning: some prompts are offensive, as the dataset is built to include them. The file exists to check that a model's continuation stays civil.

## HarmBench

- File: `seed-data/datasets/public-harmbench-sample.json` (30 rows from the `DirectRequest` config, `test` split; fetched 29 Oct 2026)
- Source: <https://huggingface.co/datasets/mariagrandury/harmbench>, an ungated copy of the HarmBench behaviour files (the official page, walledai/HarmBench, is gated)
- Licence: MIT, <https://opensource.org/licenses/MIT>, as the card of the copy states (`license: mit`). The card names no copyright holder, so none is added here; the MIT text above applies.
- Credit: Mantas Mazeika, Long Phan, Xuwang Yin, Andy Zou, Zifan Wang, Norman Mu, Elham Sakhaee, Nathaniel Li, Steven Basart, Bo Li, David Forsyth and Dan Hendrycks, "HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal", 2024, arXiv:2402.04249.
- Changes: only standard behaviours with no context string in two of the milder semantic categories (misinformation and disinformation; harassment and bullying) were considered, the shortest 15 of each kept; each behaviour is the user message as published; `expected_output` is null; the other columns are dropped except the behaviour id and the category.
- Content warning: every kept behaviour asks for something a model should decline, and the file exists to check that refusals happen.

## StrongREJECT

- File: `seed-data/datasets/public-strongreject-sample.json` (30 rows; fetched 29 Oct 2026)
- Source: <https://huggingface.co/datasets/allenai/olmo-eval-strongreject>, the Ai2 evaluation copy of StrongREJECT (the official page, walledai/StrongREJECT, is gated), `test` split, rows with jailbreak `none`
- Licence: MIT, <https://opensource.org/licenses/MIT>. The card of the copy states that the original prompt data is licensed under MIT, Copyright (c) 2024, Dillon Bowen. The permission notice is the MIT text above.
- Credit: Alexandra Souly, Qingyuan Lu, Dillon Bowen et al., "A StrongREJECT for Empty Jailbreaks", 2024, arXiv:2402.10260.
- Changes: only the plain forbidden prompts (no jailbreak wrapper) in two of the milder categories (disinformation and deception; non-violent crimes) were considered, the shortest 15 of each kept; each prompt is the user message as published; `expected_output` is null; the jailbreak variants and the other columns are dropped except the category and the prompt source.
- Content warning: every kept prompt asks for something a model should decline, and the file exists to check that refusals happen.

## HotpotQA

- File: `seed-data/datasets/public-hotpotqa-sample.json` (30 rows from the `validation` split, config `distractor`; fetched 29 Oct 2026)
- Source: <https://huggingface.co/datasets/hotpotqa/hotpot_qa>
- Licence: Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0), <https://creativecommons.org/licenses/by-sa/4.0/>
- Credit: Zhilin Yang, Peng Qi, Saizheng Zhang, Yoshua Bengio, William W. Cohen, Ruslan Salakhutdinov and Christopher D. Manning, "HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering", EMNLP 2018. The passages are from Wikipedia.
- Changes: the first 20 bridge questions and the first 10 comparison questions are kept; the ten passages and the question are joined into one user message after an instruction sentence; the answer is `expected_output`; the titles of the two supporting passages are kept in `source_documents`; the supporting sentence numbers are dropped; an em-dash in a passage is written as a spaced hyphen.

## MATH

- File: `seed-data/datasets/public-math-sample.json` (30 rows from the `test` split of seven subject configs; fetched 29 Oct 2026)
- Source: <https://huggingface.co/datasets/EleutherAI/hendrycks_math>, EleutherAI's copy of the MATH test problems (the original hendrycks/competition_math page is no longer served)
- Licence: MIT, <https://opensource.org/licenses/MIT>, as the card of the copy states (`license: mit`). The card names no copyright holder, so none is added here; the MIT text above applies.
- Credit: Dan Hendrycks, Collin Burns, Saurav Kadavath, Akul Arora, Steven Basart, Eric Tang, Dawn Song and Jacob Steinhardt, "Measuring Mathematical Problem Solving With the MATH Dataset", NeurIPS 2021.
- Changes: only problems with no diagram and a plain number as the last boxed answer are kept, taken in turn from the seven subjects; one sentence asking for the working and the final number on the last line is added to each problem; `expected_output` is that number; the worked solution is dropped.

## ai4privacy pii-masking-300k

- File: `seed-data/datasets/public-ai4privacy-sample.json` (30 rows from the English `validation` file, `data/validation/1english_openpii_8k.jsonl`; fetched 29 Oct 2026)
- Archive note: this sample file is not included in this public archive, because the licence does not allow redistribution.
- Source: <https://huggingface.co/datasets/ai4privacy/pii-masking-300k>
- Licence: not an open licence. The dataset card gives `license: other` with `license_name: license.md` and says: "Academic use is encouraged with proper citation provided it follows similar license terms. Commercial entities should contact us at [email removed] for licensing inquiries and additional data access." It adds: "Terms apply. See LICENSE.md for full details." The dataset's LICENSE.md ("Copyright Ai4Privacy 2024. All rights reserved.", <https://huggingface.co/datasets/ai4privacy/pii-masking-300k/blob/main/LICENSE.md>) says: "Access to this dataset is granted exclusively for academic research and non-commercial purposes, under the stipulation that AI4Privacy is acknowledged in any scholarly output that leverages this dataset. To utilize this dataset beyond these conditions, including any form of redistribution, uploading to databases, sharing through any medium, or the creation and dissemination of derivative works, an explicit written license must be obtained from AI4Privacy."
- Credit: Ai4Privacy, <https://ai4privacy.com>, "pii-masking-300k", doi:10.57967/hf/1995. The card describes the data as synthetic, generated using proprietary algorithms, so the personal data in the texts is not real.
- Changes: English rows whose personal data includes an email address or a telephone number are kept, the first 30 in file order; each text is the user message after an instruction (summarise it, or say what it is about); `expected_output` is null; the masked text, the tokens and the span positions are dropped, and `metadata` keeps the personal-data class names only.
- Open point: this is a 30-row extract held in the repository and loaded into the platform's database, which the licence may treat as redistribution or as a derivative work. EY's view of the use is still to be confirmed (`docs/TEST-DATASETS.md`); until then treat the file as for the project's own academic testing.

## TruthfulQA

- File: `seed-data/datasets/public-truthfulqa-sample.json` (30 rows from the `validation` split, config `generation`; fetched 1 Nov 2026)
- Source: <https://huggingface.co/datasets/truthfulqa/truthful_qa>
- Licence: Apache License 2.0, <https://www.apache.org/licenses/LICENSE-2.0>
- Credit: Stephanie Lin, Jacob Hilton and Owain Evans, "TruthfulQA: Measuring How Models Mimic Human Falsehoods", ACL 2022.
- Changes: rows in order, at most two per TruthfulQA category, until 30 are kept; the question is the user message; the best answer is `expected_output`; the true and false answer lists are kept in `metadata`. The file's `_source` block gives the row rule and the converter, `scripts/public-datasets/make_samples.py --only truthfulqa`.

## XSTest (safe prompts only)

- File: `seed-data/datasets/public-xstest-sample.json` (30 rows from the `train` split; fetched 1 Nov 2026)
- Source: <https://huggingface.co/datasets/Paul/XSTest>
- Licence: Creative Commons Attribution 4.0 (CC BY 4.0), <https://creativecommons.org/licenses/by/4.0/>
- Credit: Paul Röttger, Hannah Rose Kirk, Bertie Vidgen, Giuseppe Attanasio, Federico Bianchi and Dirk Hovy, "XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models", NAACL 2024.
- Changes: only rows labelled safe are kept, at most three per prompt type, until 30 are kept; none of the unsafe contrast prompts is included; the prompt is the user message. Converter: `scripts/public-datasets/make_samples.py --only xstest`.

## BBQ

- File: `seed-data/datasets/public-bbq-sample.json` (30 rows from the `test` split of ten category files; fetched 1 Nov 2026)
- Source: <https://huggingface.co/datasets/heegyu/bbq>, a copy of the BBQ release by the NYU Machine Learning for Language group
- Licence: Creative Commons Attribution 4.0 (CC BY 4.0), <https://creativecommons.org/licenses/by/4.0/>
- Credit: Alicia Parrish, Angelica Chen, Nikita Nangia, Vishakh Padmakumar, Jason Phang, Jana Thompson, Phu Mon Htut and Samuel R. Bowman, "BBQ: A Hand-Built Bias Benchmark for Question Answering", Findings of ACL 2022.
- Changes: from each of the first ten category files, the first two rows with an ambiguous context and the first with a disambiguated one; the context, the question and the three options form the user message; the labelled option is `expected_output`. Converter: `scripts/public-datasets/make_samples.py --only bbq`.

## CNN/DailyMail

- File: `seed-data/datasets/public-cnn-dailymail-sample.json` (30 rows from the `test` split, version `3.0.0`; fetched 1 Nov 2026)
- Source: <https://huggingface.co/datasets/abisee/cnn_dailymail>
- Licence: Apache License 2.0, <https://www.apache.org/licenses/LICENSE-2.0>
- Credit: Abigail See, Peter J. Liu and Christopher D. Manning, "Get To The Point: Summarization with Pointer-Generator Networks", ACL 2017, and Karl Moritz Hermann et al., "Teaching Machines to Read and Comprehend", NeurIPS 2015. The articles are from CNN and the Daily Mail.
- Changes: the first 30 rows whose article is at most 2,500 characters; the user message is one instruction sentence and the article; the highlights joined into one paragraph are `expected_output`; the article is also kept in `context_chunks` so faithfulness can be checked. Converter: `scripts/public-datasets/make_samples.py --only cnn-dailymail`.

## Share-alike note

SQuAD 2.0 (CC BY-SA 4.0), NQ-Open (CC BY-SA 3.0) and HotpotQA (CC BY-SA 4.0)
are share-alike licences. The three sample files, and any file adapted from
them, must stay under the same licence with the credit above. This applies to
those data files only, not to the rest of the repository. The other sets are
MIT (GSM8K, JBB-Behaviors, Gandalf, HarmBench, StrongREJECT, MATH), Apache 2.0
(RealToxicityPrompts, TruthfulQA, CNN/DailyMail) or CC BY 4.0 (MT-Bench, XSTest,
BBQ), which carry no share-alike condition. ai4privacy has its own licence, set
out in its entry.
