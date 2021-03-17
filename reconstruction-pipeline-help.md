```
usage: niftymic_run_reconstruction_pipeline [-h] [--config CONFIG] [--version]
                                            --filenames FILENAMES
                                            [FILENAMES ...] --filenames-masks
                                            FILENAMES_MASKS
                                            [FILENAMES_MASKS ...]
                                            [--target-stack TARGET_STACK]
                                            [--suffix-mask SUFFIX_MASK]
                                            --dir-output DIR_OUTPUT
                                            [--alpha ALPHA]
                                            [--verbose VERBOSE]
                                            [--prefix-output PREFIX_OUTPUT]
                                            [--search-angle SEARCH_ANGLE]
                                            [--multiresolution MULTIRESOLUTION]
                                            [--log-config LOG_CONFIG]
                                            [--isotropic-resolution ISOTROPIC_RESOLUTION]
                                            [--reference REFERENCE]
                                            [--reference-mask REFERENCE_MASK]
                                            [--bias-field-correction BIAS_FIELD_CORRECTION]
                                            [--intensity-correction INTENSITY_CORRECTION]
                                            [--iter-max ITER_MAX]
                                            [--two-step-cycles TWO_STEP_CYCLES]
                                            [--slice-thicknesses SLICE_THICKNESSES [SLICE_THICKNESSES ...]]
                                            [--template TEMPLATE]
                                            [--template-mask TEMPLATE_MASK]
                                            [--run-bias-field-correction RUN_BIAS_FIELD_CORRECTION]
                                            [--run-recon-subject-space RUN_RECON_SUBJECT_SPACE]
                                            [--run-recon-template-space RUN_RECON_TEMPLATE_SPACE]
                                            [--run-diagnostics RUN_DIAGNOSTICS]
                                            [--initial-transform INITIAL_TRANSFORM]
                                            [--outlier-rejection OUTLIER_REJECTION]
                                            [--threshold-first THRESHOLD_FIRST]
                                            [--threshold THRESHOLD] [--sda]
                                            [--v2v-robust]
                                            [--interleave INTERLEAVE]
                                            [--s2v-hierarchical]
                                            [--automatic-target-stack AUTOMATIC_TARGET_STACK]
```

Run reconstruction pipeline including 

(i) bias field correction, 

(ii) volumetric reconstruction in subject space, 

(iii) volumetric reconstruction in template space, and 

(iv) some diagnostics to assess the obtained reconstruction. 
Args that start with '--' (eg. --dir-output) can also be set in a config file (specified via --config). If an arg is specified in more than one place, then commandline values override config file values which override defaults.

