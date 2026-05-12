RBE 577 Project 4: Imitation Learning Expert
Authors: Filippo Marcantoni, Prahladh Raja

============================================================
1. Project Overview
============================================================

This project trains and evaluates imitation learning policies for the
robosuite PickPlaceCan task using robomimic.

We collected 59 successful human demonstrations with a Panda robot and
trained two imitation learning methods:

1. Behavioral Cloning (BC)
2. Diffusion Policy

The best Behavioral Cloning model was an LSTM BC policy with sequence
length 20. It achieved a rollout success rate of 0.80.

The best Diffusion Policy result was obtained in the controlled
demonstration-count experiment. The image-based Diffusion Policy trained
with 50 demonstrations achieved a rollout success rate of 0.90.

Earlier diffusion hyperparameter tuning runs reached 0.50 success, but
the final 50-demonstration diffusion run achieved the highest overall
success rate.

============================================================
2. Directory Structure
============================================================

The submission folder is organized as follows:

Project4/

  checkpoints/
    bc_rnn_seq20_lr1e4_model.pth
    diffusion_image_1000_lr5e5_model.pth
    diff_demo50_model.pth

  logs/
    bc_50_log.txt
    bc_image_lr1e4_log.txt
    bc_lowdim_gmm_log.txt
    bc_lowdim_lr3e4_b64_log.txt
    bc_rnn_gmm_seq10_log.txt
    bc_rnn_seq10_lr3e5_log.txt
    bc_rnn_seq20_lr1e4_1500_log.txt
    bc_rnn_seq20_lr1e4_log.txt
    bc_rnn_seq30_lr1e4_log.txt

    diffusion_image_1000_lr1e4_log.txt
    diffusion_image_1000_lr5e5_log.txt
    diffusion_image_base_log.txt
    diffusion_lowdim_h32_log.txt

    demo_count/
      bc/
        bc_demo5_log.txt
        bc_demo10_log.txt
        bc_demo20_log.txt
        bc_demo50_log.txt
      diffusion/
        diff_demo5_log.txt
        diff_demo10_log.txt
        diff_demo20_log.txt
        diff_demo50_log.txt

  tensorboard/
    bc/
    diffusion_policy/

  training_configs/
    bc_50_original.json
    bc_image_lr1e4.json
    bc_lowdim_gmm.json
    bc_lowdim_lr3e4_b64.json
    bc_rnn_gmm_seq10.json
    bc_rnn_seq10_lr3e5.json
    bc_rnn_seq20_lr1e4_1500.json
    bc_rnn_seq20_lr1e4.json
    bc_rnn_seq30_lr1e4.json

    diffusion_image_1000_lr1e4.json
    diffusion_image_1000_lr5e5.json
    diffusion_image_base.json
    diffusion_lowdim_h32.json

  videos/
    bc_rollout.mp4
    diffusion_rollout.mp4
    diff_demo50_rollout.mp4

  README.txt

============================================================
3. Code
============================================================

The two repositories used in this project are:

- robomimic/
- robosuite/

robosuite was used for the PickPlaceCan simulation environment and
demonstration collection. robomimic was used for dataset conversion,
Behavioral Cloning training, Diffusion Policy training, rollout
evaluation, checkpoint saving, and video generation.

============================================================
4. Dataset
============================================================

The processed dataset used during training was:

datasets/demo_obs.hdf5

The dataset contains 59 successful demonstrations for the PickPlaceCan
task. It includes both low-dimensional state observations and rendered
RGB observations.

Low-dimensional observation keys used in the main BC experiments:

- robot0_eef_pos
- robot0_eef_quat
- robot0_gripper_qpos
- object

RGB observation keys used in image-based experiments:

- agentview_image
- robot0_eye_in_hand_image

The rendered RGB observations were generated at 84 x 84 resolution.

The full dataset may not be included in this ZIP if it is too large.
All training configurations, logs, selected checkpoints, figures, and
rollout videos used in the report are included.

============================================================
5. Main Behavioral Cloning Result
============================================================

