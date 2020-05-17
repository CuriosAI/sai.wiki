[SAI](https://github.com/sai-dev/sai) is a variable-komi fork of [Leela Zero](https://github.com/leela-zero/leela-zero), a Go AI software trained from 'zero', that is, without human provided knowledge. Leela Zero is an open source implementation of [AlphaGo Zero](https://deepmind.com/blog/article/alphago-zero-starting-scratch).

More precisely, SAI started from Leela Zero 0.17 + [AutoGTP](https://github.com/leela-zero/leela-zero/tree/next/autogtp) 18. Thus, SAI and Leela Zero share many similarities, but SAI brings [its own specific features](https://github.com/sai-dev/sai/wiki/Features) as compared to Leela Zero, for instance:
- support for any komi;
- support of high handicap stones;
- hardcoded options to make play more reliable, like ladder planes.

For details on how SAI works, the relevant papers are:
- [SAI7x7](https://arxiv.org/abs/1809.03928)
- [SAI9x9](https://arxiv.org/abs/1905.10863)

SAI server, used for [contributing](https://github.com/sai-dev/sai/wiki/How-to-contribute), is currently running [here](http://sai.unich.it/), on resources provided by Chieti-Pescara University.