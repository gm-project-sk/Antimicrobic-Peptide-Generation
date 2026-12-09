# From a binding predictor to a project I could defend

## A first-person scoping report on lectin-conditioned glycan generation

**Final project | Free University of Tbilisi**  
**Working report for discussion with my tutor and teammate**  
**Status:** literature and feasibility scoping; no generator was trained and the required empirical smoke test has not yet been completed.

## Abstract

I began with a practical question: could a model use a target lectin representation to generate plausible glycans and rank them by predicted binding? I expected the main challenge to be designing the generator. Research instead raised earlier questions: what counts as a valid glycan, how much structural diversity the binding data contain, whether array measurements can be reused, and whether a predictor can score unfamiliar structures reliably.

I reviewed prediction papers, datasets, grammar and parsing tools, and glycan generation or inference work, then contacted researchers in these areas. Their replies recognized the scientific interest but emphasized data scarcity, biological validation, synthesizability and predictor reliability. Under the course guide’s eight mandatory criteria, I could not establish that the original project passes: measurement reuse rights remain unclear, I found no complete fast checker for biological plausibility, and I did not run the required smoke test. I conclude this scope is not yet a defensible final project—not that glycan generation itself is unimportant or impossible. A smaller structure- or motif-conditioned project may be feasible.

## 1. How the question took shape

Lectins recognize carbohydrate structures, and small changes in a glycan’s sugars or linkages can change recognition. I wondered whether a model could use a lectin to generate candidate glycans and rank their predicted binding.

This reverses **prediction**: a classifier or regressor scores a supplied protein–glycan pair, while a generator constructs a glycan. I initially assumed a predictor could judge the candidates, but a high model score need not mean real binding.

The project I first wanted to pursue can be stated as:

> Given a target lectin representation, generate plausible candidate glycan structures and rank them by predicted binding to that lectin.

This is conditional inverse design over structured outputs. A glycan is a labelled, branched graph: nodes are monosaccharides, and edges encode connections, linkage positions and alpha/beta configuration. Different text strings can represent the same graph.

Formally, `G ~ pθ(G | P)` generates glycan graph `G` from lectin representation `P`, such as a sequence embedding. A separate scorer `s(P,G)` estimates binding. Neither step demonstrates real binding.

## 2. Learning the domain and its constraints

Grammar matters because a parseable graph is not necessarily plausible. An output should be connected and chemically coherent, with supported sugars and compatible linkage positions and alpha/beta configurations. Stronger claims require biological plausibility or synthesizability.

These are different levels of validity:

1. **Notation:** can software parse the representation?
2. **Graph:** is it a connected glycan tree with allowed sugars and linkages?
3. **Chemical and biological plausibility:** are those sugars and linkages coherent and plausible in context?
4. **Experimental function:** does the molecule bind the target in an assay?

Passing one level does not imply the next. GlyLES translates supported notations, RDKit checks converted molecules, and GlycoWork provides graph utilities. I found no universal checker for biosynthetic plausibility or function. A constrained decoder could enforce a chosen vocabulary and graph rules; it cannot prove that an output can be made, occurs naturally or binds a lectin.

## 3. What I found in prediction and classification

Because predicted binding would guide generation, binding-prediction studies became my main starting point.

