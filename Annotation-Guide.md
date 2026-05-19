
# Annotation Guide

## Introduction

This guide explains the best practice to write phenotypic statements in Phenoscript. Phenoscript uses Entity-Quality (EQ) syntax as the foundation for all phenotypic statements, allowing precise description of morphological traits through ontologies. This approach builds upon previous standardized frameworks, such as those documented in the [Phenoscape Character Annotation Guide](https://wiki.phenoscape.org/wiki/Guide_to_Character_Annotation). It provides explanation of main character patterns and how to use positional and anatomical terminology in the most proper and consistent way.

-------------

The main strategy is to identify the specific anatomical structure on the insect body that you want to describe, and then assign the appropriate quality or characteristic to it. Descriptions involve three major ontology objects:

- **entity**: something that exists and can be referred to as a distinct thing. In Phenoscript we can use both material (*e.g.*, the protibia, the anterior region) or immaterial (*e.g.*, an anatomical line, a body axis).

- **quality**: describes an intrinsic feature of an entity (*e.g.*, red, curved, length, diameter, presence). Qualities are of two types: 

  - ***value***: observable values like "red" or "diameter", typically associated with an entity via `has_characteristic` (=`bearer_of`);
  - ***relational qualities***: qualities that express a relationship between two entities, such as "distal to" or "fused with";

- **relationship**: defines relationships between an entity and a quality or another entity (*e.g.*, `part_of`, `has_characteristic`, `encircles`). Different relationships are used to describe how qualities associate with entities.

--------------------------------------------------------------

Phenotypic statements are built as triplets (or combinations of triplets) connecting an entity to another entity or a quality through a relationship. At minimum, Phenoscript requires composition involving at least two entities forming complete statements:

- **Simple composition**: `this > aism-protibia;` (stating that protibia is part of the organism)

```mermaid
graph LR
    A["this"] -- .bfo-has_part --> B["aism-protibia"]
    linkStyle default stroke:#0077be
```

- **Composition with quality**: `this > protibia >> pato-present;` (stating that the protibia is present as part of the organism)

```mermaid
graph LR
    A["this"] -- .bfo-has_part --> B["aism-protibia" --> C["pato-present"]]
    linkStyle default stroke:#0077be
```

- **Complete EQ statement**: `this > protibia >> pato-red;` (stating that the protibia is red)

```mermaid
graph LR
    A["this"] -- .bfo-has_part --> B["aism-protibia" --> C["pato-red"]]
    linkStyle default stroke:#0077be
```

--------------------------------------------------------------

## Syntax and notation

| Element | Description | Example |
|---------|-------------|----------|
| **Entity** | Objects written with an ontology prefix | `aism-protibia`, `bspo-anatomical_line` |
| **Quality** | Characteristics written with ontology prefix | `pato-red`, `pato-length` |
| **Relationship** | Written with a period prefix and ontology prefix | `.ro-adjacent_to`, `.phs-has_element_count` |
| **Statement closure** | Each statement must end with a semicolon | `aism-protibia .ro-has_characteristic pato-red;` |

The prefixes are provided automatically by the snippets in the dropdown menu, so you don't need to remember them!

--------------------------------------------------------------

Don't forget that the described specimen, to which all statements refer, can be referred to as `this`. For exmaple, to say that the insect is red, you can simply write:

`this .ro-has_characteristic pato-red;`


Moreover, if you want to mention the same individual structure (*e.g.*, exactly the same protibia) more than once within your description, you need to label it with a unique hexadecimal id-tag (generated automatically through the snippets dropdown menu). You will need to use this tag every time you are referring to that same structure throughout the description. For example, to state that the protibia is red and has a dorsal margin:

```py
this > aism-protibia:id-1954fa .ro-has_characteristic pato-red;
aism-protibia:id-1954fa .bfo-has_part bspo-dorsal_margin;
```

Also note that, after the first time you state the presence of that specific structure, you do not need to state again that the structure is `part_of this` in the following statements about it. The existence of that structure has already been encoded the first time you declared it.




## Making Entities

In reality, most anatomical entities are postcompositional, *i.e.*, frequently require combining spatial terms from the Biospatial Ontology (BSPO) to create precise descriptions of body structures.

### Spatial terms for main body parts:
- anterior region/margin
- posterior region/margin
- lateral
- medial
- dorsal 
- ventral

And their combinations: antero-lateral, antero-medial region/margin, etc.

### Spatial terms for appendages:
- anterior region/margin
- posterior region/margin
- dorsal 
- ventral
- proximal 
- distal

And their combinations: antero-proximal region/margin, etc.

***Important:*** Do not use alternative terms such as basal or apical.

### Composition rules:

Each anatomical entity should be composed with **at most one spatial term** to describe a region or margin:

**Correct:**
```py
# Anterior region of head is red
insect_head > anterior_region >> red;
aism-protibia > bspo-antero-lateral_region >> red;
```

**Incorrect (avoid stacking spatial terms):**
```py
# Anterior region of head is red
insect_head > anterior_region > lateral_region >> red;
```

## Positional terminology

Positional terms must consistently refer to the main insect body axes and not the relative axis of each structure.

<img src="https://raw.githubusercontent.com/sergeitarasov/phenoscript-workshop-incol-2026/main/images/position_1.jpg" alt="Position 1" width="700" />

In some cases, the positional conventions adopted in the anatomy ontologies (and therefore in Phenoscript) may be counterintuitive for taxonomists used to traditional taxon-specific terms. However, it is important to remind that, in order to guarantee a consistent description of morphology across different insect families and orders, only the general positional conventions used in the ontologies must be utilized. 

For example, in some Coleoptera, legs are variously rotated around their proximo-distal axis, which led traditional family-specific terminology not to reflect the true correspondence between leg regions across all Coleoptera -- *e.g.*, calling "lateral" the protibial teeth of some scarabeoid beetles which are in fact on the dorsal region of the protibia (see image below).

<img src="https://raw.githubusercontent.com/sergeitarasov/phenoscript-workshop-incol-2026/main/images/position_2.jpg" alt="Position 2" width="700" />

## Post-composition

Descriptions should try to maximize the use of general insect anatomical terms and combine (post-compose) them in the descriptions to characterize specific structures. For example, even if the term `aism-protibial_spur` is present in AISM ontology, the preferred statement is:

`this > aism-protibia > aism-cuticular_spur;`

Similarly, `aism-abdomen_with_7_sternites` should instead be rendered as

`this > aism-abdominal_sternite .has_element_count 7;`

## Post-composition

Descriptions should try to maximize the use of general insect anatomical terms and combine (post-compose) them in the descriptions to characterize specific structures. For example, even if the term `aism-protibial_spur` is present in AISM ontology, the preferred statement is:

`this > aism-protibia > aism-cuticular_spur;`

Similarly, `aism-abdomen_with_7_sternites` should instead be rendered as

`this > aism-abdominal_sternite .has_element_count 7;`

--------------------------------------------------------------

## Main types of phenotypic statement

### 1. `has_part` and `part_of`

The property `has_part` (alias: **\>**) is used to state that an **entity** is part of another **entity**:

```py
this > aism-insect_head;
```

The reverse property is `part_of` (alias: **<**), which, however, should not be used unless strictly necessary to avoid a more difficultly intelligible rendering of the natural translation of the text.

`aism-insect_head < this;`


### 2. `has_characteristic` and `inheres_in`

The relationship `has_characteristic` (alias: **>>**) is used to state that an **entity** is characterised by some **quality**. For example, to say that the head is red:

`this > aism-insect_head >> pato-red;`

The reverse relationship `inheres_in` (alias: **<<**) can also be used to state that a quality inheres in some entity. This relationship, however, should not be used unless strictly necessary to avoid a more difficultly intelligible rendering of the natural translation of the text.

`pato-red << aism-insect_head < this;`


### 3. `encircles` and `encircled_by`

The relationship `encircles` (alias: **->**) is used instead of has part when referring to ring sclerites that are connected to other ring sclerites via a conjunctiva. Common cases in species descriptions are appendage sclerite (tarsus, tibia, femur, antennomeres, etc.), as well as **setae**, which technically are separate sclerites articulated to other sclerites. For example, you may want to say that the protibia has (=encircles) a seta:

`this > aism-protibia -> aism-cuticular_seta;`

The reverse relationship is `encircled_by` (alias: **<-**):

`aism-cuticular_seta <- aism-protibia < this;`


### 4. Presence and absence

The `has_part` property implies that the object entity is present. However, the presence or absence of a structure can also be stated explicitly by using the qualities `present` or `absent`. For example, to say that the head has/lacks the antenna:

`this > aism-insect_head > aism-antenna >> pato-present;` / `this > aism-insect_head > aism-antenna >> pato-absent;`


We may also state the absence of a structure by saying that an entity does **not have part** another entity, which can be done by negating `has_part`. The same is possible for `encircles`.

`this !> aism-antenna;`

`aism-protibia !-> aism-cuticular-seta;`

### 5. Relative comparison

The relative comparison pattern is used to compare the extents of two qualities, *i.e.* if one is **larger than** or **smaller than** another. For this, we use the relationships `increased_in_magnitude_relative_to` (alias: **|>|**) and `decreased_in_magnitude_relative_to` (alias: **|<|**), respectively. It is expressed in the form:

`'E1' >> 'Q1' |>| 'E2' >> 'Q2'` (larger than) 
or `'E1' >> 'Q1' |>| 'E2' >> 'Q2'` (smaller than)

The pattern can be generated automatically from the snippets by typing the **tmp** command and selecting it from the dropdown menu, then filling the different elements with the relevant entities and qualities. For example, to say that the length of the protibia is larger than the length of the protarsus (=the protibia is longer than the protarsus):

`this > aism-protibia >> pato-length |>| pato-length << aism-protarsus < this;`


### 6. Relative measurements

The relative measurement pattern allows you to measure the quality of an entity using the quality of another entity as the measurement unit. The pattern can be generated automatically as a YAML block from the snippets dropdown menu by typing **tmp**, and it is expressed in the form:

```py
    relative_measurement:
      .measured_trait:
        .entity: 'E1'
        .quality: 'Q1'
      .unit:
        .entity: 'E2'
        .quality: 'Q2'
      .value: 'Val'
```

 For example, to say that the length of the protibia is 3 times the length of the protarsus:

```py
    #>>>YAML relative_measurement
    relative_measurement:
      .measured_trait:
        .entity: aism-protibia:id-010498
        .quality: pato-length
      .unit:
        .entity: aism-protarsus:id-538y56
        .quality: pato-length
      .value: 3
    #<<<YAML
```


### 7. Absolute measurements

The absolute measurement pattern allows you to provide a measurement value of a quality using standard measurement units (length, volume, mass, etc.). It is also generated automatically from the snippets dropdown menu by typing **tmp** and it is expressed in the form:

```py
    absolute_measurement:
        .measured_entity: 'E'
        .measured_quality: 'Q'
        .value: 'Val'
        .unit: 'Unit'
```

For example, to say that the body length of an insect is 21.5 mm:

```py
    #>>>YAML absolute_measurement
    absolute_measurement:
        .measured_entity: this
        .measured_quality: pato-length
        .value: 21.5
        .unit: unit-millimeter
    #<<<\YAML
```

### 8. Element count

For structures occurring in series, you may want to state their exact number. This can be done with the `has_element_count` property. For example, to say that the protarsus has 5 protarsomeres:

`this > aism-protarsus > aism-protarsomere .has_element_count 5;`


### 9. Other useful statements

Other statements that can be useful in species descriptions involve other object relationships and qualities.

***Example 1***. To say that the head has a cuticular groove along its posterior margin, you may use the relationship `coincident_with`:

`this > aism-insect_head:id-56sh72 > aism-cuticular_groove .ro-coincident_with bspo-posterior_margin < aism-insect_head:id-56sh72;`

-------------

***Example 2***. To say that a cuticular_tubercle is placed medially (=closer to the sagittal plane) with respect to the eye, you will use the `medial_to` (make sure to use the object relationship `aism-medial_to` and not the quality `pato-medial_to`!):

`this > aism-insect_head:id-2094sx > aism-cuticular_tubercle .aism-medial_to aism-eye_cuticle < aism-insect_head:id-2094sx;`

-------------

***Example 3***. Other statements may require the combined use of qualities and object relationships. For example, if you want to say that the protibial spur is fused with the protibia, you will need to use the relational quality `fused_with` and the relationship `towards`:

`this > aism-protibia:id-296644 > aism-cuticular_spur pato-fused_with:id-748ca8 .ro-towards aism-protibia:id-296644;`

You may then want to specify the degree of fusion of the spur to the tibia (for example, strongly fused). In this case, the quality `fused_to` is further specified as `increased_magnitude` through the relationship `has_modifier`:

`pato-fused_with:id-748ca8 .ro-has_modifier pato-increased_magnitude;`

## Body regions and margins

To describe specific parts of an anatomical structure, the term "region" (`bspo-anatomical_region` and its derivatives) must be used. Do not use `anatomical_side`, `anatomical_surface`, or other variants. Similarly, the term "margin" (`bspo-anatomical_margin` and its derivatives) must be used to refer to the flat surface that delimit the boundary of a surface. Do not use `anatomical_boundary` or other variants.

All combinations of positional terms referred to anatomical region and margin are present in the ontology (*e.g.*, `bspo-ventro-distal_region`, `bspo-dorso-medial_margin`, etc.). **Do not post-compose region nor margin!** For example:

`aism-protibia > bspo-ventral_region > bspo-distal_region;` must be avoided, with the correct form being

`aism-protibia > bspo-ventro-distal_region;`

## Punctuation and setation

In taxonomic descriptions, it is often needed to describe traits referring to the presence of an unspecified number of structures of the same kind, like punctuation, setation, etc. While the simplest way could be using qualities such as `punctate` or `setose`, these terms do not allow to characterize punctures and setae in further detail. For this reason, it is recommended to use `anatomical_collection` and, for a linear assemblage of structures, its derivative `anatomical_row`. The property `has_member` must be used when assigning entities to an anatomical collection.

***Example 1***. Head with simple setigerous punctures:

`this > aism-insect_head > uberon-anatomical_collection .has_member aism-simple_setigerous_cuticular_puncture;`

***Example 2***. Posterior margin of head with a row of setae:

`this > aism-insect_head > bspo-posterior_margin > uberon-anatomical_row .has_member aism-cuticular_seta;`


## Numbering of serial structures

Some structures with the same developmental origin are often repeated in series along body axes, for example some cuticular spines on the dorsal margin of a leg, some hairs along the midline of the prothorax, or some teeth on the anterior or medial margin of the head.

If we are not interested in referring to some specific element of the series, `uberon-anatomical_collection` can be used (see below). However, when we want to further specify some characteristics of single serial elements, we need to refer to their relative position within the series using the `aism-serial_position_id_X` **quality**. 

***Example 1***. Dorsal margin of protibia with 3 cuticular teeth:

```py
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> aism-serial_position_id_1;
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> aism-serial_position_id_2;
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> aism-serial_position_id_3;
```

--------------

If the series of structures is present in two specular copies on the left and right body sides, it is not necessary to state the presence of both left and right copies. The structure must simply be qualified as `pato-bilaterally_paired`:

***Example 2***. Anterior margin of clypeus with four teeth (assuming there are two pairs of specular teeth):

```py
this > aism-clypeus > bspo-anterior_margin > aism-cuticular_tooth >> (aism-serial_position_id_1, pato-bilaterally_paired);
this > aism-clypeus > bspo-anterior_margin > aism-cuticular_tooth >> (aism-serial_position_id_2, pato-bilaterally_paired);
```
The position of each tooth relative to the others, useful to describe the order in which the elements are set, can be further specified later. For example, if, on each side, tooth 1 is medial to tooth 2: 

```py
this > aism-clypeus > bspo-anterior_margin > aism-cuticular_tooth:id-9e09d9 >> (aism-serial_position_id_1, pato-bilaterally_paired);
this > aism-clypeus > bspo-anterior_margin > aism-cuticular_tooth:id-1f5b66 >> (aism-serial_position_id_2, pato-bilaterally_paired);
aism-cuticular_tooth:id-9e09d9 .aism-medial_to aism-cuticular_tooth:id-1f5b66;
```

The chosen order of numbering (what element has `id_1` and so on) will depend on conventions used within each taxon, which should be adopted consistently among authors describing species within that group.

***Note.*** In Coleoptera, elytral striae are also repeated structures with the same developmental origin; however, specific numbered terms are present for them and shall be used instead of serial position ids (*e.g.*, `colao-elytral_stria_1`, `colao-elytral_interstria_2`).

## Useful shape qualities

Useful qualities that may be recurrent in the description of shapes are:

- `angular`: used to describe a convexly angular margin. The type of angle can be further specified in its derivatives such as `acutely_angular`, `obtusely_angular` and `right-angled`;
- `notched`: used to describe a concavely angular margin. The type of notch can be further specified in its derivatives such as `acutely_notched`, `obtusely_notched`, `right-angled_notched` and `emarginate`.


# Limitations

Phenoscript allows the description of a broad variety of phenotypic traits. However, the shape of some structures is notoriously difficult to capture even with natural language, for example some complex colour patterns or genital traits. In such cases, we suggest that the best solution is to avoid writing Phenoscript statement that may prove to be very difficult to craft and understand. Instead, complementing the taxonomic description with a self-explanatory picture of the structure is probably a much more effective solution. However, Phenoscript is constantly under development and the description of very complex structures may be easier in the future upon definition of additional ontology classes and tested descriptive patterns.

