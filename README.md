<h1 align="center">Mark Bad Channels and Segments in Raw MEG/EEG Data</h1>

<p align="center">
  Marks bad channels and bad time segments in raw MEG/EEG data with MNE-Python, from a channel list, a BIDS channels.tsv and annotation lines, and outputs the updated raw .fif with a PSD plot.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.743"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.743-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Marks bad channels and bad time segments in raw MEG/EEG data with MNE-Python, from a channel list, a BIDS channels.tsv and annotation lines, and outputs the updated raw .fif with a PSD plot.**

Reads the raw data with `mne.io.read_raw_fif`, adds channels to `raw.info['bads']` from the `bads` parameter and from the rows of a channels.tsv whose status is `bad`, and, if `annotations` is given, builds an `mne.Annotations` object from `onset, duration, description[, channels]` lines and applies it with `raw.set_annotations()`. The raw data are saved with `raw.save`, a PSD plot (bad channels excluded) is drawn, and a `product.json` summarises the marked channels and annotations. Use it to record manual quality-control decisions: the marked channels are listed in `raw.info['bads']`, and MNE treats annotations whose description starts with `bad` as bad segments (other descriptions are saved but not treated as bad). `reset_bads` clears the bad channels already in the file first.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meg/fif-override` (optional) |
| **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 20 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.743](https://doi.org/10.25663/brainlife.app.743) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data in MNE raw .fif format. |
| `channels` | `neuro/meg/fif-override` | no | channels.tsv file (at least 2 columns: `name` and `status`). Channels with status `bad` are added to the bad channels. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `bads_marked`) | Raw data with the marked bad channels and annotations (`raw.fif`). |
| `out_figs` | `generic/image/png` | Power spectral density plot with bad channels excluded (`psd.png`). |

<details>
<summary><b>Parameters</b> (3)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `bads` | string | required | Comma-separated list of channels to mark as bad. Blank: no channel is added. The key must be present in `config.json`. |
| `annotations` | string | `""` | Annotated time segments, one per line, described by their start, duration, description, and optionally the channels they apply to (all channels if omitted). Descriptions starting with `bad` mark bad segments in MNE. Blank: annotations are left unchanged. |
| `reset_bads` | boolean | `false` | Reset bad channels before adding the new ones specified here. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.743](https://doi.org/10.25663/brainlife.app.743), choose the raw data (`neuro/meeg/mne/raw`) from your project as the `raw` input, optionally add a channels.tsv (`neuro/meg/fif-override`) as the `channels` input, set `bads`, `annotations` and `reset_bads`, and press **Execute**. The marked data are saved to your project as `neuro/meeg/mne/raw` (tag `bads_marked`).

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/mark-bad-raw.git
   cd mark-bad-raw
   ```

2. Create `config.json` with the path to your raw data and the parameters (`channels` is optional and can be left out; keep the `bads` key, but it can be `""`):

   ```json
   {
       "raw": "/path/to/sub-01_task-example_raw.fif",
       "channels": "/path/to/sub-01_task-example_channels.tsv",
       "bads": "MEG2423,MEG2422",
       "annotations": "2, 2, bad_segment",
       "reset_bads": false
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

## Configuration Parameters

Besides the required input `raw` and the optional input `channels` (see Inputs above), `config.json` holds three parameters.

| key | type | default | description |
|---|---|---|---|
| `bads` | string | required | Comma-separated list of channel names to mark as bad (e.g., `"MEG2423,MEG2422,EEG001"`). Names not present in the data are ignored. Blank: no channel is added. The key must be present in `config.json`. |
| `annotations` | string | `""` | Annotated time segments, multiline, one per line: `onset, duration, description[, channels]`. If `channels` is omitted the annotation applies to all channels. MNE treats descriptions starting with `bad` (case-insensitive) as bad segments; other descriptions are kept as plain annotations. Blank: annotations are left unchanged. |
| `reset_bads` | boolean | `false` | If `true`, clears any bad channels already marked in the input file before adding the new ones from `bads`/`channels`. |

Example `annotations` value:
```
2, 2, bad_segment
5, 2, bad_movement, MEG2121, MEG2122
```

## Local Testing

```bash
# Edit config.json to point "raw" (and optionally "channels") at your own files, then, with MNE,
# pandas and matplotlib available in your Python environment:
python main.py
```

## Technical Details

- **Bad channels**: names from `bads` (split on `,`, stripped of surrounding spaces) and channels.tsv rows whose `status` is `bad` (case-insensitive) are added to `raw.info['bads']` if they are present in the data, with duplicates removed. With `reset_bads` set, the existing bad channels are cleared first.
- **Annotations**: each line of `annotations` is split on `,`, `;` or `-` into `onset, duration, description[, channels...]` and assembled into a single `mne.Annotations` object; the description is stored as given. MNE-Python only treats descriptions starting with `bad` (case-insensitive) as bad segments, so use e.g. `bad_movement` for segments to be excluded. It is applied with `raw.set_annotations()`, which replaces any annotations already present in the input file. A channel named in an annotation that is not in the data raises an error.
- **Preload**: the data are opened without preloading and written with `raw.save` to `out_dir/raw.fif`.
- **Outputs**: the PSD plot is drawn with `raw.compute_psd().plot(exclude='bads')` and saved to `out_figs/psd.png`; `product.json` lists the raw info, the marked bad channels, the number of annotations and the PSD plot.

## Limitations

- Because `-` is also a separator, descriptions or channel names containing a hyphen are split apart.
- Annotation lines with fewer than three fields are skipped without a message.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Mark Bad Channels and Segments in Raw MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.743](https://doi.org/10.25663/brainlife.app.743)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
