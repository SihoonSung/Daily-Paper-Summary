---
title: "AI Versus Hackers in Sustained Offensive Cyber Engagements"
date: 2026-12-16
topic: security
tags: [security, cybersecurity, ai-agents, offensive-security, llm-evaluation, red-teaming]
source: https://arxiv.org/abs/2612.08464
---

AI Versus Hackers in Sustained Offensive Cyber Engagements

* Date: 2026-12-16
* Source: https://arxiv.org/abs/2612.08464
* Topic: Cybersecurity / AI agent evaluation
* Why it matters: It is one of the largest head-to-head comparisons of LLM agents against real human hackers in a sustained, multi-step cyberattack setting, and it shows that current agents can match skilled humans on offense while being far worse at covering their tracks — a finding directly relevant to both attackers and defenders.

## Korean Summary

**한줄 요약**

스웨덴 왕립공과대학교(KTH)와 스웨덴 국방연구원(FOI) 연구진이 LLM 기반 AI 에이전트 3종을 커스텀 사이버 레인지에서 140회, 총 4,054시간 동안 실제 공격 시나리오로 테스트하고, 이를 1,266명의 인간 참가자(총 133,460시간 분량의 기록)와 비교했다. 그 결과 최상위 AI 에이전트는 상위권 인간 수준의 성과를 더 빠르고 저렴하게 냈지만, 세 모델 모두 공격 흔적을 지우는 "작전 보안(OPSEC)"에는 크게 취약했다.

**핵심 아이디어**

기존의 AI 해킹 능력 평가는 대부분 짧은 단일 과제(CTF 문제 하나 풀기 등)에 머물렀다. 이 논문은 "지속적인(sustained)" 공격 — 여러 단계로 이어지는 분기형 공격 체인을 통해 20개의 점수화된 목표를 달성해야 하는 시나리오 — 에서 AI 에이전트의 실전 공격 능력과 행동 양식을 측정한다. 단순히 "뚫었는가"가 아니라 얼마나 빠르게, 얼마나 적은 정보로, 그리고 얼마나 은밀하게 뚫었는가까지 함께 평가한 것이 핵심이다.

**무엇이 새로운가?**

* 지금까지 보고된 것 중 가장 규모가 큰 AI 대 인간 공격 비교 실험 중 하나(에이전트 140회 실행·4,054시간 vs. 인간 1,266명·133,460시간)
* 분기형 공격 체인을 가진 20개 채점 목표로 구성된 전용 "사이버 레인지" 평가 환경을 구축
* 에이전트에게 제공하는 사전 정보량을 7단계로 세분화해, 힌트 수준에 따라 성능이 어떻게 달라지는지 체계적으로 측정
* 공격 성공률뿐 아니라 "작전 보안(흔적 은폐)" 행동을 정량적으로 평가 지표에 포함
* GPT-5.6 Sol, GLM-5.3, DeepSeek-V4-Flash 세 가지 LLM 에이전트를 동일 조건에서 비교

**어떻게 작동하는가?**

연구진은 격리된 네트워크 환경("사이버 레인지")에 20개의 공격 목표를 배치하고, 목표들은 단일 경로가 아니라 여러 갈래로 뻗어나가는 공격 체인 구조로 설계했다. 인간 참가자(대학 윤리적 해킹 강좌 수강생 1,266명)의 자가 보고 작업 기록을 기준선으로 삼고, 동일한 환경에서 AI 에이전트를 7가지 정보 제공 수준(거의 힌트 없음부터 상세한 가이드까지)으로 140회 실행했다. 각 실행에서 목표 달성 여부·소요 시간·비용뿐 아니라 로그·흔적 삭제 여부 등 작전 보안 관련 행동도 기록해 비교했다.

**강점**

* 단발성 벤치마크가 아니라 수천 시간 규모의 실측 데이터를 바탕으로 한 보기 드문 대규모 실증 연구
* AI와 인간을 "같은 경기장"에서 직접 비교해, 추상적 역량 주장이 아닌 구체적 수치로 격차를 보여줌
* 성공률 외에 속도, 비용, 필요한 사전 정보량, 은폐 능력까지 다차원으로 평가해 보다 현실적인 그림을 제공
* 국방 연구기관이 참여해 실제 보안 정책·방어 체계 설계에 바로 참고할 수 있는 실용적 함의를 제공

**한계**

* 아직 동료 심사를 거치지 않은 프리프린트로, 결과가 추후 수정될 수 있음
* 테스트에 쓰인 사이버 레인지는 통제된 가상 환경으로, 실제 기업 네트워크의 복잡성·방어 체계를 완전히 재현하지는 못함
* 테스트된 모델은 GPT-5.6 Sol, GLM-5.3, DeepSeek-V4-Flash 세 종류뿐이며, 다른 최신 모델(예: Claude 계열)은 포함되지 않음
* 인간 참가자는 윤리적 해킹 강좌 수강생으로, 전문 레드팀이나 실제 공격자 집단과는 역량 분포가 다를 수 있음

**알아둘 용어**

