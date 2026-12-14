Most tools in this library load files they don't contain themselves: model weights, and for some models code from the model's repository. The tool description lists these files under Resources, together with the date their state was recorded.

## What the date means

At that date, the listed version was what the source provided: for Hugging Face and GitHub the commit given in the description, for direct downloads the file with the given checksum. The tool always loads exactly this version, even if the source has published a newer one since. Before every use, the file is checked against its SHA-256 checksum. A file that doesn't match is deleted and the tool stops with an error.

## What it doesn't mean

The date is not a review, a test or an endorsement of the model or its results. We record which version is used. We don't vouch for its quality, accuracy or suitability. The resources are published by their authors under their own licenses and terms, which are linked in the description.

## Why

Results should be traceable. Anyone who knows which version of the tool produced a result can find out which model files were used, check that they got the same files, and cite them, for example in the methods section of a paper or a report. The checksums also protect against corrupted downloads and against files that change unnoticed at the source.

This is traceability, not reproducibility: the same files don't guarantee identical results, which can also depend on hardware, drivers and library versions.

## How it is kept up to date

An automated check looks at all sources once a week. If one has changed, it proposes an update, which is reviewed and merged like any other change. Each release lists the state of all resources in its release notes. If a source removes the recorded version, the tool fails with a checksum or download error until the next update.