# Lagrangian Simulations of Flood Events in Cabo Verde

Repository for Henry's master's thesis on Lagrangian Coherent Structures, Dispersal Patterns and Inter-Island Connectivity of Simulated Particles in the Cabo Verde Region.

It contains the notebooks used to download the ocean, wind and drifter data, and to analyse and plot the particle tracking simulations, the Lagrangian coherent structures (LCS) and the connectivity between the islands.

## The flood events

Three flood events are studied. For each event, particles are released from boxes off the coasts where the runoff entered the sea, and tracked in two ocean models:

- August 2025: Santo Antão, São Vicente and São Nicolau (9 release boxes), particles released hourly 11-13 August 2025 and tracked for 23 days
- September 2022: São Vicente (released 6-8 September) and Santo Antão and São Nicolau (released 9-11 September), 9 release boxes, tracked for 26 days
- September 2020: Santiago and Brava (3 release boxes), released 12-14 September 2020 and tracked for 23 days

The particles are passive and stay at the surface, so they represent land-derived material (sediment, nutrients, pollutants) carried by the surface flow.

## Project structure

This project contains the following folders:

- `codes/datasets`: notebooks to download the data the simulations and the analysis need
- `codes/2025_september_flood_cv`: analysis notebooks for the August 2025 event
- `codes/2022_september_flood_cv`: analysis notebooks for the September 2022 event
- `codes/2020_september_flood_cv`: analysis notebooks for the September 2020 event
- `dkrz`: how to set up the software environment on DKRZ Levante
- `pixi.toml`, `pixi.lock`: the software environment

## Data

Information about the data:

- Ocean currents: GLORYS12V1 global reanalysis, hourly surface currents at 1/12° on the native NEMO C-grid, from the Mercator Ocean THREDDS server
- Ocean currents: HYCOM, 3-hourly surface currents at 1/12°: GOFS 3.1 until September 2024 and ESPC-D-V02 after that, from tds.hycom.org
- Wind: ERA5 global atmosphere reanalysis, hourly 10-m wind, from the DKRZ data pool or the Copernicus Climate Data Store
- Drifters: surface drifters of the NOAA Global Drifter Program, near-real-time positions from the NOAA ERDDAP server (used for the 2025 event)
- Coastline: OpenStreetMap (© OpenStreetMap contributors)
- Domain: 30°W to 16°W, 12°N to 20°N (the whole archipelago and the surrounding ocean)

The data files are too large for GitHub and are not included. The notebooks expect them in a `data` folder in the root of the repository.

## Scripts to download the data

`codes/datasets`:

- `01a_native_c_grid_download.ipynb`: downloads hourly GLORYS12V1 currents (T, U and V grids) for the Cabo Verde domain, combines them into one file, and adds the land mask and the grid corner points needed by Parcels. Needs a Mercator session cookie, set in the terminal with `export AUTHELIA_COOKIE='...'` before starting Jupyter
- `01b_hycom_download.ipynb`: downloads HYCOM surface currents and temperature for an event, in 3-day pieces, so a run that stops halfway can simply be restarted. The second part computes the HYCOM mean currents for the same dates in the other years (2020-2025), used as a reference in `event_flow_and_wind`. This second part needs the particle simulations, because the map region is cut around the plumes
- `02_era5_download.ipynb`: downloads ERA5 10-m wind for an event. Reads the DKRZ pool on Levante if it is available, otherwise downloads from the Copernicus Climate Data Store (needs a `~/.cdsapirc` file; the notebook explains how to set it up)
- `03_drifters_download.ipynb`: downloads the positions of the surface drifters that were in the domain during an event, and removes duplicate fixes and position spikes

Each of these notebooks works for all three events: choose the event with `EVENT = "..."` in the Config cell.

## Scripts to analyse and plot the results

Every analysis notebook loads the data, does the analysis and makes the figures. All paths are set in its first code cell. Figures are saved to `figures/` and tables to `results/` next to the notebook.

`codes/2025_september_flood_cv` (August 2025 event):

- `01_plume_trajectories.ipynb`: where the particles go. Footprints of the plumes up to each day, how far the same particle ends up apart in GLORYS and HYCOM, and the trajectories coloured by release box, drawn on the attracting LCS
- `02_retention_arrival_connectivity.ipynb`: how long the particles stay near their own island, when they first reach the other islands, and a connectivity matrix between the release boxes and the islands, for GLORYS (top row) and HYCOM (bottom row)
- `03_vorticity_lcs_particles.ipynb`: vorticity of the surface flow with the LCS and the particles on top, at 13, 18 and 23 days after the first release
- `04_lcs_declumping.ipynb`: shows how the LCS lines are cleaned up (declumping): all lines on the left, the lines that are kept on the right
- `05_event_flow_and_wind.ipynb`: the mean surface currents during the event compared with the same dates in other years, and the ERA5 wind next to the currents at the release boxes
- `06_drifter_on_lcs.ipynb`: one surface drifter (4804020) drawn on the LCS of both models, with virtual drifters released along its track

`codes/2022_september_flood_cv` and `codes/2020_september_flood_cv`: the same analysis for the 2022 and 2020 events (`01` to `03`, and `04_event_flow_and_wind.ipynb`). The declumping and drifter notebooks are only made for 2025.

## Setup and maintenance on DKRZ

See [`dkrz/README.md`](./dkrz/README.md) for installing the environment, registering the JupyterHub kernel, and placing Parcels example data on `/work`.
