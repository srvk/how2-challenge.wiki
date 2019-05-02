This page also holds information for model evaluation for the How2 Challenge.

## Evaluation

### Speech Recognition

For ASR you should execute the following script:

https://github.com/srvk/how2-dataset/tree/master/eval/asr/score.py

### Machine Translation and Summarization
For machine translation and summarization evaluation, we will use `nmtpytorch`. Please install following the instructions here https://github.com/lium-lst/nmtpytorch.

To evaluate, run:
nmtpy-coco-metrics hypothesis_file -r reference_file

This will give the results on automatic evaluation metrics like BLEU, METEOR, ROUGE etc.

