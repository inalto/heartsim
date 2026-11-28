# Changelog

All notable changes to heartsim are documented here. Format: Keep a Changelog; versioning: SemVer.

## [Unreleased]

## [0.27.1] — 2026-11-28

### Fixed
- A `.hs` case file has the same bytes on Windows as on Linux and macOS: it, a library `index.ron` and a saved rhythm are
  written with LF line ends, and the zip headers always name Unix as the system that made the file. 0.27.0 on Windows wrote
  CR LF and "made by DOS", so the same case had another SHA-256 there; such files stay valid and open everywhere.

## [0.27.0] — 2026-11-28

### Added
- A wiki page for the `.hs` patient case file (`docs/wiki/Case-file-format.md`): the format for teachers and library
  hosts, with every field, the limits, online libraries, the command line and a worked example checked with the CLI.
- Online case libraries (brief B43): the Cases page's **Online** section lists the cases of a library on the web and imports
  one into My cases with a click, on the desktop and in the browser. A library is plain static files, `index.ron` (documented
  in the "Libraries" chapter of `docs/case-file.md`) and one `.hs` per case, so anyone can host one; a **Library address**
  field (kept in the settings; https only, or `http://localhost` for testing) picks another library than heartsim's own. The
  index is read strictly (256 KiB, 500 entries, bounded strings, bad entries dropped and counted, a newer version refused);
  a download must have the listed size and SHA-256, pass the same reader as a file from disk and hold the listed case; a
  different file under an id already in My cases is offered as an update, never replaced silently. One request at a time with
  Cancel, nothing requested at start. Desktop: `ureq` (new feature `online-cases`, on by default). Browser: `fetch` with an
  `AbortController`, default library `../cases/`. `cargo xtask case-library` writes the official library deterministically
  and the Pages workflow publishes it at `https://inalto.github.io/heartsim/cases/`. Strings in English, Italian, German,
  French and Spanish. Never run against a real server or in a real browser (see the known issues).
- A case editor on the Cases page (brief B42): **New case** and **Edit a copy** (on every card) open a form for the file
  details, the stages (add, duplicate, delete, move), the vignette with a live preview, the actions as one RON row each
  (helpers for Load rhythm, Show panel, Select lead, Wait and an example of every other kind), and the questions (three to
  five choices, a radio for the right one, an explanation). A problems panel stays in view: the rules of the case file and
  an action row that does not parse stop **Save as…**; the editorial rules are advice. **Try it** plays the draft from the
  selected stage in the normal reader. A rhythm from another case file or added in the session is offered for bundling into
  the file. The draft is kept for the session and the page says "not saved" while it has unsaved changes (the program does not
  ask before it closes). Strings in English, Italian, German, French and Spanish. Not seen on a real screen (see the known issues).
- Patient cases get their own page, **Cases**, in the Learn group after Tutorials (brief B41; no number key, so no shortcut
  moved). It lists the built-in cases, **My cases** and the online library (B43); each card shows the counts, the best
  score of the session, and for a file its authors, licence and origin, with Start, Save as… and (for My cases) Remove. The
  Tutorials page no longer lists the cases and links to the new page.
- Case files, `name.hs` (brief B41): a case and the rhythms it needs in one zip, documented in `docs/case-file.md`. A new pure
  crate, `heartsim-casefile`, reads them strictly (2 MiB per file, 16 entries, 1 MiB per entry and 4 MiB in all counted while
  inflating, only the documented names, no encryption, a newer version refused with a message) and writes them
  deterministically, so a SHA-256 identifies a file. Open a file with **Open case file…** or by dropping it on the window, on
  the desktop and in the browser (file picker, download; `rfd` 0.17 on both); save any case, built-in ones as templates, with
  **Save as…**. My cases stay in `<user data dir>/cases/` on the desktop and in the browser's storage (at most 1 MiB). A
  case's bundled rhythms join the rhythm picker under *From cases* for the session and never enter a quiz. The dialogs and
  the browser picker were not seen on a real screen or in a real browser (see the known issues).
- `heartsim-cli case pack | unpack | check` for case files; `validate-cases` is unchanged.
- Caliper handles, pointer shapes and a zoom for the interval drill (brief B39). Every caliper line now has a tab at the top
  and at the bottom of the strip and a pair has a grip on its read-out bar; lines and tabs are easy to grab (6 points
  either side of a line, at least 24 x 24 points on a tab, 44 x 44 under a finger) and the pointer shows resize arrows,
  an open hand over the grip and a closed hand while a pair moves. Two fingers on a strip no longer drag a line or scrub.
  `[` and `]` select the previous and the next line. The interval drill's strip zooms from 25 to 400 mm/s (buttons,
  Ctrl/⌘ + wheel, the wheel, a pinch, `+` `-` `0`), pans along the recording (a drag, a horizontal wheel, a position bar),
  says the scale in words and keeps the calipers on their samples; a new question resets both. Not seen on a real screen
  (see the known issues).
- Pinch zoom in every 3-D view, on a touch screen and on a laptop trackpad (brief B38); the mouse wheel zooms as before, and
  two fingers no longer rotate the heart or drag an electrode or a probe handle.
- Time zoom of the ECG strips: the wheel over a strip, Ctrl/⌘ + wheel and a pinch change the paper speed the strip is drawn at
  (6.25 to 400 mm/s), keeping the sample under the pointer while paused. The *Paper speed* box shows the speed in use and gains
  *Reset zoom*; choosing a speed resets it. Exports and the interval drill keep the chosen speed. Not seen on a real touch
  screen or trackpad (see the known issues).
- Six new patient cases (brief B44), nine in all: a regular wide-complex tachycardia, an anterior infarct with ventricular
  fibrillation and defibrillation, acquired long QT with torsades, atrial flutter with 2:1 conduction, a pacemaker that
  fails, and pericarditis against infarction (`assets/cases/case_*.ron`, English only). Where the simulator cannot show a step
  the text tells it. No clinician has reviewed them; the statements to check are listed in the known issues.
- `heartsim-cli validate-cases` also checks that the right answer is not in the same place in more than half of a case's
  questions (the three first cases are exempt). The patient cases are listed in the user book's *Patient cases* page.

### Fixed
- In the rhythm quiz the trace sometimes did not start at the left of the strip (brief B40). The quiz drew its finished
  recording with the live strips' window, which puts the newest sample at the right edge, so on a strip wider than the
  10 s recording (a wide window, or 12.5 mm/s) the left part stayed empty. A recording is now drawn like a printout, its
  first sample at the left edge, in the two-lead strip and in the 12-lead layout; the interval drill had the same fault on
  very wide windows and is fixed too. The quiz now records 50 s instead of 10 s, so a slow paper speed fills a wide
  strip; the first 10 s are unchanged. The live strips are as before.

### Changed
- At start-up the 3-D heart shows the four valve layers (*Tricuspid valve*, *Mitral valve*, *Aortic valve*, *Pulmonary valve*)
  and hides *Valve planes* and the torso (brief B37). Existing installations get the valve layers switched on once, when they
  first run this version; after that the stored choice is kept.
- The new-release bar stands out: an accent-tinted band with the version in bold and *Update now…* as the accent button.
- The page tabs of the top bar have more padding (10 × 6 points instead of 8 × 4).

## [0.26.0] — 2026-11-26

### Added
- Designed mitral, aortic and pulmonary valves in the 3-D heart (brief B36): *Mitral valve*, *Aortic valve* and *Pulmonary valve*
  layers (Italian *Valvola mitrale*, *Valvola aortica*, *Valvola polmonare*) in *Anatomy and camera*, off by default and saved
  with the preferences. Each is generated by rule from published dimensions on this heart's valve rings, not taken from any model,
  and no clinician has reviewed it. When shown, it replaces that valve's flat disc; it opens and shuts on the valve schedule and
  follows the wall motion. The designed valves are heartsim's own (MIT OR Apache-2.0).
- Anatomy pack files `valve_mitral.bin`, `valve_aortic.bin` and `valve_pulmonary.bin` (`HSAV` format, pack format 4).
- `cargo xtask bake-valve` gains `--valves tricuspid,mitral,aortic,pulmonary` (default: all four).
- The research note `docs/research/designed-valve-leaflets.md`: every source and every designed value.
- User page section *The mitral, aortic and pulmonary valve layers* (in *The beating heart*), and known-issues entries for the
  designed valves and the pulmonary trunk.

### Changed
- The Echo page's mitral, aortic and pulmonary leaflets (image and cross-section) are now these meshes, 1.6 mm (mitral) and 1.0 mm
  (semilunar) thick, whether or not the 3-D layers are shown. A pack without the valve files still draws the designed cones. No
  existing echo measurement target changed. Measured cost of the slice and the M-mode column: about +2 % to +19 % against the cones
  from run to run on a noisy machine; the speed is not confirmed.
- The default anatomy pack continues the pulmonary trunk 20 mm beyond the dataset's end, as a designed straight tube, so the
  pulmonary cusps have room. The pulmonary artery lumen goes from 3.6 mL to 11.8 mL. The RV outflow echo view's stored pose moved
  slightly.
- Default anatomy pack files changed: `labels_heart.bin`, `labels_thorax.bin` and `mesh_pulmonary_artery.glb`. Pack format stays 4;
  `valve_tricuspid.bin` is byte-identical to 0.25.0.
- Preferences gain the three new valve layer switches. A 0.25.0 settings file still loads.
- The echo's lung edge in front of the heart (the parasternal notch) is measured from the heart proper: the pulmonary trunk and
  its pericardium above the heart's top are left out, so the suprasternal window is as it was.
- The asset rule: since 2026-11-26 CC BY-NC and CC BY-NC-SA assets may ship if marked non-commercial; none ships in this release.

### Fixed
- The plug that closed the pulmonary stub in the echo's heart label volume no longer cuts a sliver of pulmonary wall out of the
  aortic lumen (aortic lumen 26.2 mL to 26.4 mL).

## [0.25.0] — 2026-11-26

### Added
- A measured tricuspid valve in the 3-D heart (brief B35): a *Tricuspid valve* layer (Italian *Valvola tricuspide*) in *Anatomy
  and camera*, off by default and saved with the preferences. It shows three leaflets and their chordae from one donor valve, Texas
  TriValve 1.1 (CC BY 4.0, Mathur et al. 2022), fitted to the pack heart's tricuspid ring. When shown it replaces the flat
  tricuspid disc, and the tricuspid closure flash is on the leaflets. It follows the wall motion and opens and shuts on the valve
  schedule. It is one donor's valve on another heart, for education only, and no clinician has reviewed it.
