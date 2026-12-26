# Demonstration Media

Store approved walkthroughs and demonstration recordings here.

## Naming convention
Use `<SUBSYSTEM>-DEMO-<NUMBER>_<YYYY-MM-DD>_rev<REV>.<ext>`.

For every recording include:
- Purpose and scope
- Software/UI version shown
- Whether the display is simulation, hardware-in-the-loop or physical prototype
- Known sample/placeholder data
- Any safety or compliance disclaimer visible in the recording
- Reviewer and date of review

Large video files should be stored using Git LFS (see root `.gitattributes`) or an approved external storage location with a stable link and access policy. Do not commit large raw videos as ordinary Git blobs.

A video walkthrough demonstrates the user interface only. It does not, by itself, prove that backend logic, connected hardware, safety interlocks, sensor readings, calibration, cryptographic signing or IEC conformity work as displayed.
