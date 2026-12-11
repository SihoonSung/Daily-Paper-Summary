---
title: "The GPU Needs an Operating System"
date: 2026-12-11
topic: systems
tags: [systems, gpu, scheduling, ai-infrastructure, operating-systems, resource-utilization]
source: https://arxiv.org/abs/2611.08720
---

The GPU Needs an Operating System

- Date: 2026-12-11
- Source: https://arxiv.org/abs/2611.08720
- Topic: Systems / GPU resource management
- Why it matters: GPUs are the most expensive and scarce resource in today's AI buildout, yet this paper measures them sitting idle most of the time during model serving, and argues for an OS-style scheduling layer that reclaims that idle capacity without hurting latency-sensitive jobs.

## Korean Summary

**한줄 요약**

OpenInfer의 Reza Nourai와 Behnam Bastani가 쓴 이 논문(arXiv:2611.08720)은 대형 언어모델을 서비스할 때 GPU의 연산 유닛이 실제로는 대부분 쉬고 있다는 점을 측정으로 보여주고, GPU에도 "운영체제"에 해당하는 스케줄링 계층이 필요하다고 주장한다. 두 개의 대형 공개 모델을 대상으로 측정한 결과 연산 유닛(텐서 코어 등) 사용률이 약 6~11%에 불과했다.

**핵심 아이디어**

LLM 서비스(추론)는 응답 속도가 생명이기 때문에 각 디코딩 단계가 메모리 접근(가중치, KV 캐시 읽기)을 기다리는 데 대부분의 시간을 쓰고, 실제 연산 유닛은 거의 놀고 있다. 기존에는 이 유휴 자원을 활용하려면 지연시간이 길어지는 위험을 감수해야 했다. 저자들은 운영체제가 CPU를 멀티태스킹으로 공유하듯, GPU에도 긴급한(지연시간 민감) 작업의 스케줄을 보장하면서 동시에 남는 용량을 다른 유용한 작업에 채워 넣는 스케줄링 계층이 필요하다고 주장한다.

**무엇이 새로운가?**

- NVIDIA RTX PRO 6000 Blackwell과 AMD MI300X 두 종류의 실제 GPU에서, 두 개의 대형 공개 모델을 서빙할 때 연산 유닛 사용률이 약 6~11%에 그친다는 구체적 측정치를 제시했다.
- 이미 제품에 반영되어 배포 중인 기능을 통해, "공유를 고려해 설계된 작업"에는 GPU의 약 4분의 1을, 일반적인 실제 작업에는 약 10분의 1을 회수할 수 있음을 보였으며, 이때 디코딩 속도 저하는 약 5%에 그쳤다고 보고했다.
- 모델 전체를 하나의 상주(常駐) 커널로 실행하는 연구용 프로토타입을 만들어, 단일 요청 처리 성능에서 vLLM의 최적 설정보다 더 빠른 결과를 얻었다고 주장했다.
- 이 상주 커널 방식으로 다른 작업과 GPU를 공유해도 지연시간 저하가 2% 미만이라고 보고했다.
- 이 접근을 하나의 수작업으로 구현한 모델을 넘어 일반화하려면 새로운 컴파일러 기법과 일부 새로운 하드웨어(칩) 기능이 필요하다고 지적하며, 이를 구체적으로 제시했다.

**어떻게 작동하는가?**

논문은 먼저 실측을 통해 문제를 정의한다. LLM 추론은 응답을 빠르게 내야 하므로 배치를 크게 묶어 GPU를 꽉 채우기 어렵고, 디코딩 각 단계는 다음 토큰을 만들기 위해 거대한 가중치와 KV 캐시를 메모리에서 읽어오는 데 많은 시간을 쓴다. 그 결과 GPU의 실제 수학 연산 유닛은 대부분 비어 있다. 저자들은 이를 해결하기 위해 운영체제의 스케줄러처럼 동작하는 계층을 제안한다. 이 계층은 지연시간이 중요한 "긴급 작업"의 스케줄을 우선 보장하고, 그 사이 비는 틈에 다른 공유 가능한 작업(배치 처리, 다른 요청 등)을 채워 넣는다. 실제 제품 기능으로 이를 구현해 GPU 용량의 일부를 회수했고, 더 나아가 모델 전체를 하나의 긴 수명을 가진("상주") GPU 커널로 컴파일해 실행하는 연구용 시스템을 만들어, 커널 전환 오버헤드를 줄이면서도 다른 작업과의 공유를 거의 손실 없이 가능하게 했다. 다만 이 상주 커널은 현재 특정 모델에 맞춰 수작업으로 만들어진 것이라서, 임의의 모델로 일반화하려면 컴파일러와 칩 수준의 추가 지원이 필요하다고 밝힌다.

