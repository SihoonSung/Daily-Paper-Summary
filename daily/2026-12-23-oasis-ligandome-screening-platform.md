---
title: "Multiplexed pan-soluble ligandome assaying via OASIS"
date: 2026-12-23
topic: biotech
tags: [biotech, functional-genomics, synthetic-biology, stem-cell-biology, single-cell-sequencing, drug-discovery]
source: https://www.nature.com/articles/s41592-026-03329-x
---

Multiplexed pan-soluble ligandome assaying via OASIS

* Date: 2026-12-23
* Source: https://www.nature.com/articles/s41592-026-03329-x
* Topic: Biotech / Functional Genomics
* Why it matters: It turns the search for useful signaling proteins (the molecules cells use to talk to each other) into a single pooled screen instead of hundreds of separate experiments, which should speed up the discovery of new growth factors, immune regulators, and drug targets.

## Korean Summary

**한줄 요약**

UC 샌디에이고 연구팀이 OASIS(Obligate Autocrine Signaling In situ Screening)라는 새로운 스크리닝 방법을 개발해, 사람이 가진 분비성 리간드(세포 간 신호 단백질) 770종을 한 번에 풀(pool) 형태로 동시에 검사할 수 있게 만들었다. 이 방법은 줄기세포 자가재생을 돕는 새로운 신호 인자들을 찾아내는 데 성공했다.

**핵심 아이디어**

분비 단백질(리간드)은 원래 세포 밖으로 퍼져나가 주변 세포에도 영향을 주기 때문에, 여러 리간드를 한 접시에 섞어서 스크리닝하면 어떤 세포가 어떤 리간드에 반응했는지 구분할 수 없다. OASIS는 각 리간드에 유전적 바코드를 붙이고, 세포 바깥쪽 표면에 묶어두는 "테더링(고정)" 도메인을 융합시켜, 리간드가 퍼지지 않고 그것을 만든 세포 자신에게만 작용하도록(자가분비, autocrine) 강제한다. 그 결과 수백 종의 리간드를 한 번에 섞어도 각 세포의 반응을 바코드로 추적해 개별적으로 해석할 수 있다.

**무엇이 새로운가?**

* 유전 바코드가 붙은 리간드를 세포막에 고정시켜 자가분비 신호만 일어나게 강제하는 설계
* IFNA2와 EGF로 검증한 결과, 자가분비 신호는 그대로 유지되면서 주변 세포로의 확산(파라크린) 신호는 크게 줄어듦을 확인
* 사람의 검증된 전장 분비 리간드 770종(503개의 수용체를 표적)으로 구성된 라이브러리를 제작해 어레이(한 우물에 하나씩) 방식 없이 전체를 동시에 스크리닝
* KOLF2.1J 인간 유도만능줄기세포(iPSC)에서 적합도(fitness) 스크리닝을 수행해 알려진 FGF 계열 인자 외에 새로운 자가재생 촉진 인자들을 발굴하고 이를 가용성 단백질 형태로 재검증
* 동일 라이브러리로 Perturb-seq(단일세포 수준 섭동 전사체 분석)을 수행해 각 리간드가 유도하는 전사체 변화를 지도화

**어떻게 작동하는가?**

1. 각 리간드 유전자에 고유한 DNA 바코드를 붙이고, 세포 표면에 붙잡아두는 테더링 도메인과 함께 렌티바이러스 벡터에 넣는다.
2. 이 렌티바이러스 라이브러리를 세포 집단에 감염시키면, 각 세포는 하나의 리간드-바코드 조합만 발현하고 그 리간드는 자기 세포 표면에 고정된다.
3. 세포 집단을 한 용기에서 함께 배양하면서 리간드에 의해 유발되는 효과(증식, 생존, 분화 등)를 관찰한다.
4. 다음 세대 시퀀싱으로 바코드 빈도 변화를 읽어 어떤 리간드가 적합도에 영향을 주었는지 식별하거나, Perturb-seq로 각 세포의 전체 전사체와 바코드를 동시에 읽어 리간드별 반응을 매핑한다.

