# PopBio Studio — Architecture, Modules & Validation

**Version**: `1.2.0`  
**Repository**: `crvscience-popbio-studio`

## Source Modules (`src/`)
- `src/haplotype_network.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/model.rs`
- `src/popgen_alignment.rs`
- `src/popgen_skyline.rs`
- `src/rng.rs`
- `src/sim_invertebrates.rs`
- `src/sim_landscapes_matrices.rs`
- `src/sim_microbiology.rs`
- `src/sim_theoretical.rs`
- `src/sim_vertebrates.rs`
- `src/workset.rs`

## Test Suites (`tests/`)
- `tests/popbio_integration.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/popbio-studio-adaptive-landscapes-skyline.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