**강점**

- 추상적 주장이 아니라 실제 최신 GPU(Blackwell, MI300X)에서 직접 측정한 구체적 수치를 제시한다.
- 이미 제품에 배포되어 있는 기능의 실제 성과(용량 회수율, 지연시간 저하)를 함께 보고해 현실성이 높다.
- 전 세계적으로 막대한 자본이 투입되는 GPU 인프라의 활용률 문제를 정면으로 다루는, 시의성이 매우 높은 주제다.
- 연구용 프로토타입(상주 커널)을 통해 이론적 상한에 가까운 성능도 함께 제시해, 향후 개선 방향을 구체적으로 보여준다.

**한계**

- OpenInfer라는 특정 스타트업이 작성한 산업계 논문으로, 동료 심사(peer review)를 거친 학술지 논문이 아니며 수치 대부분이 자사 제품과 자체 연구 시스템에 기반한다.
- 상주 커널 결과는 하나의 수작업으로 최적화된 모델에 한정되며, 다양한 모델 구조로 일반화하려면 아직 존재하지 않는 컴파일러 기술과 하드웨어 기능이 필요하다고 저자들도 인정한다.
- "공유 가능 작업"과 "실제 작업"에 대한 회수율(각각 약 25%, 10%) 수치가 어떤 조건에서 측정되었는지 세부 사항이 제한적으로만 공개되어 있다.

**알아둘 용어**

- 연산 유닛 사용률(math-unit / tensor-core utilization): GPU 내 실제 곱셈·누산을 수행하는 코어가 전체 시간 중 얼마나 바쁘게 일했는지를 나타내는 비율.
- 메모리 바운드(memory-bound): 연산 자체보다 메모리에서 데이터를 읽고 쓰는 시간이 성능을 제한하는 상황.
- KV 캐시(KV cache): 트랜스포머 모델이 이전 토큰들의 중간 결과(키·값)를 저장해 매 단계 재계산을 피하도록 돕는 메모리 구조.
- 상주 커널(resident/persistent kernel): GPU에서 짧게 실행되고 끝나는 여러 커널을 호출하는 대신, 하나의 커널이 계속 상주하며 모델 전체의 연산을 처리하도록 만드는 방식.
- SLO(Service Level Objective): 응답 지연시간 등 서비스가 지켜야 할 성능 목표치.
- vLLM: 널리 쓰이는 오픈소스 LLM 추론 서빙 프레임워크.

**왜 주목할 만한가?**

AI 산업 전체가 GPU 확보에 막대한 자본을 투입하고 있는 지금, 이 논문은 "더 많은 GPU"가 아니라 "이미 가진 GPU를 제대로 쓰는 것"이 얼마나 큰 여지를 가지고 있는지를 구체적인 수치로 드러낸다. 운영체제식 스케줄링이라는 비교적 단순하고 익숙한 개념을 GPU 인프라에 적용하자는 제안은, 데이터센터 운영 비용과 에너지 소비 모두에 실질적인 영향을 줄 수 있어 주목할 만하다.

---

## English Summary

**One-line summary**

This paper (arXiv:2611.08720), by Reza Nourai and Behnam Bastani of OpenInfer, measures how idle GPUs actually are while serving large language models and argues that GPUs need an OS-style scheduling layer. On two large open models, the math units were busy only about 6-11% of the time.

**Core idea**

LLM inference is latency-sensitive, so each decoding step spends most of its time waiting on memory (reading weights and the KV cache) rather than computing, leaving the GPU's math units mostly idle. Historically, using that idle capacity risked slowing down latency-critical requests. The authors argue that, just as an operating system multitasks a CPU, GPUs need a scheduling layer that keeps urgent, latency-sensitive work on schedule while filling the remaining idle capacity with other useful work.

**What is new?**