- Anatomy pack format 4 (brief B35): optional `valve_<name>.bin` files in the `HSAV` version 1 format, listed in the manifest's
  `valves`. The default pack gains `valve_tricuspid.bin` (155,832 bytes; 2,012 vertices, 3,000 leaflet triangles, 988 chordae
  segments, 7 keyframes). Format 3 packs still load and draw as before, without a valve.
- `cargo xtask bake-valve` adds a valve to an existing pack and leaves every other pack file byte-identical. `cargo xtask
  bake-anatomy` now bakes the valve too; `--no-valve` skips it.
- A credits line in the About window naming the three open data sources.
- The research note `docs/research/tricuspid-valve-source.md`: the source, its commit, the licence check, the rejected candidates
  and the fit numbers.
- User page section *The tricuspid valve layer* (in *The beating heart*), and known-issues entries for the valve.

### Changed
- The Echo page's tricuspid leaflets (image and cross-section) are the measured mesh, 1.6 mm thick, when the pack has the valve,
  whether or not the 3-D layer is shown. The mitral, aortic and pulmonary valves keep the designed cones. Measured cost of the
  slice: +3.7 % (8.32 ms against 8.02 ms on the development machine).
- `xtask` gains `lzma-rust2` 0.23 (Apache-2.0, pure Rust) to read the donor's LZMA-compressed frames. It is an xtask-only
  dependency; no shipped crate gains one.

### Fixed
- The xtask MD5 gave wrong digests for inputs whose length modulo 64 is 56 to 63. This affected only the bake's checksum check.

## [0.24.0] — 2026-11-25

### Added
- The Echo page (brief B31, echo simulator phase 2), in the Explore group after Heart Vector. A transthoracic probe is put on
  the figure from four windows (parasternal, apical, subcostal, suprasternal), then slid, tilted, rocked and rotated by drag,
  handles, sliders or keys; depth and sector are adjustable. The sector is drawn in the 3-D heart, with an optional cut at the
  image plane. A coloured anatomical cross-section, not an ultrasound image, shows the tissues along the plane with a legend, a
  depth scale in centimetres, a hover read-out and "No contact" where the beam misses the skin. Hidden areas behind rib or lung
  are dimmed and hatched. Valve leaflets, papillary muscles, the moderator band, the pericardium and the lung-edge retraction
  are designed and labelled as such.
- Anatomy pack format 3: two label volumes, `labels_heart.bin` (1 mm, the heart) and `labels_thorax.bin` (2 mm, the thorax), with
  the tissue labels in `docs/anatomy-pack.md`. A version-2 pack is refused with a message to re-bake it.
- User page *The Echo page: probe and cross-section*, and a known-issues entry.
- The grey simulated image on the Echo page (brief B32, echo simulator phase 3). The right panel shows a grey sector by default,
  with a display switch: *Image*, *Anatomy* (the B31 cross-section) and *Both* (the colours over the grey image, with the legend).
  The image comes from a simple line model: two-way attenuation, reflection and transmission at tissue boundaries, incidence
  weighting, bone shadow, lung reflection with designed reverberation, enhancement behind blood, speckle that moves with the
  tissue, a point-spread blur, time-gain compensation and log compression. It is labelled as a simulated image from a simple
  model, not a recording, and nothing was compared with a real echocardiogram.
- Image settings: frequency (2–5 MHz), gain (±30 dB), dynamic range (30–90 dB), focus (with an F marker on the depth scale), an
  automatic time-gain compensation with eight sliders, and a reset that also restores depth and sector (English and Italian).
- The acoustic table `assets/echo/acoustic.ron` (format version 1): one row per tissue, with the impedance, attenuation,
  backscatter, scatterer density, mean, spread and specularity, each marked read, unverified or designed.
- User page *The Echo page: probe, cross-section and simulated image*, with a *Reading the image* section; known-issues entries for
  the image; a developer note in `docs/ARCHITECTURE.md` (section 4.6).
- The standard views on the Echo page (brief B33, echo simulator phase 4), in a *Standard views* card with two modes. *Practise*
  asks for a view and scores the probe from 0 to 100 %, gives one hint in words, ticks a checklist of what the view must show,
  animates the probe to the reference pose with *Show me* (instant with Reduced motion), and can show a ghost of the target plane
  in the 3-D heart and name the structures on the image. A view is found at a score of 80 % held for one second. *Self-test*
  asks the shipped views without hints, ghost, checklist or labels, times each one and shows a summary; it has no pass mark, and
  its progress is saved like the other quizzes.
