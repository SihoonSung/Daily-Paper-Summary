---
title: "Germanium Nanoribbon PMOS with Reliable and Scaled Gate Stack for Low-Voltage CMOS Technology"
date: 2026-12-15
topic: semiconductors
tags: [semiconductors, transistors, cfet, germanium, gate-all-around, chip-manufacturing]
source: https://www.blog.baldengineering.com/2026/12/iedm-2026-intel-demonstrates-germanium.html
---

Germanium Nanoribbon PMOS with Reliable and Scaled Gate Stack for Low-Voltage CMOS Technology

* Date: 2026-12-15
* Source: https://www.blog.baldengineering.com/2026/12/iedm-2026-intel-demonstrates-germanium.html
* Topic: Semiconductors / next-generation transistor architecture
* Why it matters: Presented by Intel researchers at the IEEE International Electron Devices Meeting (IEDM) 2026 (San Francisco, Dec 12-16), this paper demonstrates a germanium-channel PMOS transistor with an ultra-thin, reliable gate stack — a building block the chip industry widely sees as necessary for "CFET" architectures, the leading candidate to extend transistor scaling after gate-all-around (GAA) nanosheet transistors reach their limits.

## Korean Summary

**한줄 요약**

인텔 연구진이 2026년 12월 12일부터 16일까지 샌프란시스코에서 열린 IEEE 국제전자소자학회(IEDM) 2026에서 게르마늄(Ge) 채널 기반 PMOS 트랜지스터와 초박막 게이트 스택 기술을 발표했습니다. 이 기술은 실리콘 PMOS 대비 더 높은 정공 이동도와 향상된 신뢰성을 보였다고 보고되었으며, 향후 CFET(상보형 트랜지스터) 구조로 가는 핵심 구성요소로 제시되었습니다.

**핵심 아이디어**

현재 반도체 업계의 주력 트랜지스터 구조인 GAA(게이트올어라운드) 나노시트 트랜지스터도 결국 미세화의 한계에 부딪힐 것으로 예상됩니다. 업계가 그 다음 단계로 유력하게 보는 것이 CFET으로, NMOS와 PMOS 트랜지스터를 수평이 아니라 수직으로 쌓아 칩 면적당 트랜지스터 밀도를 크게 높이는 구조입니다. 이때 PMOS에는 실리콘보다 정공 이동도가 높은 게르마늄을, NMOS에는 실리콘을 사용하는 "하이브리드 채널" 조합이 유력한 방향 중 하나입니다. 이번 논문은 바로 그 게르마늄 PMOS 소자 자체의 성능과 신뢰성을 끌어올리는 데 집중한 연구입니다.

**무엇이 새로운가?**

* 초박막 게르마늄 산질화물(GeON) 기반 게이트 스택을 적용해 등가산화막두께(EOT)를 약 6.4Å까지 공격적으로 축소
* 이 조건에서 약 230 cm²/Vs 수준의 높은 정공 이동도를 보고
* 실리콘 나노리본 소자 대비 음의 바이어스 온도 불안정성(NBTI) 열화가 더 낮다고 보고(매체에 따라 "약 40% 수준" 또는 "0.6배"로 표현이 엇갈려 정확한 수치는 원문 확인 필요)
* 저전압 CMOS 동작에 적합하도록 설계된 신뢰성 중심의 게이트 스택 엔지니어링 제시
* CFET을 향한 하이브리드 채널 집적의 한 축(게르마늄 PMOS)에 대한 구체적 소자 수준 데이터 제공

**어떻게 작동하는가?**

1. 게르마늄 소재로 나노리본 형태의 채널을 형성하여 PMOS 트랜지스터를 제작합니다.
2. 채널 위에 매우 얇은 게르마늄 산질화물(GeON) 기반의 게이트 유전체 스택을 올려 등가산화막두께를 약 6.4Å까지 줄입니다.
3. 이렇게 완성된 소자에서 정공 이동도와 음의 바이어스 온도 불안정성(장시간 전압 인가 시 성능 열화) 등 핵심 성능·신뢰성 지표를 측정합니다.
4. 측정된 결과를 기존 실리콘 나노리본 PMOS 소자와 비교하여, 게르마늄 채널이 저전압 환경에서 더 유리한지 평가합니다.

**강점**

