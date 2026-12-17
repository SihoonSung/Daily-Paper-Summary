---
title: "Engineered human Argonaute 2 for targeted C-to-U RNA base editing"
date: 2026-12-17
topic: biotech
tags: [biotech, rna-editing, gene-therapy, argonaute, base-editing, synthetic-biology]
source: https://www.nature.com/articles/s41587-026-03359-y
---

Engineered human Argonaute 2 for targeted C-to-U RNA base editing

- Date: 2026-12-17
- Source: https://www.nature.com/articles/s41587-026-03359-y
- Topic: biotech
- Why it matters: This paper repurposes a natural human protein, rather than a bacterial CRISPR-derived enzyme, to precisely edit RNA letters inside human cells, outperforming existing CRISPR-based RNA editors on both accuracy and off-target activity — a step toward RNA therapeutics with potentially lower immune risk.

## Korean Summary

**한줄 요약**

스탠퍼드 연구팀은 인체가 원래 가지고 있는 유전자 침묵 단백질인 Argonaute 2(AGO2)를 재설계하여, RNA를 자르지 않고 특정 위치에 결합만 하도록 만든 뒤 탈아미노화 효소(APOBEC3A)를 결합시켜 RNA의 시토신(C)을 우리딘(U)으로 바꾸는 "ALTER"라는 RNA 염기 편집 도구를 개발했다. 사람 신장세포(HEK293T)에서 기존 CRISPR 기반 RNA 편집 도구인 CURE, RESCUE보다 평균적으로 더 많은 의도된 편집과 더 적은 비의도 편집을 달성했다고 보고한다.

**핵심 아이디어**

기존 RNA 염기 편집 도구들은 박테리아 유래의 Cas13과 같은 CRISPR 계열 단백질을 사람 세포 안에 넣어야 하는데, 이는 면역 반응을 유발할 위험이 있다. 이 논문은 애초에 사람 세포가 만드는 AGO2 단백질을 가이드 RNA와 결합시켜 표적 RNA에 정밀하게 달라붙도록 재설계하고, 여기에 염기를 바꾸는 효소를 붙여서 "사람 유래 부품만으로" 작동하는 RNA 편집기를 만들었다는 것이 핵심이다.

**무엇이 새로운가?**

- 세포 내에서 자연적으로 RNA를 분해하던 AGO2를, 절단 없이 결합만 하는 형태로 재조작해 표적 지정 플랫폼으로 전환했다.
- APOBEC3A 탈아미노화 효소를 결합시켜 가이드 RNA가 지정한 위치의 시토신(C)만 선택적으로 우리딘(U)으로 바꾸는 ALTER 시스템을 완성했다.
- HEK293T 세포에서 CURE, RESCUE 등 기존 Cas13 기반 RNA 편집기 대비 평균 1.9배 높은 목표 편집 효율을 달성했다.
- 전사체 전체 시퀀싱을 통해 비의도적(off-target) 편집 수준이 기존 Cas13 기반 도구와 비슷하거나 더 낮음을 확인했다.
- 전부 사람 유래 단백질로 구성되어 있어, 치료제로 사용할 경우 면역 반응 위험이 낮을 가능성을 제시했다.

**어떻게 작동하는가?**

연구팀은 먼저 AGO2가 RNA를 절단하는 기능을 비활성화하면서도 가이드 RNA와 표적 RNA에 결합하는 능력은 유지하도록 돌연변이를 도입했다. 이렇게 만든 "결합 전용" AGO2에 APOBEC3A 탈아미노화 효소를 융합시키고, 가이드 RNA를 설계해 목표 시토신이 단일가닥으로 돌출된 "벌지(bulge)" 구조에 위치하도록 만들었다. APOBEC3A는 이 돌출된 단일가닥 영역에만 접근해 시토신을 우리딘으로 바꾸므로, 이중나선으로 보호된 나머지 염기들은 건드리지 않는다. 이후 여러 차례 단백질 공학적 개선을 거쳐 편집 효율을 초기 약 5%에서 최종 버전에서는 약 45%까지 끌어올렸다.

