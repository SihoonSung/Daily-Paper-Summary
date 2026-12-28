---
title: "IntMOSAIC: TSV-Free 3D Memory Stacking via Vertically Oriented Dies on an Organic Interposer"
date: 2026-12-28
topic: semiconductors
tags: [semiconductors, chip-packaging, 3d-integration, memory, hbm, iedm]
source: https://www.u-tokyo.ac.jp/focus/en/press/z0508_00483.html
---

IntMOSAIC: TSV-Free 3D Memory Stacking via Vertically Oriented Dies on an Organic Interposer

* Date: 2026-12-28
* Source: https://www.u-tokyo.ac.jp/focus/en/press/z0508_00483.html
* Topic: semiconductors / 3D chip packaging and memory integration
* Why it matters: High-bandwidth memory (HBM) for AI accelerators is expensive largely because stacking memory dies requires drilling through-silicon vias (TSVs), which hurts yield and cost; this work demonstrates a 48-die stack that avoids TSVs entirely by standing dies on edge and routing connections through an organic interposer instead.

## Korean Summary

**한줄 요약**

도쿄대학교(University of Tokyo) 연구팀이 2026년 12월 15일, 실리콘관통전극(TSV)을 전혀 사용하지 않고 메모리 다이 48개를 수직으로 쌓는 3차원 적층 기술 "IntMOSAIC"을 발표했습니다. 이 기술은 IEEE IEDM 2026에서 발표되었으며, 책을 책장에 세워 꽂듯 다이를 옆으로 세우고 다이 사이의 배선을 유기 수지 인터포저(organic interposer)로 옮기는 방식입니다.

**핵심 아이디어**

현재 HBM(고대역폭 메모리)처럼 여러 메모리 다이를 쌓아 올리는 방식은 각 다이에 실리콘관통전극(TSV)이라는 미세한 수직 구멍을 뚫어 연결해야 하는데, 이 공정이 까다롭고 수율을 떨어뜨려 비용 상승의 주요 원인이 됩니다. IntMOSAIC은 다이를 평평하게 쌓는 대신 책장의 책처럼 "세워서" 배치하고, 다이와 다이 사이의 복잡한 배선 문제를 실리콘이 아니라 상대적으로 제작이 쉬운 유기 수지 인터포저 쪽으로 옮겨, 메모리 다이 자체는 표준적인 접촉 패드만 가지면 되도록 설계했습니다.

**무엇이 새로운가?**

- 메모리 다이에 TSV를 전혀 뚫지 않고도 48개 다이를 하나의 스택으로 수직 적층
- 다이를 "세로로 세워" 배치함으로써 다이 간 배선을 다이 내부가 아닌 유기 인터포저로 분리
- 비싸고 수율이 낮은 실리콘 공정 대신 상대적으로 저렴한 유기 인터포저 공정에 복잡성을 떠넘기는 설계 철학
- 실제 메모리 칩 대신 더미 실리콘 테스트 칩으로 만든 48칩 프로토타입에서 다이 간 전기적 연결성을 실측 검증
- 실측값을 바탕으로 한 시뮬레이션에서 84GB 용량, 3.1TB/s 대역폭이라는 HBM급 성능을 사영

**어떻게 작동하는가?**

1. 메모리 다이들을 평평하게 눕혀 쌓는 대신, 옆으로 세운 상태로 배열합니다.
2. 다이와 다이를 연결하는 배선은 실리콘관통전극 대신, 다이 바깥쪽의 유기 수지 인터포저 안에 형성합니다.
3. 이렇게 하면 메모리 다이 자체는 표준적인 접촉 패드만 있으면 되고, 복잡하고 미세한 TSV 공정이 필요 없어집니다.
4. 연구팀은 더미 실리콘 테스트 칩 48개로 실제 스택을 제작해 연결당 6.4Gb/s 속도, 1.1pJ/bit의 에너지 효율로 전기적 연결이 정상 작동함을 확인했습니다.
5. 이 실측 결과를 바탕으로, 실제 메모리를 사용했을 때의 성능을 시뮬레이션하여 84GB 용량과 3.1TB/s 대역폭을 추정했습니다.

