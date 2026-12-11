# Do small open models understand Amharic proverbs?

A small evaluation of whether language models that write fluent Amharic actually know what Amharic proverbs mean. I tested two 4B-parameter models on 40 proverbs I wrote an evaluation set for.

**Short version:** both models fail to complete proverbs and rarely explain them correctly, even though they score about 75-85% on a two-option multiple-choice test. The multiple-choice score is not good evidence of understanding. With the proverb removed, both models still score about 75%, so the answer options themselves are giving too much away.

This is a pilot study (40 items, one grader, two models), not a benchmark. See [Limitations](#limitations).

## Why this test

A year or two ago I tried to use ChatGPT to explain some concepts to my mom in Amharic. The first few replies were fine, but as the conversation went on I could no longer follow the Amharic it was writing: the grammar and sentence flow broke down, and it could not explain itself when I asked. ChatGPT's Amharic has improved a lot since, but the question stayed with me: how well does a model understand Amharic beyond sounding fluent?

I used proverbs because they appear in almost every Amharic conversation and their meaning is not in the words themselves; you need cultural knowledge. Standard benchmarks rarely test this.

## Dataset

40 Amharic proverbs. Each has a short conversation where the proverb is used, a correct meaning and a wrong meaning (written in English). A native Amharic speaker reviewed the meanings.

- File: `data/amharic_proverbs_40q-dataset.csv`
- Columns: `id`, `proverb`, `conversation`, `correct_meaning`, `wrong_meaning`
- The AfriqueQwen notebook applies four small text corrections at load time (see `FIXES` in the notebook) and saves the corrected file as `dataset_used.csv`.

## Experiments

The same three tests were run on both models.

1. **Completion.** Give the first half of the proverb and ask for the second half. A completion counts only if the next words match the true ending (after normalising Amharic homophone letters).
2. **Multiple choice.** Pick the correct meaning out of two options. Run in two conditions: *full* (conversation and proverb shown) and *options only* (proverb and conversation hidden). Each item is run twice, with the correct answer in position A and in position B, so a preference for one letter does not inflate the score.
3. **Open-ended.** Give only the proverb and ask what it means. I graded every answer by hand against the reference meaning as correct, partly correct, or wrong.

## Models

| | Type | Notes |
|---|---|---|
| `Qwen/Qwen3-4B-Instruct-2507` | Instruct model | Chat-style prompts. Its model card does not list Amharic. |
| `McGill-NLP/AfriqueQwen3.5-4B-50Langs` | Base model | Continued pre-training of Qwen3.5-4B-Base on 50 languages including Amharic. Loaded in 4-bit (NF4) to fit a free Kaggle T4. Plain-text prompts, no chat template. |

Because the second model is a base model, its prompts differ: completion is raw only, multiple choice reads the probability of the first answer token (A vs B), and the open-ended test uses an "It means that" prompt chosen on a 7-item pilot, with only the first sentence graded.

## Results

95% Wilson confidence intervals in brackets.

| Test | Qwen3-4B-Instruct | AfriqueQwen3.5-4B (base, 4-bit) |
|---|---|---|
| Completion, exact match | 0/40 (0-9%) | 1/40 (2%; 0-13%) |
| Multiple choice, full | 68/80 (85%; 76-91%) | 67/80 (84%; 74-90%) |
| Multiple choice, options only | 60/80 (75%; 65-83%) | 59/80 (74%; 63-82%) |
| Open-ended, correct | 0/40 (0-9%) | 6/40 (15%; 7-29%) |
| Open-ended, partly correct | 5/40 (12%; 5-26%) | 7/40 (18%; 9-32%) |
| Open-ended, wrong | 35/40 (88%; 74-95%) | 27/40 (68%; 52-80%) |

Chance on multiple choice is 50%.

AfriqueQwen also leans toward answer A: it picked A on 47/80 full trials. When the correct answer was in A it scored 37/40 (92%), and when it was in B, 30/40 (75%).

![Summary figure](afriqueqwen-4b-base/summary_figure.png)

## What I take from this

- **Fluent is not the same as knowing.** Neither model can complete a proverb, and the AfriqueQwen outputs for the first half of a proverb are fluent Amharic that has nothing to do with the real ending.
- **Multiple choice hides the gap.** Both models score about 85% with the proverb shown, but about 75% with the proverb removed. A model cannot know the meaning of a proverb it cannot see, so that 75% most likely comes from how the answer options are written (for example, wrong options that are easy to spot), not from the model's Amharic. I have not tested this yet.
- **A model trained on Amharic did only somewhat better.** AfriqueQwen got 6/40 open-ended answers correct against 0/40, but the intervals overlap, the prompts differ, and the two models differ in more than Amharic training (see below). I would not claim that Amharic training does or does not help from this.

## Limitations

- **Small sample.** 40 proverbs, so intervals are wide.
- **The two runs are not a controlled comparison.** The models differ in type (instruct vs base), size family, quantization (4-bit for AfriqueQwen only), and prompt format.
- **Answer-option artifacts.** The options-only score is far above chance for both models, so the full-condition multiple-choice scores are hard to interpret.
- **One grader, not blinded.** I graded the open-ended answers myself and knew which model produced them.
- **Strict completion metric.** Exact match can miss valid variants of a proverb.
- **Prompt choice.** The AfriqueQwen open-ended prompt was chosen on a 7-item pilot. In that run every answer was graded as sounding confident, but the prompt format forces a confident-sounding statement, so I do not treat that as evidence about the model's confidence.
- **Small rerun differences.** The 4-bit model's options-only count changed by one item between two runs (60/80 vs 59/80), so treat single-item differences as noise.

## Next steps

1. Rebuild the wrong options so both options are equally proverb-like, for example by using the correct meaning of a different proverb in the set as the wrong option. If the options-only score then falls toward 50%, the full-condition score becomes interpretable.
2. Fine-tune with a parameter-efficient method such as LoRA on a curated proverb set (proverb, conversation, correct meaning), holding out some proverbs, so a gain on unseen proverbs separates understanding from memorization.
3. Test whether tokenization of Ge'ez script affects results.
4. Add more proverbs and a second grader.

## Repository layout

```
.
├── README.md
├── data/
│   └── amharic_proverbs_40q-dataset.csv
├── qwen3-4b-instruct/
│   ├── amharic-blindspot-evaluation.ipynb
│   ├── trials.jsonl
│   ├── exp3_for_review.csv
│   ├── exp3_graded.csv
│   ├── summary_exp1.csv
│   ├── summary_exp2.csv
│   ├── summary_exp3.csv
│   └── summary_figure.png
└── afriqueqwen-4b-base/
    ├── amharic-blindspot-afriqueqwen.ipynb
    ├── dataset_used.csv
    ├── trials.jsonl
    ├── exp3_for_review.csv
    ├── exp3_graded.csv
    ├── summary_exp1.csv
    ├── summary_exp2.csv
    ├── summary_exp3.csv
    └── summary_figure.png
```

`trials.jsonl` holds every model output, so any number above can be re-checked.

## Reproducing

The notebooks were run on a free Kaggle T4 GPU.

1. Upload the proverb CSV as a Kaggle dataset (or set `CSV_PATH` in the notebook).
2. Install dependencies: `pip install -U transformers accelerate bitsandbytes`.
3. Run the cells top to bottom. Finished trials are saved to `trials.jsonl`, so a crashed session can resume.
4. For the open-ended test, fill in `my_grade` (correct / partly / wrong) and `sounded_sure` (yes / no) in `exp3_for_review.csv`, save it as `exp3_graded.csv`, and re-run the scoring cell.

## Data and models

- Qwen3-4B-Instruct-2507: https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507
- AfriqueQwen3.5-4B-50Langs: https://huggingface.co/McGill-NLP/AfriqueQwen3.5-4B-50Langs
- Original results and files: https://huggingface.co/buckets/abigiyada/Amharic-proverbs-blindspot
