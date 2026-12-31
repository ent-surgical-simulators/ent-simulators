# Browser-based ENT surgical simulators

Two free surgical training simulators that run in an ordinary web browser, built entirely from open anatomical data.

| Simulator | Open online | File |
| --- | --- | --- |
| Endoscopic sinus surgery | https://ent-surgical-simulators.github.io/ent-simulators/sinus/ | [`sinus/index.html`](sinus/index.html) |
| Temporal bone drilling | https://ent-surgical-simulators.github.io/ent-simulators/temporal-bone/ | [`temporal-bone/index.html`](temporal-bone/index.html) |

**Version 1.1.0** (1 January 2027) adds realistic rendering to both simulators, on by default and switchable off with the Realistic control:

- Temporal bone: lighting with soft shadows, bone colour and surface texture, and tan air-cell walls. Anatomy, drilling, exercises and scoring are unchanged.
- Sinus: deeper red mucosa with a vessel network, wet highlights, darker and redder depths, and brushed-steel instruments. Decongestion is slightly stronger, which opens the meati; instruments and cutting are otherwise unchanged.

**Version 1.0.0** (24 December 2026), the exact version described in the manuscripts below, is kept unchanged in [`v1.0.0/`](v1.0.0/) (online at https://ent-surgical-simulators.github.io/ent-simulators/v1.0.0/) and as the v1.0.0 release.

Each simulator is a single self-contained HTML file with its anatomical volume embedded. It runs in any browser with WebGL 2 on a computer or tablet and works offline once loaded: download the file and open it, or use the links above.

## Manuscripts

- Hasan Z. An open, browser-based endoscopic sinus surgery simulator built from a public head CT: development and technical description. In preparation.
- Hasan Z. A free, browser-based temporal bone drilling simulator built from open micro-CT data: development and technical description. In preparation.

## How to cite

> Hasan Z. Browser-based ENT surgical simulators (version 1.1.0) [software]. 2027. Available from: https://github.com/ent-surgical-simulators/ent-simulators

Citation metadata is in [`CITATION.cff`](CITATION.cff).

## Data and credits

- **Sinus simulator.** Visible Human Project additional head images. Courtesy of the U.S. National Library of Medicine; this does not imply endorsement by the NLM. Maxillary sinus volume pairs used by the anatomical variant generator were measured in the NasalSeg dataset (Zhang Y, et al. *Sci Data* 2024; CC BY 4.0).
- **Temporal bone simulator.** OpenEar library (Sieber D, et al. *Sci Data* 2019;6:180297), specimen Zeta, CC BY 4.0.

The anatomical source data remain under their own terms.

## Disclaimer

For education and research only. These simulators are not medical devices, do not give medical advice, and must not be used to plan or guide the treatment of any patient. The anatomy is that of single donors with simulated variation, and tissue and instrument behaviour is simplified. Validation studies are planned and will be reported separately.

## Use of artificial intelligence

The code was written by an AI assistant (Claude, Anthropic) under the author's direction. The author specified the surgical requirements, tested the simulators, identified errors and directed corrections, and takes responsibility for the work.

## Licence

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): free for teaching, research and other non-commercial use. For commercial use, please contact the author.

## Contact

Zubair Hasan, Sydney Northwest ENT and Faculty of Medicine and Health, The University of Sydney, NSW, Australia — zhas3802@sydney.edu.au
