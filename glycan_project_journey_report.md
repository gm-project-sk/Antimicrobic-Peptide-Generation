# From a binding predictor to a project I could defend

## A first-person scoping report on lectin-conditioned glycan generation

**Final project | Free University of Tbilisi**  
**Working report for discussion with my tutor and teammate**  
**Status:** literature and feasibility scoping; no generator was trained and the required empirical smoke test has not yet been completed.

## Abstract

I began with a practical question: could a model use a target lectin representation to generate plausible glycans and rank them by predicted binding? I expected the main challenge to be designing the generator. Research instead raised earlier questions: what counts as a valid glycan, how much structural diversity the binding data contain, whether array measurements can be reused, and whether a predictor can score unfamiliar structures reliably.

I reviewed prediction papers, datasets, grammar and parsing tools, and glycan generation or inference work, then contacted researchers in these areas. Their replies recognized the scientific interest but emphasized data scarcity, biological validation, synthesizability and predictor reliability. Under the course guide’s eight mandatory criteria, I could not establish that the original project passes: measurement reuse rights remain unclear, I found no complete fast checker for biological plausibility, and I did not run the required smoke test. I conclude this scope is not yet a defensible final project—not that glycan generation itself is unimportant or impossible. A smaller structure- or motif-conditioned project may be feasible.

## 1. How the question took shape

My initial thought was simple: lectins recognize carbohydrate structures, and small changes in a glycan’s sugars or linkages can change recognition. If a model learns the relationship between a lectin and glycan, perhaps it can work in reverse by generating candidates for that lectin and ranking their predicted binding.

This reverses **prediction**: a classifier or regressor scores a supplied protein–glycan pair, while a generator constructs a new glycan graph. Functional design also needs a trustworthy way to judge candidates. I initially assumed the predictor could do this; I later recognized that a high model score need not mean experimentally measured binding.

The project I first wanted to pursue can be stated as:

> Given a target lectin representation, generate plausible candidate glycan structures and rank them by predicted binding to that lectin.

This is conditional inverse design over structured outputs, not ordinary text generation. A glycan is a labelled, branched graph: nodes are monosaccharides, and edges encode glycosidic connections, acceptor positions and alpha/beta configuration. Text notations serialize the graph, and distinct strings can represent the same structure.

Formally, the generator samples `G ~ pθ(G | P)`, where `P` represents the lectin (for example, a sequence embedding) and `G` is a glycan graph. A separate scorer `s(P,G)` estimates binding. Generation and scoring are distinct claims; neither demonstrates real binding.

## 2. Learning the domain and its constraints

Grammar matters because valid characters or a parseable graph are not enough. An output should be connected and chemically coherent, use supported sugars and compatible linkage positions/anomeric configurations, and avoid contradictory or incomplete connections. Stronger claims also require biological plausibility or synthesizability.

These are different levels of validity:

1. **Notation validity:** can software parse the chosen IUPAC-condensed or other representation?
2. **Graph validity:** does it describe a connected, well-formed glycan tree with allowed labels and linkage fields?
3. **Chemical and biological plausibility:** are the proposed residues and linkages chemically coherent and plausible in the relevant biological context?
4. **Experimental function:** does the molecule actually bind the target under a specified assay?

Passing one level does not imply the next. GlyLES translates supported notations; RDKit checks aspects of converted molecules; GlycoWork provides parsing and graph utilities. These are useful components, but I found no universal checker for biosynthetic plausibility or function. A constrained decoder could enforce a defined subset’s vocabulary and graph rules, not prove that an output can be made, occurs naturally or binds a lectin.

## 3. What I found in prediction and classification

Because predicted binding would guide the generator, binding-prediction studies became my main starting point. I distinguish classification, regression and structural inference.

