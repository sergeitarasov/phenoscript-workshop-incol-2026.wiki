
# General rules for writing Phenoscript descriptions.

## Main steps in the workflow

The sidebar guides you through three steps to produce a semantic knowledge base from your species descriptions.

**Step 1 — Write & Convert**
Write your phenotype description in a `.yphs` file, then click **Convert to OWL + Text** to convert it to OWL ontology and a natural-language description (HTML / Markdown). Use **Check Syntax** to validate the file before conversion. Powered by Docker.

**Step 2 — Build Knowledge Base**
Click **Get / Update Ontologies** to download and merge the ontologies declared in `phs-config.yaml`. Then click **Make KB (OWL → KB)** to materialise the ABox with the Whelk reasoner and produce `output/kb/<project>-kb.ttl`. Powered by Docker.

**Step 3 — Submit**
Click **Prepare for Submission** to validate SHACL logs and package your phenotypes into a `.zip` for repository upload.




## Main features

YPHS → PHS Preview

Right-click any `.yphs` file in the editor and choose **YPHS → PHS (preview)** to instantly render the YAML-embedded phenotype blocks into a human-readable `.phs` preview — no file saved.


Ontology Term Info

Place the cursor on any ontology term in a `.yphs` or `.phs` file and press **⇧⌘E** (Mac) / **Shift+Ctrl+E** (Win/Linux), or right-click → *PHS: Show Term Info*, to open a panel with the term's label, definition, and synonyms fetched from the relevant ontology.



## Semantic Statements

Generall rule for phenoscript Entity-Quality synatax: where entity represents an anantomical location on an organism (e.g., fore tibia) while quality represents it's quality (e..g red).
Graphically such statememtns can be best represented as graphs  consists of a sequence of nodes (N) and edges (.E).,where nodes are anomical entities or their qualities where edges are relatinhsips betewen them. For example, fore leg is red can be written as:

```py

aism-fore_leg .ro-has_characteristic pato-red;

```

Note, prefixes (aism-, pato-, ro-) represent ontologies from where these terms come from. For describing morphology we need to use over a dozend of ontologies. 

Edges are defined by the preceding dot `.` symbol, which is inserted automatically when snippets are selected. Each statement should begin and end with a node. The nodes are followed by edges, which specify the relationships between the nodes. Node-edge sequences may be as long as necessary. The semantic statement is closed with a semicolon `;`.

```py
# Correct statement
N .E N .E N;
# Incorrect statement
N .E N .E;
```

The comments are indicated by the symbol `#`. they are not taken by converters and can be used to comment on features.







## Nodes: `N`

There are three types of nodes: **class nodes**, **numerical nodes**, and **string nodes**.

- **Class nodes.** The class nodes correspond to the ontology classes. A class node is created by selecting the appropriate term from the snippets marked with (C), which indicates it is an ontology class. Creating a node  in Phenoscript with the a snippet of a particular class X will result in an individual belonging to that class X.

- **Numerical nodes.** There are two subtypes of numerical nodes: integers and reals. These nodes have different usage. As an example, integers are used to indicate the number of digits, while reals are used to indicate length and other real-valued entities.

  - **Integer node** is identified by specifying an integer value (e.g., 2).
  - **Real node** is identified by specifying a decimal number (e.g., 2.0). 

- **String nodes.** The string nodes are defined using single quotes (' ') or double quotes (" "). Users can define any string they wish.



```py

uberon-male_organism .rdfs-label 'Helictopleurus sicardi';
uberon-male_organism .iao-has_measurement_value 2.0;;

```
In this example all the node uberon-male_organism is class node. Wile 'Helictopleurus sicardi' and 2.0 are string and nuerical nodes.


## Edges: `.E`

Edges correspond to **object properties (OP)**, **data properties (DP)**, and **annotation properties (AP)** in ontology. VSCode Snippets indicate edge type as (OP), (DP), or (AP) respectively. 

Due to the fact that Phenoscript does not check whether the edge type has been used correctly, the user should be vigilant in using them. For instance: 
- **OP edge** can only link class nodes with other class nodes. 
- **DP edge** is only capable of linking class nodes with strings or numerical nodes. 
- **AP edge** can link two nodes of any type. 

Note, the OP and DP edges are those that will be used when reasoning about ontologies. AP edges serve merely as annotations and are not used for reasoning.

  
```py

uberon-male_organism .rdfs-label 'Helictopleurus sicardi';
uberon-male_organism .iao-has_measurement_value 2.0;;

```

In this example all edges are OPs except '.rdfs-label' (AP) and '.iao-has_measurement_value' (DP). 



## Aliases for edges:

In semantic descriptions, most edges refer to the object properties, such as `has_part`, and has_characteristic (`bearer_of`), and their inverses. To improve the readability of Phenoscript descriptions, aliases can be used instead of those long labels. Phenoscript has the following aliases:

