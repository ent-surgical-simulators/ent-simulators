# Browser-based ENT surgical simulators

Two free surgical training simulators that run in an ordinary web browser, built entirely from open anatomical data.

| Simulator | Open online | File |
| --- | --- | --- |
| Endoscopic sinus surgery | https://ent-surgical-simulators.github.io/ent-simulators/sinus/ | [`sinus/index.html`](sinus/index.html) |
| Temporal bone drilling | https://ent-surgical-simulators.github.io/ent-simulators/temporal-bone/ | [`temporal-bone/index.html`](temporal-bone/index.html) |

**Version 1.5.0** (2 January 2027) adds two advanced exercises to the temporal bone simulator:

- Translabyrinthine dissection of the internal auditory meatus: from a completed labyrinthectomy, skeletonise the IAM, expose the transverse crest and Bill's bar, open the dura with a hook and find the facial nerve with a nerve stimulator. The dura, the facial, cochlear and superior and inferior vestibular nerves, the transverse crest and Bill's bar are modelled from standard anatomy inside the specimen's canal, which is scanned for about 11 mm, so the porus and cerebellopontine angle are not included.
- Lateral temporal bone resection: extend the facial recess, dividing the chorda, remove the incus with a hook, make the superior and inferior cuts, then fracture the anterior wall with an osteotome to deliver the ear canal, drum and malleus en bloc. The osteotome reports any cut that is not yet through.
- Tools for these exercises sit under the exercise goal (T switches between them), and structures can now be removed from the volume during an exercise.

**Version 1.4.0** (2 January 2027) made the facial recess easier to work in on the temporal bone simulator:

- In the facial recess, and only there, the burr tilts as a surgeon tilts the handpiece, up to 40° around the line of sight, to reach the bone under the pointer. It always comes in through the mastoid, never through the ear canal or drum, prefers the surgeon's side of the view and a position the microscope can see, and holds its angle while the pointer is still. The shaft is drawn along the approach. A burr of 3 mm or more in the recess gets a hint that it is too wide.
- Skip to an open facial recess, under the exercise goal, starts the cochleostomy or electrode insertion exercise with the posterior tympanotomy widened, leaving thin bone over the facial nerve and chorda tympani.
- The cochleostomy exercise now opens with a view down the facial recess at the round window and cochleostomy site.

**Version 1.3.0** (2 January 2027) added cochlear implant electrode insertion to the temporal bone simulator:

- A seventh exercise: insert the electrode through the facial recess by the round window, an extended round window or a cochleostomy, with straight lateral wall or precurved arrays (on a stylet, using advance-off-stylet, or in a sheath) of representative published dimensions, under generic names.
- The array slides through the scala tympani traced from the specimen. A cochlear view shows its angular depth and contacts beside a live force trace, and the facial recess limits the insertion angle.
- Scored on trajectory, speed and force, depth and coverage, and trauma (scalar translocation, tip fold-over, modiolar wall contact and buckling), with a report.
- Controls: on a touch screen, one finger aims and holds the lead and a second finger advances it; on a trackpad, drag to aim and scroll with two fingers to advance.

**Version 1.2.0** (2 January 2027) added custom anatomy to both simulators and settled on one realistic look:

- Custom anatomy. Each simulator has a Customise panel: fix any common anatomical variant, leave it on Random to draw it at roughly its published frequency, or load a teaching preset. The settings go into a link, so one exact anatomy can be shared, and each case gets a 1–5 difficulty rating.
  - Sinus: septal deviation (side, size, bow or spur), concha bullosa, frontal sinus size, agger nasi and frontal recess cells, olfactory fossa depth (Keros), a low anterior ethmoid artery, sphenoid pneumatisation, Onodi cell, a protruding or dehiscent carotid or optic nerve, Haller cell and maxillary sinus size, set for each side.
  - Temporal bone: pneumatisation (sclerotic, diploic, pneumatised, hyperpneumatised), Körner's septum, sigmoid sinus 2 or 4 mm forward, tegmen 2 or 4 mm low, a narrow or wide facial recess, tympanic facial nerve dehiscence, a high jugular bulb and bulb dehiscence. The specimen is reshaped around the facial nerve, labyrinth, cochlea, ossicles and ear canal, which never move; the guide, scoring and warnings follow the moved structures.
- One realistic look, matched to surgical video. The Realistic control is removed. Temporal bone: cream cortex, pink drilled bone with bleeding points, pink mucosa in the air cells and coaxial microscope lighting. Sinus: salmon mucosa, fine red vessels and a broad wet sheen.
- Sinus base model: the caudal septum now sits 1.5 mm left of the bony midline and a small low ridge to the right is removed, for easier access on the right.

**Version 1.1.0** (1 January 2027) added realistic rendering to both simulators:

- Temporal bone: lighting with soft shadows, bone colour and surface texture, and tan air-cell walls. Anatomy, drilling, exercises and scoring are unchanged.
- Sinus: deeper red mucosa with a vessel network, wet highlights, darker and redder depths, and brushed-steel instruments. Decongestion is slightly stronger, which opens the meati; instruments and cutting are otherwise unchanged.

**Version 1.0.0** (24 December 2026), the exact version described in the manuscripts below, is kept unchanged in [`v1.0.0/`](v1.0.0/) (online at https://ent-surgical-simulators.github.io/ent-simulators/v1.0.0/) and as the v1.0.0 release. Later versions are in the repository history and releases.

Each simulator is a single self-contained HTML file with its anatomical volume embedded. It runs in any browser with WebGL 2 on a computer or tablet and works offline once loaded: download the file and open it, or use the links above.

## Manuscripts

- Hasan Z. An open, browser-based endoscopic sinus surgery simulator built from a public head CT: development and technical description. In preparation.
- Hasan Z. A free, browser-based temporal bone drilling simulator built from open micro-CT data: development and technical description. In preparation.

## How to cite

> Hasan Z. Browser-based ENT surgical simulators (version 1.5.0) [software]. 2027. Available from: https://github.com/ent-surgical-simulators/ent-simulators

Citation metadata is in [`CITATION.cff`](CITATION.cff).

## Data and credits

- **Sinus simulator.** Visible Human Project additional head images. Courtesy of the U.S. National Library of Medicine; this does not imply endorsement by the NLM. Maxillary sinus volume pairs used by the anatomical variant generator were measured in the NasalSeg dataset (Zhang Y, et al. *Sci Data* 2024; CC BY 4.0).
- **Temporal bone simulator.** OpenEar library (Sieber D, et al. *Sci Data* 2019;6:180297), specimen Zeta, CC BY 4.0.

The anatomical source data remain under their own terms.

## Disclaimer

For education and research only. These simulators are not medical devices, do not give medical advice, and must not be used to plan or guide the treatment of any patient. The anatomy is that of single donors, reshaped to simulate variation, and tissue and instrument behaviour is simplified. Validation studies are planned and will be reported separately.

## Use of artificial intelligence

The code was written by an AI assistant (Claude, Anthropic) under the author's direction. The author specified the surgical requirements, tested the simulators, identified errors and directed corrections, and takes responsibility for the work.

## Licence

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): free for teaching, research and other non-commercial use. For commercial use, please contact the author.

## Contact

Zubair Hasan, Sydney Northwest ENT and Faculty of Medicine and Health, The University of Sydney, NSW, Australia — zhas3802@sydney.edu.au