Best BC configuration:

  Config file:
    training_configs/bc_rnn_seq20_lr1e4.json

  Checkpoint:
    checkpoints/bc_rnn_seq20_lr1e4_model.pth

  Training log:
    logs/bc_rnn_seq20_lr1e4_log.txt

  Rollout video:
    videos/bc_rollout.mp4

  Model:
    LSTM Behavioral Cloning

  Observations:
    Low-dimensional state features

  Hyperparameters:
    Learning rate: 1e-4
    Batch size: 32
    Sequence length: 20
    RNN horizon: 20
    Number of epochs: 1000

  Result:
    Rollout success rate: 0.80

This was the best Behavioral Cloning model. The main performance
improvement came from adding temporal context through an LSTM policy
with sequence length 20.

============================================================
6. Behavioral Cloning Experiments Included
============================================================

The following BC configurations and logs are included:

1. Original BC baseline
   Config: training_configs/bc_50_original.json
   Log:    logs/bc_50_log.txt

2. Image-based BC
   Config: training_configs/bc_image_lr1e4.json
   Log:    logs/bc_image_lr1e4_log.txt

3. Low-dimensional GMM BC
   Config: training_configs/bc_lowdim_gmm.json
   Log:    logs/bc_lowdim_gmm_log.txt

4. High learning-rate BC
   Config: training_configs/bc_lowdim_lr3e4_b64.json
   Log:    logs/bc_lowdim_lr3e4_b64_log.txt

5. RNN-GMM BC
   Config: training_configs/bc_rnn_gmm_seq10.json
   Log:    logs/bc_rnn_gmm_seq10_log.txt

6. RNN BC with sequence length 10 and lower learning rate
   Config: training_configs/bc_rnn_seq10_lr3e5.json
   Log:    logs/bc_rnn_seq10_lr3e5_log.txt

7. RNN BC with sequence length 20, 1500 epochs
   Config: training_configs/bc_rnn_seq20_lr1e4_1500.json
   Log:    logs/bc_rnn_seq20_lr1e4_1500_log.txt

8. RNN BC with sequence length 20, 1000 epochs
   Config: training_configs/bc_rnn_seq20_lr1e4.json
   Log:    logs/bc_rnn_seq20_lr1e4_log.txt

9. RNN BC with sequence length 30
   Config: training_configs/bc_rnn_seq30_lr1e4.json
   Log:    logs/bc_rnn_seq30_lr1e4_log.txt

============================================================
7. Diffusion Policy Results
============================================================

Best diffusion result in the initial hyperparameter sweep:

  Config file:
    training_configs/diffusion_image_1000_lr5e5.json

  Checkpoint:
    checkpoints/diffusion_image_1000_lr5e5_model.pth

  Training log:
    logs/diffusion_image_1000_lr5e5_log.txt

  Rollout video:
    videos/diffusion_rollout.mp4

  Model:
    Diffusion Policy

  Observations:
    Low-dimensional state features + RGB images

  Hyperparameters:
    Learning rate: 5e-5
    Batch size: 16
    Sequence length: 16
    Observation horizon: 2
    Action horizon: 8
    Prediction horizon: 16
    Number of epochs: 1000

  Result:
    Rollout success rate: 0.50

Best overall diffusion result in the controlled demonstration-count study:

  Training log:
    logs/demo_count/diffusion/diff_demo50_log.txt

  Model:
    Image-based Diffusion Policy

  Observations:
    Low-dimensional state features + RGB images

  Number of demonstrations:
    50

  Result:
    Rollout success rate: 0.90

If included, the recommended checkpoint and video for this best diffusion
run are:

  checkpoints/diff_demo50_image_model.pth
  videos/diff_demo50_rollout.mp4

============================================================
8. Diffusion Policy Experiments Included
============================================================

The following Diffusion Policy configurations and logs are included:

1. Image diffusion, 1000 epochs, learning rate 1e-4
   Config: training_configs/diffusion_image_1000_lr1e4.json
   Log:    logs/diffusion_image_1000_lr1e4_log.txt

2. Image diffusion, 1000 epochs, lower learning rate 5e-5
   Config: training_configs/diffusion_image_1000_lr5e5.json
   Log:    logs/diffusion_image_1000_lr5e5_log.txt

3. Image diffusion baseline
   Config: training_configs/diffusion_image_base.json
   Log:    logs/diffusion_image_base_log.txt

