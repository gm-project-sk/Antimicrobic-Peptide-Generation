# From a binding predictor to a project I could defend

## A first-person scoping report on lectin-conditioned glycan generation

**Final project | Free University of Tbilisi**  
**Working report for discussion with my tutor and teammate**  
**Status:** literature and feasibility scoping; no generator was trained and the required empirical smoke test has not yet been completed.

## Abstract

I began with a practical question: if a machine-learning model can estimate whether a lectin binds a glycan, could a generative model use a lectin representation to propose glycans that are likely to bind it? The intended system would generate plausible glycan structures for a target lectin and rank them by predicted binding. I expected the main challenge to be designing the generator. As I read more, I found that the more difficult questions come earlier: what does “valid glycan” mean, how much independent structural diversity is available in binding data, whether released array measurements can be reused, and whether a predictor can reliably judge structures unlike those it has seen?

I reviewed lectin–glycan prediction work, glycan datasets, grammar and parsing tools, and several kinds of glycan generation or structure inference. I also contacted researchers connected to these projects. Their responses supported the scientific interest of the question while repeatedly emphasizing data scarcity, biological validation, synthesizability, and surrogate-model reliability. The course guide requires every topic to pass eight qualification criteria, including an automated validity checker, immediately open data, compute feasibility, and a memorization audit. My current evidence does not establish that the original binding-conditioned project passes all eight. In particular, the functional data’s reuse license is unclear, no complete fast checker for biological plausibility was identified, and the required smoke test was not run. I therefore conclude that the original scope is not yet a defensible final-project choice under the guide. This is a qualification decision about this version of the project, not a conclusion that glycan generation is unimportant or impossible. A smaller structure- or motif-conditioned project remains a possible redesign.

## 1. How the question took shape

My initial thought was straightforward. Lectins are proteins that recognize carbohydrate structures. Glycans are branched chains of sugar residues, and relatively small changes in the residues or in their connections can change recognition. If a model can learn a relationship between a lectin and a glycan, perhaps it can work in reverse: given the lectin, generate candidate glycans and rank them by predicted binding.

That idea grew out of the difference I saw between **prediction** and **generation**. A classifier or regressor receives a protein and a glycan and predicts a label or response. A generator would have to construct a new glycan graph, including its residues, branches and linkages. For functional design, it would also need a reliable way to decide whether a candidate is desirable for the target lectin. I initially treated the predictor as if it could provide that answer. The literature review made me less confident: a high score from a model is only a high score from that model, and it may not mean experimentally measured binding.

The project I first wanted to pursue can be stated as:

> Given a target lectin representation, generate plausible candidate glycan structures and rank them by predicted binding to that lectin.

This is a conditional inverse-design problem over structured outputs. The target is not an ordinary string. A glycan can be represented as a labelled, branched graph. Nodes correspond to monosaccharides; edges encode glycosidic connections, including acceptor positions and the alpha or beta configuration at the donor anomeric carbon. A text notation is a serialization of that structure, and different strings can sometimes encode the same graph.

The intended model can be written as `G ~ pθ(G | P)`, where `P` represents a target lectin (for example, a sequence embedding), and `G` is a glycan graph. A separate scoring function `s(P,G)` would estimate binding, after which candidates could be ranked. This formulation already exposes two different claims: the generator proposes a structure, while the scorer estimates a biological response. Neither claim alone demonstrates real binding.

## 2. Learning the domain and its constraints

As I learned more about glycans, I understood why grammar matters. A plausible output must do more than contain valid characters or parse into a graph. It should have a connected and chemically coherent branching structure; use supported monosaccharides; specify compatible linkage positions and anomeric configurations; and avoid contradictory or incomplete connections. Depending on the project’s claim, it may also need to be biologically plausible or synthesizable.

These are different levels of validity:

1. **Notation validity:** can software parse the chosen IUPAC-condensed or other representation?
2. **Graph validity:** does it describe a connected, well-formed glycan tree with allowed labels and linkage fields?
3. **Chemical and biological plausibility:** are the proposed residues and linkages chemically coherent and plausible in the relevant biological context?
4. **Experimental function:** does the molecule actually bind the target under a specified assay?