- `>` [has_part](http://purl.obolibrary.org/obo/BFO_0000051)
- `<` [part_of](http://purl.obolibrary.org/obo/BFO_0000050)
- `>>` [has_characteristic (=bearer of)](http://purl.obolibrary.org/obo/RO_0000053)
- `<<` [inheres_in](http://purl.obolibrary.org/obo/RO_0000052)
- `->` [encircles](http://purl.obolibrary.org/obo/AISM_0000078)
- `<-` [encircled_by](http://purl.obolibrary.org/obo/AISM_0000079)
- `|>|` [increased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015007)
- `|<|` [decreased_in_magnitude_relative_to](http://purl.obolibrary.org/obo/RO_0015008)

Note  `has_part` is used to express partonomy, while has charactersit is used to assign quality to a morphological enity.


```py
# Male specien with red fore leg:
uberon-male_organism > aism-aism-fore_leg >> pato-red;
```



## Code Blocks

In reality a morphological description consists of linking a specimen with taxonomy and traits. In Phenoscript this can be by making semantionc statement  to be declared within OTU (Operational Taxonomic Unit) code blocks. As a general rule, an OTU block corresponds to a particular specimen. There are two sublocks in each OTU block. A sublock DATA contains statements regarding metadata for an OTU. Statements about traits are included in the sublock TRAITS. Curly braces are used to define blocks and subblocks. There can be multiple OTU blocks in a Phenoscript file. General practice is to keep differnt species in different files rather than within diffferent OTU blocks in one file To insert use snippet `tmp: Insert OTU`.

```py
OTU = { # OTU block
  DATA = {} # DATA subblock: taxonomy and specimen
  TRAITS = {} # TRIATS subblock for traits
}
```


## Simplest description: YAML blocks

Typically, specifying taxonomy and specimen information requires commetctong a lot of data in a graph an this graph can be big as:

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

To make things simplier Phenoscript can use YAML blocks representing this data in table like format. For example the statememtn below says that the speciem with voucher id 'Luomus:123' belongs to the species Carabus nemoralis that is adult male and preserved specimen, and this specimen is red and oval.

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

Things to note:
- There two file formats yphs (default) and phs. The first is a mixture of yaml and phenoscript while the second one phenoscritp
- To see how yaml block look like graphs right click on active file and slect YPHS->PHS
- A good practive is to use gbif indetifies to keep track on taxonom y from here: https://www.gbif.org/species/search?q=
- - to get all yampl blocks and other template snippets start typing tmp, and select Tmp: Described species. 
- For new species use Tmp: New species. it requires zoobank id and gbif for parant genus.
- Note the key woth this in this >> pato-red; It refers to specifically to the first term under is_a which is uberon-male_organism.  Since when we desribe morphology we are maeaning certain features of organism we would cnstanlty need to use uberon-male_organism accross all lines, insted we refer to this term using this as a shortcit.




## Node Lists: `(N1, N2, N3)`

A node list enables a node to be linked with multiple nodes by using compact notation. The node list is defined by parentheses `(...)`. A statement such as `N1 .E (N2, N3, N4)` indicates that N1 is linked to each node in the list (i.e., N2, N3, N4) through .E.


```py

uberon-male_organism >> (pato-red, pato-convex); 


  ```





## Negation Operator: `!`

Negation is expressed using the operator `!`. In Phenoscript, it is used to indicate the absence of a particular structure. It should be placed before the relevant edge. For instance, the statement `uberon-organism !> eyes` indicates that the eyes are absent. In this example, Phenoscript creates an individual that belongs to the class `uberon-organism` and to the class `not (has_part some eye)`. There will be no separate individual for the class `eye`, since the absence of eyes indicates a lack of observation and therefore of the individual that defines that observation. 

Note, only certain edges can be used with `!` since many negations may have no ontological meaning or no available models to reason about this meaning. So far, negations should only be used in conjunction with certain OP edges (e.g., `has_part` and `encircles`).


```py
uberon-male_organism:id-1 !> aism-protibia; 
```



## Personalized Tags: `:`

Phenoscript tags are used to identify the same individual in different parts of the file, since statements about the same individual may appear on different lines. A personalized tag, which is an alphanumeric identifier attached to the node via `:` operator, can be used to indicate that individuals in different lines are the same. When individuals are not tagged, Phenoscript treats them as separate individuals and assigns them unique identifiers. In order to avoid illogical statements, tags are needed. An illogical example would be a species having two heads, or traits from the same organism being associated with different individuals.

Any alphanumeric expression can be used as a tag. Instead of constantly creating new tags, you can use the snippet *id tag*, which generates a random alphanumeric string that is unique across all statements.

Compare with and without tags

```py
# without tag
uberon-male_organism >> pato-red;
uberon-male_organism >> pato-convex;
```
```mermaid
graph LR

    A("uberon-male_organism") -- .ro-has_characteristic --> B(pato-red)
    D("uberon-male_organism") -- .ro-has_characteristic --> C(pato-convex)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```


```py
# with tag
uberon-male_organism:id-1 >> pato-red;
uberon-male_organism:id-1 >> pato-convex;
```

```mermaid
graph LR

    A("uberon-male_organism:id-1") -- .ro-has_characteristic --> B(pato-red)
    A("uberon-male_organism:id-1") -- .ro-has_characteristic --> C(pato-convex)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```