- Concrete utilization measurements (roughly 6-11%) of GPU math units on two large open models, run on real hardware — NVIDIA RTX PRO 6000 Blackwell and AMD MI300X.
- A report that a feature already shipping in a real product recovers about a quarter of a GPU for workloads designed to be shared, and about a tenth for arbitrary real jobs, at roughly a 5% decoding slowdown.
- A research prototype that runs an entire model as a single long-lived ("resident") GPU kernel, which the authors say beats vLLM's best configuration for single-request latency.
- A claim that this resident-kernel approach can share the GPU with other work at under 2% slowdown.
- An argument, with specifics, that scaling this approach beyond one hand-built model requires new compiler techniques and some new hardware features.

**How does it work?**

The paper first establishes the problem empirically: because LLM serving must respond quickly, requests can't always be batched large enough to saturate the GPU, and each decoding step is dominated by memory traffic (loading weights and the KV cache) rather than computation, leaving the math units mostly unused. The authors then propose an OS-like scheduling layer that prioritizes latency-critical "urgent" work while opportunistically filling idle cycles with other shareable work (such as batch jobs or other requests). They describe a shipping product feature that implements a version of this and recovers real GPU capacity. Going further, they build a research system that compiles an entire model into one persistent, long-running GPU kernel instead of many short-lived kernel launches, reducing overhead and enabling near-lossless sharing with other workloads. They note this resident-kernel prototype is currently hand-built for a specific model, and generalizing it to arbitrary models will require new compiler support and some chip-level features, which they outline.

**Strengths**

- Backs an abstract argument with concrete measurements on current-generation hardware (Blackwell, MI300X).
- Reports results from a feature already deployed in production, not just a lab prototype, which adds real-world credibility.
- Addresses a highly topical, high-stakes problem: utilization of the single most capital-intensive resource in the current AI build-out.
- Shows a research prototype (the resident kernel) that hints at how much further utilization and latency could improve, beyond the shipped feature.

**Limitations**

- This is an industry paper from a specific startup (OpenInfer), not a peer-reviewed academic publication, and most figures come from the authors' own product and research system.
- The resident-kernel results apply to one hand-optimized model; generalizing requires compiler and hardware capabilities that don't fully exist yet, as the authors themselves acknowledge.
- Details on the exact conditions behind the ~25% and ~10% capacity-recovery figures (for shareable vs. arbitrary workloads) are only partially disclosed.

**Terms to know**

- Math-unit / tensor-core utilization: The fraction of time a GPU's actual compute cores (as opposed to memory or control logic) are doing useful arithmetic.
- Memory-bound: A situation where performance is limited by the time spent moving data in and out of memory rather than by computation itself.
- KV cache: A memory structure that stores a transformer model's intermediate key/value results from earlier tokens, avoiding recomputation at each new step.
- Resident (persistent) kernel: A GPU programming pattern where one long-running kernel handles an entire workload, instead of launching many short kernels in sequence.
- SLO (Service Level Objective): A target performance bar, such as maximum response latency, that a service is expected to meet.
- vLLM: A widely used open-source framework for serving LLM inference.

**Why it is worth watching**

While the AI industry pours enormous capital into acquiring more GPUs, this paper puts concrete numbers behind a different lever: using the GPUs already deployed far more fully. Proposing an OS-style scheduling layer — a familiar, well-understood concept borrowed from decades of computer systems research — for today's AI accelerators could meaningfully affect both data center costs and energy consumption if it proves generalizable.

---

## My take

이 논문은 화려한 신기술보다는 "이미 있는 자원을 제대로 쓰자"는 실용적인 공학 주장에 가깝다. 수치 자체는 신뢰할 만한 실측에 근거하지만, 동료 심사를 받지 않은 스타트업의 자체 보고서이고 핵심 성과(상주 커널)는 아직 하나의 모델에 한정된 프로토타입이라는 점에서, 일반화 가능성은 조심스럽게 지켜볼 필요가 있다. 다만 GPU 활용률이라는 문제의 크기(6~11%)와 실제 제품에 적용된 결과를 함께 제시한 점은 과장 없이도 충분히 주목할 가치가 있다.

This paper is less about a flashy new technology and more about the practical engineering case for using existing resources better. The utilization numbers appear to rest on real measurements, but it is a non-peer-reviewed report from a single startup, and its headline result (the resident kernel) is still a prototype limited to one model, so claims about general applicability should be treated cautiously. Still, the sheer size of the measured problem (6-11% utilization) combined with results from an already-shipped product make this worth watching without needing to overstate it.
