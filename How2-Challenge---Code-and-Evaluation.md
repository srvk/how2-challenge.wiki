Welcome to the how2-challenge wiki!

You will find more details here about the baseline code to reproduce the results for uni or multimodal speech recognition, machine translation and summarization as listed in the paper here. This page also holds information for model evaluation for the How2 Challenge.

## Codebase 
To install the codebase, please follow instructions here: https://github.com/lium-lst/nmtpytorch
We recommend using the pip command to install (https://github.com/lium-lst/nmtpytorch#pip), if not, installing via conda is easy as well following the .yml file provided in the repository.

## Evaluation

### Speech Recognition
For speech recognition evaluation, follow the following steps:

### Machine Translation and Summarization
For machine translation and summarization evaluation, we will use `nmtpytorch`. Please install following the instructions here https://github.com/lium-lst/nmtpytorch.

To evaluate, run:
nmtpy-coco-metrics hypothesis_file -r reference_file

This will give the results on automatic evaluation metrics like BLEU, METEOR, ROUGE etc.
