# Zebrafish CHT cell counter — manuscript experiment archive

This repository is for reviewers who want to inspect how we trained and evaluated methods for segmenting the zebrafish caudal hematopoietic tissue (CHT) and counting fluorescent hematopoietic stem and progenitor cells (HSPCs). The experiment scripts preserve the paths, model checkpoints, and Slurm settings used on the lab’s machines. Many inputs live on lab storage, so the jobs will not run as written on another machine.

| If you want to… | Start here |
| --- | --- |
| Inspect an experiment or trace a plotted result | Use the figure guide below. |
| Regenerate the computational figure panels and supplementary tables | Follow the [`zf_im` v1.0.1 README][analysis] with `zfcht.cellcounter.datapkg_1.0.0.tar.gz` from the [manuscript Zenodo record][manuscript]. The figure build uses the processed data and requires no raw images or model weights. |
| Run the counter on new images | Use the maintained [counter and CLI instructions][counter]. The [software record][software] pairs the release with six example images and expected counts. |

The [data-package repository][data-package] describes the distribution. Download the tarball containing all 49 processed objects from the [manuscript Zenodo record][manuscript]. Its SHA-256 is `2908b8a21f91e991bccef4482e062ddeeaf40c490705f85c5bbe2deae484ad6b`.

The pretrained [CHT and HSPC models][models] are maintained by the Blaser Lab on Hugging Face. The reviewer demo uses the [pinned model revision][model-pin].

## Trace a manuscript result

Each figure link opens its assembly script in `zf_im` v1.0.1. The middle column points to upstream experiments in this archive. The last column names selected R objects in the data tarball. In scripts and filenames, `keyence` denotes the Keyence images, `chem_screen` the Opera Phenix chemical-screen images, and `combined` the two datasets pooled. `uw` denotes the external dataset acquired with a different microscope and fluorescent reporter.

| Manuscript result | Where to inspect the experiment | What to inspect in the data package |
| --- | --- | --- |
| [Figure 2][fig2] · Generalist models and image rescaling | The Cellpose-SAM [parameter sweep][sweep] uses the split named `test`. The [validation job][heldout] applies selected settings to separate images in `validation`. The [inference directory][inference] contains the corresponding microSAM and StarDist jobs. | `cellpose_sam_res` summarizes the Cellpose-SAM sweep. `cellpose_inf_best`, `microsam_inf_best`, and `stardist_inf_best` contain the validation results. See `gen_comp_pw_full_img_met_df` and `full_img_ns_met_df` for the rescaling comparison. |
| [Figure 3][fig3] · CHT masks, HSPC detection, and counts | [CHT training sweep][cht-train] and [end-to-end validation][full-val]. The latter runs the counter with predicted CHT masks. | `chosen_cht_model_val_data` contains CHT segmentation results. For detection and count agreement, `full_pipeline_validation_inst_metrics` has 66 image–model rows from 33 images. Each image was scored by a dataset-specific model and the pooled model. |
| [Figure 4A][fig4] · Dataset similarity | [CLIP embeddings and cosine similarity][clip] and [image and cell measurements][dataset-metrics]. | [`gen_ds_similarity.R`][similarity-recipe] converts pairwise similarities in `embed_cos_max` into the plotted similarity matrix (`dataset_sim_mat`) and clustering (`dataset_hc`). |
| [Figure 4B][fig4] · F1 across methods and preprocessing variants | The [experiment wrappers][wrappers] cover full-image, CHT-crop, and patch-based inputs. The U-Net run-selection rule is in the data package. | [`best_current_own_runs.R`][selection-recipe] selects the run with the highest mean per-image validation F1 for each dataset, using watershed (`fps`) and a probability threshold of 0.5. Those same validation images supply the displayed U-Net scores in `plot_metrics_tbl`. |
| [Figure 5][fig5] · Ibrutinib dose response and transfer to external images | [Treatment-model validation][treatment] and [UW training jobs][uw]. | `chem_screen_treatment_counts_df` pairs human and model counts for the dose response. `updated_uw_by_n_val_metrics` compares models trained with 2–12 UW images on a common UW validation set. |
| [Figure 6][fig6] · GPU cost and inference latency | [Generalist compute benchmark][compute] and [U-Net latency sweep][latency]. | `own_met_summary` and `met_summary_gen_swp` supply training cost. `own_latency_wide` and `best_gen_sgl_img_latency_df` supply timing measurements. |
| [Figure S1][figs1] · Image dimensions and CHT preprocessing | [CHT cutoff sweep][cutoff]. | `own_dbs_image_simplemetrics_df` records image dimensions. `cs_cutoff_metrics` records performance across cutoff settings. |
| [Figure S2][figs2] · Training loss, cell diameter, and timing | [Loss-function sweep][loss], [instance-segmentation rescaling][rescale], and [latency sweep][latency]. | `own_hspc_metrics_all` supplies training metrics, `inst_comparision_obj_goal_fifteen` contains the 15-pixel diameter results, and `latency_f1_component_df` supplies the timing breakdown. |