4. Low-dimensional diffusion with longer prediction horizon
   Config: training_configs/diffusion_lowdim_h32.json
   Log:    logs/diffusion_lowdim_h32_log.txt

5. Demonstration-count diffusion experiments

   Logs:
     logs/demo_count/diffusion/diff_demo5_log.txt
     logs/demo_count/diffusion/diff_demo10_log.txt
     logs/demo_count/diffusion/diff_demo20_log.txt
     logs/demo_count/diffusion/diff_demo50_log.txt

============================================================
9. Demonstration-Count Experiment
============================================================

Both BC and Diffusion Policy were retrained using subsets of:

- 5 demonstrations
- 10 demonstrations
- 20 demonstrations
- 50 demonstrations

The final rollout success rates were:

- 5 demonstrations:
  BC = 0.10
  Diffusion Policy = 0.00

- 10 demonstrations:
  BC = 0.10
  Diffusion Policy = 0.10

- 20 demonstrations:
  BC = 0.10
  Diffusion Policy = 0.60

- 50 demonstrations:
  BC = 0.80
  Diffusion Policy = 0.90

The comparison plot is included as:

  figures/success_vs_demos.png

This experiment showed that BC had a threshold-like behavior: it stayed
at 0.10 success for 5, 10, and 20 demonstrations, then improved to 0.80
at 50 demonstrations. Diffusion Policy improved more gradually as the
number of demonstrations increased, reaching 0.60 with 20 demonstrations
and 0.90 with 50 demonstrations.

============================================================
10. Videos
============================================================

The videos/ directory contains rollout videos used for qualitative
evaluation:

  videos/bc_rollout.mp4
    Rollout video from the best Behavioral Cloning model.

  videos/diffusion_rollout.mp4
    Rollout video from the best diffusion hyperparameter-sweep model.

  videos/diff_demo50_rollout.mp4
    Rollout video from the final 50-demonstration training of diffusion policy,=.

============================================================
11. Checkpoints
============================================================

The checkpoints/ directory contains selected model weights:

  checkpoints/bc_rnn_seq20_lr1e4_model.pth
    Best Behavioral Cloning checkpoint.

  checkpoints/diffusion_image_1000_lr5e5_model.pth
    Best diffusion checkpoint from the initial hyperparameter sweep.


============================================================
12. Logs
============================================================

The logs/ directory contains robomimic training logs for the major
experiments. These logs include training loss, validation loss, rollout
return, rollout success rate, checkpoint saving information, and video
saving information.

The most important logs are:

  logs/bc_rnn_seq20_lr1e4_log.txt
    Best BC run.

  logs/diffusion_image_1000_lr5e5_log.txt
    Best diffusion hyperparameter-sweep run.

  logs/demo_count/diffusion/diff_demo50_log.txt
    Best overall Diffusion Policy run in the demonstration-count study.

Other logs are included to support the hyperparameter tuning and
data-efficiency discussion in the report.

============================================================
13. Training Configurations
============================================================

The training_configs/ directory contains JSON configuration files used
to train the reported models.

The most important configuration files are:

  training_configs/bc_rnn_seq20_lr1e4.json
    Best BC configuration.

  training_configs/diffusion_image_1000_lr5e5.json
    Best diffusion configuration from the initial hyperparameter sweep.

  training_configs/diffusion_image_base.json
    Image-based diffusion baseline, also reaching 0.50 success.

============================================================
14. Reproducing Training
============================================================

Example command for reproducing the best Behavioral Cloning run:

python robomimic/robomimic/scripts/train.py \
  --config training_configs/bc_rnn_seq20_lr1e4.json \
  --dataset datasets/demo_obs.hdf5 \
  --name bc_rnn_seq20_lr1e4

Example command for reproducing the best diffusion hyperparameter-sweep run:

python robomimic/robomimic/scripts/train.py \
  --config training_configs/diffusion_image_1000_lr5e5.json \
  --dataset datasets/demo_obs.hdf5 \
  --name diffusion_image_1000_lr5e5


These commands assume that datasets/demo_obs.hdf5 exists and that the
robomimic environment has been installed correctly.