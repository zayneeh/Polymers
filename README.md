# Polymer Masked Diffusion

A property-conditioned discrete diffusion model for polymer inverse design across five chemical representations: SMILES, SMARTS, BigSMILES, PSMILES and SELFIES.

The experiment investigates how structural corruption, property guidance and denoising strategies influence the generation of valid and novel polymers with desired material properties.

## Model Architecture

The model uses a non-causal Transformer denoiser with:

- 4 Transformer encoder layers
- 8 attention heads
- Hidden dimension of 256
- Feed-forward dimension of 1024
- GELU activation in Transformer layers
- SiLU activation in timestep and property embeddings
- Dropout of 0.1
- AdamW optimizer with cosine learning rate scheduling

The model is trained using masked cross-entropy loss to reconstruct missing chemical tokens.

## Diffusion Mechanism

During training, polymer sequences are partially masked, and the model learns to reconstruct the missing tokens conditioned on their material properties.

During generation, three sampling strategies are investigated:

- **De novo:** Generation from a fully masked sequence.
- **Random infilling:** Partial reconstruction of a randomly selected polymer.
- **Guided infilling:** Partial reconstruction of a polymer selected based on favourable predicted properties.

## Configuration

Experiment settings are managed through three YAML files.

| File | Description |
|---|---|
| `config.yaml` | Model architecture, training and sampling hyperparameters. |
| `sweep.yaml` | Experimental sampling configurations. |
| `tasks.yaml` | Datasets, target properties and property tolerances. |

The sampling experiments investigate three primary parameters:

- **Guidance strength (w):** Controls the influence of property conditioning during reconstruction.
- **Reverse ranking noise (η):** Controls randomness in the order of token reconstruction.
- **Corruption fraction (c):** Determines the proportion of structural tokens masked before reconstruction.

## Property Tasks

| Property | Target |
|---|---|
| Helium permeability | 50 Barrer |
| Electronic bandgap | 3.2 eV |
| Glass transition temperature | 150°C |

## Evaluation

Generated polymers are evaluated using validity, uniqueness, novelty, internal diversity, nearest-neighbour similarity (SNN), target success rate (TSR) and valid target rate (VTR).

Configurations are selected based on distinct novel target-hit yield, a study-specific criterion that measures the proportion of generation attempts producing valid, non-duplicate, novel polymers satisfying the predicted property target.

## Configuration

All experiment configurations are stored in `config/`.

- `config/config.yaml`: Model architecture, training
  and sampling hyperparameters.
- `config/sweep.yaml`: Sampling configurations for
  corruption, reverse ranking noise and property guidance.
- `config/tasks.yaml`: Datasets, property targets
  and target tolerances.

Hyperparameters can be modified independently of the
model implementation.