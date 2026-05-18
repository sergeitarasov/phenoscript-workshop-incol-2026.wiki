
# Annotation Guide

## Introduction

This guide explains the best practice to write phenotypic statements in Phenoscript. It provides explanation of main character patterns and how to use positional and anatomical terminology in the most proper and consistent way.

Descriptions involve three major ontology objects:

- **entity**: something that exists and can be referred to as a distinct thing. In Phenoscipt we can use both material (*e.g.*, the insect head, the protibia, the antero-ventral region) or immaterial (*e.g.*, an anatomical line, a body axis).

- **quality**: describes an intrinsic feature of an entity (*e.g.*, red, rounded, length, diameter). 

- **property**: defines relationships between an entity and a quality or another entity (*e.g.*, part of, has characteristic, parallel to).

--------------------------------------------------------------

Phenotypic statements are built as triplets connecting an entity to an entity or a quality through a property:

*some entity - some property - some entity/quality*

Triplets can be combined in longer statements:

*some entity - some property - some entity - some property - some entity/quality*

--------------------------------------------------------------

In Phenoscript, each object is written with a prefix referring to the ontology from which it comes from. No worries, the prefix is provided automatically by the snippets in the dropdown menu! For example:

`aism-protibia`, `bspo-anatomical_line`, `pato-red`


Properties are written by adding a period:

`.ro-adjacent_to`, `.phs-has_element_count`


Finally, each statement must be closed by a semicolon. For example, the statement "protibia is red" would be:

`aism-protibia .ro-has_characteristic pato-red;`

--------------------------------------------------------------

Moreover, if you want to mention the same individual structure (*e.g.*, exactly the same protibia) more than once within your description, you need to label it with a unique hexadecimal id-tag (generated automatically through the snippets dropdown menu). You will need to use this tag every time you are referring to that individual throughout the description. For example, to state that the protibia is red and has a dorsal margin:

```
aism-protibia:id-1954fa .ro-has_characteristic pato-red;
aism-protibia:id-1954fa .bfo-has_part bspo-dorsal_margin;
```

## Positional terminology

Positional terms must refer to the main insect body axes and not the relative axis of each structure. Terminology must be adopted consistently throughout the descriptions.

EXPAND

## Main types of phenotypic statement

### `has_part` and `part_of`

The property `has_part` (alias: **\>**) is used to state that an **entity** is part of another **entity**.
The reverse is `part_of` (alias: **<**).

Examples:

`aism-insect_head > aism-antenna;`

`aism-antenna < aism-insect_head;`


We may also want to state that an entity does **not have part** another entity, by negating `has part`. The reverse is also possible.

`aism-insect_head !> aism-antenna;`

`aism-antenna !< aism-insect_head;`


### `has_characteristic` and `inheres_in`

The property `has_characteristic` (alias: **>>**) is used to state that an **entity** is characterised by some **quality**.

`aism-insect_head >> pato-red;`

The reverse property `inheres_in` (alias: **<<**) can also be used to state that a quality inheres in some entity.

`pato-red << aism-insect_head;`

### `encircles` and `encircled_by`

The property `encircles` (alias: **->**) is used instead of has part when referring to ring sclerites that are connected to other ring sclerites via a conjunctiva. Common cases in species descriptions are appendage sclerite (tarsus, tibia, femur, antennomeres, etc.), as well as **setae**, which technically are separate sclerites articulated to other sclerites. For example, you may want to say that the protibia has (=encircles) a seta:

`aism-protibia -> aism-cuticular_seta;`

The reverse property is `encircled_by` (alias: **<-**):

`aism-cuticular_seta <- aism-protibia;`

### Relative comparison

The relative comparison pattern is used to express that the extent of the quality of a structure is **larger than** or **smaller than** that of another quality. For this, we use the properties `increased_in_magnitude_relative_to` (alias: **|>|**) and `decreased_in_magnitude_relative_to` (alias: **|<|**), respectively. The pattern is expressed in the form:

`'E1' >> 'Q1' |>| 'E2' >> 'Q2'` or `'E1' >> 'Q1' |>| 'E2' >> 'Q2'`

For example, to say that the length of the protibia is larger than the length of the protarsus (= the protibia is longer than the protarsus):

`aism-protibia >> pato-length |>| pato-length << aism-protarsus;`


### Relative measurements

### Absolute measurements


### Presence and absence

The presence or absence of a structure can also be stated by saying that it is `present` or `absent`:

`aism-insect_head > aism-antenna > pato-absent;`

The absence 

## Post-composition

Descriptions should try to maximize the use of general insect anatomical terms and combine (post-compose) them in the descriptions to characterize specific structures.
For example, even if the term `aism-protibial_spur` is present in AISM ontology, the preferred statement is:

`this > aism-protibia > aism-cuticular_spur;`

Similarly, instead of `aism-abdomen_with_7_sternites` should be rendered as

`this > aism-protibia > aism-cuticular_spur;`

## Body regions and margins



All combinations of positional terms referred to body regions (`bspo-anatomical_region`) and margins (`bspo-anatomical_margin`) are present in the ontology (*e.g.*, `bspo-ventro-distal_region`, `bspo-dorso-medial_margin`, etc.).

## Anatomical collections -- punctures, setae, etc.

## Numbering of serial structures

Some structures with the same developmental origin are often repeated in series along body axes, for example some cuticular spines on the dorsal margin of a leg, some hairs along the midline of the prothorax, or some teeth on the anterior margin of the head.

If we are not interested in referring to some specific element of the series, `uberon-anatomical_collection` can be used (see below). However, when we want to further specify some characteristics of single serial elements, we need to refer to their relative position within the series using the `aism-serial_position_id_X` **quality**. For example, if the dorsal margin of protibia has 3 cuticular teeth:

```
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> (aism-serial_position_id_1);
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> (aism-serial_position_id_2);
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> (aism-serial_position_id_3);
```

The position of each tooth relative to the others, useful to describe the order in which the elements are set, can be further specified later. For example, if tooth 1 is anterior to tooth 2: 

```
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth:id-9e09d9 >> (aism-serial_position_id_1);
this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth:id-1f5b66 >> (aism-serial_position_id_2);
aism-cuticular_tooth:id-9e09d9 .bspo-anterior_to aism-cuticular_tooth:id-1f5b66;
```

The order of numbering (what element has `id_1` and so on) will depend on conventions used within each taxon, which should be adopted consistently among authors describing species within that group.

If the series of structures is present in two specular copies on the left and right body sides, it is not necessary to state the presence of both left and right copies. The structure must simply be qualified as `pato-bilaterally_paired`:

`this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> (aism-serial_position_id_1, pato-bilaterally_paired);`

***Note.*** In Coleoptera, elytral striae are also repeated structures with the same developmental origin; however, specific numbered terms are present for them and shall be used instead of serial position ids (*e.g.*, `colao-elytral_stria_1`, `colao-elytral_interstria_2`).



