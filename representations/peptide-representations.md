# Peptide representations in AMP generation

Ten representation views from eleven papers. Several views can occur in the same model. A sequence can have one biological dimension while its numerical encoding has two array dimensions. Examples omit padding and boundary tokens unless specified.

## 1. Discrete residue tokens

**AMPGAN v2 · AMP-RL**

`GAS → [G, A, S] → three token IDs`

One peptide is an ordered vector t of length L. Each entry identifies a residue. Boundary and padding symbols depend on the implementation.

AMPGAN v2 conditions generation on 64 binary entries describing attributes. AMP-RL trains a GPT-style decoder to predict the next token and adapts it with reinforcement learning and LoRA. Both output residue sequences.

[02-AMPGAN-v2.txt](../papers/02-AMPGAN-v2.txt) · [05-AMP-RL.pdf](../papers/05-AMP-RL.pdf)

## 2. Discrete diffusion over residue identities

**ARCADIAMP**

`Noisy residue array → denoised residue array`

At time t the state is a length-L vector of categorical residue identities. A discrete transition distribution corrupts these identities during training.

The generator learns the reverse transitions. Starting with noisy tokens, it repeatedly updates residue identities and returns a sequence. The paper identifies EvoDiff-D3PM; an all-mask initialization is not established for this model.

[06-ARCADIAMP.pdf](../papers/06-ARCADIAMP.pdf)

## 3. One-hot residues and relaxed sampling

**HydrAMP**

`GAS → three rows, each selecting one residue`

X[i,j] equals 1 when position i contains residue j and 0 otherwise. The residue-only matrix has shape L × 20. The conditional decoder outputs a distribution over residues at each position.

During training, Gumbel–Softmax approximates categorical sampling so gradients can pass through sampled outputs. Given a latent vector and activity conditions, the decoder produces a peptide sequence.

[08-HydrAMP.pdf](../papers/08-HydrAMP.pdf)

## 4. One latent vector for the whole peptide

**CLaSS · Das et al.**

`Sequence → encoder → z → decoder → sequence`

An autoencoder maps a variable-length peptide into a fixed-width real vector z of dimension d. Each latent coordinate belongs to the whole peptide.

The authors evaluate autoencoder formulations and use a Wasserstein autoencoder for controlled generation. Classifiers estimate attributes in latent space. CLaSS uses these estimates to accept sampled vectors, then decodes accepted vectors into sequences.

[11-Das-CLass-preprint.pdf](../papers/11-Das-CLass-preprint.pdf)

## 5. One contextual vector per residue

**AMP-Diffusion**

`L residues → L × 1,280 real values`

ESM-2 (650M) maps each residue to a 1,280-dimensional vector informed by surrounding residues. For GAS, the residue matrix has three rows. Its dimensions are learned features without predefined physical meanings.

Diffusion denoises the continuous embedding matrix. The ESM-2 language-model head converts the generated embeddings into amino acid identities.

[09-AMP-Diffusion.pdf](../papers/09-AMP-Diffusion.pdf)

## 6. Multiple sequence alignment

**AMPGen**

`M aligned sequences × L alignment columns`

A[r,c] is the residue or gap in row r at alignment column c. A column groups corresponding positions across sequences. Alignment width can include gaps.

In its MSA-conditioned route, AMPGen builds alignments using HHblits and UniClust30 and generates with a pretrained alignment model. The paper reports mean depth 34.5 and a generated peptide length range of 15–35 residues. It also evaluates single-sequence generation.

[12-AMPGen.pdf](../papers/12-AMPGen.pdf)

## 7. Graph of similar peptides

**AMP-Hunter / AMP-Forge**

`One node = one complete peptide`

For N peptides, node i has a mean-pooled 1,280-dimensional ESM-2 vector. Smith–Waterman alignment with PAM250 gives score s(i,j). An edge joins i and j when s(i,j)/sqrt(s(i,i)s(j,j)) exceeds 0.2.

The graph supports AMP-Hunter activity prediction. AMP-Forge constructs candidates using conserved sequence fragments and activity guidance. Graph edges encode similarity between peptides; the generator outputs sequences.

[13-AMP-Forge.pdf](../papers/13-AMP-Forge.pdf)

## 8. Chemically defined monomer tokens

**GPepT**

`Peptide SMILES → building blocks → token IDs`

Monomerizer recognizes standard residues and identifies noncanonical units and terminal modifications. The authors report 11,243 noncanonical amino acids and 6,465 terminal modifications from ChEMBL.

Give each recognized unit a reusable ID. The decoder learns to predict the next ID and generates an ordered list of chemical building blocks. For example, D- and L-tryptophan can have distinct tokens.

[14-GPepT.pdf](../papers/14-GPepT.pdf)

## 9. 3D voxel grid plus sequence

**M3-CAD**

`Structure → 3 × 64 × 64 × 64 grid`

A voxel is one small cube of space. Grid entries encode atomic mass, residue solubility and a charge-related property. The sequence branch uses a padded 20 × 50 one-hot representation. The study voxelized predicted structures stored in PDB format.

A conditional variational autoencoder learns from both the sequence and the voxelized structure. Sampling its latent representation provides new candidate sequences.

[16-M3-CAD.pdf](../papers/16-M3-CAD.pdf)

## 10. Residue identities plus backbone coordinates

**MMCD**

`GAS → 3 residue labels + 12 backbone atom positions`

Represent a peptide by (S,C). S gives one categorical identity per residue. C[i,a,:] holds the x, y, z coordinates of atom a in residue i for N, Cα, C and O. Thus C has shape L × 4 × 3.

Sequence and coordinate diffusion jointly generate residue identities and backbone geometry. An equivariant graph network processes spatial relations among residues. Sampling returns a new sequence with a proposed backbone.

[15-MMCD.pdf](../papers/15-MMCD.pdf)

## Comparison

The size column describes the represented data or pair comparisons. Runtime also depends on architecture, sequence length, denoising steps, hardware and implementation. The structural column records what the representation contains. A ranking of 3D accuracy would require common reference structures and an evaluation metric.

| Method | Size or construction cost | Structural information |
|---|---|---|
| Discrete residue tokens | O(L) token IDs | Sequence order |
| Discrete diffusion over residue identities | O(L) states per step | Sequence order |
| One-hot residues and relaxed sampling | O(20L) residue entries | Sequence order |
| One latent vector for the whole peptide | O(d) per latent vector | Learned sequence features |
| One contextual vector per residue | O(1,280L) values | Learned sequence context |
| Multiple sequence alignment | O(ML) aligned symbols | Evolutionary context |
| Graph of similar peptides | O(N²) candidate pairs | Between-peptide similarity |
| Chemically defined monomer tokens | O(L) monomer tokens | Building-block chemistry |
| 3D voxel grid plus sequence | 786,432 grid values per peptide | Gridded 3D chemistry |
| Residue identities plus backbone coordinates | 12L coordinate values + labels | Continuous 3D backbone |