For the Figure 3 column definitions, run `help("full_pipeline_validation_inst_metrics", package = "zfcht.cellcounter.datapkg")` after installing the package. To see how those rows were assembled, open [`inst/data-raw/add_full_run_csvs.R`][counts-recipe] in the tarball. Figure 1 was assembled separately. The [figure and table build instructions][analysis] identify the computational panels, spaces reserved for microscopy or artwork, and the tables generated in R.

## Reading the archive

- [`python/experiments/`][experiments] contains model training, preprocessing, benchmarking, [inter-annotator agreement][agreement], and visualization code. The [Slurm wrappers][wrappers] often show the dataset, split, and parameters passed to a Python program more directly than its defaults do.
- [`md/`][notes] documents configurations, regions of interest, and benchmark submissions.
- [`envs/`][envs] contains reconstructed Conda specifications.
- [`library_catalogs/`][catalogs] records historical R package inventories.
- [`R/`][historical-r] and [`Rmd/`][historical-rmd] preserve exploratory analyses, posters, and lab-meeting material. The final manuscript plotting code is in [`zf_im`][analysis].


[analysis]: https://github.com/blaserlab/zf_im/tree/v1.0.1#readme
[data-package]: https://github.com/blaserlab/zfcht.cellcounter.datapkg
[counter]: https://github.com/blaserlab/zf_cht_cell_counter
[manuscript]: https://doi.org/10.5281/zenodo.24786496
[software]: https://doi.org/10.5281/zenodo.24786595
[models]: https://huggingface.co/OSUblaserlab/zf_cht_cell_counter
[model-pin]: https://huggingface.co/OSUblaserlab/zf_cht_cell_counter/tree/7342210a59633f2942931a05416d2b1f4f2272c1
[fig2]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_2_panel.R
[fig3]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_3_panel.R
[fig4]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_4_panel.R
[fig5]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_5_panel.R
[fig6]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_6_panel.R
[figs1]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_S1_panel.R
[figs2]: https://github.com/blaserlab/zf_im/blob/v1.0.1/R/figs/composition/fig_S2_panel.R
[sweep]: python/experiments/in_lab_shell/inference/cpsam_inf.sh
[heldout]: python/experiments/in_lab_shell/inference/val_cpsam_inf.sh
[inference]: python/experiments/in_lab_shell/inference/
[cht-train]: python/experiments/in_lab_shell/own_methods/aug_lr_rgb_cht.sh
[full-val]: python/experiments/in_lab_shell/own_methods/run_full_val.sh
[clip]: python/experiments/benchmark_comp/a03_clip_embed_comp.py
[dataset-metrics]: python/experiments/benchmark_comp/a02_dataset_metrics_calc.py
[treatment]: python/experiments/in_lab_shell/own_methods/treatment_run_val.sh
[uw]: python/experiments/in_lab_shell/own_methods/uw.sh
[compute]: python/experiments/benchmark_comp/compute_benchmark_runs.py
[latency]: python/experiments/in_lab_shell/own_methods/upd_own_latency_sweep.sh
[cutoff]: python/experiments/in_lab_shell/own_methods/cutoff_sweep.sh
[loss]: python/experiments/in_lab_shell/own_methods/trainfxn_hspc.sh
[rescale]: python/experiments/in_lab_shell/own_methods/inst_seg_rescale.sh
[wrappers]: python/experiments/in_lab_shell/
[experiments]: python/experiments/
[agreement]: python/experiments/interhuman/
[notes]: md/
[envs]: envs/
[catalogs]: library_catalogs/
[historical-r]: R/
[historical-rmd]: Rmd/
[drug-prep]: python/experiments/training/create_drug_curve_files.py
[inst-compare]: python/experiments/analysis/instance_seg_comparision.py
[similarity-recipe]: https://github.com/blaserlab/zfcht.cellcounter.datapkg/blob/0b28f213b73bf57586fc3eac32ef48abce43bf60/inst/data-raw/gen_ds_similarity.R
[selection-recipe]: https://github.com/blaserlab/zfcht.cellcounter.datapkg/blob/0b28f213b73bf57586fc3eac32ef48abce43bf60/inst/data-raw/best_current_own_runs.R
[counts-recipe]: https://github.com/blaserlab/zfcht.cellcounter.datapkg/blob/0b28f213b73bf57586fc3eac32ef48abce43bf60/inst/data-raw/add_full_run_csvs.R
[treatment-recipe]: https://github.com/blaserlab/zfcht.cellcounter.datapkg/blob/0b28f213b73bf57586fc3eac32ef48abce43bf60/inst/data-raw/load_chem_screen_treatment_counts.R
