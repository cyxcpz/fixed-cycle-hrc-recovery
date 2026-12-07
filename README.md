# Fixed-cycle recovery planning for human–robot collaborative two-sided assembly lines

Data, solver implementations, experiment plans, raw run records and analyses accompanying the manuscript by Pengzhan Chen, Yinliang Chen and Liming Lao.

## Download

Download **ESM_2.zip through ESM_6.zip** from the [v1.0.0 release](https://github.com/cyxcpz/fixed-cycle-hrc-recovery/releases/tag/v1.0.0). These are the computational Online Resources 2–6; Online Resource 1 is the separately supplied manuscript supplement.

| Asset | Contents |
|---|---|
| ESM_2.zip | Primary/closing experiments, inputs, code and environment records |
| ESM_3.zip | Earlier control batches and supporting records |
| ESM_4.zip | Further controls and analysis records |
| ESM_5.zip | Batch 4 and serial-ladder controls |
| ESM_6.zip | Batch 5, quiet-node 5 s rerun and stage-timing diagnostic |

For ESM_2–5, extract each ZIP into its **own directory**, then run its root `python verify_package.py`. These assets preserve the previous anonymized releases byte-for-byte. For ESM_6, run `python ESM_6/verify_release.py` and read its README for environment, analyses, historical/current separation and reproduction commands. [ARCHIVE_GUIDE.md](ARCHIVE_GUIDE.md) reproduces that guide.

The release includes original solver code within the archives. This repository does not present the research scripts as a general production scheduling library. Recorded timings depend on hardware and load; integrity verification does not rerun experiments.

## Scope

The model concerns fixed-cycle scenario analysis under explicit auxiliary-work transfer assumptions. It has not been validated on an operating production line. Partial frontiers and unresolved cases are retained. The stage-timing diagnostic is explanatory, not a new confirmatory experiment. No new experiments were performed for packaging this release.

## Attribution and availability

Funding: National Natural Science Foundation of China, Grant No. 62163014. The authors declared no competing interests relevant to the article.

Third-party data and software retain their original licenses and attribution in the archives. Public availability alone does not grant an additional license to the authors' original code or data; no additional license is assigned in this release unless a separate LICENSE file explicitly provides one. No journal acceptance or publication DOI is claimed.