Passing one level does not automatically pass the next. GlyLES can translate supported glycan notations to molecular representations, and RDKit can check aspects of the converted molecule. GlycoWork provides useful parsing and graph utilities. These are valuable building blocks, but I did not find evidence that any one of them is a complete, universal validator for biosynthetic plausibility and target-specific function. A grammar constrained decoder could enforce a restricted vocabulary and legal graph-building operations, but the grammar itself would have to be explicitly defined for the chosen subset. I therefore cannot honestly claim that “a glycan grammar” solves biological validity in general.

This distinction became central to my decision. A fast parser can catch malformed output. It cannot certify that a glycan can be made, occurs naturally, or binds a lectin.

## 3. What I found in prediction and classification

Because I was considering a generator guided by predicted binding, binding-prediction studies became the most relevant starting point. I gave this literature particular attention, while keeping separate classification, regression and structural inference.

**LectinOracle** is the closest resource to my original functional idea. Lundstrøm, Korhonen, Lisacek and Bojar trained a model that combines a glycan graph representation with a fixed protein-language-model embedding to estimate lectin–glycan array responses. The paper reports 564,647 protein–glycan interaction records curated from 3,228 CFG arrays and 100 Imperial arrays. The released repository contains the `all_arrays.csv` and `all_meta.csv` files I had initially found, along with embeddings and a pretrained model. The CSVs can be opened directly in GitHub or downloaded from the official repository. They are useful, but the interaction-row count must not be mistaken for the number of distinct glycans: the audit found only 927 unique glycan structures and 1,392 lectins in this dataset. Nor does the repository’s MIT code license automatically establish reuse rights for every upstream measurement. The response values are array-based signals, not a universal solution-phase affinity scale.

Other work gave me a broader picture. **GlyNet** models protein–glycan interactions, while **CCARL** predicts lectin specificity using glycan subtree motifs. **SweetNet** is a graph-based representation and prediction model, including a viral hemagglutinin–glycan task; it is not a glycan generator. **GlycanML** provides a multi-task benchmark with prediction tasks including protein–glycan affinity. These projects show that prediction is an active area, but they do not by themselves establish that the available labels are adequate for learning a generator’s conditional distribution.

I also learned to avoid calling every binding model a classifier. Some predict continuous or transformed response values and should be treated as regression or ranking systems; others turn signals into classes or specificity labels. This matters because the generator would depend on the exact target score, assay context and uncertainty. A binding model’s ability to rank familiar examples is not the same as its ability to score novel structures reliably.

## 4. The novelty question became narrower

At first, I thought I had found a simple gap: binding classifiers existed, but a generator conditioned on a lectin embedding did not. The literature audit forced me to correct that wording. Several neighboring tasks already generate or infer glycan structures:

| Work | What it does | Why it is not the exact project I proposed |
|---|---|---|
| **SweetTalk** (Bojar et al., 2021) | Uses language and prediction tools, including mutation and reranking of glycans for predicted immunogenicity. | It is a property-guided search precedent, not a validated target-lectin whole-tree design system. |
| **Lectin-fingerprint Boltzmann/Markov inference** (Yom, Chiang & Lewis, 2024) | Samples and ranks structures to infer an unknown glycan from a panel of lectin/antibody binding observations. | It reconstructs a structure from a multi-measurement fingerprint; it does not design a new glycan to bind one chosen lectin. |
| **GlycoBART** (Abtheen et al., 2025 preprint) | Generates glycan sequences conditioned on tandem mass-spectrometry data. | The condition is a spectrum and the goal is identification, not desired lectin function. |
| **GlycanGT** (Kitani et al., 2026) | Completes masked residues or bonds in a supplied glycan graph and learns representations. | The underlying topology is supplied; this is not demonstrated de novo functional topology design. |
| **SweetFold** (Sundar & Yang, 2026 preprint) | Predicts or generates 3D coordinates for a supplied glycan identity/topology. | It concerns conformation, not choosing a new glycan topology for target binding. |
| **GlyContact** (Thomès et al., 2025) | Predicts torsion-angle distributions and related structural properties for a supplied glycan. | It is analysis/property prediction, not a complete topology generator or correlated conformer generator. |

