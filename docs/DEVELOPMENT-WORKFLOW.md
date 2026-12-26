# Development and Configuration Workflow

## Source-of-truth policy
Git is the revision-controlled source for released source files and approved engineering records. The physical prototype must have an as-built baseline identifying its hardware, firmware and software revisions.

## Change lifecycle
Issue/requirement → impact analysis → branch/implementation → review → verification with evidence → merge → baseline/release notes.

## Configuration identifiers
Use consistent IDs for hardware, firmware, host software, test procedures and report schema. Example naming conventions such as `HW-REV-A` or `v0.1.0` are examples only; they are not released revisions.

## Reproducibility
Record compiler/toolchain versions, dependencies and build options. Keep example configuration with dummy values in Git; keep actual credentials and local deployment settings out of Git.

## Release gate
A release should include version, notes, known limitations, hardware/firmware/software revisions, build/deployment instructions, verification summary and unresolved issues. A software release tag does not imply safety approval or standards certification.
