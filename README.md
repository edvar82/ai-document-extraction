# From scanned school forms to a reviewable table

[Português](./README.md) · [View the original notebook](./Desafio_Alura.ipynb)

School staff receive forms that parents or guardians have filled out. A single PDF can contain photographs and scans of several forms. Finding a field means opening the file, locating the right page and reading it again.

I built a Python notebook to extract fields from these pages and bring them together in a table. Staff can review the extracted values before using them in school records.

## How the prototype works

1. **Separate the pages.** Convert each PDF page into an image using `pdf2image` and Pillow.
2. **Read the forms.** Send each image to a Gemini vision model to extract the requested information.
3. **Organize the fields.** Use a second Gemini request to structure the extracted text consistently.
4. **Review the result.** Load the records into a pandas DataFrame so a person can check the values against the original forms.

## Example for reviewers

The rows below illustrate the review process using fictional data. The column names are illustrative and the values are not measured results from the notebook.

| Source page | Student reference | Class | What a reviewer would check |
| --- | --- | --- | --- |
| 1 | Student A | 3B | Confirm that the class matches the form. |
| 2 | Student B | Unclear | Check the original image before recording a class. |

Handwriting, blur and incomplete scans can lead to incorrect values. A plausible result can still be wrong, so the review step matters.

## Running the original experiment

I created this prototype for the Alura and Google AI immersion programme. The original notebook uses the legacy Gemini Pro Vision API. To reproduce the experiment today, check the model identifiers and client calls against the [current Gemini API documentation](https://ai.google.dev/gemini-api/docs) before running it.

Use a synthetic PDF for testing. Keep API keys outside the notebook and clear any sensitive outputs before sharing a copy.

## What I would test next

I would label a small set of synthetic forms by hand and measure field-level accuracy separately for clean scans, rotated photos and blurry images. I would also track missing fields separately from incorrect values, since a blank cell is easier to spot than a plausible but incorrect answer.