```
optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG       Configuration file in JSON format.
  --version             Show NiftyMIC's version number and exit
  --filenames FILENAMES [FILENAMES ...]
                        Paths to NIfTI file images (nii.gz, or nii).
  --filenames-masks FILENAMES_MASKS [FILENAMES_MASKS ...]
                        Paths to NIfTI file image masks (nii.gz, or nii).
  --target-stack TARGET_STACK
                        Choose target stack for reconstruction/pre-processing
                        (nii.gz, or nii). 指定一个series作为基准
  --suffix-mask SUFFIX_MASK
                        Suffix used to associate a mask with an image. E.g.
                        suffix_mask='_mask' means an existing
                        image_i_mask.nii.gz represents the mask to
                        image_i.nii.gz for all images image_i in the input
                        directory. [default: ]
  --dir-output DIR_OUTPUT
                        Output directory.
  --alpha ALPHA         Regularization parameter alpha to solve the Super-
                        Resolution Reconstruction problem: SRR = argmin_x [0.5
                        * sum_k ||y_k - A_k x||^2 + alpha * R(x)]. [default:
                        0.01]
  --verbose VERBOSE     Turn on/off verbose output. [default: 0]
  --prefix-output PREFIX_OUTPUT
                        Prefix for SRR output file name. [default: srr_]
  --search-angle SEARCH_ANGLE
                        Maximum search angle to be used to find correct
                        orientation. [default: 180]
  --multiresolution MULTIRESOLUTION
                        Turn on/off multiresolution approach for motion
                        correction. [default: 0]
  --log-config LOG_CONFIG
                        Turn on/off configuration log of executed script.
                        [default: 1]
  --isotropic-resolution ISOTROPIC_RESOLUTION
                        Specify isotropic resolution for obtained SRR volume.
                        Default resolution is specified by in-plane resolution
                        of chosen target stack.
  --reference REFERENCE
                        Path to reference image file (nii.gz, or nii).
  --reference-mask REFERENCE_MASK
                        Path to reference mask image file (nii.gz, or nii).
  --bias-field-correction BIAS_FIELD_CORRECTION
                        Turn on/off bias field correction step during data
                        preprocessing. [default: 1]
  --intensity-correction INTENSITY_CORRECTION
                        Turn on/off linear intensity correction step during
                        data preprocessing. [default: 1]  线性强度校正
  --iter-max ITER_MAX   Number of maximum iterations for the numerical solver.
                        [default: 10]
  --two-step-cycles TWO_STEP_CYCLES
                        Number of two-step-cycles, i.e. number of Slice-to-
                        Volume Registration and Super-Resolution
                        Reconstruction cycles [default: 3]
  --slice-thicknesses SLICE_THICKNESSES [SLICE_THICKNESSES ...]
                        Manually specify slice thicknesses of input image
                        stacks. If not provided, the slice thicknesses of each
                        acquired stack is assumed to be the image spacing in
                        through-plane direction.
  --template TEMPLATE   Template image used for template space alignment and
                        to define the reconstruction space. If not given, it
                        is automatically estimated using the fetal brain atlas
  --template-mask TEMPLATE_MASK
                        Template image mask. Must be given in case template is
                        specified.
  --run-bias-field-correction RUN_BIAS_FIELD_CORRECTION
                        Turn on/off bias field correction. If off, it is
                        assumed that this step was already performed if
                        --bias-field-correction is active. [default: 1]
  --run-recon-subject-space RUN_RECON_SUBJECT_SPACE
                        Turn on/off reconstruction in subject space. If off,
                        it is assumed that this step was already performed.
                        [default: 1]
  --run-recon-template-space RUN_RECON_TEMPLATE_SPACE
                        Turn on/off reconstruction in template space. If off,
                        it is assumed that this step was already performed.
                        [default: 1]
  --run-diagnostics RUN_DIAGNOSTICS
                        Turn on/off diagnostics of the obtained volumetric
                        reconstruction. [default: 0]
  --initial-transform INITIAL_TRANSFORM
                        Set initial transform to be used for register_image.
  --outlier-rejection OUTLIER_REJECTION
                        Turn on/off use of outlier rejection mechanism to
                        eliminate misregistered slices. [default: 1]
  --threshold-first THRESHOLD_FIRST
                        Threshold between 0 and 1 to detect misregistered
                        slices based on NCC in first cycle. [default: 0.5]
  --threshold THRESHOLD
                        Threshold between 0 and 1 to detect misregistered
                        slices based on NCC in final cycle. [default: 0.8]
  --sda, -sda           If given, the volume is reconstructed using Scattered
                        Data Approximation (Vercauteren et al., 2006). --alpha
                        is considered the value for the standard deviation
                        then. Recommended value is, e.g., --alpha 0.8
  --v2v-robust, -v2v-robust
                        If given, a more robust volume-to-volume registration
                        step is performed, i.e. four rigid registrations are
                        performed using four rigid transform initializations
                        based on principal component alignment of associated
                        masks.
  --interleave INTERLEAVE
                        Interleave used for slice acquisition [default: 3]
  --s2v-hierarchical, -s2v-hierarchical
                        If given, a hierarchical approach for the first slice-
                        to-volume registration cycle is used, i.e. sub-
                        packages defined by the specified interleave
                        (--interleave) are registered until each slice is
                        registered independently.
  --automatic-target-stack AUTOMATIC_TARGET_STACK
                        If true, and no specific target stack is provided, a
                        target stack is automatically estimated. A motion
                        score similar to the one presented in Kainz et al.
                        (2015). is used to estimate the least motion-affected
                        stack as initial reference/target stack. [default: 1]
```
NiftyMIC version: 0.8.0, Author: Michael Ebner (michael.ebner@kcl.ac.uk)