**강점**

* 수백 종의 리간드를 어레이 방식 없이 한 번의 실험으로 동시에 스크리닝 가능해 시간과 비용을 크게 절감
* 자가분비 강제 설계로 파라크린 간섭(이웃 세포 오염) 문제를 원천적으로 줄임
* 적합도 스크리닝과 Perturb-seq라는 두 가지 상호보완적 readout을 같은 라이브러리에 적용해 표현형과 전사체 수준의 증거를 모두 확보
* 공개된 코드(GitHub)와 데이터(figshare)로 재현 및 확장이 용이

**한계**

* 테더링 도메인이 리간드 본래의 입체구조나 수용체 결합 친화도를 바꿀 가능성이 완전히 배제되지는 않음
* 현재까지 검증은 주로 iPSC(및 일부 T세포) 환경에 집중되어 있어 다른 세포 유형이나 생체 내(in vivo) 환경에서의 일반화는 추가 검증이 필요
* 분비 후 확산을 통해서만 작용하는 전형적 파라크린/내분비성 생리 반응은 이 방법으로 재현하기 어려움
* 이 요약은 뉴스 요약과 사전인쇄본, 저널 발표 자료를 기반으로 작성되었으며, 저널 전문 및 보충자료의 세부 수치는 확인되지 않았다.

**알아둘 용어**

* 리간돔(ligandome): 한 생물체가 가진 분비성 신호 단백질(리간드) 전체 집합
* 자가분비(autocrine) / 주변분비(paracrine): 세포가 분비한 신호가 자기 자신에게 작용하는 것과 주변 다른 세포에 작용하는 것의 차이
* 풀드 스크리닝(pooled screening): 여러 요소를 한 용기에 섞어 동시에 검사하는 방식(어레이 방식과 대비됨)
* Perturb-seq: CRISPR 등으로 유전적/생화학적 섭동을 가한 뒤 단일세포 RNA 시퀀싱으로 각 섭동의 전사체 반응을 읽는 기법
* 유도만능줄기세포(iPSC): 성체 세포를 리프로그래밍해 만든, 여러 세포 유형으로 분화할 수 있는 줄기세포
* 바코딩(barcoding): 각 유전 요소에 고유한 짧은 DNA 서열을 붙여 시퀀싱으로 구분 가능하게 하는 기술

**왜 주목할 만한가?**

세포 간 신호 전달 단백질은 줄기세포 배양, 면역치료, 재생의학, 신약 개발 등에서 핵심 도구이지만, 지금까지는 하나씩 따로 검사해야 해서 전체 리간돔을 탐색하기 어려웠다. OASIS는 이 과정을 유전체 규모로 압축함으로써, 새로운 성장인자나 면역조절 인자를 더 빠르고 체계적으로 찾아낼 수 있는 플랫폼 기술을 제공한다.

---

## English Summary

**One-line summary**

A team at UC San Diego built OASIS (Obligate Autocrine Signaling In situ Screening), a method that lets all 770 validated human secreted signaling proteins (ligands) be tested together in a single pooled experiment instead of one well at a time, and used it to find new growth factors that help stem cells self-renew.

**Core idea**

Secreted ligands normally diffuse away from the cell that makes them and can affect neighboring cells, which makes pooled (mixed-together) screening impossible to interpret — you can't tell which cell's response came from which ligand. OASIS solves this by genetically barcoding each ligand and fusing it to a membrane-tethering domain that anchors the protein to the surface of the very cell that produced it, forcing the signal to act only on itself (autocrine signaling) rather than spreading to neighbors (paracrine signaling). Because each cell's identity (via its barcode) stays linked to the ligand it's producing, hundreds of ligands can be pooled in one dish and their individual effects read out by sequencing.

**What is new?**

