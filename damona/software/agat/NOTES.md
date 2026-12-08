## Notes on the AGAT container

- Built from the upstream `v1.7.0` tag with Debian trixie Perl/BioPerl packages, all frozen
  at the `snapshot.debian.org` date 20261123T000000Z. `agat --version` prints `v1.7.0`.
- R and `Statistics::R` are included for the plotting options (`agat_sp_statistics.pl -d`,
  `agat_sp_manage_introns.pl --plot`, `agat_sp_manage_UTRs.pl`,
  `agat_sp_kraken_assess_liftover.pl`), and `samtools` for the BAM input of
  `agat_convert_minimap2_bam2gff.pl`.
- `$HOME` is not needed, but the working directory must be writable: AGAT creates
  `agat_log_<input>` there (disable with `agat config --expose --no-log`). Scripts reading a
  FASTA file also write a `.index` file next to it.
- `agat_config.yaml` and `feature_levels.yaml` found in the working directory take priority
  over the shipped ones (`agat config --expose`, `agat levels --expose`).
- `agat_sp_prokka_fix_fragmented_gene_annotations.pl` may query remote services and then needs
  network access.
- Known upstream bugs in AGAT 1.7.0:
  - `agat_sp_manage_UTRs.pl -p` fails unless a filter (`-3`, `-5` or `-b`) is given, and can
    still fail when no gene falls below the `-n` threshold.
  - `agat_sp_kraken_assess_liftover.pl -p -o <prefix>` ignores the prefix for its gene list and
    plot file names, and prints Perl warnings. Its PDF output has not been verified.
