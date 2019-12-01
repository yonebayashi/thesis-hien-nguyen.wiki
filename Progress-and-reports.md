Dataset: [IWSLT2015 English-Vietnamese](https://nlp.stanford.edu/projects/nmt/)

## Week 1
Replicate state-of-the-art studies for baseline model.

References: 
* https://paperswithcode.com/sota/machine-translation-on-iwslt2015-english-1

Report:
I tried to replicate the result from this study [Stanford Neural Machine Translation Systems for Spoken Language Domains](https://nlp.stanford.edu/pubs/luong-manning-iwslt15.pdf). I followed the instructions in this [code repo](https://github.com/tensorflow/nmt). Best `bleu` score on the Luong-attention model was 15.6 on the training dataset and 17.1 on the test dataset, which was far from the result reported (23.3).  Tuning of parameters might be needed to achieve the same result. 

I pushed the code in this [notebook](https://colab.research.google.com/drive/1YMb4gSPWghhWR1t7uaal74M3k0HXW2tf#scrollTo=62m7RX8PTHYm).

For next time:
- Replicate this [paper](https://paperswithcode.com/paper/transformers-without-tears-improving-the).
- Training can now be done on Mark's machine via ssh. Refer to this [workflow](https://github.com/yonebayashi/thesis-hien-nguyen/wiki/Workflow).

## Week 2

Prepare the dataset 

```
wget https://github.com/yonebayashi/thesis-hien-nguyen/blob/master/prepare-iwslt15.sh
```

```
fairseq-preprocess -s en -t vi --trainpref $ TEXT/train --validpref $TEXT/tst2012 --testpref $TEXT/tst2013 --thresholdsrc 5 --thresholdtgt 5
--destdir data-bin/iwslt15.tokenized.en-vi
```
