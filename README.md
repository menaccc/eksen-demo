# Eksen

**From a drawing request to an editable CAD part.**

Eksen is an experimental CAD/CAM project focused on making routine, dimensioned edits faster. The current desktop beta builds on FreeCAD. This repository is a public showcase, not a source release or an installer.

## First demo: revise a flange without redrawing it

Change the main bore from **14 mm to 16 mm**. The 96 × 58 × 6 mm body, two Ø6 mm mounting holes, and 10 × 8 × 2 mm pocket stay the same. Download both STEP exports, open them in your CAD application, and measure the bore to compare.

| Export | Main bore |
| :--- | :--- |
| [Original STEP](./flange-14mm.step) | Ø14 mm |
| [Revised STEP](./flange-16mm.step) | Ø16 mm |

These exports are from a separate geometry prototype that demonstrates a saved dimension change on a synthetic test part. The STEP files contain solid geometry, not the editable Eksen feature history. They are not machining programs. This example is not a benchmark for arbitrary text-to-CAD design or a claim of CNC compatibility.

## Try it on a part of your own

Start a [discussion in Issues](../../issues/new) describing a small part and one edit you usually make by hand. A short description is enough; please do not post customer drawings or other confidential files.