**강점**

- 비인간 유래 단백질을 사용하지 않아 장기적으로 면역원성이 낮은 RNA 치료제 개발에 유리할 수 있다.
- 기존 CRISPR 기반 RNA 편집기보다 정밀도(편집 효율과 특이성)에서 우위를 보였다.
- 단백질 공학을 통한 반복적 개선으로 효율을 크게 끌어올린 과정을 투명하게 제시해 향후 최적화 방향을 명확히 보여준다.

**한계**

- 편집 효율이 최종적으로도 약 45% 수준으로, 완전한 임상 적용을 위해서는 추가 개선이 필요한 "개념 증명(proof of concept)" 단계다.
- 세포핵 내부에 위치한 RNA에 대해서는 AGO2가 잘 접근하지 못해 편집 성능이 떨어지는 한계가 있다.
- 지금까지의 검증은 배양 세포(HEK293T) 수준에 머물러 있으며, 생체 내(in vivo) 전달 방법이나 동물 모델에서의 효능·안전성은 아직 보고되지 않았다.
- 면역원성이 실제로 낮은지는 직접적인 면역 반응 실험이 아니라 "사람 유래 단백질이기 때문"이라는 추론에 가깝다.

**알아둘 용어**

- **Argonaute 2 (AGO2)**: 세포 내에서 마이크로RNA와 결합해 표적 RNA를 분해하거나 억제하는 데 관여하는 사람 단백질.
- **RNA 염기 편집(RNA base editing)**: DNA를 바꾸지 않고 RNA의 특정 글자(염기)만을 화학적으로 바꾸는 가역적 유전자 조작 기법.
- **C-to-U 편집**: 시토신(C)을 우리딘(U)으로 바꾸는 편집으로, 번역 시 특정 아미노산 변화를 일으킬 수 있다.
- **APOBEC3A**: 시토신을 우리딘으로 바꾸는 탈아미노화 효소.
- **Cas13 / CURE / RESCUE**: 박테리아 CRISPR 시스템에서 유래한 기존 RNA 편집 플랫폼들.
- **벌지(bulge) 구조**: 가이드 RNA와 표적 RNA가 결합할 때 특정 염기가 짝을 이루지 못하고 단일가닥으로 돌출되는 구조.
- **오프타겟(off-target) 편집**: 의도하지 않은 위치의 염기가 편집되는 현상.

**왜 주목할 만한가?**

RNA 편집은 DNA를 영구적으로 바꾸지 않으면서 질병 관련 단백질의 기능을 일시적, 가역적으로 조절할 수 있어 유전자 치료의 안전한 대안으로 주목받고 있다. 이 연구는 그 편집 도구 자체를 박테리아 단백질이 아닌 사람 단백질로 재구성할 수 있음을 보여줌으로써, 면역 거부 반응 위험을 줄인 차세대 RNA 치료제 플랫폼으로 발전할 잠재력을 제시한다.

---

## English Summary

**One-line summary**

A Stanford team re-engineered human Argonaute 2 (AGO2) — a protein the body already uses to silence genes — into a binding-only targeting module, fused it to the APOBEC3A deaminase, and created "ALTER," an RNA base editor that converts targeted cytosines (C) to uridines (U) using only human-derived protein components. In human kidney (HEK293T) cells, it reportedly achieved higher on-target editing and lower off-target activity than existing CRISPR-derived RNA editors.

**Core idea**

Current RNA base editors rely on bacteria-derived CRISPR-family proteins such as Cas13, which risk triggering immune responses when introduced into human cells. This paper's central idea is to build an RNA editor entirely from human parts: a catalytically disabled AGO2 that still binds guide RNA and target RNA is paired with a deaminase enzyme to make precise, programmable single-base edits.

**What is new?**

