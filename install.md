

# Installing and Setting Up Phenoscript

This page guides you through installing the Phenoscript VS Code extension, setting up your first project, and configuring a few helpful features that make writing descriptions more comfortable.

---

## Prerequisites

Before installing Phenoscript, make sure you have the following software installed. All of them are free.

| Software | Purpose | Download |
|----------|---------|----------|
| **VS Code** | Writing Phenoscript descriptions | [code.visualstudio.com](https://code.visualstudio.com) |
| **Docker Desktop** | Running the Phenoscript conversion pipeline | [docker.com](https://www.docker.com/products/docker-desktop/) |
| **Protégé** | Viewing and exploring OWL ontology output | [protege.stanford.edu](https://protege.stanford.edu) |

> ⚠️ **Docker must be running in the background** whenever you use Phenoscript's conversion features. It does not need to be open as a window — it just needs to be active.

---

## Install the Phenoscript VS Code Extension

**📹 Video walkthrough:** [Watch: Installing Phenoscript](https://sergeitarasov.github.io/insectKG100/videos/install.mp4)

The Phenoscript extension adds syntax highlighting, ontology term snippets, and conversion tools directly into VS Code.

1. Open VS Code and click the **Extensions** icon in the left-hand sidebar, or press `Ctrl+Shift+X` (Windows/Linux) / `Cmd+Shift+X` (macOS).
2. In the search bar at the top of the Extensions panel, type **Phenoscript**.
3. Select the **Phenoscript** extension from the search results.
4. Click **Install** and wait for the installation to finish.
5. When prompted, select the **Phenoscript Dark** theme — it is designed to visually distinguish the different elements of Phenoscript syntax.

### After Installation

Once installed, a **P icon** will appear in the left-hand Activity Bar.

- Click the P icon to open the Phenoscript side panel.
- **Recommended:** move the panel to the right side for a better layout. Right-click the P icon → **Move to** → **Secondary Side Bar** (right panel). This keeps the file explorer and Phenoscript panel visible at the same time.
- If you accidentally close the panel, click the **Toggle Secondary Side Bar** button in the top-right corner of the VS Code window (or press `Ctrl+Alt+B` / `Cmd+Alt+B`).

---

## Hello World: Your First Phenoscript Project

**📹 Video walkthrough:** [Watch: Getting Started with Phenoscript](https://sergeitarasov.github.io/insectKG100/videos/phs-start.mp4)

This section walks you through creating a minimal working project and running your first conversion.

### Step 1 — Create a New Project

1. In the Phenoscript side panel, click **Create New Project**.
2. A file dialog will open — select the **parent directory** where you want the project folder to be created (not the folder itself).
3. Enter a project name following this convention: `initiallastname-TaxonGroup` (first initial + last name), e.g., `jsmith-Carabidae` for J. Smith. Consistent naming makes it easier to share and identify projects.

### Step 2 — Configure the Project

After the project is created, VS Code will automatically open the **`phs-config.yaml`** file. This file controls:

- Which ontologies are imported (anatomy, phenotype, taxonomy, etc.)
- Your name ORCID identifier (for provenance)
- The tentative project name

For most users, the **default settings are appropriate for insects** and do not need to be changed. Fill in only:

- `Your Name: https://orcid.org/0000-0000-0000-0000` — your name and ORCID ID (e.g., `0000-0001-2345-6789`). Get one free at [orcid.org](https://orcid.org) if you don't have one.
- `projectName` — a short descriptive name for the project.


### Step 3 — Run the Conversion

Open the file **`example.phs`** in your project — this is where trait descriptions are written. It contains a working example you can modify and run. We will try to convert it first.


1. Make sure **Docker Desktop is running** in the background.
2. In the Phenoscript panel, click **Convert to OWL + Text**.
3. The first time you run this, VS Code will automatically pull the required Docker image — this may take a few minutes depending on your internet connection. Subsequent runs will be fast.
4. If the conversion succeeds, two output files are generated:
   - An **OWL file** (`.owl` in `output/owl_init/`) — a semantic ontology file for use in Protégé or downstream analyses.
   - An **HTML file** (in `output/nl/`) — a human-readable natural language description suitable for use in publications.

> If the conversion fails, check that Docker is running. If it is, open the VS Code terminal and look for error messages in the output panel.

---

## Play witth Main Features of the Phenoscript package

### Term Snippets

As you type, all available ontology terms appear as autocomplete suggestions in a pop-up menu. Select a term to insert it.

### Ontology Term Info

Hover over any ontology term in a `.yphs` or `.phs` file (e.g., `pato-red`) to see its **IRI, label, and definition** fetched from the source ontology — without leaving the editor.

### Syntax Checking

Click **Check Syntax** in the Phenoscript sidebar to validate your `.yphs` file before running a full conversion. Any errors are reported with line numbers in the output panel.

### YPHS → PHS Preview

Right-click the active `.yphs` file and select **YPHS → PHS** to expand all YAML blocks into raw Phenoscript statements. The result opens in a side panel so you can inspect exactly how the converter interprets your descriptions. No file is saved to disk.

---

## Output files you get

| Output | Folder | Description |
|--------|--------|-------------|
| **OWL ABox** | `output/owl_init/` | Machine-readable knowledge graph — the core semantic output for reasoning and SPARQL querying. Explore this file with Protege software. |
| **Natural language text** | `output/nl/` | HTML and Markdown descriptions auto-generated from your traits, enriched with GBIF taxonomy. You can open it in Browser. |
| **SHACL report** | `output/log-shacl/` | SHACL (Shapes Constraint Language) validates the ABox against a set of structural rules and flags missing required fields or errors |