**강점**

- TSV 공정을 생략해 메모리 다이 자체의 제조 난이도와 비용을 낮출 잠재력
- 48개 다이라는 비교적 큰 규모의 스택에서 전기적 연결 동작을 실측으로 입증
- IEEE IEDM처럼 반도체 분야에서 권위 있는 학회에서 발표되어 기술적 신뢰도가 일정 수준 확보됨
- AI 데이터센터용 고대역폭 메모리 공급 부족·고비용 문제에 대한 구체적 대안 제시

**한계**

- 48칩 프로토타입은 실제 메모리가 아니라 더미 실리콘 테스트 칩으로 제작되어, 전기적 연결성만 검증되었고 실제 메모리 동작까지 확인된 것은 아님
- 84GB 용량·3.1TB/s 대역폭은 실측이 아니라 시뮬레이션에 의한 추정치
- 유기 인터포저 공정의 실제 양산 수율과 비용은 아직 공개된 데이터가 부족해, 최종적으로 TSV 방식보다 저렴할지는 양산 단계에서 확인이 필요
- 보도 시점 기준으로 정식 논문 제목, 게재 저널/학회 자료집의 구체적 서지정보(DOI 등)가 공개되어 있지 않아, 대학 보도자료에 의존해 내용을 정리함

**알아둘 용어**

- 실리콘관통전극(TSV, Through-Silicon Via): 적층된 실리콘 칩들을 수직으로 관통해 전기적으로 연결하는 미세한 구멍 및 배선 구조
- 유기 인터포저(Organic Interposer): 칩과 칩, 또는 칩과 기판 사이를 연결하는 배선층 역할을 하는 유기 수지 기반의 중간 기판
- 고대역폭 메모리(HBM, High Bandwidth Memory): 여러 메모리 다이를 수직으로 쌓아 대역폭을 크게 높인 메모리로, AI 가속기에 널리 쓰임
- IEEE IEDM(International Electron Devices Meeting): 반도체 소자 및 공정 기술 분야의 대표적인 국제 학회
- 다이(Die): 웨이퍼에서 잘라낸 개별 반도체 칩 조각

**왜 주목할 만한가?**

AI 가속기 수요 급증으로 HBM 공급 부족과 가격 상승이 이어지는 상황에서, TSV 없이도 다이를 대규모로 적층할 수 있다는 실증은 메모리 패키징 비용 구조를 바꿀 수 있는 현실적인 대안 중 하나로 주목할 만합니다. 다만 실제 메모리로의 적용과 양산 수율 검증이라는 다음 단계를 거쳐야 그 의미가 확정될 것입니다.

---

## English Summary

**One-line summary**

Researchers at the University of Tokyo, working with Japan's JST, announced "IntMOSAIC" on December 15, 2026, a 3D stacking method that connects 48 memory dies without a single through-silicon via (TSV). The work, presented at IEEE IEDM 2026, stands the dies on edge like books on a shelf and moves the inter-die wiring into an organic interposer instead.

**Core idea**

Conventional HBM-style memory stacking connects dies vertically using through-silicon vias (TSVs) — tiny vertical holes etched and filled through each silicon die — a process that is difficult to manufacture reliably and hurts yield, driving up cost. IntMOSAIC avoids TSVs altogether by orienting the dies on their edge rather than flat, and shifting the complicated inter-die wiring out of the silicon and into a comparatively easier-to-manufacture organic resin interposer, so the memory dies themselves need only standard contact pads.

**What is new?**