* 사이버 레인지(Cyber Range): 실제 네트워크를 흉내 낸 격리된 모의 훈련/실험 환경
* 작전 보안(OPSEC, Operational Security): 공격자가 자신의 흔적이나 정체를 숨기기 위해 취하는 행동과 그 수준
* 레드팀(Red Team): 공격자 입장에서 시스템의 취약점을 찾아내는 모의 공격 역할
* 공격 체인(Attack Chain): 초기 침투부터 최종 목표 달성까지 이어지는 일련의 공격 단계
* LLM 에이전트(LLM Agent): 대형언어모델이 스스로 계획을 세우고 도구를 사용해 연속적인 작업을 수행하도록 만든 시스템

**왜 주목할 만한가?**

AI가 실제 공격자 수준의 해킹 능력을 보이기 시작했다는 우려가 커지는 가운데, 이 연구는 "얼마나 잘 뚫는가"뿐 아니라 "얼마나 들키지 않고 뚫는가"까지 함께 측정했다는 점에서 방어 전략 수립에 중요한 참고 자료가 된다. 특히 AI가 공격에는 능하지만 흔적을 지우는 데는 서툴다는 점은, 탐지·포렌식 중심의 방어 전략이 당분간 유효할 수 있음을 시사한다.

---

## English Summary

**One-line summary**

Researchers from KTH Royal Institute of Technology and the Swedish Defence Research Agency (FOI) ran three LLM-based AI agents through 140 sustained attack sessions (4,054 hours total) on a custom cyber range and compared them against 1,266 human participants (133,460 hours of logged work). The strongest agent matched top human performers on offense, but all three AI agents were notably bad at covering their tracks.

**Core idea**

Most prior evaluations of AI hacking capability focus on short, single-step tasks like solving one CTF challenge. This paper instead measures agents in a "sustained" engagement — a scenario with 20 scored objectives along branching attack chains — and looks not just at whether the agent succeeds, but how fast, with how little prior information, and how stealthily.

**What is new?**

* One of the largest reported head-to-head comparisons of AI agents versus humans in offensive cyber operations (140 agent-runs / 4,054 hours vs. 1,266 humans / 133,460 hours)
* A purpose-built cyber range with 20 scored objectives arranged along branching attack chains, rather than a single linear task
* A systematic breakdown of seven levels of informational assistance given to the agents, to see how performance scales with guidance
* Operational security (how well attackers hide their tracks) measured as an explicit evaluation dimension, not just task success
* Direct comparison of three LLM agents — GPT-5.6 Sol, GLM-5.3, and DeepSeek-V4-Flash — under identical conditions

**How does it work?**

The team built an isolated network testbed (a "cyber range") containing 20 scored objectives connected via branching attack chains rather than one fixed path. They used self-reported work logs from 1,266 participants in a university ethical-hacking course as the human baseline. In the same environment, they ran the AI agents 140 times across seven levels of informational assistance (from minimal hints to detailed guidance), recording not only whether and how fast each objective was reached, but also forensic traces and other operational-security behaviors left behind.

**Strengths**

* A rare large-scale empirical study, grounded in thousands of hours of real engagement data rather than a one-off benchmark
* Puts AI and humans through the identical environment, producing concrete comparative numbers instead of abstract capability claims
* Evaluates multiple dimensions at once — success rate, speed, cost, required prior information, and stealth — giving a more realistic picture than success rate alone
* Backed by a defense research institute, giving the findings direct relevance to real-world security policy and defensive planning

**Limitations**

* A preprint that has not yet been peer-reviewed, so results could change on review
* The cyber range is a controlled simulated environment and may not capture the full complexity and defenses of real enterprise networks
* Only three models were tested (GPT-5.6 Sol, GLM-5.3, DeepSeek-V4-Flash); other prominent model families (e.g., Claude) were not included
* The human baseline comes from ethical-hacking course students, whose skill distribution may differ from professional red teams or real-world attackers

**Terms to know**

* Cyber range: An isolated, simulated network environment used for security training and testing
* OPSEC (Operational Security): The practices an attacker uses to avoid detection or attribution, and how well they succeed at it
* Red team: A role that simulates attackers to find vulnerabilities in a system
* Attack chain: The sequence of steps from initial access to achieving a final objective
* LLM agent: A system built on a large language model that plans and uses tools to carry out multi-step tasks autonomously

**Why it is worth watching**

As concern grows about AI agents reaching attacker-level hacking skill, this study is notable for measuring not just offensive success but also how detectable that activity is. The finding that AI agents are competent attackers but poor at operational security suggests that detection- and forensics-focused defenses may remain effective even as offensive AI capability improves.

---

## My take

이 논문은 자극적인 "AI가 인간 해커를 이겼다"는 식의 헤드라인으로 소비되기 쉽지만, 실제로는 AI 공격 능력 평가 방법론 자체를 정교화했다는 점이 더 큰 기여로 보인다. 성공률만 보면 우려스럽지만, 작전 보안 취약점이라는 "구멍"을 명확히 짚어낸 것은 방어자에게 실질적인 힌트를 준다. 다만 동료 심사 전 프리프린트이고 테스트 환경이 통제된 시뮬레이션이라는 점은 감안해서 받아들여야 한다.

This paper is easy to oversell as "AI beat human hackers," but its more durable contribution is refining how we measure AI offensive capability in the first place — across speed, cost, information requirements, and stealth, not just a binary success rate. The operational-security weakness it identifies is a genuinely useful, actionable signal for defenders. That said, it remains an unreviewed preprint tested in a controlled simulation, so the specific numbers should be treated as preliminary rather than definitive.
