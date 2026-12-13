# Fake-drug-checker

A capstone **prototype** exploring how fake medicines might be flagged in Nigeria.

**Do not use it to decide whether a medicine is safe.** It does not look anything up in NAFDAC's register. To verify a product, contact NAFDAC or a pharmacist.

## What it does

- Checks that a NAFDAC number matches an expected pattern (for example `A4-1234` or `04-5678`)
- Checks that a barcode is 14 characters long
- Flags a few words in the product name
- Trains a random forest on 10 made-up example products

A result that passes these checks can still be a fake: a counterfeiter can copy a correctly formatted number.

## Files

- `My-Capstone-project-colab.ipynb`: main notebook
- `My_Fak_ Drug_Class_colab.ipynb`, `copy_of_welcome_to_colab.ipynb`: other versions
- `Week2_06_string_surgery_text_processing.ipynb`: coursework on text processing

The notebooks were written for Google Colab, and some cells need access to the author's Google Drive or Sheet.

## Next steps

- Look up numbers in an official register
- Collect real, labelled examples and evaluate on data the model has not seen
