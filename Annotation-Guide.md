
# Annotation Guide

## Introduction

This guide explains how to write phenotypic statements in Phenoscript: 

1) how to use positional and anatomical terms properly and consistently; 

2) what are the most common statement patterns and how to code them.

## Positional terminology

Positional terms must refer to the main insect body axes as described elsewhere, and must be adopted consistently throughout the descriptions. All combinations of positional terms are present in the ontology (*e.g.*, ventro-distal region, dorso-medial margin, etc.).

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

The direction of numbering (what element has `id_1`) will depend on conventions used within each taxon, which should be adopted consistently among authors describing species within that group.

If the series of structures is present in two specular copies on the left and right body sides, it is not necessary to state the presence of both left and right copies. The structure must simply be qualified as `pato-bilaterally_paired`:

`this > aism-protibia > bspo-dorsal_margin > aism-cuticular_tooth >> (aism-serial_position_id_1, pato-bilaterally_paired);`

***Note.*** In Coleoptera, elytral striae are also repeated structures with the same developmental origin; however, specific numbered terms are present for them and shall be used instead of serial position ids (*e.g.*, `colao-elytral_stria_1`, `colao-elytral_interstria_2`).

## Body regions and margins

## Anatomical collections -- punctures, setae, etc.