- Repurposed AGO2 — normally a gene-silencing, RNA-cleaving protein — into a cleavage-free targeting scaffold.
- Fused it with the APOBEC3A deaminase to create ALTER, a system that selectively converts guide-RNA-specified cytosines to uridines.
- Achieved on average 1.9-fold higher on-target C-to-U editing efficiency than existing Cas13-based editors (CURE, RESCUE) in HEK293T cells.
- Transcriptome-wide sequencing showed off-target editing levels similar to or lower than those Cas13-based tools.
- Because all components are human-derived, the system may carry lower immunogenicity risk for future therapeutic use.

**How does it work?**

The researchers introduced mutations that disabled AGO2's RNA-cleaving (slicing) activity while preserving its ability to bind guide RNA and target RNA. This "binding-only" AGO2 was fused to the APOBEC3A deaminase, and guide RNAs were designed so the target cytosine sits in a single-stranded "bulge" where it is exposed while the rest of the duplex stays protected. APOBEC3A can only access and edit that exposed bulge, giving site-specific C-to-U conversion. Through iterative protein engineering, the team raised editing efficiency from roughly 5% in early versions to about 45% in the optimized version.

**Strengths**

- Avoids non-human proteins, potentially reducing immunogenicity risk for therapeutic RNA editing.
- Outperformed established CRISPR-derived RNA editors on both editing efficiency and specificity in head-to-head comparisons.
- Transparent iterative engineering process clearly shows a path for further optimization.

**Limitations**

- Final editing efficiency (~45%) is still a proof-of-concept result, not yet at a level needed for most clinical applications.
- AGO2 has reduced access to RNA located in the cell nucleus, weakening performance on nuclear transcripts.
- Validation so far is limited to cultured cells (HEK293T); in vivo delivery methods, efficacy, and safety in animal models have not yet been reported.
- The claim of lower immunogenicity is inferred from the human origin of the protein components rather than demonstrated with direct immune-response experiments.

**Terms to know**

- **Argonaute 2 (AGO2)**: A human protein that normally binds microRNAs to silence or degrade target RNAs.
- **RNA base editing**: Chemically altering a specific letter (base) of RNA without changing the underlying DNA, making the edit reversible.
- **C-to-U editing**: Converting cytosine to uridine, which can change the resulting amino acid during translation.
- **APOBEC3A**: A deaminase enzyme that catalyzes cytosine-to-uridine conversion.
- **Cas13 / CURE / RESCUE**: Existing RNA editing platforms derived from bacterial CRISPR systems.
- **Bulge structure**: A site in a guide RNA–target RNA duplex where a base is left unpaired and single-stranded.
- **Off-target editing**: Unintended base edits occurring at sites other than the designed target.

**Why it is worth watching**

RNA editing is gaining attention as a safer, reversible alternative to permanent DNA editing for modulating disease-related proteins. This work shows the editing machinery itself can be rebuilt from human rather than bacterial proteins, pointing toward a next generation of RNA therapeutics with potentially reduced immune rejection risk.

---

## My take

이 연구는 과도한 홍보 없이 "사람 단백질 기반 RNA 편집기"라는 구체적이고 검증 가능한 개념을 제시했다는 점에서 신뢰할 만하다. 다만 편집 효율이 아직 45% 수준이고, 모든 검증이 배양 세포 단계에 머물러 있으며 생체 내 전달이나 동물 실험 데이터가 없다는 점에서 치료제로서의 실질적 가치를 판단하기에는 이르다. 저자들 스스로도 이를 "개념 증명" 단계로 규정하고 있는 만큼, 앞으로 생체 내 전달 시스템과 면역원성에 대한 직접적인 검증이 뒤따라야 할 것이다.

This work is credible precisely because it stays modest about its own stage: a concrete, testable proof-of-concept for a human-protein-based RNA editor, not a finished therapy. With editing efficiency still around 45%, no in vivo delivery data, and immunogenicity claims resting on inference rather than direct measurement, it is too early to judge its real therapeutic value. The authors themselves frame it as proof-of-concept, so the next meaningful test will be in vivo delivery and direct immunogenicity studies.
