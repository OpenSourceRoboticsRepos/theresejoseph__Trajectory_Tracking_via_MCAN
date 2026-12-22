# CLAUDE.md

Guidance for working with this repository.

## What it is

Code of "Trajectory Tracking via Multiscale Continuous Attractor Networks" (Joseph, Fischer, Milford, IROS 2023, arXiv 2308.00257). A 1D ring attractor (360 neurons) integrates the angular velocity; four 100x100 attractors at scales 0.25, 1, 4 and 16 integrate the speed. The baseline is one 200x200 attractor at scale 1. The weights are fixed: nothing is trained, but a genetic algorithm tunes four parameters. Python and NumPy only, no ROS, no GPU.

## Layout

- `Scripts/CAN.py`: the networks, the decoding and `headDirectionAndPlaceNoWrapNet()`, which runs one trajectory. The tuned parameters are constants in this file.
- `Scripts/SelectiveMultiScalewithWraparound2D.py`: the paper's experiments, selected by commenting lines in and out. It starts the Kitti single-scale experiment on import and overwrites files in `Results/`.
- `Scripts/SimpleGA_multiscale_dynamics.py`: the genetic algorithm (Fig. 8).
- `Scripts/TestEnvironmentPathPlanning.py`: bicycle model that drives along the bundled paths; writes `Datasets/CityScaleSimulatorVelocities/Test`.
- `Scripts/GeospatialRoadMaps.py`: OpenStreetMap roads to map images (only the Berlin shapefile is bundled).
- `Scripts/CAN_SLAM.py`: imports a module (`continous_attractor_network`) that is not in the repository.
- `Datasets/`: input velocities and paths. `Results/`: the authors' output trajectories.

All scripts use paths relative to the repository root, so run them from there.

## Docker

```
docker build -t mcan:demo .
docker run --rm --cpus=3 mcan:demo                                            # Table I, about an hour
docker run --rm --cpus=3 mcan:demo python docker/run_demo.py table1 Tokyo     # one row
docker run --rm --cpus=3 mcan:demo python docker/run_demo.py bundled          # Table I from Results/
docker run --rm --cpus=3 mcan:demo python docker/run_demo.py sweep            # Fig. 3
docker run --rm --cpus=3 mcan:demo python docker/run_demo.py simulator        # vehicle simulator
docker run --rm --cpus=3 mcan:demo python docker/run_demo.py ga               # Fig. 8
```

`docker/run_demo.py` imports `Scripts/CAN.py` unchanged and repeats the settings of the experiment script. Environment: `DEMO_JOBS` (worker processes, default 3), `DEMO_OUT` (output folder, default a temporary one).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/theresejoseph__trajectory_tracking_via_mcan:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/theresejoseph__trajectory_tracking_via_mcan:demo osrr/theresejoseph__trajectory_tracking_via_mcan:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
