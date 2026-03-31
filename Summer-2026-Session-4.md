#  Linked Open Data in Digital Scholarly Editions

### SunoikisisDC Digital Scholarly Editions in Classics, Byzantine, and Medieval Studies: Session 4

**Date**: Tuesday May 12, 2026 - 16:30–18:00 BST = 17:30–19:00 CEST

**Convenors**: Daniele Fusi (Ca' Foscari University of Venice), Paolo Monella (Kore University of Enna)

**Youtube link**: TBA

**Slides**: TBA (PDF)

## Outline

The lesson includes two parts: (1) a theoretical introduction to LOD and (2) a hands-on activity.

1. The introduction to LOD focuses on the conceptual presentation of the essential principles under this umbrella definition. Data modeling, at the core of Digital Humanities, is here designed for publishing and integration, and is the natural extension of structured data distribution practices which contributed to reshaping the web itself. A web of data, rather than a web of hypertexts (2.0) or applications (2.0), is the target of a universal global model, firmly rooted in existing web technologies, but designed for the highest level of atomic distribution and conceptual abstraction, along with the long-standing separation of content and presentations.

2. In the practical part of the lesson, with the help of companion software developed for the lesson, attendants enrich a TEI XML file with the *incipit* of Vergil's *Aeneis* by including references to LOD entities representing people and places, a typical real-world application scenario for LOD technologies. Course attendants find out LOD URIs for entities such as *Iuno* and *Troia* on DBPedia and mark their names in Virgil's text with the relevant TEI markup, pointing to those URIs. Then they use the companion software to generate its HTML visualization, to pull data about those entities from the Semantic Web (namely, from DBPedia) and to visualize that data.

## Required readings

### General introductions to the LOD

- Berners-Lee T., *Weaving the Web*, Harper 1999
- Jonathan Blaney, *Introduction to the Principles of Linked Open Data*, Programming Historian 6 (2017), https://doi.org/10.46430/phen0068

### Specifically on LOD for Digital Classics

- Fantoli, Margherita / Boano, Valeria Irene / de Graaf, Evelien / Pellizzari di San Girolamo, Camillo Carlo, *Wikidata as a Knowledge Base for People of the Greco-Roman World*, 2026. https://doi.org/10.5334/johd.457
- Cayless, Hugh A.. *Sustaining Linked Ancient World Data*. In *Digital Classical Philology: Ancient Greek and Latin in the Digital Revolution*, edited by Monica Berti, Berlin, Boston: De Gruyter Saur, 2019, pp. 35-50. https://doi.org/10.1515/9783110599572-004


## Further readings

### General introductions to the LOD

- Wood D., Zaidman M., Ruth L., Hausenblas M., *Linked Data: Structured data on the Web*, foreword by Tim Berners-Lee, 2014
- Allemang D., Hendler J. – Semantic Web for the Working Ontologist: Effective Modeling in RDFS and OWL – 2011
- Passin Th. B., *Explorer’s Guide to the Semantic Web*, Greenwich 2004
- Antoniou G., van Harmelen F., *A Semantic Web Primer*, 2003


### Specifically on LOD for Digital Classics

- *Current Practice in Linked Open Data for the Ancient World*. Editors: Thomas Elliott, Sebastian Heath, John Muccigrosso. ISAW Papers 7 (2014). http://doi.org/2333.1/gxd256w7



## Resources

- General LOD resources
    - https://www.dbpedia.org/
    - https://www.wikidata.org/
    - https://lod-cloud.net/
- Specific on Digital Classics
    - https://pelagios.org/
    - https://github.com/lawdi
    - https://docs.google.com/spreadsheets/d/1aAssGGswX2WNMllV4kMYexBGS8miCywbW5XdcIeE22c/edit?gid=1033348216#gid=1033348216
https://ics.sas.ac.uk/ics-digital/linked-open-data

## Exercise

### Step 1

#### What you are doing

You start from a TEI XML file of the *incipit* of the *Aeneid*, in which Troy, Italy, the shores of Lavinium and Juno (person) are mentioned, but in which the semantic markup regarding places and people is incomplete.


#### Why you are doing it

This is the base file that you will connect with LOD entities in the next steps. The scenario we are mimicking is a very common one: imagine that, in your research project, you have a TEI-encoded text that you want to enrich with semantic markup.

#### How to do it

1. Download the [Stage 1 version](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/blob/main/data/Summer-2026-Session-4/XML/aen_stage1.xml) of the TEI XML file: use the 'download raw data' button ![download button](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/gitbhub-download-detail.png), top right
2. Save the file in a folder of your computer where you will be able to find it later
3. Open it with your XML editor to check that the download worked
4. Keep it open in your XML editor, for the next step

### What to do if anything goes wrong

You need this starting file for the next steps. So call on us instructors, and we'll help you to download it.
