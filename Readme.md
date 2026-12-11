# Polymer masked diffusion

## Colab quick start
1. Upload `Polymer_Diffusion_YAML.zip` to the Colab Files panel (/content).
2. In a temporary Colab cell execute `!unzip -o /content/Polymer_Diffusion_YAML.zip -d /content`.
3. Open `diffusion.ipynb` from the extracted folder (or upload the notebook separately using File > Upload notebook). Keep the extracted configs in `/content/polymer_diffusion_yaml/configs` in the notebook's current runtime. If opening a new notebook starts a new runtime, repeat the unzip cell there.
4. Edit the YAML files using Colab's Files panel (double click a file); save before Run all. For a different location, edit CONFIG_DIR in the loader cell.
5. For training/sampling select Runtime > Change runtime type > GPU. Put the tokenized CSV datasets listed in `tasks.yaml` in `paths.data_dir` (default /content). The notebook can prompt for missing datasets. Drive mounts at /content/drive by default.
6. Run all. Compatible checkpoints are reused automatically; missing ones are trained unless checkpoint_only is true.

## Which file to edit?
- `configs/config.yaml`: model, training, sampling settings, seeds, paths and execution options.
- `configs/sweep.yaml`: named sampling conditions (guidance, reverse noise, corruption). No positional tuples to edit.
- `configs/tasks.yaml`: dataset filenames, property columns, targets, tolerances and units. Keep these fixed for the original benchmark.

## Example: sample existing checkpoints
In config.yaml change experiment.name to a new name, execution.checkpoint_only to true and optionally experiment.tiers to [2] and experiment.representations to [SELFIES]. Leave training settings unchanged. Modify sweep.yaml for the desired conditions. Run all. Checkpoint-only mode refuses to train if no compatible checkpoint exists. For checkpoints stored elsewhere, list their containing folders in paths.extra_checkpoint_dirs.

## Example: tune training
Choose a new experiment.name, set execution.checkpoint_only to false, change e.g. training.learning_rate or model.dropout, and run all. A new training fingerprint is generated. Activation choices are gelu/relu/silu; optimizer choices adamw/adam; scheduler choices cosine_annealing/constant. This is a manual sweep workflow, not an automatic optimizer. Use one new experiment name per training trial.

## Reporting without GPU
Set execution.run_sweep to false, paths.report_csv to the absolute path of the existing raw CSV, and paths.persist_to_drive to false if Drive is unnecessary. Keep seeds, tasks, sample count and sweep matching the CSV. Run all. Use a fresh experiment.name for reports if you want to keep old reports intact.

## Outputs
By default: /content/drive/MyDrive/Polymer_Diffusion/content_mask_v3/<experiment.name>/ (or /content/Polymer_Diffusion/content_mask_v3/<experiment.name>/ when persistence is off). Includes raw metrics, mean/SD results, selected configurations, plots and config snapshots. Checkpoints stay in content_mask_v3/models.

## Verification and limitations
Original defaults, DIFF dictionary, property tasks and seven sampling tuples match the previous Python configuration. Default initialized CPU model weights and forward outputs match exactly. The existing CSV aggregates into 105 conditions and 15 best selections. Full GPU training and alternative hyperparameter runs were not repeated. Datasets and checkpoints are not bundled. Keep the original benchmark settings to reproduce the original experiment; exact GPU reproducibility can depend on software/hardware. Sampling comparisons on selected configurations are exploratory and not independently validated.
