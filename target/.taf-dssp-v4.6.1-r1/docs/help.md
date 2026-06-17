dssp 4.6.1-r1

Purpose:
  Assign protein secondary structure from atomic coordinates using the
  upstream mkdssp command-line tool.

Usage:
  taf-dssp -- --help
  taf-dssp -- --version
  taf-dssp mkdssp input.cif output.dssp.cif
  taf-dssp mkdssp --output-format=dssp input.pdb output.dssp

Common workflows:
  taf-dssp mkdssp input.cif.gz > output.dssp.cif
  taf-dssp mkdssp --calculate-accessibility input.cif output.dssp.cif
  taf-dssp mkdssp --output-format=dssp input.pdb output.dssp
  taf-dssp mkdssp --mmcif-dictionary mmcif_pdbx.dic input.cif output.cif

Packaged command:
  mkdssp    DSSP 4.6.1 CLI

Installed runtime files:
  /opt/dssp/share/libcifpp/mmcif_pdbx.dic
  /opt/dssp/share/libcifpp/dssp-extension.dic
  /opt/dssp/share/libcifpp/components.cif
  /opt/dssp/share/doc/dssp

Inputs:
  input.cif          mmCIF coordinate input
  input.pdb          PDB coordinate input
  input.cif.gz       gzip-compressed coordinate input
  dictionary files   optional overrides with upstream dictionary options

Key outputs:
  annotated mmCIF    default output with DSSP categories
  legacy DSSP        fixed-column format with --output-format=dssp

Notes:
  DSSP assigns secondary structure; it does not predict it.
  The wwPDB components dictionary needed by mkdssp is included.
  No external DSSP databank is required for local mkdssp calculations.
  The optional upstream Python module is not included in this app.
  The public precomputed DSSP databank is not packaged in this image.
  Use "taf-dssp mkdssp ..." when the first upstream argument is a file path.
  PDB input may print a non-mmCIF parse warning before fallback succeeds;
  check the exit status and requested output file.

Detailed documentation:
  https://pdb-redo.eu/dssp
  https://github.com/PDB-REDO/dssp/blob/v4.6.1/doc/mkdssp.md
  https://github.com/PDB-REDO/dssp

Wrapper options:
  taf-dssp --help       Show this TAFFISH help.
  taf-dssp --version    Show TAFFISH wrapper version.
  taf-dssp --compile    Compile the TAFFISH wrapper.
  taf-dssp -- --help    Pass option-leading arguments to mkdssp.