- Thirteen of the fifteen standard views are shipped, with their pages in Mitchell et al. 2019 (doi:10.1016/j.echo.2018.06.004).
  The targets are computed from the pack's landmarks. Two views are not reachable in this model: the subcostal inferior vena cava
  (the pack's vein is too short) and the suprasternal arch (best score 35 %). Tolerances, the marker rules the guideline does not
  give, and the hint wording are designed and not reviewed by a sonographer; the user page *Standard views* lists them.
- `heartsim-cli echo views` prints each view's status, score, hidden share, reference pose and guideline pages.
- Tutorial *Echo: the standard views* (16 pages, English): windows and probe movements, then the views in guideline order, each
  page with a "view found" check (the new `view_check` page field). The tutorial actions `ProbeAtWindow`, `ProbeAtView` and
  `SetEchoView` and the Echo panel are new.
- User page *Standard views: find the view with the probe*, a known-issues subsection on the standard views, and four screenshots
  (three views, and the self-test, which is scripted: its scores and times are not real).
- *Settings → Faster M-mode trace (echo)*, off by default: the M-mode trace takes a column every 50 ms instead of every 25 ms, at half
  the cost, for computers that cannot keep the full trace in real time. The columns are the full trace's own; a time read from the
  trace is then good to 50 ms, and the M-mode panel says so. A caliper reference or a snap on a column that was not taken now reads
  the column the trace draws there.
- M-mode, tissue Doppler and calipers on the Echo page (brief B34, echo simulator phase 5), in a fourth left-column section, *Measure*,
  with three modes: *2-D*, *M-mode* and *Tissue Doppler*. M-mode puts a cursor line on the sector and draws a depth-against-time trace of
  that scan line, one column every 25 ms of simulated time, with the ECG lead on the same clock, at 25, 50 or 100 mm/s; it can be frozen
  and scrubbed. Tissue Doppler places a gate on the septal or lateral mitral annulus or the lateral tricuspid annulus and draws its
  velocity along the beam, positive toward the probe, with S', e' and a' marked. The angle to the motion is shown and not corrected, and
  a thin band round the curve is labelled designed. There is no blood Doppler. Calipers measure distances, areas, depths, times, slopes
  and velocities. Up to four named measurements (LVIDd, LVIDs, IVSd, LVPWd, LA diameter, aortic root, TAPSE, MAPSE, e', a', S') show the
  model's own value for the same place and instant, with the difference. A named measurement can be sent to the matching echo
  calculator input, marked "from the echo simulator"; nothing measured is saved.
- User page *Measuring on the echo*, with four screenshots; known-issues entries for the B34 limits and the three open decisions; three
  measuring pages appended to the tutorial *Echo: the standard views* (19 pages now, English) and four tour steps. The conventions are
  cited from Mitchell et al. 2019 with their pages.

### Changed
- Buttons have more padding (8 × 4 points) across the app, and the top-bar group menus and their rows 12 × 6 points; the rhythm
  bar wraps at narrow widths and its picker has a fixed width (a long name is cut short, the full name on hover).
- Interface pass: one accent-coloured primary button per panel (Run, Check answer, Next question, Play, Start or Continue); shared
  slider rows, helper text at a readable size and contrast, "More" for long explanations, tick rows, segmented controls and
  collapsible sections. Selected tabs and pills have at least 4.5:1 text contrast in both themes and in high contrast.
- Simulator: the left panel is five collapsible sections (Colour map, Click on the heart, Anatomy and camera, Wall motion, Heart
  vector; the first three open at first, the state remembered) in a scroll area; layers are listed by their translated names; the
  ablation hint reads "Shift-click the heart to ablate without switching mode."
- Narrow windows (below 700 px): the Echo page shows an *Image | 3-D chest* switch above the figure and keeps the sector (and the trace
  when M-mode or Tissue Doppler is on) at a fixed height, with the section control and its controls scrolling below. The Echo page's
  left column is 300 px wide by default.
- Echo page: the left column is one section at a time (Probe | Image | Views | Measure); the image keeps its rectangle in Image, Anatomy and
  Both, with the read-out and legend below it; the description is one line with "More"; Reset has its own row; the drag hint goes
  after the first probe move; the checklist shows ticks; the self-test table has Best and Time columns ("—" for a view not found);
  the view order follows the guideline (RV outflow before RV inflow, RV-focused four-chamber after the apical four-chamber).
- Narrow windows (below 700 px): Simulator, 12-lead, Sound Trainer, Auscultation Quiz, EP Lab and Electrodes show one part at a
  time behind a segmented control; the interval drill, rhythm quiz, axis quiz, axis trainer and heart vector stack the trace above
  the controls; the ECG strip toolbar folds into a lead picker and a Display menu.
- Interval drill: a line says what to do next while Check answer is disabled. Calculators: a legend explains the italic,
  formula-only entries, and the disclaimer is larger. Sound trainer: a legend explains the bracketed listen count.
- Tutorials and cases lists: one accent button on the page (Continue on the last opened unfinished tutorial, otherwise Start on the
  first not completed).

### Fixed
- Starting the echo self-test prepares the views one per frame with a "Preparing views n of 15" progress bar, instead of blocking
  the page for the whole preparation.
- The 12-lead beat markers no longer overlap the lead labels.

## [0.23.0] — 2026-11-23

### Added
- The beating heart: wall motion of the 3-D heart (brief B30, echo simulator phase 1). Each region contracts after its own
  activation for about the length of its action potential; the valve closures that place the heart sounds also bound ejection
  and filling, so the motion, the ECG, the colour map and the sounds agree. Sinus beats show the base descending toward the
  apex, thickening walls and left-ventricular twist; LBBB shows a small septal flash; a premature beat does not eject and the
  beat after it does; AF has no atrial kick and a beat-to-beat ejection fraction; complete AV block has atria on their own
  clock; an ischaemic territory moves less; VF and asystole show no organised motion.
- New pure crate `heartsim-echo` (depends on core, geometry, sim and ecg; no GPU, no I/O, builds for wasm32): the kinematic model
  in cardiac coordinates, the phase gating, the beat-to-beat ejection fraction and the mapping to every mesh of the pack. It is a
  model of wall motion, not electromechanics: no pressure, no flow, no Doppler. Every parameter is in one file with its source or
  the word "designed".
- Heart panel controls: a **Wall motion** switch (on by default, off while Reduced motion is on, remembered), an
  **Exaggeration** slider (0.5× to 1.5×, 1× by default; the read-outs always use 1×) and a **Wall-motion read-out** card with
  LVEF, LV end-diastolic and end-systolic volumes, MAPSE and TAPSE, each labelled *model* (English and Italian).
- User page *The beating heart (wall motion)*, a known-issues entry, and the layering line with `heartsim-echo` in the architecture
  docs.

## [0.22.0] — 2026-11-22

### Added
- Echo calculators (brief B29, part A): a fourth group in the top bar, **Tools** (it: *Strumenti*), with the page **Echo
  calculators** (*Calcolatori eco*). In part A, 58 calculators in nine categories (stenosis, regurgitation, filling pressures, left
  ventricle and aorta, right heart and pulmonary circulation, pericardium, shunts and congenital, prosthetic valves, ultrasound
  physics), each with its inputs in order of acquisition, units and plausible ranges, the live result, the formula with the
  numbers substituted, the findings with the criterion they meet, the reference with table and page and a DOI link, a worked
  example and a review badge: 30 are **verified** (formula and every threshold read in the primary guideline or paper during
  this work) and 28 **formula only** (standard arithmetic, no grading). Search by name or measurement in English and Italian,
  favourites and the last calculator remembered (typed values never stored), Tab and Enter between fields, decimal comma in
  Italian, a phone layout, and the heart rate of the running rhythm offered to the cardiac-output and shunt-flow calculators.
  The educational disclaimer is on the page; findings are worded as criteria, never as diagnoses.
- New pure crate `heartsim-calc` (no dependencies, no I/O, builds for wasm32): the calculator model (`Calculator`, typed
  `Inputs`, `Outcome` with values, worked steps and `Finding`s carrying criterion and locator, graded tables as data), the
  shared building blocks (Bernoulli, areas, stroke volume, continuity, PISA, body surface area, indexing) and the registry.
  Property tests check that no in-range input gives NaN or infinity.
- Echo calculators, part B (brief B29): 16 guideline decision tools, each a decision tree whose every step and result cites
  the figure or table and page: diastolic function and LAP in sinus rhythm (ASE 2025, Figure 3, with the age-specific e' of
  Table 6) and in atrial fibrillation (Figure 8), moderate or severe MAC (Figure 4), pulmonary hypertension (Figure 6), heart
  transplant (Figure 5), diastolic exercise echocardiography, and the Table 7 indicators for mitral stenosis, mitral
  regurgitation, HCM, restrictive cardiomyopathy, sinus tachycardia and LVAD (with the LAP from the RAP and septal position);
  aortic stenosis stepwise grading with the low-flow, low-gradient pathway, dobutamine and calcium score (EACVI/ASE 2017,
  Figure 8); aortic prosthesis screening (ASE 2024 Figure 13 and Table 5) with mismatch (Table 7), the serial comparison of an
  aortic bioprosthesis with its baseline (Tables 5 and 6), and mitral prosthesis screening (Tables 11 and 12). The page shows
  the path taken; any field may be left empty, and the result is **indeterminate** (with the results still possible) only when
  an empty field could change it. Two new finding classes, *abnormal* and *indeterminate*.
- Sex-specific normal ranges and abnormality partitions (chamber quantification 2015, Table 4 and Supplemental Table 3) for
  the ejection fraction, the LV diameters and volumes (absolute and indexed) and the linear LV mass, wall thickness and
  geometry: an optional *Sex* input; *ejection fraction*, *indexed LV diameters* and *indexed LV volumes* are now verified.
  74 calculators, 49 verified.
- `heartsim-cli calc list` and `heartsim-cli calc <id> input=value … [--example] [--json] [--lang it]`.
- Docs: user page *Echo calculators*, developer page *Adding a calculator*, the source table `docs/research/echo-calculators.md`.

### Changed
- With fourteen pages the top bar shows every page as a tab from about 1380 px (English) instead of 1280 px; narrower windows
  show the four group menus.

## [0.21.0] — 2026-11-22

### Added
- Real reference recordings in the Sound Trainer (brief B28, Part C): seven clips under `assets/sounds/reference/`
  (16-bit mono 4 kHz WAV, with an RON index) from Wikimedia Commons (normal heart sounds, James Heilman, CC0 1.0) and
  Kudriavtsev, Polyshchuk and Roy 2007 (innocent murmur x2, mitral valve prolapse, aortic stenosis, pulmonary stenosis,
  ventricular septal defect; CC BY 2.0). A **Real recording** button beside the matching findings loops the clip, labels it as
  a recording and shows its credit and licence; it has no ECG, no labels and is not counted as a listen; without sound output
  it explains that a recording can only be heard. Bundled in the web archive and the installers; listed in `ASSETS-LICENSES.md`.

## [0.20.0] — 2026-11-21

### Added
- Heart sounds, phase 5: teaching (brief B28). **Sound Trainer** (Practise): 22 single findings (S1 and S2, the four splits,
  soft and variable S1, S3, S4, summation gallop, clicks, opening snap, each murmur, rub) as loops cut at a quiet point of
  diastole into whole cycles (irregular rhythms: 9 s with fades), with Play/Stop, a half-speed version (labelled as altered
  sound), the trace shown or hidden, site and chest piece, breathing, and a listen counter per finding with your total, kept
  between sessions. Four contrast pairs (innocent murmur / aortic stenosis; ejection / regurgitant murmur; split S2 / opening
  snap / S3; S4 / split S1) switch with one key (S) at the same point of the cardiac cycle. **Auscultation Quiz** (Practise):
  a hidden auscultation case loops with the trace and name hidden; tick the features you hear, then choose one of four
  diagnoses; feedback shows the trace with its labels, the ECG, which features were right and the teaching text. Features and
  diagnoses are scored separately and kept; slow motion only in the feedback step. Without a sound output both pages show the
  trace and say why.
- Tutorials `11_heart_sounds` (sound check with a 200 Hz and an 800 Hz tone, S1/S2 against the ECG, the split and breathing,
  slow motion, long PR, complete block, LBBB, atrial fibrillation, S3, S4) and `12_murmurs` (systolic and diastolic murmurs,
  aortic stenosis, the innocent murmur, aortic regurgitation, mitral stenosis, where to listen). New tutorial actions:
  `HeartSoundAudio`, `HeartSoundLane`, `Listen(site, chest)`, `SoundCheck`, and the panels `SoundTrainer` and
  `AuscultationQuiz`. `heartsim-cli run-tutorial` runs them headless (audio actions are no-ops there).
- Breath-hold: a scenario-timeline action `BreathHold(phase: Some(EndExpiration | PeakInspiration))` (`None` breathes again)
  and a Breathing choice in the Display popup. The respiratory clock of the timing engine freezes, so the sinus arrhythmia and
  the S2 split stop following the breath; scenarios without the action are bit-identical.
- Small-speaker mode (Settings → Heart sounds, off by default): every heart-sound frequency ×3 in what is played (designed),
  so S3, S4 and the rumble reach laptop and phone speakers; the lane keeps the true trace and is tagged "altered sound".
- WAV export of the heart sounds (Export window, and "Save WAV" in the Sound Trainer): 16-bit mono at 44.1 kHz through the
  sound output's resampler, with the scenario, the listening site and "synthesised by heartsim" in the INFO chunk. Desktop only.
- `docs/research/heart-sound-clips.md`: candidate real recordings (CC0, public domain, CC BY) with their licences as read on
  the primary pages, for the maintainer's approval. No recording ships yet.

### Changed
- The band-limited resampler moved from the app to `heartsim_ecg::resample` (shared with the WAV export); the app re-exports it.
- The navigation has thirteen pages; the new two have no number-key shortcut.

## [0.19.0] — 2026-11-21

### Added
- Heart sounds, phase 4 part A (gallops and murmurs, brief B27): an optional `auscultation` section in the scenario files
  (`s3`, `s4`, `rub`, `fixed_split`, `lesions: [(kind, severity)]`; no format bump, files without it sound exactly as
  before). New sounds in the phonocardiogram, scheduled from the same engine events as the ECG: S3, S4 (from the P waves:
  never in atrial fibrillation, in complete block it follows the P waves), the summation gallop, aortic and pulmonary
  ejection clicks, the mid-systolic click of prolapse, the opening snap, a three-part pericardial rub, and murmurs for aortic
  and pulmonary stenosis, aortic, mitral and tricuspid regurgitation, mitral stenosis (with presystolic accentuation in sinus
  rhythm only), mitral valve prolapse, ventricular and atrial septal defect (fixed split) and the innocent murmur. Ejection
  murmurs grow after a long cycle, mitral regurgitation does not; tricuspid regurgitation grows on inspiration. The lane labels
  `S3`, `S4`, `OS`, `EC` and `C`; murmurs show as their envelope. Murmurs are seeded sums of sinusoids, so the sound stays
  deterministic and random-access, and keeps its pitch in slow motion. All spectral values are designed: the sounds are a
  model, not recordings.
- 15 heart-sound scenarios with an ordinary ECG (S3 in heart failure, S4 in hypertrophy, summation gallop, aortic stenosis
  mild and severe, aortic and mitral regurgitation, mitral stenosis in sinus rhythm and in AF, prolapse, tricuspid
  regurgitation, pulmonary stenosis, VSD, ASD, innocent murmur), under their own heading in the rhythm list and never drawn by
  the Rhythm Quiz or the Interval Drill. Acute pericarditis now plays a friction rub and the anterior STEMI an S4.
  `ExpectedFindings` gains `extra_sounds`, `murmurs` and `s2_split`.
- Heart sounds, phase 4 part B (listening sites, brief B27): a *Listening site* control in the *Display* popup with the
  overview (the default, today's mix bit for bit) and the aortic, pulmonic, Erb's point, tricuspid and mitral (apex) areas,
  also as clickable markers on a chest drawing placed from the electrode editor's intercostal landmarks; *bell* or
  *diaphragm* at a site. A site scales each heart sound and murmur by a gain from `assets/auscultation_sites.ron` (designed,
  following only the textbook statements: S1 loudest at the apex, A2 dominant at the aortic area, P2 at the pulmonic area,
  each murmur loudest over its valve, aortic regurgitation at Erb's point); the chest pieces weight every murmur partial and
  the instantaneous frequency of every discrete sound (no filter state: still deterministic and random-access). The bell
  brings out S3, S4 and the mitral rumble, the diaphragm suppresses them. The lane, its title (*Heart sounds (model) · Apex
  · Bell*) and the sound always follow the site; the choice is remembered with the settings.
- Valve highlights: with the *Valve planes* layer visible, each valve disc of the 3-D heart flashes at its closure (M1, T1,
  A2, P2) and a stenotic or regurgitant valve glows for the length of its murmur, from the same schedule as the sound and
  with the same display delay. *Reduced motion* turns them off.
- User guide: *Extra heart sounds and murmurs*, with the listening sites, the bell and the diaphragm and a chest figure.

## [0.18.0] — 2026-11-21
Seventeenth tagged release: the heart sounds also play in the browser build, after a click of the learner.
Not yet listened to in a real browser; latency figures are unmeasured.

### Added
- Heart sounds, phase 3 (browser, brief B26): the web build plays the heart sounds through Web Audio with the same player,
  samples and controls as the desktop (switch, volume, audio offset, sync check, slow motion, muting above 1×, pause, *Play*
  from the cursor with the moving playhead). Chunks of the phonocardiogram are resampled to the context rate and scheduled on
  the audio clock 100 ms ahead (contiguous to the sample, merged to at least 20 ms, re-anchored with a fade-in after a gap,
  drift-corrected); the views are drawn the look-ahead, the 40 ms queue and the browser's reported latency behind. Sound
  starts on the learner's first click or key press; until then the *Display* popup, the Settings window and the heart-sound
  lane say *Click anywhere to enable sound*. Hidden tabs suspend the audio context; on return playback restarts from the
  present. `?sound=1` in the URL switches the sound on at start. `window.heartsimStatus.audio` reports the state, the sample
  rate, the chunks scheduled, the queue and the latency. Still a plain static site: no threads, no AudioWorklet, no headers.

### Changed
- The heart-sound output is chosen at run time: the embedding crate registers a sink factory (`HeartSoundPlayer::set_factory`,
  `HeartSimApp::set_heart_sound_output`), and the sound controls appear wherever there is one. `PcmSink` reports its own
  constant delay (`latency_ms`, 40 ms for kira as before) and whether it can play now (`readiness`).
- In the browser the *Audio offset* defaults to 0 ms (desktop: 60 ms, unchanged).

## [0.17.0] — 2026-11-21
Sixteenth tagged release: the heart sounds can be heard on desktop, in step with the strip, with slow motion and replay.
Playback has been built and tested without a sound device; real latency is not yet measured.

### Added
- Heart sounds, phase 2 (desktop audio, `audio` feature): *Play heart sounds* in the strip's *Display* popup and in a new
  *Heart sounds* section of the Settings window (off by default, remembered, with volume and an *Audio offset* of 0–300 ms,
  default 60 ms). The phonocardiogram the lane draws is played through the sound card, sample for sample, about 40 ms behind
  the simulation; while it plays, the strip, the 12-lead page, the heart-sound lane and the 3-D heart are drawn that delay plus
  the offset behind (eased over 0.3 s, not shown as a scrub), so S1 is heard when the trace shows it. Below 1× the sounds are
  re-synthesised in wall time (each sound keeps its pitch, the intervals stretch); above 1× they are muted (the beep is not);
  pausing fades them out. While paused, *Play* in the heart-sound lane plays from the scrub cursor, or between the first
  caliper pair, with a moving playhead. *Check sync* in Settings plays a click once a second beside a flashing dot to set the
  offset by ear. The beep and the heart sounds share one audio device, opened only when either is switched on.
- `heartsim_ecg::pcg::WallTimeSynth`: the PCG components re-timed for slow-motion listening; at 1× it equals `PcgSynth`
  sample for sample.
- `heartsim-app`: `sound_out` (the `PcmSink` trait, a fake sink, a Kaiser-windowed sinc resampler from 4 kHz to the device
  rate, the audio-thread stream with priming, fades, drift correction and a soft limiter) and `heart_sound_player` (the
  per-frame player and the display delay), both pure and tested without a sound card; `audio_out` gains the shared
  `AudioOutput` and the heart-sound stream (a custom kira sound fed by an `rtrb` queue).

### Changed
- The heart-sound lane's hover text no longer says "silent".

## [0.16.0] — 2026-11-21
Fifteenth tagged release: grouped navigation and compact controls, per-screen design fixes, and a silent heart-sound
lane (S1, S2) drawn from the same engine events as the ECG.

### Added
- Heart sounds, phase 1 (silent): *Heart sounds* in the strip's *Display* popup (off by default, remembered) draws a
  phonocardiogram lane under the Simulator strip and under the 12-lead page, on the strip's time axis, with scrub, sweep, pause
  and calipers shared with the strip. S1 (M1 + T1) and S2 (A2 + P2) are synthesised from the same timing-engine events as the
  ECG: S1 about 40 ms after the QRS onset and louder with a short PR, A2 at the rate-dependent QS2 near the end of the T wave,
  the A2–P2 split following the breathing (10 ms in expiration, 40 ms in inspiration) and the order of ventricular activation
  (wide in RBBB, paradoxical in LBBB and RV pacing). No sounds in VF or asystole. `S1`/`S2` labels, and `A2`/`P2` when the split
  exceeds 20 ms, come from the model's schedule. No audio is played yet.
- `heartsim_ecg::pcg` (beat assembler, electromechanical model, 4 kHz synthesiser, every parameter in `PcgParams` with its
  source or marked designed) and `Recording::pcg` from `Tier0Scenario::record`; `heartsim_ecg::activation` holds the
  bundle-branch decision now shared by the QRS templates and the heart sounds. The timing engine exposes the respiratory phase
  that drives both the sinus arrhythmia and the S2 split (`TimingEngine::respiratory_phase`).
- Golden PCG snapshots for eight rhythms (`crates/heartsim-ecg/tests/pcg.rs`).
- Screenshot tour: `HEARTSIM_SCREENSHOT_OPEN=sounds` switches the heart-sound lane on; `HEARTSIM_SCREENSHOT_ONLY` takes only the
  named shots.

### Changed
- The wavefront outline on the 3-D heart is off when the app starts; tick "Wavefront outline" to show it.
- Top bar: the eleven pages are tabs in three groups (Explore, Practise, Learn) with the open page marked and its
  number-key shortcut in the hover text. On a window too narrow for eleven tabs the bar shows three group menus;
  on a phone-narrow window it keeps the page name and the hamburger menu. The bar stays one line high. The hamburger
  menu and the shortcuts are unchanged.
- Rhythm bar: one row with the rhythm picker, Restart, About this rhythm (was "About"), Run/Pause and speed,
  Pacemaker, Therapy and the re-entry presets. The sinus rate, AV block, Mobitz II, QRS axis shift and QRS width sit
  in a second row behind a new **Adjust** button, closed at start and remembered; the button shows how many values are
  away from the rhythm's own ("Adjust · 2"). The Axis Trainer always shows the row.
- Strip controls: one row (lead, paper speed, gain, Scroll/Sweep, Clear calipers, Scrub back) and a **Display** button
  that opens a popup with monitor colours, grid, wave letters, PR/RR, screen scale, the filter and the artefacts. The
  button is filled and names the filter and the artefact count while any is on. The 12-lead page's layout choices share
  that row. "Calipers ✕" is now "Clear calipers".
- Sliders show their label before the control and the unit after the value ("SA rate", slider, "72 bpm") in the rhythm bar,
  strip, pacemaker, EP lab, heart and vector panels. "Mobitz II n" reads "Mobitz II: drop every n-th beat".
- "3-D activation (Tier 1)" is "3-D activation", and the EP lab and re-entry status lines no longer say "Tier 1" or
  "Tier 2" ("2.44× real time", "Re-entry model, 0.33× real time").
- The "Frontal QRS axis" title is a heading like the card headings instead of a filled blue bar.
- Limb electrodes are described as on the left/right arm or leg instead of the wrist or ankle, since they can now sit
  anywhere on the limb.
- Electrodes tab: a **Whole body / Chest** switch above the figure; the chest view frames the trunk so the chest
  electrodes are far enough apart to place precisely.
- Electrode labels no longer cover one another: crowded labels are stacked and joined to their electrodes by a
  line. Markers keep a minimum size on screen.
- 12-lead page: the wave letters and the PR/RR read-outs no longer pile up. The 3 x 4 clinical grid shows them on its
  rhythm strip only. The 12 x 1 and 6 x 2 pages keep the wave letters and add the RR and PR read-outs only when a beat
  is at least 110 points wide (a slow rate or 50 mm/s paper). Everywhere, including the single-lead strip, a label that
  would touch the one before it is left out, so fast rhythms stay legible.
- Rhythm Quiz: after an answer the right option carries a tick on a green fill and a wrong choice a cross on a rose
  fill, the other options stay plain; the colours are not the only signal. The explanation text no longer breaks in the
  middle of a sentence. The score reads "Score: 3 of 12 correct" in all three quizzes.
- Interval Drill: the strip takes the height of the page (the paper scale is unchanged, up to a maximum height); the
  disabled "Use caliper reading" and "Check answer" buttons say why on hover; "Your measurement" looks like an input.
- Tutorials: the cards have equal widths; the button says Start, Continue or Start again (the title is its hover text);
  each card shows "3 of 6 pages" with a thin progress bar, or Completed with a tick.
- EP Lab: the channel names (I, aVF, HRA 1-2, His 1-2, CS 1-2 ...) sit in a gutter left of the electrograms, in the
  catheter's colour, so no trace crosses a name. In the dark theme the electrograms are light traces on a dark screen.
- Orientation gizmo in the corner of the 3-D heart and of the Electrodes view: L/R, S/I and A/P axes that turn with the
  camera (hover it for the key). It does not take clicks.
- "About this rhythm" is a button: hover shows the description, a click opens the full explanation. The paper-speed and
  gain boxes have hover text; the "Adjust · 2" label reads at 4.5:1 on its selected fill in the light theme.

### Fixed
- Electrodes tab: the figure is framed to the shape of the 3-D view, so its arms and the wrist electrodes are no
  longer cut off in a narrow window, and the side panels leave the view at least 300 px.
- The drag hint and the electrode labels use the theme's colours (they were white on the light theme's background)
  and the hint wraps instead of being cut off.

## [0.15.0] — 2026-11-20
Fourteenth tagged release: electrodes anywhere on the human figure, limbs included, and every marker on its skin.

### Changed
- Electrodes tab: a drop anywhere on an arm or a leg of the figure (hand, forearm, upper arm, shoulder, shin, thigh)
  puts the electrode on that limb, and the marker stays where it was dropped. Before, only the hand and the lower
  leg counted and the marker jumped to the wrist or ankle. While dragging over a limb the hint names it.
- Electrode markers on the figure are drawn on its skin: RL, LL and V7-V9, whose standard sites lie a few
  centimetres off or inside the figure, now sit on the surface. The stored sites and the ECG are unchanged.
- Wrist and ankle markers sit on the front of the limb instead of inside it.

### Fixed
- A drop on the left hip is no longer read as the left wrist (the limb capture radius is 25 mm instead of 50 mm).
- Extra chest electrodes (V3R-V9) dropped on a limb are drawn where they were dropped.
- Snapping to the axillary lines near the armpit no longer puts the electrode on the back of the upper arm; where
  the figure's arm joins the chest the electrode stays where it was dropped.
- Misplacement exercises move electrodes along the pack torso, not the figure, so an exercise gives the same
  placement and ECG as before the figure was added.

## [0.14.0] — 2026-11-20
Thirteenth tagged release: electrodes on the full human figure and the HeartSim icon on Windows.

### Changed
- The Electrodes tab drags and snaps electrodes on the human figure, which is refitted (1.55 m) so that its skin
  lies within 3 mm of the standard chest sites; landmark names are unchanged and so is the ECG. Limb electrodes are
  drawn on the figure's wrists and ankles, and a drop on a hand or lower leg puts an electrode on that limb. The tab
  frames the whole figure.

### Fixed
- Windows: the window and taskbar show the HeartSim icon instead of the egui logo, and `heartsim.exe` carries the
  icon as a resource (shortcuts, Explorer, pinned taskbar buttons).

## [0.13.0] — 2026-11-19
Twelfth tagged release: the 3-D torso is a full human figure.

### Changed
- The Torso layer of the heart view and the Electrodes tab draws a standing human figure (`human.glb` in the default
  anatomy pack, registered to the heart frame) instead of the box-like torso. It is display-only: electrode sites,
  picking and the forward model still use the pack's torso surface, so the ECG is unchanged. Without the file the
  old torso is shown.

## [0.12.0] — 2026-11-10
Eleventh tagged release: a theme button beside the menu, light 3-D views, a see-through heart on start and a layout that
narrows to phone widths.

### Added
- **Theme button** beside the hamburger menu, cycling system, light and dark with a monitor, sun or moon icon.
- Light 3-D background in the light theme; the Electrodes torso is a translucent light blue like the axis-panel picture.
- Side panels never take more than half the window (two fifths below 700 px); the top bar drops the product name on
  narrow windows; the rhythm controls wrap into rows.

### Changed
- The Simulator opens with the see-through heart.
- Selected pills and tabs and the colour bar no longer have an outline.
- Documentation screenshots retaken (light theme, 1280 × 800).

## [0.11.0] — 2026-11-09
Tenth tagged release: the 3-D heart is drawn from the Rodero et al. 2021 mesh's own 24 parts only.

### Changed
- **The 3-D heart draws only the Rodero et al. 2021 parts.** The default pack's render meshes are the dataset's 24 tagged
  parts and nothing designed: the aorta and pulmonary artery end where the dataset crops them (no extension tubes), the
  venae cavae and pulmonary veins are the dataset's inlet lids instead of tubes, the appendage lobe is gone, the atria
  include their inlet border rings, and the valve rings are replaced by the four valve-plane discs (`valve_planes`). The
  simulation (cell cloud, landmarks, segments) is byte-identical.

## [0.10.0] — 2026-11-09
Ninth tagged release: the frontal-axis panel draws a real torso picture behind the limb leads.

### Added
- **Torso picture in the axis panel.** The torso schematic of the Simulator and 12-lead tabs draws a frontal torso image
  (`assets/images/torso-front-axis.png`, CC BY 4.0, supplied by the project author; see `assets/images/LICENSE`) behind the
  limb-lead pills, in a light and a dark theme. *Settings* has a slider for its opacity (default 70 %); at 0 % the
  outline drawing of the procedural torso is shown instead. The axis quiz keeps the plain outline.

## [0.9.0] — 2026-11-09
Eighth tagged release: the new-release bar can download and start this system's installer, and the frontal-axis sidebar no
longer widens on its own.

### Added
- **In-app update.** *Update now…* in the new-release bar opens a dialog that downloads this system's installer from the
  GitHub release with a progress bar, checks its size and SHA-256 against the digest the releases API publishes, and starts
  it (Windows setup/MSI, macOS dmg, `pkexec apt-get install` for the deb, in-place replacement for the AppImage).

### Fixed
- The frontal-axis sidebar of the Simulator and 12-lead tabs no longer widens on its own: the legend wrapped against the
  width of a new row instead of the rest of the current one, and the circle-beside-cards row was wider than the panel by
  its item spacing, so the panel grew every frame.

### Changed
- Dev builds keep line tables only (dependencies none): test binaries shrink from ~720 MB and link much faster.

## [0.8.0] — 2026-11-08
Seventh tagged release: the heart and torso are real anatomy (open CT-derived meshes) instead of spheres and tubes, and the
frontal QRS-axis panel and the interface's colours are redesigned, in a light and a dark theme.

### Changed
- **Real anatomy.** The default anatomy pack is now baked from open, CC BY 4.0 meshes instead of the procedural spheres and
  tubes: the heart is the Rodero et al. 2021 *average* four-chamber mesh (the mean of 19 healthy adults' CT, Zenodo 4593739;
  tagged chambers, aorta and pulmonary artery, valve planes, vein inlets, rule-based fibres and universal ventricular
  coordinates) and the torso is the skin of the KCL whole-torso CT model 1 (Qian & Bishop 2022, Zenodo 7253863), sized to the
  heart and placed so that the heart sits where that subject's heart was (53 mm left of the midline, 84 mm behind the
  sternum). The pose stays the measured one (LV long axis 36° / 46°, septum right-anterior); the engines see the same regions,
  landmarks, PMJ seed sets, AHA segments and electrode names as before. `cargo xtask bake-anatomy` downloads the two archives
  into the git-ignored `assets/anatomy-src/`, checks their MD5s against the Zenodo records and bakes deterministically
  (`xtask/src/bake/`: legacy-VTK and openCARP readers, boundary extraction, Taubin smoothing, quadric decimation, swept
  vessel tubes and valve rings, lattice cell sampling by point-in-tetrahedron); `--procedural` still bakes the idealised
  heart, which remains the fast fixture of the geometry tests. The pack's `LICENSE` and `ASSETS-LICENSES.md` carry the
  attribution both licences require; `docs/research/anatomy-meshes.md` records every source considered and why the others
  were rejected.
- **Engines re-tuned for the real anatomy**, each change documented next to its value (`docs/anatomy-pack.md`, *What the
  engines do differently*): the fast endocardial layer covers the thin RV free wall to depth 0.5 and leaves out only the
  infundibulum (15 mm around `rvot`) instead of an apex–base limit; PMJ patches are 12 mm; atrial working myocardium is
  isotropic and the atrial CV multiplier 1.25; the coronary-sinus sleeve conducts at 1.2 m/s; the Tier-2 grid stamps atrial
  cells at a 4 mm radius and a lesion kills the whole voxel column of each cell it reaches (an ablation line now cuts a thin
  wall); the Tier-2 monodomain stencil takes the smaller of two neighbours' coefficients (stable at the calibrated
  diffusivity); the His-catheter H grouping window is 50 ms; the forward gain is 4.5 mV. The flutter lesson's bands are
  drawn on the real right atrium with the left atrium inert (a second loop through it outlived the isthmus line).
- `AnatomyPack` carries its `licence` text (read from the pack's `LICENSE`, written by `save`).
- The frontal QRS-axis panel is redesigned after a clinical teaching card: the hexaxial circle shows the four axis classes
  as soft-coloured sectors, and the one under the pointer brightens and shows its name and range (normal −30° to +90°, left deviation −30° to −90° at the upper
  right, right deviation +90° to +180° at the lower left, extreme or indeterminate −90° to ±180° at the upper left; the
  boundaries come from `AxisClass`), degree ticks every 30° in pills, faint dotted inner rings, the limb leads on the ring
  and a thick arrow with a soft drop shadow. A *Measured axis* card shows the angle on a badge in the class colour, an
  *Interpretation* card names the class and its range, lists the net QRS polarity of each limb lead as a signed glyph and
  a word, and draws a small torso schematic with the limb leads at their angles from the electrode geometry; a legend row
  under the circle doubles as the colour key. On the Simulator and 12-Lead pages the cards stack under the circle; on the
  Axis Trainer and the Axis Quiz they sit beside it (the trainer's separate polarity panel is folded into the cards).
- Dragging the axis: over the trainer's circle the pointer becomes a hand (closed while dragging), the arrow brightens
  and thickens, and a tooltip shows the angle; the read-only circles of the Simulator and 12-Lead pages do none of that.
- One palette for the whole interface, in a light and a dark variant (`heartsim_ui::theme`), with card, pill, badge and
  result-box helpers (`heartsim_ui::cards`): the rhythm bar's controls sit in soft groups, the measurement read-outs and
  the Heart Vector values are cards, the Settings and About windows use cards, and the quizzes, drills, tutorials and
  cases show their results in green or rose boxes with a check or an exclamation mark. The high-contrast setting keeps
  its black and white; the ECG paper, strip and 3-D colour maps keep their clinical colours.
- The screenshot tour takes `HEARTSIM_SCREENSHOT_THEME=light|dark` to shoot in one theme.

### Fixed
- The engines give the same bits on every platform: their transcendental functions (`exp`, `ln`, `powf`, `tanh`, `sin`,
  `cos`, `atan2`, `acos`) now come from the pure-Rust `libm` crate through `heartsim_core::math::Deterministic` instead of
  the system libm, whose last-bit differences between glibc, the MSVC CRT and Apple's libm were enough to turn the chaotic
  AF of one platform into a regular tachycardia on another (the AF tests failed on the Apple-silicon runner only).
- With bit-exact arithmetic the persistent-AF presets conducted regularly everywhere: the organised atrial wave on the
  baked grid reaches the AV node at a constant cycle, and a deterministic node settles into a fixed ratio. The node's
  concealed penetration now scatters beat to beat in those presets (`AvParams::concealment_spread`, 0.25 around 0.75,
  from the scenario seed; the stand-in for fibrillatory wavefronts reaching the node from changing directions, after
  Cohen, Berger & Dushane 1983 and Lian, Müssig & Lang 2006), giving ≈ 100 bpm with an RR coefficient of variation ≈ 0.2.
  It is 0 in every other preset, so flutter keeps its 2:1 and 4:1.

### Known limitations
- The chest-lead near field over the apex: V4 sits 30 mm from the LV apex, which this heart finishes depolarising early,
  and the unbounded homogeneous forward model then shows V4 the receding fronts, so V4 has a QS and the R wave does not
  progress through it (V3 and V5 are normal). Moving the electrode, rolling the heart, a Brody-effect source scaling and
  every endocardial timing tried left it below 0.1 mV; the fix is a bounded torso, which the forward model does not have.
  The tests that measured V4 (R progression, the V3 T inversion, pericarditis in V4) are ignored with this note.
- AF on the baked atria is organised rather than fibrillatory (the ventricular response is irregular through the AV
  node's concealment, but amiodarone does not slow the rate the node is shown and the vein-isolation ring does not
  isolate a vein on the Tier-2 grid); ventricular entrainment terminates the induced AVRT; LBBB, RBBB, RV-apex pacing
  and the fascicular-block direction miss one morphology criterion each. Each test is ignored with its reason in its
  doc comment and listed in the guide's *Known limitations* page.

## [0.7.2] — 2026-11-08
Patch release after the first run of an installer by a person: every package up to 0.7.0 lacked the `assets/` tree, so the
installed program showed a placeholder sphere instead of the heart. Also the hamburger menu with the theme switch.
(0.7.1 was tagged with the same content but its packages never built — cargo-packager does not take `**/*` globs for
resource trees — so it has no release.)

### Fixed
- The installers (MSI, NSIS, dmg, deb, AppImage) did not ship the `assets/` tree, so an installed heartsim showed the placeholder
  sphere and an empty rhythm picker. The anatomy pack, scenarios, tutorials and cases are now packaged (next to the binary on
  Windows, in `Contents/Resources` on macOS, in `usr/lib/heartsim` on Linux), the app also looks in those places, a red bar says
  when nothing was found, and `heartsim --assets-dir` (checked by every installer smoke test) prints where the assets were found
  or the paths that were tried.

### Changed
- The menu is a hamburger (☰) at the right end of the menu bar, with the open page's name on the left next to the version.
  Its bottom entry, **Theme**, chooses system, light or dark; the choice is remembered with the other settings
  (`theme` in the settings file, default `System`), and the high-contrast switch still applies on top of it.

## [0.7.0] — 2026-11-07
Sixth tagged release, the follow-up to the first look at 0.6.0: the 3-D view opens on an oblique that shows the heart as a
heart, the tab row gives way to a one-line menu bar with the version in view, and the desktop app tells you when a newer
release is on GitHub.

### Added
- Update check: at start the desktop app asks the GitHub releases API once whether a newer release exists and, if so, shows
  a notice under the menu bar and in About with a link to the release page. It sends only the app version, downloads nothing,
  and the new Settings switch *Check for a newer release at start* turns it off (no request at all). Not in the web build.

### Changed
- The 3-D view opens as a right anterior oblique (45°, slightly from above) instead of straight-on AP: since 0.6.0 the heart's long
  axis points left, caudal and anterior as measured, and the AP view looked down that axis, showing the left ventricle as a round
  outline in front of the atria. The oblique puts the long axis in the screen plane with the apex at the lower right.
- The row of eleven tabs is replaced by a one-line menu bar: the program name and version, a **Menu** with every page (the open
  one marked, each with its number-key shortcut) followed by Export / Import, Settings and About, and the name of the open page.
  On a 1280-pixel window the old row clipped Settings and About off the right edge. The version also appears in the window
  title and at the top of the Help page.

## [0.6.0] — 2026-11-07
Fifth tagged release: the wave types that were missing from the strip (flutter, AF, VF, torsades, polymorphic VT, infarct
evolution) with 14 scenarios, the user-interface gaps (first-run disclaimer and About, ECG display filters and artefacts, the
Interval Drill, quiz explanations, the monitor beep), the anatomy pack re-posed on measured values so the R wave progresses
across the chest leads, and the new *Known limitations and open questions* page in the guide with the project wiki.

### Known limitations
- Fascicular blocks shift the frontal axis the right way but not as far as in patients (sinus ≈ +24°, LAFB ≈ +17°, LPFB ≈ +35°; brief B05
  asks for ≤ −45° and ≥ +90°). `fascicular_block_axes` stays ignored; its doc comment records what was tried and why rS in V1 and these
  axes exclude each other in this model.
- The guide's new page [Known limitations and open questions](docs/book/src/known-issues.md) lists what no person has run on real
  hardware yet and the physiology numbers that still need a clinician's check.

### Added
- The guide page *Known limitations and open questions*, a rewritten README, the project wiki (Home, Features, Releases, Known
  issues, Contributing) and a 17-step screenshot tour (`HEARTSIM_SCREENSHOT_DIR`) that now covers every tab, the 6 × 2 and
  clinical 12-lead layouts, flutter, VF, torsades and an anterior STEMI.
- New wave types on the Tier-0 strip, drawn from the timing engine's own events so the strip and the 3-D heart agree: atrial
  flutter (sawtooth at about 300/min with 2:1, 4:1 and variable AV block that follow from the AV-nodal recovery curve), atrial
  fibrillation with f waves, pre-excited AF, coarse and fine ventricular fibrillation, torsades de pointes (twisting axis, started by a
  pause-dependent R-on-T beat on a long QT, ending by itself) and polymorphic VT, and the evolution of an infarct (pathological Q
  waves and T-wave inversion in the leads of its territory). New timing sections `atrial_driver` and `ventricular_driver`, event
  origin `Origin::Circuit`, and the lesion kind `"<branch> evolving"` next to `"<branch> infarct"`. Old files load unchanged, and the
  golden strips of the existing scenarios are unchanged.
- 14 new scenarios with explanations, differentials, references and golden strips: `flutter_2to1`, `flutter_4to1`,
  `flutter_variable`, `atrial_fibrillation`, `af_preexcited`, `vf_coarse`, `vf_fine`, `torsades`, `polymorphic_vt`,
  `mi_anterior_evolved`, `mi_inferior_evolved`, `mi_lateral_evolved`, `mi_old_anterior`, `mi_evolution_stages`. They enter the rhythm
  quiz with the rest of the library.
- The analyser names these rhythms from the waveform alone (`Analysis::rhythm`, `atrial_rate_bpm`, `av_ratio`,
  `dominant_frequency_hz`), and an `expected` block can require a name (`rhythm`) and leave out the rate for a rhythm with no
  countable beats. The thresholds separate what this simulator draws and are not validated on recorded ECGs.
- A shock ends these rhythms through the existing therapy path. Sync mode does not fire in VF, polymorphic VT or torsades, flutter
  needs less energy than AF (new class `RhythmClass::AtrialFlutter`), and polymorphic VT and torsades have their own class.
- Tutorial pages using the new scenarios in `06_atrial`, `08_wpw`, `09_ventricular` and `10_ischaemia`.
- QRS-synchronous monitor beep (cargo feature `audio` of `heartsim-app`, desktop only): a 1 kHz tone synthesised in code and played
  through `kira` at each ventricular activation, with a switch and a volume slider in Settings (off by default; at most one beep per
  180 ms of simulated time; silent without an audio device; never in the browser build).
- First-run medical disclaimer and About (requirement N-09): a modal dialog with the guide's disclaimer must be acknowledged once
  (remembered through the settings, which also work in the browser), and an *About* window shows the same text with the version.
- ECG display filters and artefacts (requirement F-15): diagnostic 0.05–150 Hz and monitor 0.5–40 Hz bandwidths (Butterworth
  cascades, `heartsim_ecg::filter`), and seeded baseline wander, respiration, 50/60 Hz mains and muscle tremor
  (`heartsim_ecg::artefact`), switched on above the strip and the 12-lead page. They are a display stage only: the engine, the
  measurements and the default exports stay unfiltered. An export "as displayed" (and the 12-lead *Save PNG*) states the filter and
  artefacts in the PDF, PNGs, CSV (`# trace:` line), WFDB header and bundle README.
- Quiz gaps of brief B8: the axis drill never asks a north-west axis or one within 7° of a class boundary
  (`heartsim_core::axis::draw_drill_axis`, property-tested over 10 000 draws), shows its streak and explains every answer
  ("lead I positive and lead II positive → normal axis"); a new **Interval Drill** tab (measure PR, QRS or QT with calipers,
  tolerance grading); and the rhythm quiz shows the teaching notes, the "often confused with" list and what the chosen rhythm is
  after every answer.

### Changed
- The default anatomy pack's heart now sits in the thorax as measured: the LV long axis at the CMR population mean (frontal 36°,
  transverse 46°; Engblom 2005, Kayyali 2025) with the septum facing right and anterior (Narumi 2022), so the LV free wall faces left
  and posterior and the "anterior" wall faces cranially. The torso is narrower and the heart further left, the LAF and LPF terminals
  are at Durrer's paraseptal breakthrough sites with 25 mm junction patches, and `ForwardOptions::gain_mv` is recalibrated from 5.0
  to 4.4. The R wave now grows from V1 to V5 (brief B05), and left posterior fascicular block now moves the axis to the right of
  sinus. The coronary territories follow: the LAD now owns the anterior apical part of the RV free wall (`segments.bin` value 18,
  pack format version 2), which is what keeps ST elevation in V2–V4 for an LAD occlusion, and not in an RCA one.
- The atria, caval veins, coronary sinus and pulmonary veins follow the thorax too: the veins now enter the left atrium at or above the
  mid-ventricular level instead of beside the apex, the SA node sits at the SVC–RA junction, the P axis is about +33°, and the AV node
  and His bundle stay at the septal crest. A new landmark, `la_pv_antrum`, marks the posterior left atrium between the veins.
- The persistent-AF presets (`af_persistent`, `ep_af_pvi`) are re-tuned for the new atria: the burst starts at `la_pv_antrum` at 125 ms,
  the atrial refractory period varies from patch to patch, and sensing (`sense_window_ms` 400, `sense_gap_ms` 135) and AV concealment
  (0.85) are set for conduction at 0.3 ×. The typical-flutter preset's circuit moves with the right atrium.
- Tab shortcuts: `0` opens the tenth tab (EP Lab); the new Interval Drill tab sits before Tutorials, so Tutorials is now `9`.

## [0.5.0] — 2026-11-06
Fourth tagged release: the education content (55 scenarios, ten tutorials, three patient cases), the cardiac EP lab with
catheters, electrograms, programmed stimulation and ablation, and the browser version published on GitHub Pages (briefs B18, B22).

### Added
- The browser version is published on GitHub Pages under `/app/`, next to the guide: `docs.yml` now builds the guide and, on
  `master`, the web app, and deploys both. The guide's introduction links to it.
- Education content (brief B18): the rhythm library grows from 33 to 55 scenarios (ventricular tachycardia and its runs, couplets,
  R-on-T and parasystole, blocked PACs and atrial bigeminy, atrial tachycardia, sick sinus, rate-related aberrancy, right-sided WPW,
  accelerated junctional rhythm, Mobitz II 4:3, axis deviations, and anterior, inferior, lateral, posterior, subendocardial,
  pericarditis and evolving ischaemia patterns), each with an explanation, a "confused with" list and cited references; the tutorial list to ten (basics, normal rhythm, cardiac axis, conduction abnormalities, AV blocks and
  bradycardias, atrial arrhythmias, SVT, WPW, ventricular arrhythmias, ischaemia and infarction); and three scripted patient
  cases with eight multiple-choice questions each.
- Patient cases: `assets/cases/*.ron` (format in `heartsim_core::case`, documented in `docs/tutorials.md`), a case list under the
  tutorials and a minimal player in the reader panel (stage vignettes, simulator actions, one answer per question with its
  explanation, score), with English and Italian labels. The web archive carries `cases/`.
- `heartsim-cli run-tutorial` runs every page action of a tutorial headlessly and checks the content rules; `heartsim-cli
  validate-cases` does the same for cases. `validate-scenarios` now also requires references.
- `references` field in scenarios, tutorials and cases (scenarios may still keep a `Sources:` block in `notes`); the tutorial
  action `StartReentry("<preset>")` starts a re-entry preset from a page.
- `crates/heartsim-ecg/tests/ischaemia_scenarios.rs` pins which leads rise and fall in each ischaemia scenario (the statements of
  the tutorial); `crates/heartsim-cli/tests/content.rs` runs the scenario validator, every tutorial, and the cases.
- `typos` spell-check with `_typos.toml` (medical terms), run by `cargo xtask ci` when installed and in the CI workflow.
- Cardiac EP lab (brief B22, F-16, F-33): a new **EP Lab** tab with five procedures in `assets/scenarios/ep/` (baseline study, AVNRT and
  slow-pathway modification, left-lateral accessory pathway, typical flutter and CTI ablation, AF and pulmonary-vein isolation). See the
  user-guide page *The EP lab*.
- Catheters (`heartsim_geometry::catheter`): HRA, His, CS decapolar, RVA and ablation catheters as polylines with electrodes, placed on landmarks
  or along the coronary sinus and held inside chamber cavities computed from the cell cloud.
- Electrograms (`heartsim_ecg::egm`): unipolar and bipolar local potentials from the forward model restricted to nearby cells, displayed at
  100–200 mm/s, with A, H and V deflections labelled by source; AH, HV and cycle-length measurements and the activation sequence along a catheter.
- Programmed stimulation (`heartsim_sim::ep`) from any bipole: continuous, S1×n / S2 / S3, decremental, automatic ERP search with A2–H2 jump
  detection, entrainment with PPI and PPI − TCL. In Tier 1 the timing engine decides capture and only a capture starts the mesh front.
- RF ablation: lesions that grow with a time constant, with temperature and impedance read-outs (a teaching stub, not a thermal model). A lesion
  stops the cells and voxels under it and the nodal, bundle or accessory-pathway structures it touches, and it survives an engine reset.
- Tier-2 patches: `PatchTarget::Band` and `Initiation::PhaseWave { within }`, used to draw a macro-re-entrant circuit on the spherical atria.
  Typical flutter exists only as this drawn, pre-seeded circuit (cycle 235 ms), a procedure of the EP lab; it is not induced by pacing.
- `EikonalParams::cs_os_link_mm`: joins the coronary-sinus sleeve to the right atrium (off by default, so existing rhythms do not change).

### Changed
- Inert tissue from a scenario's Tier-2 patches no longer follows the heart back to Tier 1 as lesions; lesions made during the run still do.
- The tutorial format and page runner moved from `heartsim-app` to `heartsim_core::tutorial` (re-exported by the app) so the CLI
  reads the same files. Tutorial ids are numbered for the teaching order: `basics` is now `01_basics` and `cardiac_axis`
  `03_cardiac_axis` (saved progress of those two starts afresh).
- Tutorial `Sim` actions go through the same path as the therapy window (re-entry engine if one runs, timing engine, then the 3-D
  heart), so a coronary lesion set by a page also reaches the heart view.

## [0.4.0] — 2026-11-05
Third tagged release: the re-entry framework with a persistent-AF preset, localisation and accessibility settings, the
WebAssembly build and the validation bridge to scientific solvers (briefs B17, B19, B21, B23).

### Added
- WebAssembly build (brief B21): new `heartsim-web` crate builds the whole app for the browser with `trunk build --release`
  (WebGPU, falling back to WebGL2), with a loading screen, a canvas that fills the window and `localStorage` persistence
  (quiz score, tutorial progress). The wasm carries no anatomy: the page downloads `heartsim-assets.zip` (anatomy pack,
  rhythm library, tutorials; written by `cargo xtask web-assets`) and the app loads it from memory
  (`heartsim_app::AssetBundle`, `HeartSimApp::with_assets`, `AnatomyPack::load_with`).
- `heartsim-app` features: `native` (disk asset discovery, user data directory, plain-file save/load), `export` (the
  Export / Import window and `heartsim-io`) and `parallel` (rayon); all on by default. `heartsim-render` and the
  workspace entries for `heartsim-sim` / `heartsim-ecg` get a matching `parallel` switch. The web build drops `native`,
  `export` and `parallel`: no export or file buttons, no threads (results are identical, only slower).
- `cargo xtask web-assets` and `cargo xtask web-budget` (wasm + assets must stay under 25 MiB); `.github/workflows/web.yml`
  builds, checks the budget and runs a Playwright smoke test on pull requests. It uploads an artifact and does not publish.
- Test that no shader uses storage buffers, compute or `@interpolate(linear)` (WebGL2 fallback); `docs/web.md` with the
  browser test matrix.
- The web build also gets the re-entry presets (`scenarios/reentry/` and the anatomy pack from the downloaded archive; the frame
  budget reads `Date.now()` because `Instant` panics in a browser), the browser's language (`sys-locale` `js`) and the Settings
  choices in `localStorage`.
- Validation bridge to scientific solvers (brief B23; see `docs/validation-bridge.md`). `heartsim-cli export-opencarp` writes a scenario as an openCARP experiment:
  tetrahedral mesh, fibres, region tags, timing-engine stimuli, Aliev-Panfilov or TT06 parameters and a carputils script. `import-vtk` reads VTU, legacy VTK, PVD, IGB and
  activation `.dat` results onto the cell cloud by nearest point. `validation-report` compares them with a Tier-1 or Tier-2 run (activation RMS, per-lead ECG RMSE, QRS and
  T correlation; Markdown, PNG, JSON). `niederer` runs the benchmark slab on Tier 2 and reports its deviations. No solver has been run on these files yet: this is tested
  against the documented formats, Tier 2 is calibrated rather than TT06, and the stored reference is a secondary table, not the paper's supplement.
- Re-entry framework (brief B17): scenario files may carry a `reentry:` section (`heartsim_sim::tier2::ReentrySpec`) with tissue patches
  (APD / CV scaling by region, sphere, box or compartment, inert obstacles, APD mosaics), the initiation (S1–S2–S3 or burst pacing,
  cross-field stimulation, a pre-seeded rotating wave, or a `Tier2Snapshot` state file) and the tier-switch policy.
- `assets/scenarios/reentry/af_persistent.ron`: persistent atrial fibrillation (no P waves, f waves ≈ 0.15 mV in V1, irregularly irregular
  ventricular response at ≈ 100–130/min). Its atrial rate is ≈ 165/min, below clinical AF. Flutter, scar-related VT, torsades and VF
  presets are **not** included: no induction protocol produced a surviving rotor in the heart-shaped model.
- `SwitchingEngine`: runs Tier 1 until the scenario or an action (rapid pacing burst, S2/S3 extrastimuli, an unsynchronised shock) needs
  re-entry, continues the same simulation in Tier 2, and hands back to Tier 1 after 2 s without re-entry (a phase-singularity run of 0.6 s
  or an unexplained tissue activation at the AV-nodal input or lead tip; minimum dwell 3 s), keeping the beat timing and lesions.
- Tier 2 follows the timing engine's drug effects (`calibrate::retarget` re-solves the diffusivity, so short-APD tissue still conducts),
  applies an unsynchronised shock on the T wave of a normal beat as a field stimulus, and saves / restores its state
  (`Tier2Engine::snapshot`, `restore`).
- Pulmonary-vein isolation and cavotricuspid-isthmus ablation lines (`preset::pvi_lesions`, `preset::cti_lesions`).
- Simulator tab: a **Re-entry presets** list runs a preset on the switching engine; the strip, the 12-lead page and the 3-D heart show the
  forward-model ECG and the Tier-2 cells, and the therapy window, click-to-ablate and the timeline act on it. The status line shows the
  tier, the phase-singularity count and the achieved speed.
- User guide page *Re-entry presets*.
- Localisation with Project Fluent (brief B19): every user-visible string of the panels and tabs goes through `t!("key")`
  (`heartsim_ui::i18n`), with catalogues in `assets/locales/<language>/*.ftl` embedded at compile time. Italian is complete;
  German, French and Spanish are stubs that fall back to English. The language follows the operating system and can be
  changed in the new Settings window (the choice is remembered). Domain names (regions, coronary branches, lead sites,
  rhythm classes, limbs) are translated through `heartsim_ui::labels`.
- Settings window: language, high-contrast theme and reduced motion. Reduced motion stops the automatic rotation of the
  3-D heart and the defibrillator's shock flash.
- Keyboard shortcuts: Space pauses or resumes; ←/→ scrub while paused (Shift for 1 s steps); + / − change the simulation
  speed; 1–9 open a tab. They are listed in the Help tab and are off while a text box has the keyboard.
- Labelled transport controls (Run / Pause and the speed slider) so screen readers and AccessKit see their names.
- Tests (`crates/heartsim-ui/tests/i18n.rs`): every English key exists in Italian; stub languages define no unknown keys; the
  embedded catalogue list matches the files; every key used in code is defined in English; no hard-coded label text in the
  panels; switching language relabels the toolbar.

### Changed
- The timing engine no longer vetoes tissue-sensed atrial or ventricular activations with its own ERP, and classifies tissue-sensed
  ventricular activity as VT (cycle ≥ 250 ms) or VF (shorter), so a shock to a re-entry preset is scored as VT/VF rather than SVT.
- Tier-2 sensing: an activation within `sense_window_ms` (now 300 ms, was 150) of a timing event is that event's own conduction;
  `sense_gap_ms` (150 ms) is the new minimum spacing of fed-back activations.

### Not yet translated
- Tutorial pages and scenario texts (`assets/tutorials`, `assets/scenarios`), electrode presets and exercise texts, the
  descriptions of ischaemia presets and the detector's findings, the pacemaker preset codes, the Territory names, and the
  export preset descriptions. These remain English.

## [0.3.0] — 2026-11-04
Second tagged release: the Tier-1 and Tier-2 engines, the forward ECG, the clinical pages, the rhythm library, pacing,
therapy, tutorials and exports (briefs B03–B11, B13–B16, B20).

### Added
- Tabbed application: Simulator, 12-Lead ECG, Axis Trainer, Axis Quiz and Help.
- 12-lead page with three layouts (12 x 1, 6 x 2, clinical 3 x 4 plus rhythm strip) and a live hexaxial axis circle with per-lead QRS polarity.
- `heartsim_ecg::estimate_frontal_axis`: measures the QRS axis from leads I and aVF, and `GaussianSynth::qrs_axis_deg` gives the axis implied by the waves.
- Clinical strip and 12-lead pages (brief B07): sweep 12.5–200 mm/s, gain 5/10/20 mm/mV, screen calibration, grid toggle,
  monitor colours, scrolling and sweep-bar modes, Cabrera lead order, consecutive-segment time base on multi-column pages;
  60 s history with pause and drag-to-scrub (3-D view follows via a 10 Hz `SnapshotRing`); draggable calipers with
  Δt/bpm/ΔV read-out, snapping, shift-click to add, arrow-key nudge; P/R/T labels and PR/RR brackets from the B4 analyser;
  HR/PR/QRS/QT/QTc/axis read-out panel; PNG snapshot of the 12-lead page.
- Drugs, ischaemia and defibrillation (brief B14): `assets/drugs.ron` drug table (adenosine, verapamil, diltiazem,
  digoxin, flecainide, amiodarone, atropine, adrenaline, lidocaine, hyper-/hypokalaemia) with onset/hold/half-life
  kinetics (`heartsim_sim::pharma`); `Action::Stenosis` by coronary branch with the wavefront rule, injury current,
  infarct scar and presets (`heartsim_sim::ischaemia`); synchronised / unsynchronised shocks with charge time and
  per-rhythm success probability (`heartsim_sim::defib`); Tier-0 `SynthModulation`; Therapy window with drug tray,
  coronary-tree picker (territory highlight on the heart) and defibrillator.
- Exports and documentation (brief B20): new `heartsim-io` crate shared by the app and the CLI — 12-lead PDF (3 x 4 + lead II
  rhythm strip, A4/Letter landscape, patient-free header), 12-lead page and rhythm-strip PNGs, CSV, WFDB (format 16, 500 Hz,
  1000 units/mV), scenario RON and a deterministic share-bundle zip; Export / Import window in the app (drag-and-drop import
  of CSV, WFDB or bundles into the strip and 12-lead views for review with the calipers, `.ron` scenario files, window screenshot);
  `heartsim-cli run <scenario> --seconds … --out …` writing byte-identical files; mdBook user and developer guide in
  `docs/book` published to GitHub Pages by `.github/workflows/docs.yml`.

- Tier-1 anisotropic graph-eikonal activation engine (brief B03): wavefronts on the cell cloud driven by `TimingEngine` events,
  refractoriness, restitution, a fast endocardial layer per bundle, ablation; calendar queue with results identical on any thread count.
- ECG analysis (brief B04): Pan-Tompkins QRS detection, P/T boundaries, HR, PR, QRS, QT, QTc (Bazett, Fridericia), axes,
  regularity, wave marks and the heart-vector loop of the last beat.
- Tier-1 forward ECG (brief B05): precomputed electrode weight matrix from the cell cloud, single-electrode updates, per-wave gains.
- Multi-mesh renderer (brief B06): layers with opacity and contours, clip plane, instanced glyphs, CPU picking, PNG capture.
- Real heart in the 3-D view (briefs B08, B09): voltage, activation-time and APD maps with a colour-blind-safe scale and legend,
  anatomy panel, camera presets, click to stimulate, shift-click to ablate; rhythm picker, 3-D scrub, heart vector with
  vectorcardiogram planes, and a Rhythm Quiz tab.
- Electrode editor (brief B10): drag electrodes on the torso, placement presets (standard, Mason-Likar, posterior, right-sided,
  paediatric), misplacement exercises and a detector that explains them.
- Tier-0 scenario library (brief B11): 27 rhythms with teaching notes, sources, expected findings and golden ECG snapshots;
  `heartsim-cli validate-scenarios`.
- Pacing devices (brief B13): lead sites, capture thresholds, sensing, biventricular pacing, pacemaker-mediated tachycardia
  intervention, pacemaker panel and six new paced scenarios.
- Tutorial engine and scenario timeline editor (brief B15): reader panel with knowledge checks, self-study and tutor modes,
  saved progress, and two original tutorials (Basics, Cardiac axis).
- Tier-2 monodomain reaction-diffusion engine on masked voxels (brief B16): Aliev-Panfilov, Mitchell-Schaeffer and Fenton-Karma
  cell models, results independent of thread count, hand-over from Tier 1.

### Changed
- The default left-ventricular free wall has an endo-to-epi APD gradient and the septum a uniform APD, which makes the T wave upright.

### Fixed
- Tier 2 follows the timing engine's shock outcome: a synchronised shock waits for the R wave and a failed shock leaves the tissue alone.
- A heart that has not beaten yet is no longer classed as asystolic, which made an early shock fail.
- LAO and RAO camera presets were swapped; LAO now puts the camera at the patient's left.
- Tier-1 eikonal: a front reaching absolutely refractory tissue is blocked instead of being slowed until the tissue
  recovers (that let it re-excite the heart where short-APD ischaemic cells border slow-conducting ones).

### Known limitations
- Tier 1 takes about 60–85 ms per beat against a 15 ms budget, and Tier 2 at 64³ takes 46–62 ms per frame against 8 ms, so Tier 2 is
  not real time on the dev machine.
- Tier 2 has no GPU path yet and does not apply spatial `Action::SetRegion`.
- Two forward-model acceptance tests stay ignored (R-wave progression and fascicular axes) until the anatomy pack geometry is fixed.

## [0.2.0] — 2026-11-01
First tagged release: M0 foundation plus briefs B01 (timing engine), B02 (anatomy pipeline) and B12 (packaging).

### Added
- Cargo workspace (`core`, `geometry`, `sim`, `ecg`, `render`, `ui`, `app`, `cli`, `xtask`) with pinned toolchain, lints,
  `cargo-deny` policy, CI workflow (Linux/Windows/macOS tests, MSRV, wasm32 check).
- `heartsim-core`: `Millis`/`SimClock`, `Region`, 10-electrode → 12-lead derivation, frontal axis maths and classification,
  per-region `Parameters`, versioned RON `Scenario` with intervention `Action`s.
- `heartsim-geometry`: `TriMesh`, icosphere, `CellCloud` with 8-NN graph (distance + fibre alignment).
- `heartsim-sim`: `Engine` trait, AP templates, `TimingEngine` (SA node with respiration, AV node recovery curve, Mobitz II,
  complete block, junctional/ventricular escape) with rhythm tests.
- `heartsim-ecg`: lead vectors, event-driven Tier-0 12-lead synthesiser, ring buffers, min/max decimation, IIR filters, noise.
- `heartsim-render`: offscreen wgpu scene (colour + depth) with per-vertex scalar LUT colouring and blit into egui.
- `heartsim-ui`: paper-grid ECG strip painter, 3-D viewport widget (egui-wgpu callback).
- `heartsim-app`: eframe desktop app with live strip, 12-lead page, parameter toolbar, viewport.
- `heartsim-cli`: `synth` (CSV export) and `default-scenario`.
- Documentation: requirements, architecture, roadmap, 23 implementation briefs, research reports, Epicardio analysis.
- Packaging and release CI (brief B12): `Packager.toml` (cargo-packager) with app icon (`assets/icon.svg` → PNG/ICO/ICNS via
  `cargo xtask icons`), `.desktop` entry, `.heartsim.ron` association, macOS `Info.plist` extras and hardened-runtime
  entitlements; `.github/workflows/release.yml` (MSI + NSIS, notarised universal `.dmg`, AppImage + `.deb`, `SHA256SUMS`,
  cargo-about `THIRD_PARTY_LICENSES.html`, draft GitHub Release, per-artefact `--version` smoke tests); actionlint job in CI;
  `cargo xtask release-check | release-notes | licenses | prepare-packaging | version`; `heartsim --version`.
- `heartsim-sim` timing engine (brief B01): grouped `TimingParams` (`sinus`, `av`, `his_purkinje`, `escape`, `foci`,
  `accessory`, `pacer`) with documented units/ranges and RON round-trip; sinus pauses, SA exit block, sick sinus,
  overdrive suppression; ectopic foci (PAC/PVC, bigeminy/trigeminy, couplets/runs, parasystole); dual AV-nodal pathways with
  AVNRT loop, concealed conduction, adenosine (`Action::Drug`); accessory pathway with pre-excitation and orthodromic/
  antidromic AVRT; separate RBB/LBB/LAF/LPF edges with fixed and rate-dependent block; junctional rhythm with retrograde P;
  pacemaker channels (AOO/AAI/VOO/VVI/DOO/DDD/DDI with sensing, capture, blanking, PVARP, upper rate); `Event::origin` and
  `Event::chamber`; ladder-diagram `LadderSample` export; `TimingEngine::apply` for scenario actions; 18 acceptance tests in
  `crates/heartsim-sim/tests/rhythms.rs`.
- `heartsim-geometry` anatomy pipeline (brief B02): implicit-surface modelling with a marching-tetrahedra polygoniser
  (`implicit`), exact hash-grid k-NN (`spatial::HashGrid`, now also behind `CellCloud`), procedural idealised four-chamber
  heart (`procedural::idealised_heart`: truncated-ellipsoid ventricles with septum, spherical atria with septum and
  appendage, great-vessel stubs, valve rings; ~17.5 k cells on a 2.3 mm lattice with transmural depth, ±60° helix fibres,
  21 labelled regions, SA/AV node, His, bundle branches and fascicles as cell polylines, 22 landmarks, PMJ seed sets per
  fascicle, AHA 17 segments → coronary territories), procedural superellipsoid torso with the 10 standard + V3R/V4R/V7–V9
  electrode sites in the heart frame, vertex→cell hoods with inverse-distance weights, and the versioned, checksummed
  anatomy-pack format with `AnatomyPack::{procedural, save, load}` (`docs/anatomy-pack.md`).
- `assets/anatomy/default/`: the baked procedural pack (10 MB, loads in ≈ 60 ms) with its `LICENSE`.
- `cargo xtask bake-anatomy` (procedural path done; real-mesh path for the Strocchi/Rodero CC BY 4.0 cohort scaffolded
  with format detection and a stage plan) and `heartsim-cli anatomy-info <pack>`.
- Acceptance tests in `crates/heartsim-geometry/tests/anatomy_pack.rs`.

### Changed
- AV-node recovery time is now the H–A interval (last His output → atrial arrival), so Wenckebach emerges from the recovery
  curve; `erp_ms` is documented in those terms.
