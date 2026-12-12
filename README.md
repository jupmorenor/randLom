# RandLom

[English](README.md) | [Español](README.es.md) | [日本語](README.ja.md)

RandLom is a desktop application for modifying a **Legend of Mana** PlayStation 1 disc image. It extracts the selected image, applies the requested randomizers to the game's files, and builds a new BIN/CUE image.

The interface is available in English, Spanish, and Japanese. Use the **Language** menu to switch languages; the change applies immediately.

## Development note

RandLom was developed with assistance from artificial intelligence tools. The project author remains responsible for the code, design decisions, and releases.

## Features

### Seed

Choose **Add seed** to enter a numeric seed. If you leave it unset, RandLom creates a random seed when generation starts and displays the value used. Keep that value to reproduce a run with the same selections.

After a seed exists, use **New seed** to replace it with another random value. This is useful if a seed does not produce a compatible arrangement for an option—for example, when scene-transition constraints leave no coherent set of destinations. Try another seed and generate again. A new seed changes the results for all enabled randomizers; save it if you want to reproduce that run.

### Autorun

Enable **Autorun** to invert the game's run-button condition in the FIELD overlay. The patch changes only the conditional branch: holding Circle or L1 walks, while releasing both enables running. When disabled, the game's original behavior is preserved.

### Randomize items

Enable **Randomize items** to reveal the item randomization options:

- **Chests**: randomizes the items found in chests.
- **Item drops**: randomizes direct item drops from enemies.
- **Equipment drops**: replaces the material used by equipment items dropped by enemies. The material is selected from the game's primary material catalog and may appear more than once.

Chests and item drops can be enabled together. In that case, their existing destinations draw from the same pool of eligible non-equipment items, with replacement; the same item can be assigned to multiple destinations. If only one of the two options is enabled, only that destination type is changed. Equipment drop materials are randomized independently.

### Item shops

Enable **Item shops** to reveal:

- **Normal item shops**: shuffles the items already present in normal shop slots, preserving the existing slots and their prices.
- **Equipment shops**: changes the materials used by weapons, armor, and instruments sold in equipment shops, and recalculates their material-dependent derived values.

### Randomize artifacts

**Randomize artifacts** permutes eligible artifact IDs across scene unlock commands and the direct grants in FIELD's default-land routine. It excludes the required Mailbox (`0x00`), Flames (`0x17`), which is a special story-state land, unnamed or unused land records, and Lucemia's second-form record. The randomizer does not add reward destinations and preserves the eligible artifact pool without replacement.

Artifact availability can be part of story progression. Some events may check for a specific artifact or depend on its placement, so this option can make progression difficult or block an event. The randomizer does not adjust those dependencies. Back up your saves and preferably start a new game when using this option; already-unlocked artifacts in an existing save are not changed retroactively.

### Artifacts and lands

Enable **Artifacts and lands** to reveal additional world-map options:

- **Randomize artifacts**: see the progression warning above.
- **Land levels**: permutes the 63 nonzero rank entries in FIELD's distance-to-monster-level table, keeping rank zero fixed. It preserves the table's existing level values and their frequency, while changing which levels correspond to each rank. The game's difficulty setting and event-specific level limits still apply.
- **Essence levels**: shuffles each of the eight spirits' initial strengths across the artifact table, preserving each spirit's distribution and the placement flags. The resulting land levels also depend on terrain and neighboring lands; the change is applied when lands are placed, so existing saves may retain levels already calculated.

### Scene transitions

Enable **Scene transitions** and choose one of the mutually exclusive modes:

- **Local**: shuffles compatible room destinations within the same land. Scene files are grouped by their land prefix, including scenes stored under both `INFO` and `MAPINFO`. It does not preserve paired return doors.
- **Local with return**: shuffles compatible reciprocal door pairs within the same land, so returning through the arrival doorway leads back to the scene you left.
- **Global with return**: shuffles compatible reciprocal doors across lands while keeping their paired return. Event exits are also randomized in a separate pool; those exits do not gain a return door.
- **Global extreme**: permutes compatible transitions across the game, including event exits, world-map exits and special destinations where possible. It does not preserve a return route.

