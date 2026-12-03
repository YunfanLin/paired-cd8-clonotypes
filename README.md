# Paired CD8 clonotype workflow

Version 1.1.0 accompanies *An R workflow to quantify clonotype contributions to CD8 T cell state differences between paired head and neck tumor biopsies*. [The complete source patch](./source-v1.1.0.patch) contains 71 files. Git shows the R and Python scripts, documentation and license texts as ordinary additions. The fitted state classifier is the only file represented by a Git binary patch. No T cell receptor sequences, individual pathology records or patient-level expression matrices are in the code release.

## Restore the source

Run these commands from a parent directory where both `publication` and `reconstruction` are new names. The second directory is initialized as its own Git repository so that applying the patch writes only there.

```sh
git clone https://github.com/YunfanLin/paired-cd8-clonotypes.git publication
mkdir reconstruction
git -C reconstruction init -q
git -C reconstruction apply --binary --whitespace=nowarn --check ../publication/source-v1.1.0.patch
git -C reconstruction apply --binary --whitespace=nowarn ../publication/source-v1.1.0.patch
```

If you downloaded the patch instead of cloning, put it in a folder named `publication` and run the commands from `mkdir reconstruction` onward. The SHA-256 of `source-v1.1.0.patch` is `7b68db3697faed614a102311399e8d000e6e4866cff33e688921770447bc84a4`. Each reconstructed file is listed in `reconstruction/SHA256SUMS.txt`, apart from the checksum list itself. To verify that list on a system with `shasum`, run:

```sh
(cd reconstruction && shasum -a 256 -c SHA256SUMS.txt)
```

## Run the example

The example generates synthetic cells and completes the primary analysis in base R (tested with R 4.5.2). Use a new or empty output directory.

```sh
Rscript reconstruction/run.R example example-output
```

The reconstructed `README.md` explains how to analyze a new set of paired biopsies, reproduce the four study cohorts from the journal numerical supplement, and redraw six main and eight supplementary figures. The underlying public studies are GSE232240, GSE200996, GSE296954 and GSE286827. The independent GSE286827 analysis can also be rerun from its original GEO files and the supplied fitted state classifier. Reproducing all study figures requires the separate numerical supplement and the listed R packages. Some secondary figures use stored model probabilities and fitted coordinates. The package documentation distinguishes a figure redraw from a raw-data analysis.

## Licensing

The authors’ original code, documentation and fitted classifier are covered by the MIT license. Adapted figure routines retain the Apache License 2.0. After applying the patch, see `LICENSE`, `NOTICE.md` and `third_party/academic-figure-skill-Apache-2.0.txt` for the full notices. Original studies, external software and data repositories retain their own terms.
