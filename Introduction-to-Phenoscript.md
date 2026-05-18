# General Rules for Writing Phenoscript Descriptions

## Main Steps in the Workflow

The Phenoscript sidebar guides you through three steps to produce a semantic knowledge base from your species descriptions.

**Step 1 — Write & Convert**
Write your phenotype description in a `.yphs` file, then click **Convert to OWL + Text** to generate an OWL ontology file and a natural-language description (HTML / Markdown). Use **Check Syntax** to validate the file before conversion. This step is powered by Docker.

**Step 2 — Build Knowledge Base**
Click **Get / Update Ontologies** to download and merge the ontologies declared in `phs-config.yaml`. Then click **Make KB (OWL → KB)** to materialise the ABox using the Whelk reasoner and produce `output/kb/<project>-kb.ttl`. This step is also powered by Docker.

**Step 3 — Submit**
Click **Prepare for Submission** to validate SHACL logs and package your phenotypes into a `.zip` file for repository upload.

---

## Main Features

**YPHS → PHS Preview**

Right-click any `.yphs` file in the editor and choose **YPHS → PHS (preview)** to instantly render the YAML-embedded phenotype blocks into a human-readable `.phs` preview. No file is saved to disk.

**Ontology Term Info**

Place the cursor on any ontology term in a `.yphs` or `.phs` file and press **⇧⌘E** (macOS) / **Shift+Ctrl+E** (Windows/Linux), or right-click → **PHS: Show Term Info**. A panel will open showing the term's label, definition, and synonyms fetched from the relevant ontology.

---

## Semantic Statements

Phenoscript is based on the **Entity–Quality (EQ) syntax**: an *entity* represents an anatomical structure (e.g., fore tibia) and a *quality* describes a property of that structure (e.g., red). Together, they form a semantic statement.

Statements are expressed as a sequence of **nodes (N)** and **edges (.E)**, where nodes are anatomical entities or their qualities, and edges are the relationships between them. For example, "fore leg is red" is written as:

```py
aism-fore_leg .ro-has_characteristic pato-red;
```

```mermaid
graph LR
    A("aism-fore_leg") -- .ro-has_characteristic --> B(pato-red)
    linkStyle default stroke:#0077be
```


The prefixes (`aism-`, `pato-`, `ro-`) indicate which ontology each term comes from. Morphological descriptions typically draw on more than a dozen ontologies.

**Rules for statements:**
- Edges are indicated by a preceding dot `.` — inserted automatically when a snippet is selected.
- Each statement must begin and end with a node.
- Statements can be as long as needed.
- Every statement must end with a semicolon `;`.

```py
# Correct — ends with a node
N .E N .E N;

# Incorrect — ends with an edge
N .E N .E;
```

**Comments** are marked with `#` and are ignored by the converter. Use them to annotate your descriptions.

---

## Nodes: `N`

There are three types of nodes: **class nodes**, **numerical nodes**, and **string nodes**.

- **Class nodes** correspond to ontology classes. Selecting a snippet marked `(C)` creates a class node — Phenoscript will generate an individual belonging to that class in the output OWL file.

- **Numerical nodes** come in two subtypes:
  - *Integer* (e.g., `2`) — used for counts such as the number of digits.
  - *Real* (e.g., `2.0`) — used for measurements such as length.

- **String nodes** are enclosed in single quotes (`' '`) or double quotes (`" "`). Any text can be used.

**Example:**

```py
uberon-male_organism .rdfs-label 'Helictopleurus sicardi';
uberon-male_organism .iao-has_measurement_value 2.0;
```

Here, `uberon-male_organism` is a class node, `'Helictopleurus sicardi'` is a string node, and `2.0` is a numerical (real) node.

---

## Edges: `.E`

Edges correspond to three types of ontology properties:

| Type | Abbreviation | Connects | Used in reasoning? |
|------|-------------|----------|--------------------|
| Object property | **OP** | class node → class node | ✅ |
| Data property | **DP** | class node → string or number | ✅ |
| Annotation property | **AP** | any node → any node | ❌ |

VS Code snippets label each edge as **(OP)**, **(DP)**, or **(AP)**. Phenoscript does **not** enforce correct edge usage, so care is required.

**Example:**

```py
uberon-male_organism .rdfs-label 'Helictopleurus sicardi';
uberon-male_organism .iao-has_measurement_value 2.0;
```

