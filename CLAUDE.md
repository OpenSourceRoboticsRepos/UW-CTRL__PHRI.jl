# PHRI.jl (ProactiveHRI)

Julia code of "Legible and Proactive Robot Planning for Prosocial Human-Robot Interactions" (ICRA 2024). A robot and a human, both dynamically extended unicycles, plan in receding horizon (2.5 s, steps of 0.1 s) by iterated best response; each inner problem is a sequential convex program solved with ECOS through JuMP. A markup on future cost and an inconvenience budget make the robot turn early and share the avoidance.

## Layout
- `src/dynamics.jl`, `planner.jl`, `planner_utils.jl`, `mpc.jl`: models, ideal and inconvenience problems, `InteractionPlanner`, `ibr_mpc`.
- `src/sim.jl`, `experiments.jl`: closed-loop simulation (`simulate_oc`, `simulate_human_social_forces`, `simulate_hj`), sweeps and metrics. Noise on the human is seeded per step.
- `src/human.jl` (social forces), `velocity_obstacles.jl` (HJ reachability baseline, needs a table `../hj_cache/*.mat` that is not in the repository).
- `src/*.ipynb`: the authors' notebooks (Julia 1.9.3); `data_analysis.ipynb` draws the figures.
- `experimental_results/*.dat`: `Dict{String, SimMetrics}` with 199 head-on scenarios per condition, written with `serialize` from `Main`, so the sources must be included in `Main` to read them. In them `hps.time_horizon` is 51, not 25, because `compute_path_efficiency` overwrites it.

## Docker replication
- `docker build -t phri . && docker run --rm --init --cpus=2 phri`
- `docker/install_env.jl`: packages resolved with the General registry of 2023-09-07, JuMP 1.11.0 and Plots 1.38.17 pinned to the versions seen in the notebooks; no Gurobi.
- `docker/replay.jl`: simulates every n-th scenario again from the saved start and parameters; `docker/conditions.jl`: which file is which bar of Fig. 6; `docker/check.jl`: comparison and result line; `docker/run_demo.sh`: starts Xvfb (Gtk needs a display) and the workers.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/uw-ctrl__phri.jl:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/uw-ctrl__phri.jl:demo osrr/uw-ctrl__phri.jl:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