**LectinOracle** is closest to my idea. Lundstrøm, Korhonen, Lisacek and Bojar combine glycan graph features with fixed protein-language-model embeddings to predict array responses. The paper reports 564,647 interactions from 3,228 CFG and 100 Imperial arrays. Its repository includes the `all_arrays.csv` and `all_meta.csv` files I found, embeddings and a pretrained model; the CSVs are viewable or downloadable from GitHub. But those rows cover only 927 unique glycans and 1,392 lectins. The MIT code license does not establish reuse rights for upstream measurements, and array signals are not universal solution-phase affinities.

**GlyNet** models protein–glycan interactions; **CCARL** predicts lectin specificity from glycan subtree motifs; **SweetNet** learns graph representations and predicts tasks including viral hemagglutinin binding; and **GlycanML** benchmarks multiple tasks, including affinity. These works establish active prediction research, not that available labels are sufficient for conditional generation.

I also learned not to call every binding model a classifier: some predict continuous responses, while others classify signals or specificity. The generator depends on the score, assay and uncertainty. Ranking familiar examples does not prove reliable scoring of novel structures.

## 4. The novelty question became narrower

At first, I thought binding classifiers existed but lectin-conditioned generation did not. The audit corrected this broad claim: several neighboring tasks already generate or infer glycans:

| Work | What it does | Why it is not the exact project I proposed |
|---|---|---|
| **SweetTalk** (Bojar et al., 2021) | Uses language and prediction tools, including mutation and reranking of glycans for predicted immunogenicity. | It is a property-guided search precedent, not a validated target-lectin whole-tree design system. |
| **Lectin-fingerprint Boltzmann/Markov inference** (Yom, Chiang & Lewis, 2024) | Samples and ranks structures to infer an unknown glycan from a panel of lectin/antibody binding observations. | It reconstructs a structure from a multi-measurement fingerprint; it does not design a new glycan to bind one chosen lectin. |
| **GlycoBART** (Abtheen et al., 2025 preprint) | Generates glycan sequences conditioned on tandem mass-spectrometry data. | The condition is a spectrum and the goal is identification, not desired lectin function. |
| **GlycanGT** (Kitani et al., 2026) | Completes masked residues or bonds in a supplied glycan graph and learns representations. | The underlying topology is supplied; this is not demonstrated de novo functional topology design. |
| **SweetFold** (Sundar & Yang, 2026 preprint) | Predicts or generates 3D coordinates for a supplied glycan identity/topology. | It concerns conformation, not choosing a new glycan topology for target binding. |
| **GlyContact** (Thomès et al., 2025) | Predicts torsion-angle distributions and related structural properties for a supplied glycan. | It is analysis/property prediction, not a complete topology generator or correlated conformer generator. |

The defensible gap is narrower: **prospective design of glycan topologies for a selected lectin or selectivity objective, evaluated by family, validity, near-duplicate and surrogate-exploitation checks**. I found no reviewed paper demonstrating this complete loop with prospective experimental validation; this describes my search, not proof that no such work exists.

## 5. Data I identified and what each dataset can support

The data depend on the task: public structure data are easier to obtain than openly licensed, consistent binding data.