The defensible gap is therefore much narrower: **prospective design of new glycan topologies conditioned on a selected lectin or selectivity objective, with family-aware evaluation, explicit validity checks, near-duplicate analysis, and evidence that the scorer is not being exploited**. My audit did not find a named paper demonstrating that full loop with prospective experimental validation. That is not proof that no such work exists; it is a careful statement about what I found in the sources reviewed.

## 5. Data I identified and what each dataset can support

One of my useful discoveries was that the data situation depends on which version of the question I ask. Public structure data are easier to obtain than openly licensed, consistent functional binding data.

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

The biggest data lesson was that “many rows” does not necessarily mean “many independent examples of the objects I want to generate.” LectinOracle has many interaction records but relatively few distinct glycan structures. Repeated measurements across proteins and arrays may help train a predictor, yet they do not create a broad universe of new glycan topologies. Data license, access, and the scientific meaning of the measured response are also separate questions.

## 6. Researcher feedback and what changed in my thinking

I prepared a list of 49 researchers associated with relevant prediction, generation, benchmarking, structure and notation projects, then sent project emails from my Free University address. I received substantive replies from Aashish Satyajith, Akihiro Kitani, Zachary Klamer, Roman Joeres, Luc Thomès, Daniel Bojar and Frédérique Lisacek; Zach sent a follow-up. I also received automatic replies from Andrew Guy and Niclas Karlsson. In addition, Luka Jincharadze gave me practical feedback on how to describe this as a final/bachelor project and how to phrase the novelty claim. (The contact list records the researchers and project associations; it is separate from this report.)

The replies did not tell me simply to abandon the idea. They helped me see what a credible version would have to answer:

- **Aashish Satyajith** thought the question was scientifically interesting, while pointing to data scarcity and possible transfer learning. He shared a related preprint on designing protein binders for glycoproteins, which is the reverse design direction.
- **Akihiro Kitani**, a GlycanGT author, said the idea was worth exploring but that I needed to define a clear gap relative to existing work and account for LectinOracle’s limitations and limited glycan diversity.
- **Zachary Klamer** asked what “conditioned” meant in practice and how a large list of predicted binders would be validated. He emphasized that combinatorial glycan space can be enormous while many formal combinations may be improbable. He saw experimental arrays as more meaningful validation and suggested that designing lectins for known glycans might be a more accessible reverse problem. His follow-up shared leads on mirror-image glycans and docking; I treat those as pointers for further reading, not as validated solutions to the project.
- **Roman Joeres** said he did not know of a scaled in-silico glycan generator for this purpose, identified data scarcity as a major issue, and suggested contacting Peter Seeberger’s and Delbianco’s groups for biochemical glycan generation. He also recommended Daniel Bojar.
- **Luc Thomès** warned that a narrow structure set could lead a generator to repeat familiar motifs, while the binding predictor might be least reliable on novel structures. He advised keeping a student project modest and checking both structural and biological plausibility.
- **Daniel Bojar** stressed synthesizability and validation. He warned that an optimizer may find structures that score well because they resemble known binders, not because they truly bind, and that predictors may generalize poorly outside their training distribution. He also noted that a modest exploratory project can still be valuable if it identifies limitations and sharper future questions. He pointed me to SweetTalk as relevant prior work.
- **Frédérique Lisacek** similarly encouraged careful exploration while emphasizing that identifying weaknesses and forming a better follow-up question could be a worthwhile student outcome. She characterized GlycanGT as an opportunistic solution relative to the deeper biological problem.
- **Luka Jincharadze** correctly pointed out that I should describe this as my final project rather than a PhD project, and that my novelty wording should acknowledge the generation papers I had found.