- A 48-die vertical stack assembled with no through-silicon vias in any memory die
- Dies oriented "on edge" so inter-die routing is handled by an external organic interposer rather than by silicon vias
- A design philosophy that deliberately moves manufacturing complexity from expensive, yield-sensitive silicon processes to cheaper organic interposer processes
- A working 48-chip prototype (using dummy silicon test dies rather than real memory) with measured electrical continuity across connections
- Simulated projections, based on the measured prototype, of HBM-class performance: 84 GB capacity and 3.1 TB/s bandwidth

**How does it work?**

1. Memory dies are arranged standing on edge rather than stacked flat on top of one another.
2. Connections between dies are routed through an organic resin interposer outside the silicon, instead of through TSVs etched into the dies.
3. This lets each memory die carry only standard contact pads, eliminating the need for the delicate, expensive TSV etch-and-fill process.
4. The team built an actual 48-chip stack using dummy silicon test chips and measured working electrical connections at up to 6.4 Gb/s per connection at 1.1 pJ/bit of energy.
5. Based on these hardware measurements, the team simulated performance with real memory dies and projected 84 GB of capacity and 3.1 TB/s of bandwidth.

**Strengths**

- Removes the TSV step entirely, with the potential to lower both the manufacturing difficulty and cost of multi-die memory stacks
- Demonstrates working electrical connectivity at a relatively large scale — 48 dies — rather than just a small proof of concept
- Presented at IEEE IEDM, a leading peer-reviewed venue for semiconductor device and process research, lending the claims a baseline of credibility
- Offers a concrete alternative path to address the high cost and tight supply of HBM-class memory for AI data centers

**Limitations**

- The 48-chip prototype used dummy silicon test dies, not functioning memory, so only electrical connectivity was verified — not actual memory read/write operation
- The headline figures of 84 GB capacity and 3.1 TB/s bandwidth are simulated projections, not direct hardware measurements
- Real-world production yield and cost for the organic interposer process are not yet public, so whether this ends up cheaper than TSV-based stacking at volume remains to be seen
- As of this reporting, no formal paper title, journal/proceedings citation, or DOI was publicly available; this summary relies on the university's own press release and conference coverage

**Terms to know**

- Through-silicon via (TSV): a tiny vertical hole etched through a silicon die and filled with conductor, used to electrically connect stacked chips
- Organic interposer: an intermediate substrate made of organic resin that carries wiring between chips, or between a chip and a package
- High Bandwidth Memory (HBM): memory built by stacking multiple dies vertically to achieve very high bandwidth, widely used in AI accelerators
- IEEE IEDM (International Electron Devices Meeting): a leading international conference for semiconductor device and process technology research
- Die: an individual piece of a semiconductor chip cut from a processed wafer

**Why it is worth watching**

With AI accelerator demand driving persistent HBM shortages and rising prices, a demonstrated way to stack dies at scale without TSVs is a concrete candidate for rethinking the cost structure of memory packaging. Its real significance will depend on follow-up work that applies the method to functioning memory and validates yield and cost at production scale.

---

## My take

이 연구는 화려한 신소재나 알고리즘이 아니라, AI 메모리 공급난이라는 매우 실질적인 문제에 대해 패키징 공정을 재설계하는 방식으로 접근했다는 점이 인상적입니다. 다만 프로토타입이 더미 칩 기반이고 성능 수치가 시뮬레이션이라는 점, 그리고 유기 인터포저 공정의 실제 양산성이 아직 검증되지 않았다는 점에서, 이것이 실제로 TSV 방식보다 저렴하고 신뢰할 수 있는 대안이 될지는 좀 더 지켜볼 필요가 있습니다.

What stands out here is not a flashy new material or algorithm, but a packaging-level rethink aimed squarely at a very practical problem: the cost and scarcity of AI memory. That said, the prototype used dummy chips rather than real memory, the headline performance numbers are simulated rather than measured, and the organic interposer process has not yet been validated at production scale — so whether this actually becomes a cheaper, reliable alternative to TSV-based stacking is still an open question.
