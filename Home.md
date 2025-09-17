# **Aegis: Annotation Extraction Genomic Integration Suite**

**Aegis** is a **powerful and flexible Python-based suite designed for the manipulation, analysis, and integration of genomic annotations**. It offers a robust, object-oriented framework for handling genomic data, facilitating complex analyses and data transformations through intuitive, high-level commands.

#### **Key Features**

*   **Object-Oriented Design**: Aegis represents genomic features (such as genes, transcripts, and exons) as a hierarchical system of Python classes, providing a clear and intuitive Application Programming Interface (API) for data manipulation. This approach means genomic features are treated as objects with properties and relationships, making code more readable, maintainable, and less prone to errors compared to traditional line-by-line processing. For example, a `Gene` object can contain `Transcript` objects, which in turn contain `Exon` and `CDS` objects.
*   **Comprehensive Annotation Handling**: It seamlessly parses, processes, and exports genomic annotations, specifically supporting the GFF3 format.
*   **Sequence Extraction**: Aegis allows for easy extraction of sequences for various genomic features, including genes, transcripts, Coding Sequences (CDS), proteins, and promoters.
*   **Comparative Genomics**: The suite can perform comparative analyses, such as identifying orthologs and syntenic regions across different species.
*   **Extensible and Modular**: Its modular design promotes easy extension and integration with other bioinformatics tools and pipelines.

#### **The Aegis Class System: Core Concepts**

The foundation of Aegis is its sophisticated class system, which models the hierarchical nature of genomic annotations, providing significant advantages:
*   **Data Integrity**: When a `Gene` object is updated, all its associated `Transcript` and sub-feature objects are updated accordingly, ensuring the annotation remains consistent.
*   **Complex Queries and Manipulations**: The object-oriented structure enables complex queries and manipulations that are difficult with text-based tools, such as retrieving all coding transcripts for a specific gene or calculating the total length of all exons in a transcript.
*   **Code Reusability**: The class-based design promotes reusing code, where a defined class for a genomic feature can be used across different parts of an analysis pipeline.

**Core Classes include**:
*   **`Genome`**: Represents an entire genome.
*   **`Scaffold`**: Represents a chromosome or scaffold within a genome.
*   **`Annotation`**: The primary container for genomic annotations.
*   **`Gene`**: Represents a gene.
*   **`Transcript`**: Represents a transcript, containing sub-features like `Exon`, `CDS`, and `UTR` objects.
*   **`Exon`, `CDS`, `UTR`, `Intron`**: Represent sub-features of a transcript.
*   **`Protein`, `Promoter`**: Represent other biological features.

#### **Getting Started**

To install Aegis, you can clone its GitHub repository and install dependencies using `pip`. It is designed to be used as a library in Python scripts, with examples provided for loading an annotation and extracting gene sequences.

#### **Tutorial**

See our [tutorial](../wiki/Tutorial) section for detailed and interactive code examples


#### **Contributions and Licensing**

Contributions to Aegis are welcomed through pull requests or by opening issues on the GitHub repository. Aegis is licensed under the **GNU General Public License v3.0**.