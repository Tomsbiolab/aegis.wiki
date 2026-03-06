# **Aegis: Tutorials**

Welcome to the Aegis tutorial section! Here, you will find guided examples on how to leverage the **powerful and flexible Python-based suite for genomic annotation manipulation, analysis, and integration**. Aegis's **object-oriented framework** makes it intuitive to work with genomic data, enabling complex analyses through high-level commands.

#### **Part 1: Getting Started with Aegis – Loading Genomes and Annotations**

This introductory tutorial will guide you through the fundamental steps of initializing Aegis, loading a genome sequence, and parsing a GFF3 annotation file. You will learn how to create **`Genome` and `Annotation` objects**, which are the cornerstone for all subsequent analyses in Aegis. We will then demonstrate how to **generate and export basic gene sequences**, providing a hands-on understanding of Aegis's core functionalities.

Try it out in an iPython Notebook:
Access an interactive version of this tutorial [here](https://github.com/Tomsbiolab/aegis/blob/main/notebook/Tutorial1.ipynb)

# **Aegis: Tutorials**

Welcome to the Aegis tutorial section! Here, you will find guided examples on how to leverage the **powerful and flexible Python-based suite for genomic annotation manipulation, analysis, and integration**. Aegis's **object-oriented framework** makes it intuitive to work with genomic data, enabling complex analyses through high-level commands.

---

#### **Part 1: Getting Started with Aegis – Loading Genomes and Annotations**

This introductory tutorial will guide you through the fundamental steps of initializing Aegis, loading a genome sequence, and parsing a GFF3 annotation file. You will learn how to create **`Genome` and `Annotation` objects**, which are the cornerstone for all subsequent analyses in Aegis. We will then demonstrate how to **generate and export basic gene sequences**, providing a hands-on understanding of Aegis's core functionalities.

**Try it out in an iPython Notebook:** Access an interactive version of this tutorial [here](https://github.com/Tomsbiolab/aegis/blob/main/notebook/Tutorial1.ipynb)

---

#### **Part 2: The Aegis CLI**

Beyond its Python API, Aegis offers a robust **Command Line Interface (CLI)** designed for rapid, high-throughput manipulation of genomic files. This tutorial walks through a comprehensive suite of commands to "clean," filter, and transform the data. Availabe aegis commands are:

* **`tidy` and `reformat`**: Repair poorly structured GFF3 files (such as those with overlapping exons) and convert them into alternative formats like GTF.
* **`prune` and `subset`**: Selectively remove transcripts or isolate specific biotypes, such as generating a dedicated ncRNA annotation.
* **`rename` and `symbols`**: Automatically overhaul ID structures for consistency or enrich GFF3 by importing gene symbols from external tabular catalogs.
* **`extract proteins` and `summary`**: Generate protein sequences under different translation modes and report essential annotation statistics.

**Try it out in an iPython Notebook:** Access an interactive version of this tutorial [here](https://github.com/Tomsbiolab/aegis/blob/main/notebook/Tutorial2.ipynb)

---

#### **Part 3: Extending 3' Exons for 3'-Seq Analysis**

Standard genome annotations often suffer from truncated 3' and 5' UTRs, which can hinder the analysis of 3' end sequencing (3'-Seq) data. This tutorial demonstrates Aegis’s ability to perform **structural modifications** on genomic features.

Using an *Arabidopsis* dataset as a case study, we demonstrate how to load an annotation, programmatically **extend the 3' exons** of transcripts by a specified length, and export the modified results. This workflow is essential for capturing reads that map just beyond computationally predicted boundaries, allowing for a more accurate representation of UTR regions that may be missing from original GFF files.

**Try it out in an iPython Notebook:** Access an interactive version of this tutorial [here](https://github.com/Tomsbiolab/aegis/blob/main/notebook/Tutorial3.ipynb)