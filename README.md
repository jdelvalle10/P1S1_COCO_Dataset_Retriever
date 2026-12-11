# P1S1 Dataset Generator

Step 3 of the Distance-vs-Accuracy experiment: download the COCO 2017 images that meet the protocol's
selection rules, from the terminal.

    python3 -m venv .venv && source .venv/bin/activate
    python3 -m pip install -r requirements.txt     # pinned versions, CPython 3.12
    python3 generate_dataset.py                 # asks for each setting; Enter keeps the default
    python3 generate_dataset.py -n 500 -s 400 -o ~/COCOSubset      # no questions
    python3 generate_dataset.py --help

The full experiment protocol — research questions, the 21 steps, the catalogues, the analysis and the
reproducibility rules — lives in [`protocol_v4.md`](protocol_v4.md). This README documents only the P1S1
script (step 3); the protocol is the single source of truth for everything else.

## Where this script sits in the experiment

P1S1 carries out step 3: it selects the 2,000 originals that the later steps copy, hash and analyse.
Each script reads only the output of the scripts before it (protocol v4.10, 11 December 2026).

![Steps of the experiment](docs/step_diagram.png)

**This repository (P1S1):** protocol step 3. **Other scripts** (P1S2 · P1S2_Copy_Generator, steps 4–7; P1S3 · P1S3_Hash_Distances, steps 8–10; P1S3b · P1S3b_Pinned_Reference, step 9b; P1S4 · P1S4_Analysis_P1_Error_curves, steps 11a, 11b and 12–15; P1S4b · P1S4b_Benign_Transformation_Analysis, steps 11c and 11d; P1S5 · P1S5_Analysis_P2_Hash_Comparison, steps 17, 17b, 19 and 20). Step 4 (grouping for splice donors) is not drawn; it takes no part in any result. Steps 16 (not used) and 18 (dropped in protocol v4.2) are not drawn. Each box names the step by what it does; the script codes are in this list. **Teal:** built and run. **Dashed grey:** not started yet.

## Usage

Settings: number of images (`-n`), minimum short side in px (`-s`), COCO pool (`--split val|train|trainval`;
`val` has 5,000 images and is enough for a few hundred; `train` and `trainval` need the much larger train
annotation file and ask for confirmation unless `-y`), seed (`--seed`), output folder (`-o`, must have no
images yet). The first run downloads the COCO annotation zip (about 250 MB) into `OUT/annotations/`; later
runs reuse it. Ctrl+C cancels cleanly and keeps the images already saved, with their labels.

The protocol's pool is train2017 + val2017:

    python3 generate_dataset.py -n 2000 --split trainval -o ~/COCOProtocol -y

Step 9b of protocol v4 (the pinned reference photograph) reuses this script with one image more, in a new
folder; only the 2,001st image is used, by `P1S3b_Pinned_Reference`:

    python3 generate_dataset.py -n 2001 --split trainval -o ~/DVA_pinned_selection -y

Rules (protocol section 5): short side >= the chosen minimum; at least one non-crowd object whose filled
outline covers 1-20% of the image; EXIF orientation 1; each image once (by COCO id and by pixel content).

Output: `OUT/images/*.jpg` (original bytes, untouched), `OUT/labels/*.txt` (YOLO segmentation),
`OUT/classes.txt`, `OUT/selection_log.csv` (why each image examined was kept or rejected, and its split),
`OUT/images_manifest.csv` (one row per saved image: order, id, split, size, licence id, URL, SHA-256 of the
saved bytes, SHA-1 of the decoded pixels), `OUT/run_metadata.json` (settings, result counts, SHA-256 of the
annotation files, of the output tables and of the two scripts, Python and package versions). The same seed
and settings give the same images.

Exit codes: 0 finished, 1 error or invalid settings, 130 cancelled.

Tests (no network): `python3 -m unittest discover -s tests -v`

Files: `dataset_core.py` (selection and download logic), `generate_dataset.py` (terminal interface),
`tests/test_core.py`, `tests/test_cli.py`.

## Author and license
Author: Jose Luis del Valle (joseluisdelvalle@gmail.com).
Open source under the MIT License; see the `LICENSE` file.