| Dataset or source | What it contains and reported size | Access and fit for my project |
|---|---|---|
| [**LectinOracle released files**](https://github.com/BojarLab/LectinOracle/tree/main/data) | `all_arrays.csv` (12,762,021 bytes), `all_meta.csv` (1,245,254 bytes), protein embeddings and model checkpoint; paper reports 564,647 interactions, representing 927 distinct glycans and 1,392 lectins in the audited snapshot. | Immediate public repository files. Strong starting point for studying/reproducing a binding predictor. Underlying array reuse terms were not established by the code license alone. |
| [**GlyCosmos bulk glycan list**](https://download.glycosmos.org/glycosmos_glycans_list.csv) | Public glycan structures and identifiers; the audited download was about 79.71 MB. | CC BY 4.0 and immediately downloadable. More appropriate for structure-only or motif-conditioned generation. Must filter ambiguous or incomplete structures. |
| [**GlycanGT processed structures**](https://github.com/matsui-lab/GlycanGT/tree/main/data/clean) and [Zenodo source archive](https://zenodo.org/records/18636040) | Paper reports 83,739 graphs; the repository says 83,740, a one-record discrepancy. Archive size 7,688,791 bytes. | Source data listed as CC BY 4.0; repository code Apache-2.0. Public structures support modeling/completion, not lectin binding labels. The pretrained weights are gated, but the data are not. |
| [**GlycanML benchmark**](https://glycanml.github.io/project/) | Eleven prediction tasks, including taxonomy, immunogenicity, glycosylation and protein–glycan affinity. | Useful baselines and splits. Task-specific data licensing and exact access need checking before reuse; not itself a generative dataset. |
| [**SweetNet task data**](https://github.com/BojarLab/SweetNet) | Multiple tasks; viral binding includes 126,894 HA–glycan interactions from 587 arrays. | Public repository, but upstream measurement terms need separate review. The viral target is not an arbitrary lectin. |
| [**GlyGen array repository**](https://glygen.ccrc.uga.edu/ggarray/) | Portal reported 989 array datasets and 533 glycans in the audit. | CC BY 4.0 stated by the portal. A unified, immediately downloadable table suitable for this exact training task was not verified. |
| [**GlycoBART Zenodo release**](https://zenodo.org/records/15741423) | Paper reports 510,160 spectra and 3,590 glycan identities before described filtering; XLSX is 1,509,745,314 bytes and glycan CSV is 807,866 bytes. | CC BY 4.0, direct download. Relevant to spectrum-conditioned generation, not lectin-conditioned design. |
| [**SweetTalk released CSV**](https://raw.githubusercontent.com/midas-wyss/sweettalk/master/datasets/combined_database_long.csv) | Current CSV has 21,296 records and 13,541 distinct literal target strings, while the paper reports 19,299 unique glycans. | Public, Apache-2.0 code repository; paper/release version mismatch and source-data rights need care. Useful for historical precedent, not a clean functional binding corpus. |

My main data lesson: many rows do not mean many distinct glycans. Repeated measurements may help a predictor but do not provide broad topology diversity. Licensing, access and what a signal means are separate questions.

## 6. Researcher feedback and what changed in my thinking

I compiled 49 relevant contacts and emailed them from my Free University account. Substantive replies came from Aashish Satyajith, Akihiro Kitani, Zachary Klamer, Roman Joeres, Luc Thomès, Daniel Bojar and Frédérique Lisacek (Zach followed up). Andrew Guy and Niclas Karlsson sent automatic replies. Luka Jincharadze advised me on describing this as a final/bachelor project and qualifying the novelty claim. The contact file lists researchers and project associations.

The replies did not simply tell me to abandon the idea; they clarified what a credible version must address:

- **Aashish Satyajith** found the question interesting but noted data scarcity and possible transfer learning. He shared a related preprint on the reverse task: designing protein binders for glycoproteins.
- **Akihiro Kitani**, a GlycanGT author, encouraged exploration while urging a clear gap and attention to LectinOracle’s limits and glycan diversity.
- **Zachary Klamer** asked what “conditioned” means and how predicted binders would be validated. He noted that combinatorial space is enormous but many structures may be improbable, favored experimental arrays for validation, and suggested designing lectins for known glycans as a more accessible reverse task. His follow-up shared leads on mirror-image glycans and docking, which I treat as reading pointers, not solutions.
- **Roman Joeres** knew of no scaled in-silico generator for this purpose, emphasized data scarcity, and suggested Seeberger’s and Delbianco’s groups for biochemical generation. He also recommended Daniel Bojar.
- **Luc Thomès** warned that limited structures may lead to repeated motifs and that predictors may be least reliable on novel glycans. He advised a modest scope and checks for structural and biological plausibility.
- **Daniel Bojar** stressed synthesizability, validation and poor out-of-distribution reliability: optimization may exploit similarities to known binders rather than real binding. He saw value in a modest project that identifies limitations and sharper questions, and pointed me to SweetTalk.
- **Frédérique Lisacek** likewise valued careful exploration that identifies weaknesses and better questions, and described GlycanGT as an opportunistic solution to a deeper problem.
- **Luka Jincharadze** advised calling this my final project, not a PhD project, and acknowledging existing generation papers.

Researchers found the question interesting but did not confirm that my proposed loop was feasible or biologically persuasive. Their feedback shifted my question from “which generator should I train?” to “how would I know it learned something useful?”

## 7. Qualification against the final-project requirements

The guide requires primary-source evidence for all eight pass/fail criteria. I used this gate as the central test; this provisional audit does not replace the smoke test or tutor review.

| # | Required criterion | Assessment for the original lectin-conditioned project | Reason |
|---|---|---|---|
| 1 | Structured, non-grid output | **Pass** | A glycan is naturally represented as a labelled, branched graph with chemically meaningful nodes and linkage edges. |
| 2 | 100× compute does not remove the data bottleneck | **Partial** | Real binding ground truth comes from assays, and more computation cannot create new measured interactions. However, existing repeated array records and the limited number of unique glycans complicate the simple data-scarcity argument. This needs a sharper quantitative account. |
| 3 | Natural generation or inverse-design formulation | **Pass** | Conditional candidate generation and ranking for a target lectin is a coherent inverse-design formulation. |
| 4 | Free, fast, automated validity checker or oracle | **Fail / not established** | Parsers and molecular sanitation tools exist, but I did not establish a fast, comprehensive checker for glycan graph semantics, biosynthetic plausibility and functional validity. A restricted grammar could improve syntactic/graph validity but would not validate binding. |
| 5 | At least two open methodological levers | **Pass** | Representation, grammar-constrained decoding, family-aware splits, conditional objectives, surrogate robustness, novelty and diversity are open choices. |
| 6 | Immediate, openly licensed data | **Fail / not established for the functional task** | Open structure data are available, but the right to reuse the third-party measurements bundled with LectinOracle was not established in this audit. GlyCosmos can support a different, structure-only task. |
| 7 | Student-tier compute feasibility | **Fail / unverified** | Published full generator recipes are generally too large for the intended four-GPU-hour allowance or lack sufficient timing evidence. A reduced model could fit, but I did not run the required small pilot, timed setup or checker benchmark. Therefore I cannot report a pass. |
| 8 | Exact duplication and trivial memorization protocol | **Pass in design, not executed** | Canonical graph matching, exact structure deduplication, family-level splits and nearest-neighbor comparisons provide a plausible protocol, but no outputs exist yet to audit. |

Because all eight are mandatory, “partial” and “not established” remain unresolved. The proposal therefore does **not** qualify as written. This does not make glycan generation a bad direction; it means the data, validity and compute questions must be resolved before I can promise this project.

Relevance is credible: academic groups publish in this area, and glycan recognition is a real biological problem. Headroom remains, but prior art is broader than I first thought, the functional-generation gap is narrow, and proxy exploitation and memorization complicate evaluation. These points support research interest but do not override the mandatory gate.

## 8. Feasibility, evaluation and a responsible next scope

The required smoke test must record the chosen data’s size, schema, usable count and license; time a checker on at least 100 structures; verify fresh setup, hardware and memory; and run a short training pilot. I have done none of these. My notes contain estimates, not results; I have not trained a model, generated candidates or evaluated binding prospectively.

For a functional version, define evaluation before training: canonicalize before splitting; hold out lectins and structural families where possible; compare motif/tree and mutation baselines; report parsing, graph validity and biological plausibility separately; measure exact copies, nearest neighbors, diversity and condition satisfaction; and freeze the scorer. A second scorer or held-out assay could expose exploitation. Without experiments, conclusions must concern predicted scores, not actual binding.

The most feasible redesign is a **small motif-conditioned generator** trained on openly licensed structures with a limited vocabulary and testable grammar. It would ask whether the model can generate diverse, valid structures containing a motif and generalize beyond exact training examples—not design binders. Binding could be a later extension after finding open measurements, validating an out-of-family predictor and planning realistic validation. Since this changes the question, I would first discuss it with my tutor.

## 9. Limitations, risks and responsible claims

My search was not exhaustive. Some work is preprint-only; repositories change; code licenses do not necessarily cover data. Counts refer to cited snapshots and can differ between papers and releases, as with GlycanGT and SweetTalk.

The central scientific risks are:

- **Data coverage:** 564,647 interaction records sound large, but they cover a much smaller number of distinct glycan structures; new structures may be out of distribution.
- **Label meaning:** glycan-array signals depend on assay presentation and processing. They are not automatically comparable across studies or equivalent to binding affinity in solution.
- **Surrogate exploitation:** optimization can exploit a predictor’s errors and produce high predicted scores without true binding.
- **Validity gap:** a parser or restricted grammar can guarantee only the rules it encodes; it cannot prove biological occurrence or synthesize-ability.
- **Memorization and leakage:** related branches or canonical-equivalent structures can cross random splits unless structure-aware splitting is used.
- **Practical validation:** synthesis and experimental binding assays may be outside the resources of a student final project.

I would describe any outputs as **candidate structures with predicted scores**, not validated binders or therapeutic leads.

## 10. Conclusion: what I learned and decided

Binding predictors were a natural starting point, but exposed the idea’s limits: the data contain relatively few unique structures, measurement rights need checking, neighboring generation and inference work exists, and no reviewed tool certifies all validity levels required. Researchers found the question interesting while raising the same concerns.

My conclusion is specific: **generating whole glycans from a target lectin embedding and ranking by predicted binding is not yet a good final project under the stated requirements.** I cannot show it passes validity, open-data or compute criteria, and the smoke test remains undone. The question is interesting, but this version is not yet demonstrably executable or evaluable.

I would keep controlled generation under structural constraints, but narrow to open structures and motif control—or first resolve licensing, validation and smoke-test gaps before seeking approval for the functional version. My thinking moved from “reverse the classifier” to recognizing that credible generation needs trustworthy data, explicit rules and evidence that scores mean what they claim.

---

# Appendices

## Appendix A. Screening worksheet

| Criterion | Outcome | Evidence still needed or caveat |
|---|---|---|
| Structured output | Pass | Freeze the graph schema and supported vocabulary. |
| 100× compute invariance | Partial | Quantify unique assays, unique glycans, label noise and what more data collection—not compute—would require. |
| Natural generation formulation | Pass | Specify whether output is full topology, motif completion or candidate ranking. |
| Automated validity | Fail / unverified | Define a restricted grammar and benchmark coverage, speed and failure modes; do not call it a biological oracle. |
| Open levers | Pass | Select at least two testable methodological comparisons. |
| Instant openly licensed data | Fail / unverified for binding | Confirm rights for the exact measurement rows, not just the repository code; otherwise use an open structure dataset and revise the task. |
| Compute | Fail / unverified | Complete fresh setup, hardware log, 50-step or one-epoch pilot and end-to-end estimate under the course cap. |
| Memorization audit | Pass in design | Canonicalize before splitting; report exact isomorphs, family split, nearest-neighbor similarities and novelty. |

## Appendix B. Primary-source reading log (selected)

The linked papers and repositories are the primary sources. Detailed access, licensing, size, model and compute notes are in [`glycan_np_audit.md`](glycan_np_audit.md) and [`glycan_project.md`](glycan_project.md).

| Work | Main contribution to my understanding |
|---|---|
| [SweetTalk, Bojar et al. (2021)](https://doi.org/10.1016/j.chom.2020.10.004) | Historical property-guided mutation and ranking; corrected an overly broad novelty claim. |
| [SweetNet, Burkholz et al. (2021)](https://doi.org/10.1016/j.celrep.2021.109251) | Glycan graph representation and prediction baseline. |
| [CCARL, Coff et al. (2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7001330/) | Motif/subtree-based lectin specificity classification. |
| [LectinOracle, Lundstrøm et al. (2022)](https://doi.org/10.1002/advs.202103807) | Closest binding predictor and the released array data I examined. |
| [GlyNet, Carpenter et al. (2022)](https://doi.org/10.1039/D1SC05681F) | Protein–glycan interaction prediction and data-scarcity context. |
| [Machine-learning annotation of 57 lectin specificities (2022)](https://pubmed.ncbi.nlm.nih.gov/35084820/) | Lectin-specificity prediction from array observations. |
| [Boltzmann model, Yom et al. (2024)](https://doi.org/10.1021/acs.analchem.3c04992) | Lectin-fingerprint-conditioned structure inference; important adjacent inverse task. |
| [GlyLES, Joeres et al. (2023)](https://doi.org/10.1186/s13321-023-00704-0) | Glycan notation conversion; useful, but not a universal biological validity checker. |
| [GlycanML (ICLR 2025)](https://arxiv.org/abs/2405.16206) | Shared prediction tasks, metrics and benchmark context. |
| [GlycanAA (ICML 2025)](https://arxiv.org/abs/2506.01376) | Multi-scale glycan representation learning and masked recovery. |
| [GlycoBART (2025 preprint)](https://doi.org/10.1101/2025.07.02.662857) | MS/MS-conditioned structure generation and a public dataset release. |
| [GlycanGT (2026)](https://doi.org/10.1093/bioinformatics/btag147) | Masked graph completion and its limits relative to topology design. |
| [GlyContact (2025)](https://doi.org/10.1038/s41467-025-67590-y) | Torsion/property prediction and remaining conformational limitations. |
| [SweetFold (2026 preprint)](https://doi.org/10.64898/2026.07.16.738959) | 3D coordinate generation conditional on supplied glycan identity. |
| [DeepGlycanSite (2024)](https://pubmed.ncbi.nlm.nih.gov/38886381/) | Adjacent prediction work on glycan/protein recognition sites. |

## Appendix C. AI-use and verification note

AI assistants helped with literature discovery, comparison tables, metadata extraction, drafting and editing. I have not reconstructed exact prompts; add them from saved conversations if a verbatim log is required. AI claims were treated as leads and checked against papers, official repositories and dataset records. Corrections included distinguishing interaction rows from unique glycans, noting GlycanGT’s one-record discrepancy, and separating spectrum-conditioned GlycoBART, graph-completion GlycanGT and topology-conditioned SweetFold. The course guide requires the human author to spot-check every source before submission.

## Appendix D. Researcher outreach record

The 49-person contact list, project roles and public contact sources are in [`glycan_research_contacts.md`](../glycan_research_contacts.md) and [`glycan_research_contacts.csv`](../glycan_research_contacts.csv). Replies are expert opinions, not published evidence. I have not verified the number of delivered messages.

## Appendix E. Proposed smoke-test checklist if the scope is reopened

1. Choose one task version and dataset; archive the exact files and record byte count, schema, source, access conditions and license.
2. Canonicalize and deduplicate glycan graphs; publish counts before and after filtering and split by structural family.
3. Implement a restricted grammar. Run at least 100 representative structures through parser and graph checks, recording pass rate, failure categories and throughput on the intended platform.
4. Test a fresh environment setup and record the actual elapsed time and hardware/memory.
5. Run the course-required short training pilot and evaluation; record elapsed time and GPU-hours rather than extrapolating from papers.
6. Freeze an evaluation protocol for exact memorization, nearest structural neighbors, diversity and condition satisfaction before generating final candidates.
7. If binding remains a target, resolve measurement reuse terms and use an external assay or independent scorer if available. Keep claims to predicted binding if experimental evidence is unavailable.
