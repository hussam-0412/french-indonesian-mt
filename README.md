# French–Indonesian Machine Translation

COE025 Project 4 · Group Coders

We compare direct translation with translation through English in both directions between French and Indonesian. The controlled comparison uses `facebook/nllb-200-distilled-600M` on the same held-out sentences, with beam size 4 and seed 42. The English route saves its intermediate translations so each step can be inspected.

## Data and evaluation

The test set uses 1,012 aligned examples from Meta's FLORES-200 `devtest` split in French, Indonesian and English. The preparation code aligns the three languages by ID and normalizes Unicode and whitespace. The experiments also use FLORES-200 `dev` for judge calibration, 20 hand-written French messages for fact preservation, and 30,000 French–Indonesian OPUS TED2020 pairs for LoRA training. The archived material includes the test references, normalized test CSV, per-sentence translations and training metadata. The exact raw TED2020 extract, filtered training pairs and adapter weights are absent from the archived material.

| Direction | NLLB-600M direct BLEU | NLLB-600M via English BLEU |
| --- | ---: | ---: |
| French → Indonesian | 30.81 | 30.45 |
| Indonesian → French | 30.75 | 32.03 |

Corpus BLEU gives a common reference-based comparison. Character-level chrF and chrF++ add sensitivity to partial word matches and inflection. The fact test examines whether the translation preserves details such as times, names and negation. The judge analysis records blind A/B, swapped A/B and reference-assisted votes. Cohen's kappa measures agreement with an audited answer key for each direction. The archived bilingual-review sheets are blank. See `results_flores.csv`, `paired_comparisons.csv`, `judge_calibration.csv` and `README.txt` inside the results archive for the full results and provenance.

## Repository files

| Path | Contents |
| --- | --- |
| `Project4_MT_French_Indonesian.ipynb` | Colab workflow for data preparation, translation, evaluation, judging and LoRA training. |
| `project4_mt_french_indonesian.py` | Python export of the experiment workflow. |
| `Project4_test_data.zip` | Test references, critical-fact items, spreadsheet, judge records and example outputs. |
| `project4_outputs_v2.zip` | Saved translations, pivot intermediates, normalized test CSV, score tables, plots and run records. The workflow can restore these cached runs from the repository root. |
| `Project4_French_Indonesian_MT.pptx` | Presentation and examples. |
| `contributions/` | Individual team-member contribution records. |
| `.gitignore` | Local caches, environments and generated output folders. |

## Recompute a saved result

From a checkout, extract the two archives into a separate directory and run the following commands. They score French → Indonesian for the NLLB-600M direct route without running a model. Use `S04.txt` for the matching English-pivot route. For Indonesian → French, use files under `runs/id-fr/` and switch the reference to `flores_devtest.fr`.

```bash
python -m pip install sacrebleu==2.4.3
unzip -q Project4_test_data.zip -d audit
unzip -q project4_outputs_v2.zip -d audit
sacrebleu audit/Project4_test_data/flores_devtest.id \
  -i audit/outputs_p4/runs/fr-id/S03.txt -m bleu chrf -w 2
sacrebleu audit/Project4_test_data/flores_devtest.id \
  -i audit/outputs_p4/runs/fr-id/S03.txt -m chrf --chrf-word-order 2 -w 2
```

For the full workflow, open the notebook in a GPU-enabled Colab runtime. The recorded translation runs used a Tesla T4. The provenance file identifies the runs that were reused and the analyses that were recomputed on CPU. The notebook is supplied without embedded outputs. The results archive contains the saved outputs.

## Data attribution

FLORES-200 is from Meta's NLLB team under CC BY-SA 4.0. This repository uses the French, Indonesian and English `devtest` references and an aligned CSV with Unicode and whitespace normalization. [FLORES-200 release](https://github.com/facebookresearch/flores/tree/main/flores200) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

The LoRA workflow sources its parallel text from OPUS TED2020. [OPUS TED2020](https://opus.nlpl.eu/datasets/TED2020)
