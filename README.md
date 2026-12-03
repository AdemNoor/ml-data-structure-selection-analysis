# Data-structure selection: analysis supplement

Submission-stage analysis materials for **Runtime Benefits and Limits of Learning Guided Data Structure Selection**, prepared for *SN Computer Science*.

**Authors:** Mahmoud Saed Alkhouli, Shamsa Bader Alhaddad and Khadeeeja Ghulam Bakhsh  
**Affiliation:** Faculty of Mathematics and Data Science, Emirates Aviation University, Dubai, United Arab Emirates  
**Correspondence:** eaus477@eau.ac.ae

## Download and verify

Download **ESM_2.zip** from this repository’s Releases page. The release archive is **77,294,864 bytes** (approximately 73.71 MiB).

SHA-256:

```text
cc946b9cd2920bef3f4aabf7404ec105848d2e7de7cabd9bd74110647ff4d8ea
```

On Windows PowerShell:

```powershell
Get-FileHash .\ESM_2.zip -Algorithm SHA256
```

On Linux:

```sh
sha256sum ESM_2.zip
```

On macOS:

```sh
shasum -a 256 ESM_2.zip
```

Compare the returned digest with the value above. Extract the archive completely, then open a terminal in the `analysis_supplement` directory.

## Reproduce the analyses

Python **3.11 or later** is required. These verification commands use the Python standard library:

```sh
python reproduce/check_results.py --bootstrap --output bootstrap_check_new.json
python reproduce/verify_analysis.py --output analysis_check_new.json
```

Use fresh output names for subsequent runs; existing reports are not overwritten. The first command checks the measured extract containing 93,600 replays, 7,200 job medians, 32 parent effects, twelve ratios and 100,000 frozen bootstrap draws. The second verifies the supplement’s file manifest and recomputes the additional descriptive analyses. Finite floating-point comparisons use absolute and relative tolerances of `1e-12`; the report counts and summarizes tolerated differences.

Neither command retrains models or starts Java. Successful verification establishes consistency of the retained calculations, not independent experimental replication or guaranteed statistical coverage.

The archive’s `README.txt` also documents figure reproduction, the retained Apache Velocity diagnostic, the evidence layout and the scope of each check. Plotting requires NumPy and Matplotlib. Retained diagnostic results do not establish a common Velocity warmup cutoff.

## Included evidence and limitations

The archive contains analysis scripts, the audited measured-replay extract, frozen design and analysis inputs, numerical summaries, plots, selected development records and supporting compatibility and warmup diagnostics. Post hoc descriptive outputs are explicitly identified.

It does **not** contain every original V81 job directory, all trained model weights or every dependency required to rerun the complete experimental collection. It is an analysis-reproduction supplement, not a complete raw-data or experiment-rerun package. Historical machine paths remain in some retained evidence files.

The internal `MANIFEST_SHA256.json` binds the packaged files. Hash matching detects byte changes; it does not independently validate the scientific method. This public release preserves the verified `ESM_2.zip` bytes without editing measurements, scripts, stored results or nested archives.

The archive retains dated packaging statements from before this public release, including statements that no public repository was then asserted. This repository now provides access to that unchanged archive. No permanent DOI is claimed.

## Rights and notices

No new blanket software or data licence is granted by this repository. Existing component licences, copyright statements and third-party notices retained within the archive and nested archives remain applicable. Public access alone does not grant rights beyond those notices or the rights held by the authors. Consult the applicable component terms before redistribution or reuse.

This repository distributes only the approved analysis archive and its descriptive documentation. The authors’ separate private project and manuscript files are not included.