**LectinOracle** is closest to my idea. Lundstrøm, Korhonen, Lisacek and Bojar combine glycan graph features with fixed protein embeddings to predict array responses. Their [paper](https://doi.org/10.1002/advs.202103807) reports 564,647 unique interactions involving 927 glycans and 1,392 lectins, from 3,228 CFG and 100 Imperial arrays. Its repository includes the `all_arrays.csv` and `all_meta.csv` files I found, embeddings and a pretrained model. The MIT code license does not establish rights to reuse upstream measurements, and array signals are not universal solution-phase affinities.

**GlyNet** models protein–glycan interactions; **CCARL** predicts lectin specificity from glycan subtree motifs; **SweetNet** learns graph representations and predicts tasks including viral hemagglutinin binding; and **GlycanML** benchmarks multiple tasks, including affinity. These works establish active prediction research, not that available labels are sufficient for conditional generation.

Not every binding model is a classifier: some predict continuous responses, while others classify specificity. Ranking familiar examples does not prove reliable scoring of novel structures.

## 4. The novelty question became narrower

At first, I thought binding classifiers existed but lectin-conditioned generation did not. The audit corrected this broad claim: several neighboring tasks already generate or infer glycans:

| Work | What it does and how it differs from my proposal |
|---|---|
| **SweetTalk** (Bojar et al., 2021) | Mutates and reranks glycans for predicted immunogenicity: property-guided search, not validated target-lectin design. |
| **Boltzmann/Markov inference** (Yom, Chiang & Lewis, 2024) | Samples and ranks structures to infer an unknown glycan from a panel of lectin/antibody measurements, rather than design a binder for one lectin. |
| **GlycoBART** (Abtheen et al., 2025 preprint) | Generates glycan sequences from mass spectra for identification, rather than desired binding. |
| **GlycanGT** (Kitani et al., 2026) | Completes masked residues or bonds in a supplied topology and learns representations. |
| **SweetFold** (Sundar & Yang, 2026 preprint) | Predicts 3D coordinates for a supplied glycan topology rather than designing one. |
| **GlyContact** (Thomès et al., 2025) | Predicts torsion-angle distributions and structural properties, not complete topologies or correlated conformers. |

The defensible gap is narrower: **prospective design of glycan topologies for a selected lectin or selectivity objective, evaluated by family, validity, near-duplicate and surrogate-exploitation checks**. I found no reviewed paper demonstrating this complete loop with prospective experimental validation; this describes my search, not proof that no such work exists.

## 5. Data I identified and what each dataset can support

The data depend on the task: public structure data are easier to obtain than openly licensed, consistent binding data.

| Dataset or source | Contents, access and project fit |
|---|---|
| [**LectinOracle**](https://github.com/BojarLab/LectinOracle/tree/main/data) | Paper reports 564,647 interactions, 927 glycans and 1,392 lectins. `all_arrays.csv`: 12,762,021 bytes; `all_meta.csv`: 1,245,254 bytes. Public predictor files, but underlying array reuse rights remain unconfirmed. |
| [**GlyCosmos**](https://download.glycosmos.org/glycosmos_glycans_list.csv) | Public structures and identifiers (about 79.71 MB), CC BY 4.0. Suitable for structure or motif generation after filtering incomplete entries. |
| [**GlycanGT structures**](https://github.com/matsui-lab/GlycanGT/tree/main/data/clean); [Zenodo archive](https://zenodo.org/records/18636040) | Paper reports 83,739 graphs; repository says 83,740. Archive: 7,688,791 bytes, CC BY 4.0; code: Apache-2.0. Data are public, weights gated, and binding labels are absent. |
| [**GlycanML**](https://glycanml.github.io/project/) | Eleven prediction tasks including taxonomy, immunogenicity, glycosylation and protein–glycan affinity. Useful baselines and splits; verify task-specific data access and licenses. |
| [**SweetNet data**](https://github.com/BojarLab/SweetNet) | Multiple tasks, including 126,894 viral HA–glycan interactions from 587 arrays. Public files; upstream measurement terms need checking. |
| [**GlyGen array repository**](https://glygen.ccrc.uga.edu/ggarray/) | Audit found 989 array datasets and 533 glycans. Portal states CC BY 4.0; a unified, immediately downloadable training table was not verified. |
| [**GlycoBART release**](https://zenodo.org/records/15741423) | 510,160 spectra and 3,590 glycan identities before filtering. CC BY 4.0: XLSX 1,509,745,314 bytes; glycan CSV 807,866 bytes. Supports spectrum-conditioned identification. |
| [**SweetTalk CSV**](https://raw.githubusercontent.com/midas-wyss/sweettalk/master/datasets/combined_database_long.csv) | Current release: 21,296 records and 13,541 distinct literal target strings; paper: 19,299 unique glycans. Public Apache-2.0 code; account for version differences and upstream data rights. |

My main data lesson: many interaction rows do not mean many distinct glycans. Repeated measurements may help a predictor without providing broad topology diversity.

## 6. Researcher feedback and what changed in my thinking

I compiled 49 relevant contacts and emailed them from my Free University account. Aashish Satyajith, Akihiro Kitani, Zachary Klamer, Roman Joeres, Luc Thomès, Daniel Bojar and Frédérique Lisacek replied substantively; Zach followed up. Andrew Guy and Niclas Karlsson sent automatic replies. Luka Jincharadze also advised me on the project description and novelty claim.

The replies clarified what a credible project must address:

- **Aashish Satyajith** highlighted data scarcity and possible transfer learning, and shared a preprint on the reverse task: designing proteins that bind glycoproteins.
- **Akihiro Kitani** encouraged exploration but urged a clear gap and attention to LectinOracle’s limits and glycan diversity.
- **Zachary Klamer** asked how conditioning and validation would work: enormous combinatorial space includes improbable structures. He favored experimental arrays and suggested designing lectins for known glycans as a potentially more accessible reverse task. His follow-up offered leads on mirror-image glycans and docking.
- **Roman Joeres** knew of no scaled in-silico generator for this purpose, emphasized data scarcity, and suggested Seeberger’s and Delbianco’s groups and Daniel Bojar.
- **Luc Thomès** warned about repeated motifs and unreliable predictions on novel glycans; he advised a modest scope and structural and biological checks.
- **Daniel Bojar** stressed synthesizability, validation and poor reliability outside the training distribution. He pointed to SweetTalk and saw value in a modest project that identifies weaknesses and sharper questions.
- **Frédérique Lisacek** also valued investigating weaknesses and better questions; she described GlycanGT as an opportunistic solution to a deeper problem.
- **Luka Jincharadze** advised calling this my final project and acknowledging existing generation papers.

Researchers found the question interesting but did not confirm that my proposed loop was feasible or biologically persuasive. Their feedback shifted my question from “which generator should I train?” to “how would I know it learned something useful?”

## 7. Qualification against the final-project requirements

The guide requires primary-source evidence for all eight pass/fail criteria. I used this gate as the central test; this provisional audit does not replace the smoke test or tutor review.

| # | Criterion | Assessment | Reason |
|---|---|---|---|
| 1 | Structured output | **Pass** | Glycans are labelled, branched graphs. |
| 2 | 100× compute cannot remove data bottleneck | **Partial** | Binding ground truth requires assays. Limited unique glycans and repeated array records need closer quantification. |
| 3 | Natural generation or inverse design | **Pass** | Generating and ranking candidates for a lectin is a coherent formulation. |
| 4 | Free, fast validity checker or oracle | **Not established** | Parsers and predictors exist, but I have not tested a checker for the chosen grammar or established a reliable biological binding oracle. A restricted grammar would not prove binding. |
| 5 | At least two open methodological levers | **Pass** | Representation, constrained decoding, family splits, surrogate robustness and novelty evaluation offer choices. |
| 6 | Immediate, openly licensed data | **Not established for binding** | Open structure data exist, but reuse rights for LectinOracle’s third-party measurements remain unconfirmed. |
| 7 | Student-tier compute | **Unverified** | Published full recipes are not verified to fit the intended four-GPU-hour budget. A smaller model may fit, but the pilot, setup and checker timing are undone. |
| 8 | Memorization protocol | **Pass in design** | Canonical graph matching, family splits and nearest-neighbor comparisons are planned; no outputs exist to audit. |

Because all eight are mandatory, unresolved criteria prevent qualification as written. The guide allows a suitably scoped checker or surrogate; it does not require one tool to prove every level of biological validity. I still need to demonstrate that my chosen checker and predictor are adequate for the claims I want to make.

The question is relevant and has research headroom, but prior work is broader than I first thought, the functional gap is narrow, and proxy exploitation and memorization complicate evaluation.

## 8. Feasibility, evaluation and a responsible next scope

The required smoke test must record data size, schema, usable count and license; time a checker on at least 100 structures; verify fresh setup, hardware and memory; and run a short training pilot. I have done none of these or trained a model, generated candidates or evaluated binding prospectively. My notes contain estimates, not results.

For a functional version, define evaluation before training: canonicalize before splitting; hold out lectins and structural families where possible; compare motif/tree and mutation baselines; report parsing, graph validity and biological plausibility separately; measure exact copies, nearest neighbors, diversity and condition satisfaction; and freeze the scorer. A second scorer or held-out assay could expose exploitation. Without experiments, conclusions must concern predicted scores, not actual binding.

The most feasible redesign is a **small motif-conditioned generator** trained on openly licensed structures with a limited vocabulary and testable grammar. It would ask whether the model can generate diverse, valid structures containing a motif and generalize beyond exact training examples—not design binders. Binding could be a later extension after finding open measurements, validating an out-of-family predictor and planning realistic validation. Since this changes the question, I would first discuss it with my tutor.

## 9. Limitations, risks and responsible claims

My search was not exhaustive. Some work is preprint-only; repositories change; code licenses do not necessarily cover data. Counts refer to cited snapshots and can differ between papers and releases, as with GlycanGT and SweetTalk.

The central scientific risks are:

- **Data coverage:** many interaction records cover relatively few glycans, so novel structures may be outside the training distribution.
- **Label meaning:** array signals depend on the assay and are not automatically comparable across studies or equivalent to solution affinity.
- **Surrogate exploitation:** a generator may exploit predictor errors without achieving true binding.
- **Validity:** a parser or grammar cannot prove biological occurrence or synthesizability.
- **Memorization:** related or equivalent structures may cross random splits.
- **Validation:** synthesis and binding assays may exceed student resources.

I would describe any outputs as **candidate structures with predicted scores**, not validated binders or therapeutic leads.

## 10. Conclusion: what I learned and decided

Binding predictors exposed the idea’s limits: relatively few unique structures, uncertain measurement rights, relevant prior generation work and incomplete validity checks. Researchers found the question interesting while raising similar concerns.

My conclusion is specific: **generating whole glycans from a target lectin embedding and ranking by predicted binding is not yet a good final project under the stated requirements.** I cannot show it passes validity, open-data or compute criteria, and the smoke test remains undone. The question is interesting, but this version is not yet demonstrably executable or evaluable.

I would keep controlled generation under structural constraints, but narrow to open structures and motif control—or first resolve licensing, validation and smoke-test gaps for the functional version. I moved from “reverse the classifier” to recognizing the need for trustworthy data, explicit rules and meaningful evaluation.

---

# Appendices

## Appendix A. Screening worksheet

| Criterion | Outcome | Evidence still needed or caveat |
|---|---|---|
| Structured output | Pass | Freeze the graph schema and supported vocabulary. |
| 100× compute invariance | Partial | Quantify unique assays, unique glycans, label noise and what more data collection—not compute—would require. |
| Natural generation formulation | Pass | Specify whether output is full topology, motif completion or candidate ranking. |
| Automated validity | Not established | Define a restricted grammar and benchmark the checker’s coverage, speed and failure modes. |
| Open levers | Pass | Select at least two testable methodological comparisons. |
| Instant openly licensed data | Not established for binding | Confirm rights for the measurement rows; otherwise use open structures and revise the task. |
| Compute | Unverified | Complete fresh setup, hardware log, 50-step or one-epoch pilot and end-to-end estimate under the course cap. |
| Memorization audit | Pass in design | Canonicalize before splitting; report exact isomorphs, family split, nearest-neighbor similarities and novelty. |

## Appendix B. Primary-source reading log (selected)

The linked papers and repositories are the primary sources. Detailed access, licensing, size, model and compute notes are in [the glycan audit](../research/glycan/glycan_np_audit.md) and [project brief](../research/glycan/glycan_project.md).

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

The 49-person contact list, roles and public sources are in [the contact notes](../research/glycan_research_contacts.md) and [spreadsheet](../research/glycan_research_contacts.csv). Replies are expert opinions; the number of delivered messages is unverified.

## Appendix E. Proposed smoke-test checklist if the scope is reopened

1. Choose one task version and dataset; archive the exact files and record byte count, schema, source, access conditions and license.
2. Canonicalize and deduplicate glycan graphs; publish counts before and after filtering and split by structural family.
3. Implement a restricted grammar. Run at least 100 representative structures through parser and graph checks, recording pass rate, failure categories and throughput on the intended platform.
4. Test a fresh environment setup and record the actual elapsed time and hardware/memory.
5. Run the course-required short training pilot and evaluation; record elapsed time and GPU-hours rather than extrapolating from papers.
6. Freeze an evaluation protocol for exact memorization, nearest structural neighbors, diversity and condition satisfaction before generating final candidates.
7. If binding remains a target, resolve measurement reuse terms and use an external assay or independent scorer if available. Keep claims to predicted binding if experimental evidence is unavailable.
