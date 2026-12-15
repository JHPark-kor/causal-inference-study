![돋보기로 데이터를 살피고, 엉킨 화살표를 풀고, 사다리 위에서 인과 그래프를 완성하는 연구자들](./assets/banners/06-causal-workshop.png)

> 이 페이지는 여러 방면에서 온몸비틀기로 인과관계 규명에 헌신한 연구자들에 대한 저의 리스펙과
>
> 소박한 데이터 속에서도 의미 있는 인과관계를 발견하고자 하는 저의 열정을 담은 글입니다.

<br />

# Causal Inference with Data (데이터 분석과 인과 추론)

<br />

**데이터 분석으로 원인을 발견하는 것이 가능할까요?**

어떤 사건의 원인을 입증하는 것은 쉬운 일이 아닙니다. 단순해 보이는 인과관계 하나를 규명하는 데에도 까다로운 실험 조건이 요구되곤 합니다.

과학자들은 때로 실험을 설계하는 일에만 상당한 시간과 에너지를 쏟습니다. 그만큼 어려운 일이지만, 일련의 사건들 사이에 존재하는 인과관계를 밝혀내고 그 관계를 현실에 적용할 수 있다면, 그로부터 얻을 수 있는 가치는 상당할 것입니다. 과학자들이 그토록 까다로운 실험 조건을 충족하고자 노력하는 이유도 여기에 있습니다.

그러나 우리가 마주하는 현실에서는 시간과 예산, 윤리적 문제를 비롯한 여러 제약으로 인해 정교한 실험을 설계하기 어려운 경우가 많습니다. 그럴 경우엔 추가적인 실험 없이, 이미 주어진 데이터 안에서 인과관계를 찾는 방법을 궁구해야 할 것입니다.

<br />

**그렇다면, 주어진 데이터만으로도 인과관계를 추론할 수 있을까요?**

다행히도 수많은 연구자가 오랜 시간 이 문제를 고민해 왔으며, 인과관계를 규명하기 위한 다양한 이론과 분석 방법을 고안해 왔습니다.

이 페이지는 여러 방면에서 온몸비틀기로 인과관계 규명에 헌신한 연구자들에 대한 저의 리스펙과 소박한 데이터 속에서도 의미 있는 인과관계를 발견하고자 하는 저의 열정을 담은 글입니다.

이곳은 다음의 내용을 담고 있습니다: 

<인과추론의 이론과 분석 기법 그리고 이를 다루는 페이퍼와 사례들>


동시에 저는 데이터 분석의 결과는 다른 사람이 이해할 수 있는 쉬운 말로 설명될 수 있어야 한다고 생각합니다.

따라서, 다음의 내용도 포함합니다:

<복잡한 추론과 결과를 어떻게 하면 직관적으로 이해할 수 있을지에 대한 표현 방법과 고민의 흔적>


감사합니다.

<br />

## Curriculum

| 단계 | 주제 | 키워드 | 리소스 |
|:---:|---|---|---|
| 01 | [인과추론의 기초](./01-causal-basics/README.md) | 잠재결과, 반사실, ATE, ATT, 선택편향 | [인과추론 소개](https://causalinferencelab.github.io/Causal-Inference-with-Python/01-Introduction-To-Causality.html) |
| 02 | [무작위 실험](./02-randomized-experiments/README.md) | RCT, 무작위 배정, A/B 테스트, 신뢰구간 | [무작위 실험](https://causalinferencelab.github.io/Causal-Inference-with-Python/02-Randomised-Experiments.html) |
| 03 | [관찰자료와 인과 설계](./03-causal-design/README.md) | DAG, 교란변수, 매개변수, 충돌변수, 비교란성, 중첩 | [그래프 인과 모델](https://causalinferencelab.github.io/Causal-Inference-with-Python/04-Graphical-Causal-Models.html) · [What If](https://miguelhernan.org/whatifbook) |
| 04 | [처치효과 추정과 점검](./04-treatment-effect/README.md) | 회귀분석, PSM, IPW, 공변량 균형, 민감도 분석 | [매칭](https://causalinferencelab.github.io/Causal-Inference-with-Python/10-Matching.html) · [성향점수](https://causalinferencelab.github.io/Causal-Inference-with-Python/11-Propensity-Score.html) |
| 05 | [인과트리와 효과 이질성](./05-causal-tree/README.md) | CATE, HTE, 정직한 추정, EMSE, 분기 안정성 | [Athey & Imbens (2016)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4941430/) · [Brand et al. (2021)](https://escholarship.org/content/qt33949553/qt33949553.pdf) |
| 06 | [인과포레스트](./06-causal-forest/README.md) | Causal Forest, GRF, 효과 이질성, 변수 중요도 | [Generalized Random Forests](https://arxiv.org/abs/1610.01271) |
| 07 | [준실험 설계](./07-quasi-experiments/README.md) | 이중차분법, 회귀불연속설계, 도구변수, LATE | [DiD](https://causalinferencelab.github.io/Causal-Inference-with-Python/13-Difference-in-Differences.html) · [RDD](https://causalinferencelab.github.io/Causal-Inference-with-Python/16-Regression-Discontinuity-Design.html) · [IV](https://causalinferencelab.github.io/Causal-Inference-with-Python/08-Instrumental-Variables.html) |
| 08 | [인과추론과 머신러닝](./08-causal-machine-learning/README.md) | AIPW, 이중 머신러닝, 교차적합, 직교화 | [이중강건 추정](https://causalinferencelab.github.io/Causal-Inference-with-Python/12-Doubly-Robust-Estimation.html) · [직교화 머신러닝](https://causalinferencelab.github.io/Causal-Inference-with-Python/22-Debiased-Orthogonal-Machine-Learning.html) |