Across these conversations, I heard a consistent distinction: people found the scientific question interesting, but they did not confirm that my proposed training and evaluation loop would be feasible or biologically persuasive with the data I had. Their feedback shifted the main research challenge in my mind from “which generator should I train?” to “can I define a test that would tell me whether this generator learned anything useful?”

## 7. Qualification against the final-project requirements

The course guide defines a pass/fail gate with eight criteria and requires all eight to be supported by primary-source evidence. I used it as the central test for the idea. This is a provisional audit, not a substitute for the empirical smoke test or the tutor’s review.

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

Since all eight are mandatory, “partial” and “not established” count as unresolved, not as passes. The current proposal therefore does **not** qualify as written. This is the central conclusion of my report. It does not mean that glycan generation is a bad research direction; it means I cannot responsibly promise a binding-conditioned generator under this project’s requirements before resolving critical data, validity and compute questions.

The guide also asks for relevance and headroom. Qualitatively, relevance is credible: several academic groups publish glycan prediction, representation and generation work, and glycan recognition is a real biological problem. The field is active across domain journals and machine-learning venues. Headroom is also real but complicated: prior art is more extensive than I first thought; the exact functional-generation gap is narrow; and evaluation is vulnerable to proxy-score exploitation and structural memorization. These observations support research interest, but they cannot rescue a project that has not passed the mandatory gate.

## 8. Feasibility, evaluation and a responsible next scope

The required feasibility smoke test would need to download the actual intended subset; record its byte size, schema, usable example count and license; run the validity checker on at least 100 representative structures and report throughput; verify a fresh setup on the intended free/grant platform; record hardware, memory and elapsed time; and run a short training pilot. I have not done these steps. There are planning estimates in my research notes, but estimates are not smoke-test results. I also have not trained a model, generated candidate glycans, or evaluated binding prospectively.

If I or my teammate continue with the functional version, the evaluation should be designed before model training. At minimum it should separate lectins and structural families where possible; deduplicate canonical glycan graphs before splitting; compare a simple motif/tree sampler and mutation baseline with the learned generator; report parsing and graph-validity rates separately from biological plausibility; measure exact duplication and nearest training-neighbor similarity; test diversity and condition satisfaction; and freeze the binding predictor during generation. A second scorer or held-out assay would help reveal predictor exploitation. If no experimental follow-up is possible, conclusions must remain about predicted scores and structural properties, not actual binding.

The most feasible redesign is a **small motif-conditioned glycan structure generator** using an openly licensed structure corpus, with an explicitly limited vocabulary and a grammar whose rules can be stated and tested. That version would ask whether a model can produce diverse, valid structures containing a specified motif and generalize beyond exact training examples. It would not claim to design binders. The lectin-binding objective could remain a future extension once a suitable open measurement table, a robust held-out predictor and a realistic validation plan are established. This redesign changes the scientific question, so it would need approval from my tutor before I treat it as the project direction.

## 9. Limitations, risks and responsible claims

My literature search was broad but not exhaustive. Some papers are preprints, some repositories change over time, and a repository’s source code license does not automatically cover every data file. The sizes and counts above are tied to the cited paper or release snapshot and sometimes differ between paper and repository, as in GlycanGT and SweetTalk. Those discrepancies should be preserved, not silently reconciled.

The central scientific risks are:

- **Data coverage:** 564,647 interaction records sound large, but they cover a much smaller number of distinct glycan structures; new structures may be out of distribution.
- **Label meaning:** glycan-array signals depend on assay presentation and processing. They are not automatically comparable across studies or equivalent to binding affinity in solution.
- **Surrogate exploitation:** optimization can exploit a predictor’s errors and produce high predicted scores without true binding.
- **Validity gap:** a parser or restricted grammar can guarantee only the rules it encodes; it cannot prove biological occurrence or synthesize-ability.
- **Memorization and leakage:** related branches or canonical-equivalent structures can cross random splits unless structure-aware splitting is used.
- **Practical validation:** synthesis and experimental binding assays may be outside the resources of a student final project.

