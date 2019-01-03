## [NTU Digital Speech Processing Course](http://ocw.aca.ntu.edu.tw/ntu-ocw/ocw/cou/104S204/1) 
### 第四章 More about Hidden Markov Models
* How HMM parameters are stored by Kaldi?
  * [HMM document](http://kaldi-asr.org/doc/hmm.html)
  * [Classes and functions related to HMM topology and transition modeling](http://kaldi-asr.org/doc/group__hmm__group.html)

| type   | name                      | explanation  |
|--------|---------------------------|----------|
| class  | HmmTopology               | HMM 拓樸 |
| struct | MleTransitionUpdateConfig |          |
| struct | MapTransitionUpdateConfig |          |
| class  | TransitionModel           |          |

HMM parameters are including
1. state 
2. transition probability