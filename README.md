# Proton–proton collision simulation at √s = 13.6 TeV

Simulation and analysis of particle distributions in proton–proton collisions at a centre-of-mass energy of √s = 13.6 TeV. Pythia 8 generates 100,000 inelastic minimum-bias events (`SoftQCD:inelastic`). A C++17 and ROOT 6 program selects final-state particles, computes the multiplicity and the pT, η and φ distributions, and saves the histograms to `analysis.root`. The `draw_plots.C` macro exports the plots to PNG and PDF.

## Results

<p align="center">
  <img src="plots/hN_combined.png" alt="Multiplicity distributions for all particles, charged particles, pions, kaons, protons and antiprotons" width="700">
</p>

The plot shows P(N), the probability that a collision produces N particles of a given type. An inelastic collision produces on average about 192 final-state particles, of which about 92 are charged. The distributions have long tails, reaching 1008 particles in total and 486 charged particles in a single event.

Legend: `all` – all particles, `ch` – charged particles, `pip`/`pim` – π⁺/π⁻, `Kp`/`Km` – K⁺/K⁻, `p`/`pbar` – protons/antiprotons.

The remaining plots are in the [plots/](plots/) directory.

## Requirements

- GNU Make
- `g++` with C++17 support
- Pythia 8.318
- ROOT 6

The `Makefile` finds Pythia through the `PYTHIA8` variable or `pythia8-config` in `PATH`, and ROOT through `root-config` in `PATH`.

## Project structure

| Path | Purpose |
| --- | --- |
| `Makefile` | Checks dependencies, builds `generate` and `analyze`, and provides the `pipeline` target |
| `src/generate.cc` | Pythia generator. Saves the event tree to `event.root` |
| `src/analyze.cc` | Reads `event.root`, fills the histograms and saves `analysis.root` |
| `src/draw_plots.C` | Reads `analysis.root` and saves the plots to `plots/` |
| `event.root` | Generator output: the `events` tree (`pp_collisions_data`). Not included in the repository |
| `analysis.root` | Analysis output: 32 normalised `TH1D` histograms |
| `plots/` | Plots in PNG and PDF format |
| `.vscode/c_cpp_properties.json` | Pythia and ROOT header paths and the C++17 standard setting |

Compilation creates the `generate` and `analyze` executables in the project directory.

## Running the project

Clone the repository and enter its directory:

```bash
git clone https://github.com/Kacpers89233/proton-proton_simulation.git
cd proton-proton_simulation
```

Set up ROOT and point to the Pythia installation directory:

```bash
source /path/to/root/bin/thisroot.sh
export PYTHIA8=/path/to/pythia8318
```

Check the dependencies, compile the programs and run the whole pipeline:

```bash
make check
make
make pipeline
```

`make` builds `generate` and `analyze`. `make pipeline` runs the generator, the analysis and the plotting macro in sequence. `make clean` removes only the compiled programs.

Each stage can also be run separately:

```bash
./generate
./analyze
root -l -b -q src/draw_plots.C
```

The stages produce:

- `generate` → `event.root`
- `analyze` → `analysis.root`
- `draw_plots.C` → `plots/<histogram_name>.png` and `plots/<histogram_name>.pdf`

Run the programs from the project's main directory, because they use relative paths.

## Editor configuration

The `.vscode/c_cpp_properties.json` file uses the `PYTHIA8` and `ROOTSYS` variables, so it contains no machine-specific paths. This configuration is optional and does not affect compilation with `make`.

For the editor to find the correct headers, set up the environment before starting it:

```bash
source /path/to/root/bin/thisroot.sh
export PYTHIA8=/path/to/pythia8318
```

Then start the editor from the same terminal.

## Notes

- **Random seed:** the generator seed is fixed (`Random:setSeed = on`, `Random:seed = 100`), so the results are reproducible.
- **Event selection:** elastic scattering (pp → pp) is excluded. With `SoftQCD:all` it made up about 22% of events and created an artificial peak at multiplicity N = 2.
- **Azimuthal angle:** φ is stored unchanged in the range [−π, π]. The `hPhi_*` histograms cover this range with 64 bins.
- **Normalisation:** histograms are divided by the number of events and the bin width. `hPt_*` shows (1/N_ev) dN/dpT, `hEta_*` shows (1/N_ev) dN/dη, `hPhi_*` shows (1/N_ev) dN/dφ, and `hN_*` shows the probability distribution P(N).
- **Multiplicity range:** it is chosen separately for each particle category.
