# Reproducing ALERT Simulation & Reconstruction Validation

This directory contains sanitized example calibration decks, CCDB table schemas/examples, and GEMC cards corresponding to the validation plots in `../plots/`. All site-specific filesystem paths have been replaced with generic placeholders (`<clas12Tags_dir>`, `<coatjava_dir>`, `<ccdb_sqlite>`, `<bg_dir>`, etc.).

---

## 1. Prerequisites

1. **Geometry (`clas12Tags`)**: Checkout `fix/alert-ahdc-k3-geometry-overlaps` (commit `1c25d48`), which updates:
   - `geometry_source/alert/ahdc_factory.groovy` (loads `/geometry/alert/ahdc/layer_alignment` and `/geometry/alert/ahdc/wire_alignment`, trims SL2–SL4 subcells to `1.95 mm` radial half-width, orders `G4GenericTrap` XY vertices CCW)
   - `geometry_source/alert/materials.pl` & `ahdc_geometry_java.pl` (`AHDCgas` `0.000501544 g/cm^3` 80:20 He:CO2 by volume; `AHDCclearHe` inner clear-space tube `r = 4.0..27.95 mm`)
   - `experiments/clas12/alert/alert__{geometry,materials,volumes}_{default,rga_fall2018}.txt`
2. **COATJAVA (`coatjava` branches)**:
   - `fix/alert-status-map-and-kf-nan`: CCDB status-map masking (`/calibration/alert/{ahdc,atof}/status`) and finite/non-zero-momentum `AHDC::kftrack` + `KFitter` guards
   - `fix/alert-frame-offset-ccdb`: CCDB `/geometry/alert/frame_offset` lookup in `ALERTEngine` (and `GFitEngineAdapter` on the global-fit stack)
   - `feat/alert-bg-merger-high-current`: `EventMerger` / `ADCTDCMerger` ALERT waveform/TDC background merging and high-current (`300 nA` / `325 nA`) space-charge / gain-sag / ToT-droop / overlap-capture modeling
3. **CCDB SQLite / Server**: Standard CLAS12 CCDB populated with the optional ALERT tables below for target runs.

---

## 2. Optional CCDB Tables Registration

### 2.1 Channel Status Maps (`alert_ahdc_status_schema_and_23014_example.tsv`, `alert_atof_status_schema_and_23014_example.tsv`)

Status code convention (`0 < status < 5` hits are filtered out in `HitReader` / `HitFinder`):
- `0`: live / nominal channel
- `1..4`: dead / masked channel (dropped prior to clustering and ATOF bar pairing)
- `5`: weak / noisy channel (kept in reconstruction)

Example CCDB registration using the included Run 23014 example files:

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

Leave `run 11` (standard MC) unmasked (`status = 0` for all channels) or absent to preserve exact unmasked baseline parity.

### 2.2 Frame Offset Table (`/geometry/alert/frame_offset`)

`ALERTEngine` reads `/geometry/alert/frame_offset` (`nRows=1`, `nColumns=6`: `sector int, layer int, component int, dx double, dy double, dz double`, in mm; falls back to legacy `(torus > 0) ? -67.0 : -36.0` mm when absent).

For RG-L 2.24 GeV FD-aligned replay (`fd85`, `dz = -40.5271 mm`):

```bash
cat > frame_offset_rgl.txt <<'EOF'
0	0	0	0.0684	0.9016	-40.5271
EOF

ccdb mktbl /geometry/alert/frame_offset -r 1 sector=int layer=int component=int dx=double dy=double dz=double
ccdb add /geometry/alert/frame_offset -v default -r 21284-23065 frame_offset_rgl.txt
```

---

## 3. Step 1 — GEMC Simulation (`clas12Tags`)

Run GEMC 6.1+ from inside `<clas12Tags_dir>` (or with `CLAS12_GEOMETRY_DIR=<clas12Tags_dir>`) using `rgl_spring2025_H2_k3_aligned_example.gcard` and a LUND input file (`<lund_input>.lund`):

```bash
cd <clas12Tags_dir>
gemc \
  <configs_dir>/rgl_spring2025_H2_k3_aligned_example.gcard \
  -USE_GUI=0 \
  -N=2500 \
  -INPUT_GEN_FILE="LUND, <lund_input>.lund" \
  -OUTPUT="hipo, sim_gemc.hipo"
```

