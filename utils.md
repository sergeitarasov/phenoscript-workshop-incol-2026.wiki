## Main Steps in the Workflow

The Phenoscript sidebar guides you through three steps to produce a semantic knowledge base from your species descriptions.

**Step 1 — Write & Convert**
Write your phenotype description in a `.yphs` file, then click **Convert to OWL + Text** to generate an OWL ontology file and a natural-language description (HTML / Markdown). Use **Check Syntax** to validate the file before conversion. This step is powered by Docker.

**Step 2 — Build Knowledge Base**
Click **Get / Update Ontologies** to download and merge the ontologies declared in `phs-config.yaml`. Then click **Make KB (OWL → KB)** to materialise the ABox using the Whelk reasoner and produce `output/kb/<project>-kb.ttl`. This step is also powered by Docker.

**Step 3 — Submit**
Click **Prepare for Submission** to validate SHACL logs and package your phenotypes into a `.zip` file for repository upload.

