---
marp: true
theme: default
paginate: true
---

# Annotation guide for writing Phenoscript descriptions

**Giulio Montanaro**  
https://www.tarasovlab.com/

<img src="https://github.com/sergeitarasov/phenoscript-workshop-incol-2026/raw/main/icons/tarasov-lab.png" alt="Tarasov Lab" width="200" />


---

## Introduction

Phenoscript patterns for entity/quality/property statements.

Review how to express anatomy, characters, and relationships using ontology-based syntax.

This guide explains the best practice to write phenotypic statements in Phenoscript.

---

## Core objects

- entity: material or immaterial object
- quality: intrinsic feature
- property: relationship between entity and quality or entity

---

## Syntax examples

`aism-protibia`, `bspo-anatomical_line`, `pato-red`

`.ro-adjacent_to`, `.phs-has_element_count`

`aism-protibia .ro-has_characteristic pato-red;`

---

## Reference object

`this .ro-has_characteristic pato-red;`

---

## Reuse structure

`this > aism-protibia:id-1954fa .ro-has_characteristic pato-red;`

`aism-protibia:id-1954fa .bfo-has_part bspo-dorsal_margin;`

---

## Positional terminology

Positional terms refer to the main insect body axes, not local axes. This keeps morphology consistent across insect families and avoids confusing family-specific terms.

<img src="https://raw.githubusercontent.com/sergeitarasov/phenoscript-workshop-incol-2026/main/images/position_1.jpg" alt="Position 1" width="700" />

<img src="https://raw.githubusercontent.com/sergeitarasov/phenoscript-workshop-incol-2026/main/images/position_2.jpg" alt="Position 2" width="700" />

---

## Main statement types

`has_part`, `has_characteristic`, `encircles`, presence/absence, comparisons, measurements.

---

## has_part / part_of

`this > aism-insect_head;`

`aism-insect_head < this;`

---

## has_characteristic / inheres_in

`this > aism-insect_head >> pato-red;`

`pato-red << aism-insect_head < this;`

---

## encircles / encircled_by

`this > aism-protibia -> aism-cuticular_seta;`

`aism-cuticular_seta <- aism-protibia < this;`

---

## Presence / absence

`this > aism-insect_head > aism-antenna >> pato-present;`

`this > aism-insect_head > aism-antenna >> pato-absent;`

---

## Negation

`this !> aism-antenna;`

`aism-protibia !-> aism-cuticular-seta;`

---

## Relative comparison

`'E1' >> 'Q1' |>| 'E2' >> 'Q2'`

`this > aism-protibia >> pato-length |>| pato-length << aism-protarsus < this;`

---

## Relative measurement

```py
relative_measurement:
  .measured_trait:
    .entity: aism-protibia:id-010498
    .quality: pato-length
  .unit:
    .entity: aism-protarsus:id-538y56
    .quality: pato-length
  .value: 3
```

---

## Absolute measurement

```py
absolute_measurement:
  .measured_entity: this
  .measured_quality: pato-length
  .value: 21.5
  .unit: unit-millimeter
```

---

## Element count

`this > aism-protarsus > aism-protarsomere .has_element_count 5;`

---

## Example 1

`this > aism-insect_head:id-56sh72 > aism-cuticular_groove .ro-coincident_with bspo-posterior_margin < aism-insect_head:id-56sh72;`

---

## Example 2

`this > aism-insect_head:id-2094sx > aism-cuticular_tubercle .aism-medial_to aism-eye_cuticle < aism-insect_head:id-2094sx;`

---

## Example 3

`this > aism-protibia:id-296644 > aism-cuticular_spur pato-fused_with:id-748ca8 .ro-towards aism-protibia:id-296644;`

`pato-fused_with:id-748ca8 .ro-has_modifier pato-increased_magnitude;`

---

## Post-composition

Prefer general terms and compose them:

`this > aism-protibia > aism-cuticular_spur;`

---

## Regions and margins

`aism-protibia > bspo-ventro-distal_region;`

Avoid post-composition by region/margin.

---

## Punctuation and setation

Use anatomical_collection and anatomical_row for setae and punctures.

`this > aism-insect_head > uberon-anatomical_collection .has_member aism-simple_setigerous_cuticular_puncture;`

`this > aism-insect_head > bspo-posterior_margin > uberon-anatomical_row .has_member aism-cuticular_seta;`

---


## End

Use these conventions to write precise, ontology-aligned species descriptions. Keep statements compact, consistent, and grounded in entity/quality/property patterns.

