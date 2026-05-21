# Phenoscript Workflow

The Phenoscript workflow consists of three main steps, all accessible from the **Phenoscript sidebar** in VS Code:

1. [Convert to OWL + Text](#step-1--convert-to-owl--text) (We have already overviwed it)
2. [Build Knowledge Base](#step-2--build-knowledge-base)
3. [Submit](#step-3--submit-experimental) (Experimental)

After building the knowledge base, you can also [query your descriptions](#querying-descriptions) using Sparklis — a natural-language SPARQL interface.

---

## RECAP: Step 1 — Convert to OWL + Text

Click **Convert to OWL + Text** in the Phenoscript sidebar.

This step converts your `.yphs` files into OWL and generates human-readable output. It also automatically enriches descriptions with GBIF taxonomy. Three outputs are produced:

| Output | Folder | Description |
|--------|--------|-------------|
| OWL files | `output/owl_init/` | One `.owl` file per `.yphs` file — the machine-readable semantic descriptions |
| Natural language | `output/nl/` | HTML/Markdown files with auto-generated text for each described specimen |
| SHACL log | `output/log-shacl/` | Validation report — should contain `Conforms` if everything is correct |

**SHACL validation** ([what is SHACL?](https://en.wikipedia.org/wiki/SHACL)) checks that the structure of your knowledge graph is correct — for example, that the taxonomy graph is properly formed. If the log contains `Conforms`, the structure is valid. If not, the log will list specific issues that need to be fixed.

---

## Step 2 — Build Knowledge Base

Once your `.yphs` files are converted to OWL, the next step is to verify the consistency of all descriptions and make them fully queryable. This requires merging your descriptions with all the background ontologies and running a reasoner. Phenoscript plugin does it automtically throught the two steps below.

### 2a — Get / Update Ontologies

Click **"Get/Update Ontologies"** in the sidebar.

This downloads all ontologies specified in `phs-config.yaml`, places them in the `source_ontologies/` folder, and merges them into a single `tbox.owl` file. You only need to do this **once per project**, unless the ontologies are updated with new terms during the course of your work.

### 2b — Make (OWL → KB)

Click **Make (OWL → KB)** in the sidebar.

This takes all translated OWL species descriptions from `output/owl_init/`, merges them with `tbox.owl`, and runs the **[Whelk reasoner](https://github.com/INCATools/whelk)**. If all descriptions are consistent, the terminal will print:

```
Success: your dataset is consistent
```

The main output is:

| Output | Folder | Description |
|--------|--------|-------------|
| Knowledge base | `output/kb/` | `<projectname>-kb.ttl` — the final queryable knowledge base in Turtle format |

> ⚠️ It is important to see **"Success: your dataset is consistent"** before proceeding. If the reasoner reports an inconsistency, your descriptions need to be revised.

### What the Reasoner Does

**1. Consistency checking**

The reasoner checks whether all your Phenoscript statements are in accordance with the rules defined by the ontologies you use. A common mistake that causes inconsistency is using the wrong edge:

```py
# Incorrect — quality cannot be a part of a structure
aism-insect_head > pato-red;

# Correct — quality must be a characteristic of a structure
aism-insect_head >> pato-red;
```

`pato-red` is a *quality* and cannot be a *part* (`>`) of an anatomical entity — it must be a *characteristic* (`>>`). This is an ontological rule, and the reasoner will catch violations like this.

**2. Inference of implicit relationships**

The reasoner also infers relationships that are not explicitly stated. For example, given:

```py
this > aism-insect_head > bspo-anterior_region >> pato-red;
```

the reasoner will automatically infer:

```py
# Inferred — because has_part is transitive
this > bspo-anterior_region;

# Inferred — because red is a colour; the described individual also belongs to the class pato-color
pato-red SubClassOf pato-color;
```

This enrichment is essential for making species traits automatically queryable across descriptions.

### Debugging Inconsistencies

Unfortunately, the reasoner does not indicate which specific Phenoscript statement caused the error. Two approaches can help you find the problem:

**Option 1 — Comment out blocks of code**

Select a block of statements and comment it out using:
- **macOS:** `Cmd + /`
- **Windows/Linux:** `Ctrl + /`

Then save the file, click **Convert to OWL + Text**, and then **Make (OWL → KB)** again. Repeat until you identify the block containing the error.

**Option 2 — Use PhenoScript-GPT**

Paste the problematic description into [PhenoScript-GPT](https://chatgpt.com/g/phenoscript-gpt) and ask it to find the error. The GPT is trained on Phenoscript syntax and annotation rules and can often identify the issue quickly.

---

## Querying Descriptions

Once the knowledge base is built, you can query it using **Sparklis** — a tool that lets you build SPARQL queries using natural language, without needing to write SPARQL manually.

To open Sparklis, right-click the knowledge base file `output/kb/<projectname>-kb.ttl` and select **Phenoscript: Browse with Sparklis**. This will open Sparklis in your default web browser.

The example below (using the given Scarabaeus example) shows a query that retrieves all coloured body parts and the species they belong to:

**Sparklis interface:**

![Sparklis](https://github.com/sergeitarasov/phenoscript-workshop-incol-2026/blob/main/presentations/Phenoscript-workflow/img/sparklis.png)

**Example query result:**

![Sparklis query](https://github.com/sergeitarasov/phenoscript-workshop-incol-2026/blob/main/presentations/Phenoscript-workflow/img/sparlis-query.png)

**Useful links:**
- [Sparklis example queries](https://www.irisa.fr/LIS/ferre/sparklis/examples.html)
- [Sparklis on GitHub](https://github.com/sebferre/sparklis)

---

## Step 3 — Submit *(Experimental)*

Once your descriptions are consistent (SHACL conforms + reasoner success), click **Prepare for Submission**.

The program will verify that both the SHACL check and the reasoner passed, then create a single `.zip` file in the `submit/` directory containing all your `.yphs` files and `phs-config.yaml`.


### How to Submit


> ⚠️ Note: submitted data will be **publicly accessible**.

1. Name your zip file using the convention: `<FamilyName>_<SurnameInitial>.zip`
   - Example: `Scarabaeinae_SmithA.zip`
2. Fill out the submission form and upload your zip file:
   👉 [Submission Form](https://docs.google.com/forms/d/e/1FAIpQLScARO6AdiNZu7Uh_dM0XVwEYuxwwRA8hviEH4UJ1fERjkZPkA/viewform?usp=sharing&ouid=108361484733324364157)

Your file will be automatically uploaded to the shared repository, where the full Phenoscript pipeline will run across all submitted descriptions:

👉 [insectKG100 repository](https://github.com/sergeitarasov/insectKG100-repo)