For those reasons, I will describe generated outputs, if any are later made, as **candidate structures with predicted scores**, not as validated binders or therapeutic leads.

## 10. Conclusion: what I learned and decided

I started with the belief that binding classifiers might make a natural starting point for a generator. They did, but they also exposed the limitations of the idea. The available binding table is not a large collection of unique glycan structures; the measurement licensing needs separate attention; existing work already covers several neighboring forms of glycan generation and inference; and no tool I reviewed could certify every level of glycan validity required by the functional claim. The researchers I contacted generally found the question interesting, while independently raising many of these same concerns.

My conclusion is therefore specific: **the original project—generate whole glycan structures conditioned on a target lectin embedding and rank by predicted binding—is not yet a good final-project choice under the course’s stated pass/fail requirements.** I cannot claim it passes the validity, open functional-data or measured compute-feasibility criteria, and I have not completed the required smoke test. The project idea is scientifically interesting, but interest is not enough to make this version executable or evaluable.

What I would keep is the core question of controlled generation under meaningful structural constraints. What I would change is the immediate target: either narrow to open structure data and motif control, or first complete the missing licensing, validation and smoke-test work before asking the tutor to approve the binding-conditioned version. This is how the research journey changed my project: from assuming a model could simply reverse a classifier, to recognizing that a credible generator needs trustworthy data, explicit grammar, honest evaluation and evidence that its outputs mean what the score says they mean.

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

The linked articles and repositories are the primary sources used for this report. The detailed notes, including source-by-source access, license, size, model and compute caveats, are in [`glycan_np_audit.md`](glycan_np_audit.md) and [`glycan_project.md`](glycan_project.md).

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

AI assistants were used during literature discovery, organizing the comparison, extracting repository and dataset metadata, drafting and editing this report. The exact prompt history should be added from the project’s saved conversations if the tutor requires a verbatim prompt log; I have not reconstructed exact prompts from memory. AI-generated citations, counts and interpretations were treated as leads, not final evidence. I checked claims against the cited papers, official repositories, Zenodo records and dataset pages, and corrected important distinctions: LectinOracle rows are interaction measurements rather than unique glycans; GlycanGT’s paper and repository differ by one structure; GlycoBART is spectrum-conditioned; GlycanGT completes a supplied graph; and SweetFold conditions on an existing glycan topology. Remaining caveats are stated in the report rather than filled with guesses. The human author should spot-check each linked source again before final submission, as the course guide requires.

## Appendix D. Researcher outreach record

I compiled a 49-person contact list from authors of relevant projects. The full list, affiliations/project roles and public professional contact sources are in [`glycan_research_contacts.md`](../glycan_research_contacts.md) and [`glycan_research_contacts.csv`](../glycan_research_contacts.csv). The substantive respondents and the principal point I took from each are recorded in Section 6. Email replies informed my framing but are expert opinions, not substitutes for published evidence. The contact file should be used for any exact sent-message count; this report does not claim a verified total number of delivered messages.

## Appendix E. Proposed smoke-test checklist if the scope is reopened

1. Choose one task version and dataset; archive the exact files and record byte count, schema, source, access conditions and license.
2. Canonicalize and deduplicate glycan graphs; publish counts before and after filtering and split by structural family.
3. Implement a restricted grammar. Run at least 100 representative structures through parser and graph checks, recording pass rate, failure categories and throughput on the intended platform.
4. Test a fresh environment setup and record the actual elapsed time and hardware/memory.
5. Run the course-required short training pilot and evaluation; record elapsed time and GPU-hours rather than extrapolating from papers.
6. Freeze an evaluation protocol for exact memorization, nearest structural neighbors, diversity and condition satisfaction before generating final candidates.
7. If binding remains a target, resolve measurement reuse terms and use an external assay or independent scorer if available. Keep claims to predicted binding if experimental evidence is unavailable.
