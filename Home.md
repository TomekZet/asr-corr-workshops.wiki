ASR correction workshops at AMU
===============================

https://github.com/TomekZet/asr-corr-workshops/wiki
---------------------------------------------------

## 1. Resources:
* [https://gonito.net/challenge/asr-corrections](https://gonito.net/challenge/asr-corrections)
* [Presentations](https://github.com/TomekZet/asr-corr-workshops/tree/master/presentations)
* [LTC task article](https://github.com/TomekZet/asr-corr-workshops/blob/master/articles/ltc-task.pdf)

## 2. Tasks
1. Login to gonito.net:
* Send an email to tomasz.zietkiewicz@amu.edu.pl
* Wait for email with password reset link
* Login

2. Make a baseline submission to ASR Correction challenge. Baseline = copy unchanged input as output 
* go to [https://gonito.net/challenge/asr-corrections](https://gonito.net/challenge/asr-corrections)
* follow instructions on [https://gonito.net/challenge-how-to/asr-corrections](https://gonito.net/challenge-how-to/asr-corrections) to clone repo and submit your (baseline) solution

3. Improve the baseline solution
Possible simple methods:
* look for frequent errrors, create regex replacement rules (i.e. in sed)
* used some diff program (i.e. diff) to find most frequent replacements between hypothesis and reference. Generate regex replacement rules from them
* use alignment tool like SClite from [SCTK](https://github.com/usnistgov/SCTK) to find most frequent replacement pairs or insertions and use them to generate regex replacement rules