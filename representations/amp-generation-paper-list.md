# AMP generation and sequence-design papers (2020–2026)

This is a broad, source-linked search list for papers that **train, implement, or evaluate a model/algorithm that generates or optimizes AMP peptide sequences**. It includes methods that generate from scratch and methods that optimize a known AMP scaffold. Pure AMP classifiers, reviews, genome-mining-only studies, and peptide binders unrelated to antimicrobial activity are excluded.

**Verified candidate list: 65 distinct research papers/preprints.** This is a reproducible search set, not a claim that it is the literal top 100 papers by citation count. Year is the first peer-reviewed online publication year; if no peer-reviewed version was located, the first preprint year is used and marked. Multiple papers describing the same work are deduplicated.

| Year | Paper | Generative approach | Source/type |
|---:|---|---|---|
| 2020 | [A Generative Approach toward Precision Antimicrobial Peptide Design (AMP-GAN)](https://doi.org/10.1101/2020.10.02.324087) | Conditional/adversarial peptide sequence generation | Preprint |
| 2020 | [Generating Ampicillin-Level Antimicrobial Peptides with Activity-Aware Generative Adversarial Net (PepGAN)](https://doi.org/10.1021/acsomega.0c02088) | Activity-aware GAN | Article |
| 2020 | [Variational Autoencoder for Generation of Antimicrobial Peptides](https://doi.org/10.1021/acsomega.0c00442) | VAE + latent-space sampling | Article |
| 2021 | [Accelerated antimicrobial discovery via deep generative models and molecular dynamics simulations (CLaSS)](https://doi.org/10.1038/s41551-021-00689-x) | Autoencoder latent sampling + attribute classifiers | Article |
| 2021 | [AMPGAN v2: Machine Learning-Guided Design of Antimicrobial Peptides](https://doi.org/10.1021/acs.jcim.0c01441) | Conditional GAN | Article |
| 2021 | [Deep Learning for Novel Antimicrobial Peptide Design](https://pubmed.ncbi.nlm.nih.gov/33810011/) | LSTM generator + classifier | Article |
| 2021 | [Machine learning designs non-hemolytic antimicrobial peptides](https://doi.org/10.1039/D1SC01713F) | RNN sequence generator with activity/hemolysis guidance | Article |
| 2021 | [Optimizing Molecules Using Efficient Queries from Property Evaluations (QMO)](https://doi.org/10.1038/s42256-021-00422-y) | Latent-space query optimization for AMP analogues | Article |
| 2021 | [PepVAE: Variational Autoencoder Framework for Antimicrobial Peptide Generation and Activity Prediction](https://doi.org/10.3389/fmicb.2021.725727) | VAE | Article |
| 2022 | [Application of a deep generative model produces novel and diverse functional peptides against microbial resistance (AMPTrans-LSTM)](https://doi.org/10.1016/j.csbj.2022.12.029) | LSTM followed by Transformer generation | Article |
| 2022 | [Biological Sequence Design with GFlowNets](https://proceedings.mlr.press/v162/jain22a.html) | GFlowNet active-learning generator; AMP design task on DBAASP | Article |
| 2022 | [Deep Attention Based Variational Autoencoder for Antimicrobial Peptide Discovery](https://doi.org/10.1101/2022.07.08.499340) | Attention VAE sequence generator | Preprint |
| 2022 | [Novel Antimicrobial Peptides Designed Using a Recurrent Neural Network Reduce Mortality in Experimental Sepsis](https://doi.org/10.3390/antibiotics11030411) | LSTM/RNN generator; experimental validation | Article |
| 2023 | [Accelerating Antimicrobial Peptide Discovery with Latent Structure (LSSAMP)](https://arxiv.org/abs/2212.09450) | VQ-VAE with sequence + secondary-structure latent codes | Article |
| 2023 | [Binary Discriminator Facilitates GPT-Based Protein Design](https://doi.org/10.1101/2023.11.20.567789) | GPT sequence generation + discriminator; AMP generation and wet-lab validation | Preprint |
| 2023 | [Cell-free biosynthesis combined with deep learning accelerates de novo-development of antimicrobial peptides](https://doi.org/10.1038/s41467-023-42434-9) | Pretrained and AMP-fine-tuned VAEs + MIC ranking | Article |
| 2023 | [Design of Antimicrobial Peptides Containing Non-Proteinogenic Amino Acids Using Multi-Objective Bayesian Optimisation (MODAN)](https://doi.org/10.1039/D3DD00090G) | Bayesian optimization of substitutions with non-proteinogenic amino acids | Article |
| 2023 | [Designing Antimicrobial Peptides Using Deep Learning and Molecular Dynamic Simulations](https://doi.org/10.1093/bib/bbad058) | Sequence GAN + BERT screening; molecular-dynamics validation | Article |
| 2023 | [Discovering highly potent antimicrobial peptides with deep generative model HydrAMP](https://doi.org/10.1038/s41467-023-36994-z) | Conditional VAE; de novo and analogue generation | Article |
| 2023 | [Intelligent De Novo Design of Novel Antimicrobial Peptides against Antibiotic-Resistant Bacteria Strains](https://doi.org/10.3390/ijms24076788) | WGAN-GP | Article |
| 2023 | [Latent spaces for antimicrobial peptide design](https://doi.org/10.1039/D2DD00091A) | RNN, attention-RNN, WAE, AAE, Transformer comparison | Article |
| 2023 | [Quantum Annealing Designs Nonhemolytic Antimicrobial Peptides in a Discrete Latent Space (MOQA)](https://doi.org/10.1021/acsmedchemlett.2c00487) | Binary VAE latent codes + quantum annealing multi-objective optimization | Article |
| 2024 | [A Foundation Model Identifies Broad-Spectrum Antimicrobial Peptides against Drug-Resistant Bacterial Infection (deepAMP)](https://doi.org/10.1038/s41467-024-51933-2) | Masked language model for generation and sequence optimization | Article |
| 2024 | [A Multi-Modal Contrastive Diffusion Model for Therapeutic Peptide Generation (MMCD)](https://doi.org/10.1609/aaai.v38i1.27749) | Joint sequence and backbone diffusion; includes AMP task | Article |
| 2024 | [De Novo Antimicrobial Peptide Design with Feedback Generative Adversarial Networks](https://doi.org/10.3390/ijms25105506) | Feedback GAN with k-mer or ESM2 classifier | Article |
| 2024 | [De Novo Synthetic Antimicrobial Peptide Design with a Recurrent Neural Network (AMPd-Up)](https://doi.org/10.1002/pro.5088) | Autoregressive RNN | Article |
| 2024 | [Diff-AMP: tailored designed antimicrobial peptide framework with all-in-one generation, identification, prediction and optimization](https://doi.org/10.1093/bib/bbae078) | RLGen thermodynamic diffusion + reinforcement learning | Article |
| 2024 | [dsAMP and dsAMPGAN: Deep Learning Networks for Antimicrobial Peptides Recognition and Generation](https://doi.org/10.3390/antibiotics13100948) | GAN generator + separate recognition model | Article |
| 2024 | [Exploring the repository of de novo-designed bifunctional antimicrobial peptides through deep learning](https://doi.org/10.7554/eLife.97330) | GAN generator + activity regressor | Article |
| 2024 | [Multi-CGAN: Deep Generative Model-Based Multiproperty Antimicrobial Peptide Design](https://doi.org/10.1021/acs.jcim.3c01881) | Multi-condition GAN | Article |
| 2024 | [ProT-Diff: A Modularized and Efficient Strategy for De Novo Generation of Antimicrobial Peptide Sequences](https://doi.org/10.1002/advs.202406305) | Protein-language-model latent diffusion | Article |
| 2024 | [TG-CDDPM: text-guided antimicrobial peptides generation based on conditional denoising diffusion probabilistic model](https://doi.org/10.1093/bib/bbae644) | Text/property-conditioned DDPM | Article |
| 2025 | [A conditional denoising VAE-based framework for antimicrobial peptides generation with preserving desirable properties (PPGC-DVAE)](https://doi.org/10.1093/bioinformatics/btaf069) | Property-conditioned denoising VAE + Transformer decoder | Article |
| 2025 | [A Multi-Property Optimizing Generative Adversarial Network for de novo Antimicrobial Peptide Design (MPOGAN)](https://doi.org/10.1002/advs.202503443) | Iterative multi-property GAN | Article |
| 2025 | [A novel generative framework for designing pathogen-targeted antimicrobial peptides with programmable physicochemical properties](https://doi.org/10.1371/journal.pcbi.1013833) | Conditional VAE + pathogen-conditioned diffusion | Article |
| 2025 | [AMPGen: an evolutionary information-reserved and diffusion-driven generative model for de novo design of antimicrobial peptides](https://doi.org/10.1038/s42003-025-08282-7) | Order-agnostic diffusion conditioned by multiple-sequence alignments | Article |
| 2025 | [Artificial intelligence using a latent diffusion model enables the generation of diverse and potent antimicrobial peptides](https://doi.org/10.1126/sciadv.adp7171) | VAE latent diffusion + molecular-dynamics selection | Article |
| 2025 | [BroadAMP-GPT: AI-Driven generation of broad-spectrum antimicrobial peptides](https://doi.org/10.1080/19490976.2025.2523811) | GPT-based sequence generation + screening | Article |
| 2025 | [Computational Design of Potentially Multifunctional Antimicrobial Peptide Candidates via a Hybrid Generative Model](https://doi.org/10.3390/ijms26157387) | FBGAN + potency and multifunctionality guidance | Article |
| 2025 | [Controllable Generation of Pathogen-Specific Antimicrobial Peptides Through Knowledge-Aware Prompt Diffusion Model (KPPepGen)](https://doi.org/10.1002/advs.202507457) | Pathogen-prompted diffusion + partial-diffusion optimization | Article |
| 2025 | [Discovery of antimicrobial peptides with notable antibacterial potency by an LLM-based foundation model (AMP-Designer)](https://doi.org/10.1126/sciadv.ads8932) | Prompt/label-conditioned GPT-like peptide language model | Article |
| 2025 | [DLFea4AMPGen: de novo design of antimicrobial peptides by integrating features learned from deep learning models](https://doi.org/10.1038/s41467-025-64378-y) | Feature-guided sequence-space design + experimental validation | Article |
| 2025 | [EBAMP: An efficient de novo broad-spectrum antimicrobial peptide discovery framework](https://doi.org/10.1016/j.celrep.2025.116215) | Transformer generator + discriminative screening | Article |
| 2025 | [From AI to action: Antimicrobial peptides engineered by generative adversarial networks](https://doi.org/10.1016/j.cej.2025.164905) | WGAN-GP + computational screening; experimental validation | Article |
| 2025 | [From AI-Driven Sequence Generation to Molecular Simulation: A Comprehensive Framework for Antimicrobial Peptide Discovery](https://doi.org/10.1021/acs.jcim.5c00892) | Character-string GAN + simulation and wet-lab test | Article |
| 2025 | [Generative latent diffusion language modeling yields anti-infective synthetic peptides (AMP-Diffusion)](https://doi.org/10.1016/j.celbio.2025.100183) | ESM-2 latent diffusion | Article |
| 2025 | [GPepT: generative peptide transformer for non-canonical peptidomimetics](https://doi.org/10.1021/acsmedchemlett.5c00375) | GPT-2 next-monomer generation after SMILES-to-monomer tokenization | Article |
| 2025 | [MOFormer: navigating the antimicrobial peptide design space with Pareto-based multi-objective transformer](https://doi.org/10.1093/bib/bbaf376) | Transformer latent-space generation + Pareto multi-objective optimization | Article |
| 2025 | [Reinforcement learning with low-rank adaptation for targeted antimicrobial peptide design (AMP-RL)](https://doi.org/10.1093/bib/bbaf641) | GPT peptide generator fine-tuned with RL/LoRA | Article |
| 2025 | [SQ-DiffuPep: A multimodal information-guided quantitative latent diffusion model for antimicrobial peptide discovery](https://doi.org/10.1016/j.inffus.2025.103119) | Quantitative latent diffusion with sequence/structure information | Article |
| 2025 | [Targeted AMP generation through controlled diffusion with efficient embeddings (OmegAMP)](https://arxiv.org/abs/2504.17247) | Property-controlled latent diffusion | Preprint |
| 2026 | [A generative artificial intelligence approach for peptide antibiotic optimization (ApexGO)](https://doi.org/10.1038/s42256-026-01237-5) | Generative optimization of AMP/antibiotic peptide scaffolds | Article |
| 2026 | [A unified framework for potency-oriented AMP discovery via multi-modal learning and guided sequence synthesis (AMP-Forge)](https://doi.org/10.1371/journal.pcbi.1014771) | ESM-2/VAE latent generator guided by MIC and MSA masking | Article |
| 2026 | [Agentic Discovery of Non-Canonical Antimicrobial Peptides with AMPGAN v3](https://arxiv.org/abs/2606.17127) | Conditional GAN with noncanonical monomer/modification vocabulary | Preprint |
| 2026 | [CFlowAMP: Property controllable De Novo AMP design via integrating ESM-2 with conditional flow matching](https://doi.org/10.1016/j.jmgm.2026.109401) | Conditional flow matching in ESM-2 latent space | Article |
| 2026 | [Controllable generation of predicted non-hemolytic antimicrobial peptides by multi-guided latent diffusion (NHAMP)](https://doi.org/10.1186/s13321-026-01269-4) | ESM-2 latent diffusion with antimicrobial and non-hemolysis guidance | Article |
| 2026 | [De Novo Design of Membrane-Targeting Antimicrobial Peptides Against Gram-Negative Bacteria Using a Generative Artificial Intelligence Framework (GenMTAMP)](https://doi.org/10.1002/advs.75928) | Conditional VAE guided by membrane-related physicochemical/spatial descriptors | Article |
| 2026 | [De Novo Multi-Mechanism Antimicrobial Peptide Design via Multimodal Deep Learning (M3-CAD)](https://doi.org/10.1002/advs.202515835) | Condition-controlled VAE with sequence and 3D voxel modalities | Article |
| 2026 | [Deep learning-driven integrated pipeline for de novo design and synthesis of antimicrobial peptides](https://doi.org/10.1038/s44386-026-00045-6) | Soft-prompt-tuned ProtGPT2 sequence generation + experimental validation | Article |
| 2026 | [Discovery of potent low-toxicity antimicrobial peptides through diffusion modeling (ARCADIAMP)](https://doi.org/10.1038/s41467-026-75030-8) | Iterative discrete denoising diffusion + activity/safety screening | Article |
| 2026 | [Generative models for antimicrobial peptide design: auto-encoders and beyond](https://doi.org/10.1186/s13040-026-00558-w) | Comparative study: RNN, VAE, WAE, language model; each generates AMP sequences | Article |
| 2026 | [Harnessing generative AI for predicting and optimizing antimicrobial peptides against drug-resistant infections (AmpGPT2)](https://doi.org/10.1038/s44259-026-00218-3) | AMP-fine-tuned GPT-2 sequence generation | Article |
| 2026 | [MAC-AMP: A Closed-Loop Multi-Agent Collaboration System for Multi-Objective Antimicrobial Peptide Design](https://arxiv.org/abs/2602.14926) | Agent-guided generation and multi-objective sequence optimization | Preprint |
| 2026 | [Mechanism-Guided Antimicrobial Peptide Design through Membrane-Surface Fingerprinting and Graph Diffusion](https://pubmed.ncbi.nlm.nih.gov/42906046/) | PepGraph-Diffusion; graph-based de novo peptide generation | Article |
| 2026 | [ProDCARL: Reinforcement Learning-Aligned Diffusion Models for De Novo Antimicrobial Peptide Design](https://arxiv.org/abs/2602.00157) | Diffusion generator aligned by RL rewards | Preprint |

## Year totals

| Year | Papers |
|---:|---:|
| 2020 | 3 |
| 2021 | 6 |
| 2022 | 4 |
| 2023 | 9 |
| 2024 | 10 |
| 2025 | 19 |
| 2026 | 14 |
| **Total** | **65** |

## Search limits

Searches used AMP-generation phrases, model-family terms (GAN, VAE, RNN/Transformer/LLM, diffusion, flow matching), review bibliographies, PubMed, publisher pages, arXiv, and repository/paper references. Search-engine coverage is not exhaustive, and newly published 2026 work is still appearing. The bibliography records the directly relevant items found and gives a link for checking each entry. No citation-ranking claim is made.
