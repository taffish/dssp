# dssp

`dssp` packages DSSP for TAFFISH.

Package identity:

- name: `dssp`
- command: `taf-dssp`
- kind: `tool`
- version: `4.6.1-r1`
- license: Apache-2.0
- upstream: <https://github.com/PDB-REDO/dssp>

## What This App Packages

DSSP assigns secondary structure from atomic coordinates. The packaged
upstream executable is `mkdssp`, the command-line program that calculates DSSP
annotations from PDB or mmCIF input. DSSP does not predict secondary structure.

This app builds DSSP from the upstream `v4.6.1` Git tag. The GitHub Releases
page currently lists `v4.5.8` as the newest published release entry, but the
repository has newer stable tags, including `v4.6.1`; this package follows the
tag-based upstream policy used by TAFFISH Hub.

## Scope

This app supports:

- `mkdssp` CLI execution.
- PDB and mmCIF input, including gzip-compressed input files.
- Default annotated mmCIF output with DSSP categories.
- Legacy fixed-column DSSP output with `--output-format=dssp`.
- Optional accessibility calculation in mmCIF output with
  `--calculate-accessibility`.
- Custom compound and dictionary paths through upstream options such as
  `--components`, `--extra-compounds`, and `--mmcif-dictionary`.

This app does not include the optional Python module. Upstream documents that
module as an opt-in CMake build mode; this TAFFISH app focuses on the CLI
runtime used by workflows.

## Container Contents

- `mkdssp`: DSSP 4.6.1 command-line executable.
- `/opt/dssp/share/libcifpp/mmcif_pdbx.dic`: installed mmCIF dictionary from
  the bundled libcifpp build.
- `/opt/dssp/share/libcifpp/dssp-extension.dic`: DSSP dictionary extension.
- `/opt/dssp/share/libcifpp/components.cif`: wwPDB Chemical Component
  Dictionary snapshot required by libcifpp compound lookup. It is built from a
  checksum-verified `components.cif.gz` source snapshot and stored uncompressed
  because this is the reliable runtime format for libcifpp compound lookup.
- `/opt/dssp/share/doc/dssp`: upstream README, changelog, manual, and source
  build marker.
- `/opt/dssp/share/testdata`: small upstream fixtures used by smoke tests.

The image builds `libmcfp` v1.4.2 and `libcifpp` v10.0.2 through the upstream
CMake CPM configuration. The runtime keeps the installed dictionaries and CCD
component table required for normal offline `mkdssp` execution.

## Usage

Show wrapper and upstream help:

```sh
taf-dssp --help
taf-dssp -- --help
taf-dssp mkdssp --version
```

Annotate a structure and write default mmCIF output:

```sh
taf-dssp mkdssp input.cif output.dssp.cif
```

Read compressed mmCIF input and write to stdout:

```sh
taf-dssp mkdssp input.cif.gz > output.dssp.cif
```

Write legacy DSSP format:

```sh
taf-dssp mkdssp --output-format=dssp input.pdb output.dssp
```

Calculate solvent accessibility in mmCIF output:

```sh
taf-dssp mkdssp --calculate-accessibility input.cif output.dssp.cif
```

Use an explicit dictionary path:

```sh
taf-dssp mkdssp --mmcif-dictionary /path/to/mmcif_pdbx.dic input.cif output.cif
```

## Command Mode

`taf-dssp` uses the standard TAFFISH tool-app command mode. Use the explicit
upstream command form for normal data runs:

```sh
taf-dssp mkdssp input.cif output.dssp.cif
```

This avoids ambiguity when the first upstream argument is an input file path.
Use `taf-dssp -- --help` and `taf-dssp -- --version` only for option-leading
upstream arguments.

Automatic command mode is enabled for the container runtime. For example,
`taf-dssp mkdssp --version` runs the packaged upstream command explicitly.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| PDB file | Atomic coordinate input | PDB input must be well-formed; upstream notes that PDB files need a CRYST1 record. |
| mmCIF file | Atomic coordinate input | Preferred modern input format. |
| `.gz` input | Compressed PDB or mmCIF input | Supported by upstream. |
| dictionary / components files | Optional overrides | Use upstream `--components`, `--extra-compounds`, or `--mmcif-dictionary`. |

When reading legacy PDB input, mkdssp may first report that the file is not an
mmCIF file before falling back to PDB parsing. Treat the command exit status and
the requested output file as the success criteria.

## Outputs

By default DSSP writes annotated mmCIF output. The output includes secondary
structure annotations in mmCIF categories such as `_struct_conf`. Use
`--output-format=dssp` to request the legacy DSSP fixed-column format.

If no output file is provided, `mkdssp` writes output to stdout. If an output
filename is provided, upstream chooses the format from the extension unless
`--output-format` is set.

## Resources and Platform

No external DSSP databank is required to run `mkdssp` on user-provided
structures. The image includes the wwPDB Chemical Component Dictionary file
needed by libcifpp for compound lookup. The full precomputed DSSP databank
available from the DSSP website is a separate data resource and is not packaged
in this tool image.

This app is declared for native `linux/amd64` and `linux/arm64` builds. The
image is source-built on Ubuntu 24.04 with a C++20 compiler and pinned upstream
tags for the DSSP source plus its CMake-managed dependencies.

## Boundaries

The optional Python module is not built. Use a dedicated Python environment or
a future Python-focused app if that API is needed.

The packaged runtime includes the dictionaries and CCD component table needed
for ordinary local `mkdssp` execution, but it does not mirror or download the
public DSSP databank from `pdb-redo.eu`.

The upstream manual and smoke fixtures are retained, but the upstream CTest
suite and Python tests are not shipped in the final runtime image.

## Testing

The smoke test covers:

- upstream tag identity and source archive SHA256 marker
- installed mmCIF dictionary, DSSP extension dictionary, and CCD components
  file
- `mkdssp --version` and `mkdssp --help`
- dynamic-library completeness for `mkdssp`
- real compressed mmCIF input to annotated mmCIF output
- real compressed PDB input to legacy DSSP output

It does not replace full scientific validation on production structures,
large PDB-scale batches, custom dictionaries, or the optional Python module.

## License and Citation

TAFFISH app packaging: Apache-2.0.

DSSP is distributed under the BSD-2-Clause License. The upstream license notice
is retained under `/opt/dssp/share/licenses/dssp`.

Primary current citation:

Hekkelman ML, Salmoral DA, Perrakis A, Joosten RP. DSSP 4: FAIR annotation of
protein secondary structure. Protein Science. 2025;34(8):e70208.
<https://doi.org/10.1002/pro.70208>

Original DSSP algorithm citation:

Kabsch W, Sander C. Dictionary of protein secondary structure: pattern
recognition of hydrogen-bonded and geometrical features. Biopolymers.
1983;22:2577-2637.
