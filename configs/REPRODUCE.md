# Reproducing ALERT Simulation & Reconstruction Validation

This directory contains example calibration files, CCDB table schemas and Run 23014 examples, and a GEMC configuration card corresponding to the validation plots in `../plots/`. All site-specific filesystem paths are replaced with placeholders (`<clas12Tags_dir>`, `<coatjava_dir>`, `<ccdb_sqlite>`, `<bg_dir>`, etc.).

---

## 1. Prerequisites

1. **Geometry ([`gemc/clas12Tags#95`](https://github.com/gemc/clas12Tags/pull/95), commit `1c25d48`)**, which updates:
   - `geometry_source/alert/ahdc_factory.groovy` (loads `/geometry/alert/ahdc/layer_alignment` and `/geometry/alert/ahdc/wire_alignment`, trims superlayer 2–4 cells to `1.95 mm` radial half-width, orders `G4GenericTrap` XY vertices counter-clockwise on both `z` faces)
   - `geometry_source/alert/materials.pl` and `ahdc_geometry_java.pl` (`AHDCgas` `0.000501544 g/cm^3`, 80:20 He:CO2 by volume using mass fractions; `AHDCclearHe` inner helium tube `r = 4.0–27.95 mm`)
   - `experiments/clas12/alert/alert__{geometry,materials,volumes}_{default,rga_fall2018}.txt`
2. **COATJAVA PRs** (independent, can be applied in any order):
   - [`hklest/coatjava#1`](https://github.com/hklest/coatjava/pull/1): Optional CCDB dead-channel masking (`/calibration/alert/{ahdc,atof}/status`) and finite / non-zero-momentum checks for `AHDC::kftrack` in `KFitter`, `RecoBankWriter`, and `ALERTEngine`
   - [`hklest/coatjava#2`](https://github.com/hklest/coatjava/pull/2): Optional CCDB `/geometry/alert/frame_offset` lookup in `ALERTEngine`
   - [`hklest/coatjava#3`](https://github.com/hklest/coatjava/pull/3): ALERT `AHDC::wf` and multi-hit `ATOF::tdc` background merging in `EventMerger` / `ADCTDCMerger` / `BackgroundEngine`, with optional high-beam-current (`300 nA` / `325 nA`) detector effects
3. **CCDB SQLite file or server**: Standard CLAS12 CCDB populated with the optional ALERT tables below for the target runs.

---

## 2. Optional CCDB Tables

### 2.1 Channel Status Maps (`alert_ahdc_status_schema_and_23014_example.tsv`, `alert_atof_status_schema_and_23014_example.tsv`)

Status code convention (`0 < status < 5` hits are dropped in `HitReader` / `HitFinder`):
- `0`: live / nominal channel
- `1..4`: dead / masked channel (dropped before clustering and ATOF bar pairing)
- `5`: weak / noisy channel (kept in reconstruction)

Example CCDB registration using the included Run 23014 tables:

```bash
export CCDB_CONNECTION="sqlite:///<ccdb_sqlite>"

# Create table definitions if absent
ccdb mktbl /calibration/alert/ahdc/status -r 576 sector=int layer=int component=int status=int
ccdb mktbl /calibration/alert/atof/status -r 720 sector=int layer=int component=int order=int status=int

# Strip comment lines and load Run 23014 status tables (repeat per target run range)
grep -v '^#' alert_ahdc_status_schema_and_23014_example.tsv > ahdc_23014.txt
grep -v '^#' alert_atof_status_schema_and_23014_example.tsv > atof_23014.txt

ccdb add /calibration/alert/ahdc/status -v default -r 23013-23014 ahdc_23014.txt
ccdb add /calibration/alert/atof/status -v default -r 23014-23014 atof_23014.txt
```

Leave run `11` (standard simulation) unmasked (`status = 0` for all channels) or omit the table to reproduce the exact unmasked baseline.

### 2.2 Frame Offset Table (`/geometry/alert/frame_offset`)

`ALERTEngine` reads `/geometry/alert/frame_offset` (`nRows=1`, `nColumns=6`: `sector int, layer int, component int, dx double, dy double, dz double`, in mm; falls back to legacy `(torus > 0) ? -67.0 : -36.0` mm when absent).

For RG-L 2.24 GeV replay with the updated forward-detector alignment (`dz = -40.5271 mm`):

```bash
cat > frame_offset_rgl.txt <<'EOF'
0	0	0	0.0684	0.9016	-40.5271
EOF

ccdb mktbl /geometry/alert/frame_offset -r 1 sector=int layer=int component=int dx=double dy=double dz=double
ccdb add /geometry/alert/frame_offset -v default -r 21284-23065 frame_offset_rgl.txt
```

---

## 3. Step 1 — GEMC Simulation (`clas12Tags`)

Run GEMC 6.1 or newer from `<clas12Tags_dir>` (or with `CLAS12_GEOMETRY_DIR=<clas12Tags_dir>`) using `example_rgl_spring2025_h2_aligned.gcard` and a LUND input file (`<lund_input>.lund`):

```bash
cd <clas12Tags_dir>
gemc \
  <configs_dir>/example_rgl_spring2025_h2_aligned.gcard \
  -USE_GUI=0 \
  -N=2500 \
  -INPUT_GEN_FILE="LUND, <lund_input>.lund" \
  -OUTPUT="hipo, sim_gemc.hipo"
```

### Checking for AHDC Geant4 Volume Overlaps

```bash
gemc \
  <configs_dir>/example_rgl_spring2025_h2_aligned.gcard \
  -USE_GUI=0 -N=10 -CHECK_OVERLAPS=1 \
  -OUTPUT="hipo, overlap_check.hipo" | tee overlap_check.log

grep -E "Overlap is detected.*(superlayer|ahdc_cell)" overlap_check.log
# Expected: no output (0 AHDC cell/superlayer overlaps).
# The 16 existing overlaps in mechanical support rings (including ahdc_mother:1) are unchanged by PR #95.
```

---

## 4. Step 2 — AHDC + ATOF Digitization (`example_ahdc_digitization.json`, `example_atof_digitization.json`)

These JSON files document the example digitization parameters (not directly read by upstream COATJAVA) fitted to run 23014 even-numbered events; odd-numbered events were held out for validation:

- **AHDC** (`example_ahdc_digitization.json`): CR-(RC)^n gamma pulse model for the DREAM frontend ASIC (`t0 = -115.38 ns`, `tau = 125.41 ns`, `n = 2.157`, `48 ns` sampling, `8 ns` fine-timestamp bins, coherent common-mode noise of `27.78 / 41.08 ADC` in outer layers `42` and `51`, zero-suppression and per-layer gain calibration, dead/weak wires from status map).
- **ATOF** (`example_atof_digitization.json`): Birks-quenched (`kB = 0.025 cm/MeV`) 720-channel empirical-Bayes time-over-threshold (ToT) and efficiency model, near-SiPM roll-off, per-end TDC survival, wedge saturation, and `z`/`phi`/late-echo crosstalk.

Key parameter names used in the example JSON files:
- `g_L`, `eps_L`, `r_wire_75na`: per-layer relative gain, hit efficiency, and 75 nA wire hit rate across AHDC layer codes `[11, 21, 22, 31, 32, 41, 42, 51]`.
- `qrms_white_adc`, `ped_wander_adc`, `cm_*`: uncorrelated readout noise, baseline wander, and outer-layer common-mode noise (`cm_sigma_42_adc`, `cm_sigma_51_adc`).
- `thr_0`, `sig_ZS`, `thr_mean_L`: zero-suppression threshold center, width, and effective per-layer mean threshold in ADC.
- `dn` / `up`: downstream / upstream ends of each ATOF bar.
- `low_frac`, `main_median_tot`, `empirical_bayes_shrinkage_k`: fraction of hits in the low-ToT band, median ToT of the main peak, and empirical-Bayes shrinkage count `k` toward the global prior.
- Additional AHDC model keys: `n_pre`/`n_post` (pre-trigger and post-pulse samples kept in each readout window); `cm_dc_frac`, `cm_incoherent_frac`, `cm_thr_coef` (common-mode DC fraction, wire-uncorrelated fraction, and threshold-shift coefficient); `k_ion`, `beta_occ` (ionization-efficiency slope and occupancy-dependent threshold shift); `alpha_dip_coef`, `alpha_xy_coef`, `dt_50_anchor_ns`, `cfa_time_offset_ns`, `w_str` (drift-jitter angular terms, 50% leading-edge anchor shift, extra front-end time offset, and reserved time-walk stretch weight); `sim_2p24GeV_raw_3bin_median` / `auto_threshold_3bin_median` (3-sample median ADC references for auto gain scaling).
- Additional ATOF model keys: `p_zn_L`/`p_zn_R` (left/right `z`-neighbor wedge crosstalk probabilities), `fold_start_e_end_MeV`/`fold_width_e_end_MeV` (bar-end ToT fold-over turn-on and width), `p_z_migrate` (wedge `z`-bin migration probability), `target_z1_tol_rel` (proton Birks reference tolerance), `off_proton_prompt_rate_track_a`/`_b` (prompt off-proton background rates for the two reconstruction configurations).

This step produces an intermediate digitized signal HIPO (`sim_dgtz.hipo`) for background merging.

---

## 5. Step 3 — Background Merging (`bg-merger`, `example_high_current_merging.json`)

### 5.1 Nominal 75 nA Merge (Run 23014)

Using the parameters in `example_high_current_merging.json` (`regimes.75nA_23014`):

```bash
export CCDB_CONNECTION="sqlite:///<ccdb_sqlite>"

<coatjava_dir>/bin/bg-merger \
  -i sim_dgtz.hipo \
  -o sim_merged_75na.hipo \
  -d AHDC,ATOF \
  -x 1 -s 0 -l 1 -r 1 \
  -ahdcSigBase 261.0 \
  -ahdcShift -114.44860291485088 \
  -atofShift -5832 \
  -seed 20261203 \
  <bg_dir>/bg_23014.hipo
```

### 5.2 High-Current 300 nA / 325 nA Merge

For high-current runs (`300nA_23011`, `325nA_22606`, `325nA_22627`), append the corresponding `bg_extra_args` from `example_high_current_merging.json` (where `-bgPhiRot 1` randomly rotates background events in azimuth and `-ahdcPedShift` adds a baseline shift in ADC; optional innermost-layer space-charge broadening `-ahdcScJitterInnerNs` and overlap-capture / drift delay `-ahdcBgOverlapDropProb`, `-ahdcScDelayBaseNs` are not set in the example JSON):

```bash
<coatjava_dir>/bin/bg-merger \
  -i sim_dgtz.hipo \
  -o sim_merged_300na.hipo \
  -d AHDC,ATOF \
  -x 1 -s 0 -l 1 -r 1 \
  -ahdcSigBase 261.0 \
  -ahdcShift -115.17 \
  -atofShift -5879 \
  -ahdcOccRef 0.125 -ahdcOcc300 0.242 -ahdcHcMaxAlpha 1.6 \
  -ahdcGainSag 0.10,0.12,0.125,0.13,0.135,0.145,0.15,0.16 \
  -ahdcTotDroopNs 19.5 -ahdcTotRollKnee 300.0 -ahdcTotRollPower 2.5 \
  -ahdcScJitterBaseNs 8.0 -ahdcScJitterLayerSlopeNs 1.5 \
  -ahdcHcZsThr 80.0 -ahdcHcZsSig 15.0 -ahdcPileupExtraProb 0.0025 \
  -xAHDCf 1.0 -xATOFf 0.75 \
  -seed 20261203 \
  <bg_dir>/bg_23011.hipo
```

---

## 6. Step 4 — Reconstruction (`recon-util`) & Verification

### 6.1 Reconstruction with Status Masking & Frame Offset

```bash
export CCDB_CONNECTION="sqlite:///<ccdb_sqlite>"

<coatjava_dir>/bin/recon-util \
  -y <recon_yaml>.yml \
  -i sim_merged_75na.hipo \
  -o sim_reco.hipo \
  -- \
  -Xmx6g \
  -Dalert.status.run=23014 \
  -Dalert.status.apply=true \
  -Dahdc.kf.frame.ccdb=true
```

Runtime JVM options:
- `-Dalert.status.apply=false`: disable CCDB status masking (produces output identical to unmasked reconstruction).
- `-Dalert.status.run=<run>`: override the run number used for `/calibration/alert/{ahdc,atof}/status` (or set `statusRun: "<run>"` in YAML engine configuration).
- `-Dahdc.kf.frame.ccdb=false`: revert to legacy torus-sign frame offset (`-67 mm` / `-36 mm`).
- `-Dahdc.kf.frameoffset=<mm>`: explicit numeric override in mm.

### 6.2 Unit Tests & Expected Validation Results

Run the COATJAVA unit tests on the corresponding PR branch:

```bash
# Status map & Kalman-filter row checks (coatjava#1; 4 SQLite tests run when -Dalert.test.ccdb.sqlite is supplied)
mvn -o -pl reconstruction/alert -Dtest=AlertStatusMapTest,RecoBankWriterTest -DskipTests=false test

# Frame offset lookup (coatjava#2; builds its own temporary SQLite CCDB)
mvn -o -pl reconstruction/alert -Dtest=FrameOffsetIntegrationTest -DskipTests=false test

# Background merger (coatjava#3; 26 tests in AlertMergerTest)
mvn -o -pl common-tools/clas-analysis,reconstruction/bg -am -Dtest=AlertMergerTest -DskipTests=false -Dsurefire.failIfNoSpecifiedTests=false test
```

Expected validation outcomes (see `../plots/`):
- **Dead-channel masking**: `0` hits on masked (`0 < status < 5`) AHDC/ATOF channels across runs `23014`, `22981`, and `22772`; `0` ATOF hits in run `22981`; `0/550` differing Kalman-fit tracks on the Run 11 unmasked control.
- **Kalman-fit bank checks**: `0` non-finite or zero-momentum rows written to `AHDC::kftrack`.
- **Vertex & angle alignment (full chain, 2.24 GeV elastic H2)**: forward-detector electron `v_z` residual median `-0.07 mm` (`|median| <= 1.5 mm`), AHDC Kalman-fit proton polar-angle bias median `+0.49 deg` (`|median| <= 1.5 deg`), global-fit momentum response slope `[200, 350) MeV/c` of `0.900` (simulation) vs `0.926` (run 23014 data, `Delta s = -0.027`).