* 게이트 스택을 극도로 얇게 만들면서도 신뢰성을 함께 확보하려 했다는 점에서 실제 양산 적용을 염두에 둔 접근
* 높은 정공 이동도는 저전압에서도 PMOS 성능을 유지하는 데 유리
* CFET이라는, 업계가 공통적으로 차세대 구조로 주목하는 방향에 구체적인 실험 데이터를 더함
* IEDM이라는 반도체 소자 분야 최고 권위 학회에서 발표되어 검증 수준이 비교적 높음

**한계**

* 이번 연구는 게르마늄 PMOS 단일 소자와 게이트 스택 자체에 대한 시연이며, 실리콘 NMOS와 함께 수직으로 쌓은 완전한 하이브리드 채널 CFET을 만들어 전기적으로 동작시킨 것은 아님
* 관련 업계 분석에 따르면, 같은 인텔이 VLSI 2026에서 선보인 별도의 접합형 하이브리드 방향 CFET 공정도 소스/드레인 형성 단계까지만 진행했을 뿐 게이트 형성이나 하이브리드 스택의 전기적 동작 시연에는 이르지 못한 것으로 알려져, 완전한 CFET 구현까지는 상당한 추가 연구가 필요함
* 신뢰성 개선 수치(NBTI 열화 정도)가 매체마다 다르게 보도되어("약 40%" vs "0.6배") 정확한 수치는 논문 원문 확인이 필요함
* 양산 시점이나 실제 제품 적용 계획은 이번 발표에서 명시되지 않음

**알아둘 용어**

* **PMOS/NMOS**: 각각 정공과 전자를 이용해 동작하는 상보형 금속산화막반도체(CMOS) 트랜지스터의 두 종류
* **CFET(Complementary FET, 상보형 전계효과 트랜지스터)**: NMOS와 PMOS를 수평이 아닌 수직으로 쌓아 집적도를 높이는 차세대 트랜지스터 구조
* **나노리본(nanoribbon)**: 게이트올어라운드(GAA) 트랜지스터에서 전류가 흐르는 매우 가늘고 납작한 채널 형태
* **등가산화막두께(EOT, Equivalent Oxide Thickness)**: 서로 다른 유전체 재료의 게이트 절연 성능을 이산화규소 기준 두께로 환산해 비교하는 지표로, 작을수록 게이트 제어력이 강함
* **음의 바이어스 온도 불안정성(NBTI)**: PMOS 트랜지스터에 장시간 전압을 가했을 때 성능이 서서히 열화되는 신뢰성 문제
* **IEDM(International Electron Devices Meeting)**: 매년 12월 미국에서 열리는 반도체 소자 분야의 대표적인 국제 학회

**왜 주목할 만한가?**

AI 반도체 수요가 폭증하면서 업계는 GAA 이후의 트랜지스터 구조를 적극적으로 모색하고 있으며, CFET은 그 유력한 후보로 꼽힙니다. 이번 연구는 CFET의 핵심 구성요소 중 하나인 게르마늄 PMOS의 성능과 신뢰성을 동시에 끌어올렸다는 점에서, 아직 완성된 제품 기술은 아니지만 실제 양산 가능한 CFET으로 가는 길목에서 중요한 데이터를 제공합니다.

---

## English Summary

**One-line summary**

Intel researchers presented a germanium-channel PMOS transistor with an ultra-thin, reliability-focused gate stack at IEEE IEDM 2026 (San Francisco, Dec 12-16). The device reportedly showed higher hole mobility than silicon PMOS along with improved reliability, and is framed as a building block toward future CFET (complementary FET) architectures.

**Core idea**

Today's dominant transistor architecture, the gate-all-around (GAA) nanosheet transistor, is expected to eventually hit its own scaling limits. The semiconductor industry widely views CFET as the leading next step: instead of placing NMOS and PMOS transistors side by side, CFET stacks them vertically, substantially increasing transistor density per chip area. One promising path for CFET is a "hybrid-channel" design that pairs a germanium PMOS (which has higher hole mobility than silicon) with a silicon NMOS. This paper focuses specifically on pushing the performance and reliability of that germanium PMOS building block.

**What is new?**

