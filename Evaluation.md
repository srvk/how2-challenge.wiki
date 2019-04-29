Welcome to the how2-challenge wiki!

You will find more details here about the baseline code to reproduce the results for uni or multimodal speech recognition, machine translation and summarization as listed in the paper here. This page also holds information for model evaluation for the How2 Challenge.

## Baseline Codebase 
To install the codebase, please follow instructions here: https://github.com/lium-lst/nmtpytorch
We recommend using the pip command to install (https://github.com/lium-lst/nmtpytorch#pip), if not, installing via conda is easy as well following the .yml file provided in the repository.

## Evaluation

### Submission details
To submit your results to the How2 Challenge on ASR, MT or Summarization, please follow the steps below.

***Method 1***
1. Run your model and obtain hypothesis file 
2. Score using the evaluation instructions below
3. Submit your scores (either WER/BLEU/METEOR/ROUGE) through the submission portal on https://srvk.github.io/how2-challenge/
4. We will verify your scores and update the challenge leaderboard.

***Method 2***
Email the output files to `how2challenge@gmail.com` with the following naming style:
`${teamname}_${(asr/mt/sum)}_${(unimodal/multimodal)}_${modelname}` eg. `cmu_asr_unimodal_baseline` or `cmu_sum_multimodal_hierarchical-attn`. Please send a short description of every output file you submit. Please note that the input and output files are parallel based on just line numbers. Hence, it is important to maintain the same sequence of lines in the files you submit or else your models will be scored wrongly. After evaluation, we will update the challenge leaderboard with your results.

We wish you the best for the challenge! Remember that the challenge is open until the very last day before the workshop ie 11:59pm PST June 13/14th. 
### Speech Recognition
For speech recognition evaluation, follow the following steps:

### Machine Translation and Summarization
For machine translation and summarization evaluation, we will use `nmtpytorch`. Please install following the instructions here https://github.com/lium-lst/nmtpytorch.

To evaluate, run:
nmtpy-coco-metrics hypothesis_file -r reference_file

This will give the results on automatic evaluation metrics like BLEU, METEOR, ROUGE etc.