In this example, `.rdfs-label` is an AP edge and `.iao-has_measurement_value` is a DP edge.

---

## Aliases for Edges

Phenoscript provides short **aliases** for the most commonly used edges to improve readability:

| Alias | Property |
|-------|----------|
| `>` | [has_part](http://purl.obolibrary.org/obo/BFO_0000051) |
| `<` | [part_of](http://purl.obolibrary.org/obo/BFO_0000050) |
| `>>` | [has_characteristic (= bearer_of)](http://purl.obolibrary.org/obo/RO_0000053) |
| `<<` | [inheres_in](http://purl.obolibrary.org/obo/RO_0000052) |
| `->` | [encircles](http://purl.obolibrary.org/obo/AISM_0000078) |
| `<-` | [encircled_by](http://purl.obolibrary.org/obo/AISM_0000079) |
| `\|>\|` | [increased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015007) |
| `\|<\|` | [decreased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015008) |

Use `>` (`has_part`) to express part–whole relationships between anatomical structures, and `>>` (`has_characteristic`) to assign a quality to a structure.

```py
# A male specimen with a red fore leg:
uberon-male_organism > aism-fore_leg >> pato-red;
```

---

## Code Blocks

A complete morphological description links a specimen to its taxonomy and traits. In Phenoscript, all statements must be placed inside an **OTU (Operational Taxonomic Unit)** block. Each OTU block typically corresponds to one specimen.

An OTU block has two subblocks:
- `DATA` — specimen metadata: taxonomy, catalogue number, labels.
- `TRAITS` — trait statements describing morphological features.

```py
OTU = {
  DATA = {}   # taxonomy and specimen metadata
  TRAITS = {} # morphological trait statements
}
```

Multiple OTU blocks are allowed per file, but the recommended practice is to keep different species in **separate files** rather than in multiple OTU blocks within a single file. To insert an OTU block, use the snippet `tmp: Insert OTU`.

---

## YAML Blocks: A Shorthand for Specimen Data

Specifying full taxonomy and specimen metadata as raw Phenoscript statements can be lengthy:

```py
DATA = {
  uberon-male_organism:genus_species[this = True, linksTraits = True, cls = 'uberon-adult_organism', cls = 'dwc-Preserved_Specimen'] .rdfs-label '_ORG_Genus species';
  uberon-male_organism:genus_species .dwc-Catalog_Number 'CATALOG_NUMBER';
  uberon-male_organism:genus_species .ro-has_role_in_modeling cdao-TU .iao-denotes taxrank-species:yml-2db3c3;
  taxrank-species:yml-2db3c3 .dwc-Taxon_ID_taxonID 'https://www.gbif.org/species/GBIF_ID';
  taxrank-species:yml-2db3c3 .rdfs-label 'tax_Genus species';
  taxrank-species:yml-2db3c3 .phs-represents_specimen uberon-male_organism:genus_species;
  uberon-male_organism:genus_species .phs-represents_taxon taxrank-species:yml-2db3c3;
}
```

```mermaid
graph LR
    ORG("uberon-male_organism:genus_species<br/>AND uberon-adult_organism<br/>AND dwc-Preserved_Specimen")
    ORG -- .rdfs-label --> LABEL("'Genus species'")
    ORG -- .dwc-Catalog_Number --> CAT("'CATALOG_NUMBER'")
    ORG -- .ro-has_role_in_modeling --> TU(cdao-TU)
    TU -- .iao-denotes --> TAX("taxrank-species:yml-2db3c3")
    TAX -- .dwc-Taxon_ID_taxonID --> GBIF("'gbif.org/.../GBIF_ID'")
    TAX -- .rdfs-label --> TLABEL("'tax_Genus species'")
    TAX -- .phs-represents_specimen --> ORG
    ORG -- .phs-represents_taxon --> TAX

    linkStyle default stroke:#0077be
    style LABEL fill:#ffd580
    style CAT fill:#ffd580
    style TLABEL fill:#ffd580
    style GBIF fill:#ffd580
```


To simplify this, Phenoscript supports **YAML blocks** that express the same information in a compact, table-like format. The example below describes a preserved male adult specimen (*Carabus nemoralis*, voucher `Luomus:123`) that is red and oval:

```py
OTU = {
  DATA = {
    #>>>YAML described_species
    described_species:
        .id: carabus_nemoralis
        .rdfs-label: 'Carabus nemoralis'
        .gbif_id: 'https://www.gbif.org/species/8056040'
        .dwc-Catalog_Number:
            - 'Luomus:123'
        .is_a:
            - uberon-male_organism
            - uberon-adult_organism
            - dwc-Preserved_Specimen
    #<<<YAML
  }

  TRAITS = {
    this >> pato-red;
    this >> pato-convex;
  }
}
```

**Key points:**

- There are two file formats: `.yphs` (default) — a mix of YAML and Phenoscript — and `.phs` — pure Phenoscript. YAML blocks are only available in `.yphs` files.
- To see how a YAML block expands into a graph, right-click the active file and select **YPHS → PHS**.
- Always use a GBIF identifier to link your taxon to a global registry. Search for species at [gbif.org/species/search](https://www.gbif.org/species/search?q=).
- To insert template snippets for existing species, start typing `tmp` and select **Tmp: Described species**. For new species not yet in GBIF, use **Tmp: New species** (requires a ZooBank ID and a GBIF ID for the parent genus).
- The keyword `this` in `this >> pato-red` refers to the first class listed under `.is_a` — in the example above, `uberon-male_organism`. Because morphological traits always belong to a specific organism individual, `this` acts as a convenient shorthand so you do not need to repeat the full node name on every line.

**Example:**

```py
# YAML block for new species

#>>>YAML new_species
new_species:
    .id: genus_species
    .rdfs-label: 'Genus species'
    .zoobank_id: 'http://zoobank.org/ZOOBANK_ID'
    .dwc-Parent_Name_Usage_ID: 'https://www.gbif.org/species/GBIF_ID_of-Parent-Genus'
    .dwc-Catalog_Number:
        - 'CATALOG_NUMBER'
    .is_a:
        - uberon-male_organism
        - uberon-adult_organism
        - dwc-Preserved_Specimen
#<<<YAML
```


---



## Negation Operator: `!`

The `!` operator expresses the **absence** of a structure. Place it before the relevant edge.

```py
# Protibia is absent:
uberon-male_organism:id-1 !> aism-protibia;
```

This creates an individual of class `uberon-male_organism AND NOT (has_part SOME aism-protibia)`. No separate individual is created for the absent structure, since its absence implies it was not observed.

> Only certain OP edges can be used with `!` — currently `has_part` and `encircles`. Many other negations have no well-defined ontological meaning.

---

## Personalized Tags: `:`

When the same individual is referenced on multiple lines, a **tag** is used to indicate that all occurrences refer to the same individual. Tags are alphanumeric identifiers attached to a node via the `:` operator.

Without a tag, Phenoscript treats each occurrence of a class name as a **different** individual, which can lead to logical errors — for example, a specimen being described as having two separate organisms' worth of traits.

Use the **id tag** snippet to generate a unique random alphanumeric tag automatically.

**Without tag — two separate individuals (incorrect):**

```py
uberon-male_organism >> pato-red;
uberon-male_organism >> pato-convex;
```

```mermaid
graph LR
    A("uberon-male_organism") -- .ro-has_characteristic --> B(pato-red)
    D("uberon-male_organism") -- .ro-has_characteristic --> C(pato-convex)
    linkStyle default stroke:#0077be
```

**With tag — one individual (correct):**

```py
uberon-male_organism:id-1 >> pato-red;
uberon-male_organism:id-1 >> pato-convex;
```

```mermaid
graph LR
    A("uberon-male_organism:id-1") -- .ro-has_characteristic --> B(pato-red)
    A("uberon-male_organism:id-1") -- .ro-has_characteristic --> C(pato-convex)
    linkStyle default stroke:#0077be
```


## Node Lists: `(N1, N2, N3)`

A **node list** allows one node to be linked to multiple nodes simultaneously using compact notation. The syntax `N1 .E (N2, N3, N4)` means that N1 is linked to each of N2, N3, and N4 via `.E`.

```py
# Assign two qualities to the same organism at once:
uberon-male_organism >> (pato-red, pato-convex);
```

This is equivalent to writing the two statements separately:

```py
uberon-male_organism:id-1 >> pato-red;
uberon-male_organism:id-1 >> pato-convex;
```

---