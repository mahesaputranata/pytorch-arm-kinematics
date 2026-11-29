# Differentiable Robot Arm Kinematics in PyTorch

A notebook with reproducible forward and inverse kinematics experiments for a six-joint robot arm. It builds differentiable forward kinematics from Denavit–Hartenberg parameters, checks the position Jacobian against autograd, and compares classical and gradient-based inverse kinematics (IK).

## Experiments

| Experiment | What it measures | Recorded result |
| --- | --- | --- |
| Jacobian validation | Cross-product position Jacobian versus `torch.autograd.functional.jacobian` at the home pose and 32 seeded poses | Maximum absolute difference of 2.22 × 10⁻¹⁶ m/rad in float64 |
| Single-target IK | Position error by iteration for Adam and a geometric pseudoinverse solver, starting from the same joint angles | Adam first reached the 1 mm tolerance at step 119 and achieved a best error of 0.000163 mm. The pseudoinverse solver stopped at 0.818 mm. |
| Batched IK | One vectorized Adam solve for 1,000 reachable targets, using a shared home-pose initialization | 1,000/1,000 targets within 1 mm after 600 steps. The 95th-percentile error was 2.98 × 10⁻⁵ mm in the saved CPU run. |
| Workspace analysis | 2D and 3D views of sampled end-effector positions colored by the Yoshikawa position manipulability index | Regenerated when the notebook runs |

![Two plots showing the fraction of targets within tolerance by optimizer step and the distribution of final position errors](plots/03_batched_ik.png)

[Jacobian agreement heatmap](plots/01_jacobian_agreement.png) · [Single-target convergence plot](plots/02_adam_convergence.png)

## Run the notebook

Install the dependencies in your Python environment and launch Jupyter:

```bash
python -m pip install torch matplotlib notebook
python -m notebook fk_ik_experiment.ipynb
```

Open [fk_ik_experiment.ipynb](fk_ik_experiment.ipynb) and select **Run All**. The notebook prints the metrics and saves five figures to `plots/`. The batched experiment automatically uses CUDA when PyTorch detects a CUDA device, with a CPU fallback.

## Scope

The batch targets are generated with forward kinematics from seeded joint samples within ±45° of the home pose. Success measures Cartesian position within 1 mm. The solvers optimize joint angles for each target, and the experiments do not evaluate orientation, collisions, or real-hardware accuracy. The single-target plot compares convergence by iteration.