### Geometry Overlap & CCW Trap Verification

To verify zero AHDC Geant4 volume overlaps (`gemc_overlaps_ahdc == 0`):

```bash
gemc \
  <configs_dir>/rgl_spring2025_H2_k3_aligned_example.gcard \
  -USE_GUI=0 -N=10 -CHECK_OVERLAPS=1 \
  -OUTPUT="hipo, overlap_check.hipo" | tee overlap_check.log

grep -E "Overlap is detected.*(superlayer|ahdc_cell|ahdc_mother)" overlap_check.log
```

---

## 4. Step 2 — Realistic AHDC + ATOF Digitization (`calib_ahdc_v2_example.json`, `calib_atof_v2_example.json`)

The `pid_v2` / S5 digitization stage takes `sim_gemc.hipo` (`MC::True` + `AHDC::adc`/`ATOF::tdc`) and generates:
- **AHDC** (`calib_ahdc_v2_example.json`): CR-(RC)^n `gamma` DREAM pulse model (`t0 = -115.38 ns`, `tau = 125.41 ns`, `n = 2.157`, `48 ns` sampling, `8 ns` fine-timestamp bins, `L42/L51` coherent common-mode noise `27.78 / 41.08 ADC`, zero-suppression & gain calibration per layer, `dead_wires`/`weak_wires` from status map).
- **ATOF** (`calib_atof_v2_example.json`): Birks-quenched (`kB = 0.025 cm/MeV`) 720-channel empirical-Bayes ToT/efficiency model, near-SiPM collapse roll-off, per-end TDC survival, wedge saturation, and `z`/`phi`/late-echo crosstalk.

Outputs an intermediate digitized signal HIPO (`sim_dgtz.hipo`) ready for background merging.

---

## 5. Step 3 — Background Merging (`bg-merger` / `calib_hc_merge_example.json`)

### 5.1 Nominal 75 nA Merge (Run 23014)

Using the parameters in `calib_hc_merge_example.json` (`regimes.75nA_23014`):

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

### 5.2 High-Current 300 nA / 325 nA Merge (`calib_hc_merge_example.json`)

For high-current runs (`300nA_23011`, `325nA_22606`, `325nA_22627`), append the `bg_extra_args` from `calib_hc_merge_example.json` (plus optional L11 inner space-charge broadening `-ahdcScJitterInnerNs` and overlap-capture / drift delay `-ahdcBgOverlapDropProb`, `-ahdcScDelayBaseNs`):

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
  -Dahdc.simcuts=true \
  -Dalert.status.run=23014 \
  -Dalert.status.apply=true \
  -Dahdc.kf.frame.ccdb=true
```

Useful JVM overrides:
- `-Dalert.status.apply=false`: disable CCDB status masking while preserving byte-identical unmasked output.
- `-Dalert.status.run=<run>`: override the run number used for `/calibration/alert/{ahdc,atof}/status` (or set `statusRun: "<run>"` in YAML engine configuration).
- `-Dahdc.kf.frame.ccdb=false`: revert to legacy torus-sign frame offset (`-67 mm` / `-36 mm`).
- `-Dahdc.kf.frameoffset=<mm>`: explicit numeric override in mm.

### 6.2 Unit Tests & Validation Checks

Run the COATJAVA unit tests for each topic branch:

```bash
# Background merger (26 tests in AlertMergerTest)
mvn -o -pl common-tools/clas-analysis -Dtest=AlertMergerTest -DskipTests=false test

# Status map, KF NaN filtering, and frame offset tests
mvn -o -pl reconstruction/alert -Dtest=AlertStatusMapTest,RecoBankWriterTest,FrameOffsetIntegrationTest -DskipTests=false test
```

Expected parity outcomes on validation runs:
- **Status masking**: `0` hits on masked (`0 < status < 5`) AHDC/ATOF channels across runs `23014`, `22981`, and `22772`; `0` ATOF hits in run `22981`; exact `0/550` track difference on Run 11 unmasked control.
- **KF row hygiene**: `0` non-finite or zero-momentum rows written to `AHDC::kftrack`.
- **P2 vertex & angle closure**: FD `dvz,e` median `-0.07 mm` (`<= 1.5 mm`), KF `dtheta` median `+0.49 deg` (`<= 1.5 deg`), GF slope `[200, 350)` `0.900` MC vs `0.926` Data (`Delta s = -0.027`).
