# MNPS 3.4 anchor index

This index includes byte-for-byte copies of the frozen experimental ds005385 cohort references and a dataset-specific pooled SART reference. The registered preset files remain under `mndm/config/v.3.4/anchors`; the ds005385 copies are for central inventory and do not change preset resolution.

| File | Anchor ID | Reference | SHA-256 | Status |
|---|---|---|---|---|
| `mnps_v3_4_ds005385_ses1_pretask_EyesClosed_20261111_v1.json` | `ds005385_ses1_pretask_EyesClosed_20261111_v1` | ds005385, session 1, pre-task EyesClosed | `79da8c208a6c9240e84cefee7abc9a26c3121d59c1c86bc3324d33172193d1ab` | experimental, unqualified |
| `mnps_v3_4_ds005385_ses1_pretask_EyesOpen_20261111_v1.json` | `ds005385_ses1_pretask_EyesOpen_20261111_v1` | ds005385, session 1, pre-task EyesOpen | `f3bb94310778e91b046fbf77f0540ce860af6a65d4607e1e8593c01f800705b1` | experimental, unqualified |
| `mnps_v3_4_zenodo23592484_sart_pooled_55participant_20261123_v1.json` | `zenodo23592484_sart_pooled_55_common_surface_20261123_v1` | Zenodo 23592484 SART, pooled 55-participant batch reference, common surface | `ecf2b382c046ad00351f7cbe5773468a90c49771625ab92babd1e211ad9250bf` | experimental, transductive, unqualified |

The ds005385 fits and scope are documented in `project/diary/20261112_mnps_v3_4_ds005385_condition_specific_cohort_anchor.md`. Those two references were not fitted on Zenodo 23592484 SART data. Their measurement surface differs from the SART batch, so applying one there is an exploratory transfer and does not establish comparability or qualification.

The Zenodo SART reference was fitted with participant-balanced window weights from 34,325 windows belonging to 55 recordings with source-surface hash `312a94ce7b820d82bb2cdefd70e2fddc1e0c98b94f8b5aa19e8c4412ab88ecb8`. Fit and application overlap, so this is a transductive batch calibration rather than held-out validation or a population norm. P01's distinct source-surface hash is not covered. The full run and its limits are recorded in `project/diary/20261123_mnps_v3_4_zenodo23592484_anchor_followup.md`.