* An ultra-thin germanium oxynitride (GeON)-based gate stack that aggressively scales equivalent oxide thickness (EOT) down to roughly 6.4 Å
* A reported high hole mobility of around 230 cm²/Vs at that scaled EOT
* Reported improvement in negative bias temperature instability (NBTI) degradation versus silicon nanoribbon devices (described variously as "about 40%" or "0.6x" of the silicon baseline across different secondary sources — the exact figure needs checking against the original paper)
* A reliability-focused gate stack engineering approach explicitly aimed at low-voltage CMOS operation
* Concrete device-level data for one half (germanium PMOS) of a hybrid-channel CFET integration path

**How does it work?**

1. A germanium nanoribbon channel is formed to build a PMOS transistor.
2. An ultra-thin germanium oxynitride (GeON)-based gate dielectric stack is deposited on the channel, scaling equivalent oxide thickness down to about 6.4 Å.
3. The resulting device is characterized for key performance and reliability metrics, including hole mobility and negative bias temperature instability (long-term voltage-induced degradation).
4. These results are compared against conventional silicon nanoribbon PMOS devices to assess whether germanium offers an advantage specifically for low-voltage operation.

**Strengths**

* Combines aggressive gate-stack scaling with an explicit focus on reliability, suggesting a manufacturing-minded approach rather than a pure lab demonstration
* Higher hole mobility helps sustain PMOS performance at lower operating voltages
* Adds concrete experimental data to CFET, a direction the industry broadly agrees on as the likely successor to GAA
* Presented at IEDM, the premier international venue for electron device research, which implies a relatively high level of peer scrutiny

**Limitations**

* This work demonstrates a germanium PMOS device and gate stack on its own, not a fully fabricated, electrically functioning hybrid-channel CFET stacked with a silicon NMOS
* Industry analysis notes that Intel's separate, related bonded hybrid-orientation CFET process flow shown at VLSI 2026 only reached the source/drain formation stage, without gate fabrication or electrical demonstration of the hybrid stack — indicating a full working CFET is still a considerable way off
* The reliability improvement figure (NBTI degradation) is reported inconsistently across secondary sources ("about 40%" vs. "0.6x"), so the precise number should be verified against the original paper
* No production timeline or product application was disclosed in this presentation

**Terms to know**

* **PMOS/NMOS**: The two transistor types in complementary metal-oxide-semiconductor (CMOS) logic, operating via holes and electrons respectively
* **CFET (Complementary FET)**: A next-generation transistor architecture that stacks NMOS and PMOS vertically rather than side by side, to increase density
* **Nanoribbon**: The thin, flat channel shape used in gate-all-around (GAA) transistors
* **Equivalent Oxide Thickness (EOT)**: A metric that converts the gate-insulating performance of different dielectric materials into an equivalent silicon-dioxide thickness; smaller EOT means stronger gate control
* **Negative Bias Temperature Instability (NBTI)**: A reliability issue in which a PMOS transistor's performance gradually degrades under sustained voltage stress
* **IEDM (International Electron Devices Meeting)**: The leading annual international conference on semiconductor device research, held each December

**Why it is worth watching**

With AI chip demand surging, the industry is actively searching for a transistor architecture to follow GAA, and CFET is the leading candidate. By improving both performance and reliability of the germanium PMOS building block, this work — while not a finished product technology — provides meaningful data on the path toward a manufacturable CFET.

---

## My take

이번 발표는 CFET이라는 미래 트랜지스터 구조를 향한 "부품 단위" 개선으로 보는 것이 정확합니다. 게르마늄 PMOS의 이동도와 신뢰성을 동시에 개선했다는 점은 의미 있지만, 실제 NMOS와 수직으로 결합된 완전한 CFET 소자의 전기적 동작까지는 아직 거리가 있으며, 같은 인텔의 VLSI 2026 발표에서도 유사한 격차가 확인됩니다. 신뢰성 수치가 매체마다 다르게 보도되는 점도 감안할 때, 이 연구는 "CFET 실현 가능성을 뒷받침하는 유용한 증거" 정도로 평가하는 것이 적절해 보입니다.

This presentation is best understood as a component-level advance toward the future CFET architecture rather than a finished technology. Improving both mobility and reliability of the germanium PMOS building block is meaningful, but a fully integrated, electrically functioning CFET stacked with an NMOS remains some distance away — a gap also visible in Intel's own related VLSI 2026 work. Given that reliability figures are also reported inconsistently across sources, this is best read as useful supporting evidence for CFET's feasibility rather than a completed breakthrough.
