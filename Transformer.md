# Transformer란,
- 기존 RNN 기반의 순차적 학습 구조에서 탈피.
- 오직 Attention만을 사용하여(Attention is all you need) 병렬 처리가 가능하도록 하였음.

## Dependency
- [Dependency Parsing in NLP [Explained with Examples]](https://www.upgrad.com/blog/dependency-parsing-in-nlp/)
<img width="831" alt="스크린샷 2022-07-11 오전 12 01 48" src="https://user-images.githubusercontent.com/49427979/178150400-7062db4f-5dab-4021-a4b2-0c3577458fb0.png">
<img width="771" alt="스크린샷 2022-07-11 오전 12 01 56" src="https://user-images.githubusercontent.com/49427979/178150410-3cff4a36-8e1c-4d97-a137-a94ad671ed69.png">

- 자연어처리를 통해 사람이 사용하는 언어의 문맥을 이해하기 위해서는 문장 내 사용되는 단어간 유기적 관련성을 파악해야 하는데, NLP에서 통용되는 dependency(의존성)는 이러한 단어간 관련성을 의미함.