* A membrane-tethering design that forces barcoded secreted ligands into autocrine-only signaling
* Validation with IFNA2 and EGF showing intact autocrine activity alongside substantially reduced paracrine (bystander) signaling
* A pooled library of 770 validated full-length human secreted ligands targeting 503 cognate receptors, screened without an arrayed (one-well-per-ligand) format
* A fitness screen in KOLF2.1J human induced pluripotent stem cells (iPSCs) that recovered known FGF-family self-renewal factors plus newly identified proliferation-promoting ligands, independently validated in soluble form
* A companion single-cell Perturb-seq experiment using the same ligand library to map the transcriptional response each ligand induces

**How does it work?**

1. Each ligand gene is fused to a membrane-tethering domain and tagged with a unique DNA barcode, then packaged into a lentiviral library.
2. Cells are transduced so each cell expresses one ligand-barcode pair, with the ligand protein anchored to that cell's own outer membrane.
3. The pooled cell population is cultured together, and phenotypic effects (such as proliferation or survival) emerge from each cell's self-signaling.
4. Next-generation sequencing of barcode abundance over time reveals which ligands affect cell fitness; in parallel, Perturb-seq reads each cell's full transcriptome together with its barcode to map ligand-specific transcriptional programs.

**Strengths**

* Enables simultaneous, pooled screening of hundreds of secreted ligands, avoiding costly arrayed (well-by-well) formats
* The autocrine-forcing design directly addresses the cross-contamination problem that has limited pooled ligand screens
* Combines a phenotypic fitness readout with a transcriptomic (Perturb-seq) readout on the same library for complementary evidence
* Code (GitHub) and data (figshare) are publicly released for reuse

**Limitations**

* It isn't fully established whether the tethering domain alters a ligand's native conformation or receptor-binding affinity in every case
* Validation so far centers on iPSCs (and some T-cell work); generalization to other cell types or in vivo settings needs further testing
* The method cannot easily model genuine paracrine or endocrine biology that depends on diffusion to distant cells
* This summary is based on press coverage, the preprint, and the journal's publication listing; detailed figures in the full paper and supplement were not independently verified

**Terms to know**

* Ligandome: the full set of secreted signaling proteins (ligands) an organism produces
* Autocrine vs. paracrine signaling: a cell responding to its own secreted signal versus a signal affecting neighboring cells
* Pooled screening: testing many elements together in one vessel, as opposed to arrayed (one-at-a-time) screening
* Perturb-seq: a technique combining genetic/molecular perturbations with single-cell RNA sequencing to read each perturbation's transcriptional effect
* Induced pluripotent stem cells (iPSCs): reprogrammed adult cells capable of differentiating into many cell types
* Barcoding: tagging genetic constructs with short, unique DNA sequences so they can be distinguished by sequencing

**Why it is worth watching**

Secreted signaling proteins are central tools in stem cell culture, immunotherapy, regenerative medicine, and drug discovery, but they have traditionally been tested one at a time. By compressing ligand discovery to genome scale, OASIS offers a platform that could substantially speed up the search for new growth factors and immune-modulating molecules.

---

## My take

OASIS는 화려한 신규 분자라기보다는 영리한 공학적 트릭(바코드 + 막 고정)으로 오래된 실험적 병목을 해결한 '플랫폼' 논문이다. 아이디어 자체는 단순하고 검증 방식(IFNA2/EGF 대조 실험)도 합리적이지만, iPSC 중심의 결과만으로는 이 방법이 다른 세포 종류나 생체 내 상황에서도 똑같이 잘 작동할지 아직 단정하기 이르다. 다만 공개된 라이브러리와 코드 덕분에 다른 연구실들이 빠르게 검증하고 확장할 수 있다는 점에서 실질적 파급력이 기대된다.

OASIS reads as a platform paper: a clever engineering trick (barcoding plus membrane tethering) solving a real experimental bottleneck, rather than a flashy new molecule or mechanism. The validation (IFNA2/EGF controls) is sound, but the results are still mostly from iPSCs, so it's too early to say the approach generalizes cleanly to other cell types or in vivo settings. Still, because the ligand library, code, and data are openly released, other labs can quickly test and extend it, which is where its real impact will likely be decided.
