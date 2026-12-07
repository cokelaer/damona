## Version

Upstream tags the release `sage-v4.2` and `sage -version` prints `Sage version 4.2`. The damona
key is padded to `4.2.0` to follow the `X.Y.Z` convention; there is no upstream `4.2.0`.

The container is built from source at commit `b17f238db911631cf86baf05402f65df55b1dc88`.

## Usage

    sage -Xmx16g -tumor SAMPLE -tumor_bam tumor.bam ... -output_vcf out.vcf.gz

JVM options (`-Xm*`, `-Xs*`, `-XX*`, `-D*`) are passed to java, everything else to SAGE. The
default maximum heap is 2g so that a forgotten option cannot take over the machine; real data
needs a larger `-Xmx`.

## R

The `-bqr_write_plot` option calls `Rscript`, so the container ships R with ggplot2, dplyr, tidyr
and patchwork from Debian. The other R packages of the upstream Dockerfile (VariantAnnotation,
GenomicRanges) are not used by the script found in the SAGE jar and are left out. SAGE only logs
an error if the plot fails: check for the `.png` file.

## Reproducibility

Pinned: git tag and commit, builder image (`maven:3.9.11-eclipse-temurin-17-noble`), runtime
image (`debian:bookworm-20261123-slim`), apt packages (versions, plus a snapshot.debian.org
date for their dependencies).

Not pinned by this recipe:

- base images are referred to by tag, not by digest
- Maven artifacts are downloaded at build time. The versions are those of the upstream `pom.xml`
  files; plugins without an explicit version there follow the defaults of Maven 3.9.11. No
  checksums are verified beyond Maven's own
- the jar embeds its build date, so two builds are not bit-identical