All four modes update conditional variants of a logical exit together and exclude debug scenes (`BTL`, `DMY`, `MID`) and initialization scenes (`INIT`). Local modes preserve scripted event exits and world-map exits. A destination's scene, object, audio and spawn travel together without changing script sizes. Global modes keep ordinary doors separate from event exits so a doorway is not assigned an arrival that only has a scripted way out. Event conditions are preserved: reaching a scene does not force its dialogue or boss event to run, and this static check cannot guarantee story progression. The return guarantee applies to the paired doors, not to one-way event exits.

### Disc-image validation

Before extraction, RandLom checks for the North American game ID `SLUS_010.13` or Japanese ID `SLPS_021.70`. An image that does not contain either ID is rejected. The Japanese ID is recognized, but randomizer behavior has **not been verified against the Japanese release**.

## Create a modified image

1. Start RandLom and choose the interface language from **Language** if needed.
2. Select a Legend of Mana PlayStation 1 disc image. The file picker accepts `.cue`, `.bin`, and `.img` files. Select the CUE sheet for multi-track discs. Raw `.bin` and `.img` images must use 2352-byte sectors; ordinary 2048-byte ISO images are not supported by `dumpsxiso`.
3. Optionally enter a numeric seed. If omitted, RandLom generates one and displays it.
4. Enable the randomization sections and individual options you want. Select at most one scene-transition mode.
   If you enable **Randomize artifacts**, be aware that changing artifact grants can interfere with story progression; see the warning above.
5. Click **Generate**. RandLom validates the game ID before proceeding.
6. If `mkpsxiso` is not installed beside the application, approve its download. RandLom downloads the latest GitHub release archive matching the current operating system and, when available, architecture. This download requires an internet connection.
7. If you did not enter a seed, RandLom creates one and displays it. Review the seed in the generation confirmation dialog and accept to continue.
8. RandLom extracts the disc files and applies the selected changes.
9. Choose an output folder. RandLom builds `legend_of_mana.bin` and `legend_of_mana.cue` in that folder.
10. When the build succeeds, you are ready to play.

Keep both the BIN and CUE files together when using the generated image. The extracted `legend_of_mana` folder is currently kept after generation for debugging; remove it manually when it is no longer needed. If generation is cancelled after extraction but before the build finishes, the extraction also remains in the application directory.

## Requirements and compatibility

### Run from source

- Python **3.10 or newer**.
- PyQt6 **6.7 or newer** (`PyQt6>=6.7` in the project dependencies).
- Internet access the first time `mkpsxiso` must be downloaded.
- A supported operating system: Windows, Linux, or macOS. The application selects an `mkpsxiso` release asset for the current platform and architecture; availability depends on the assets published by the upstream project.

Set up a virtual environment and install the dependency:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install "PyQt6>=6.7"
python main.py
```

On Linux or macOS:

```bash
source .venv/bin/activate
python -m pip install "PyQt6>=6.7"
python main.py
```

### Prebuilt releases

GitHub Actions builds the application with Python **3.12** for:

- Windows x64 (`RandLom-windows-x64.zip`)
- Linux x64 (`RandLom-linux-x64.tar.gz`)
- macOS ARM64 (`RandLom-macos-arm64.zip`)

The file picker accepts `.cue`, `.bin`, and `.img`. Select a CUE sheet for multi-track discs. Raw BIN/IMG images must use 2352-byte sectors; ordinary 2048-byte ISO images are not supported by `dumpsxiso`.

## Dependencies

- [Python](https://www.python.org/) 3.10+ when running from source.
- [PyQt6](https://pypi.org/project/PyQt6/) 6.7+ for the desktop interface.
- [mkpsxiso](https://github.com/Lameguy64/mkpsxiso) for extracting and rebuilding PlayStation images. RandLom downloads the latest compatible upstream release archive on demand; its version is not pinned by this project.

## Releases

Download a package from the repository's [GitHub Releases](https://github.com/jupmorenor/randLom/releases) page. The release workflow publishes the Windows, Linux, and macOS artifacts listed above.

## Acknowledgments

Special thanks to [Celophi](https://github.com/celophi), author of [lom-decomp](https://github.com/celophi/lom-decomp). Without this project, developing RandLom would have taken much longer. Its documentation and research have been invaluable to understanding Legend of Mana's files and implementing the randomizers.
