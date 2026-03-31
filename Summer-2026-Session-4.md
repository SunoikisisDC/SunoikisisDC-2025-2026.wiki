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

You start from a TEI XML file of the *incipit* of the *Aeneid*, in which Troy, Italy, the shores of Lavinium and Juno (person) are mentioned, but in which the semantic markup regarding places and people is incomplete. In step 1 we simply download and inspect this file.


#### Why you are doing it

This is the base file that you will connect with LOD entities in the next steps. The scenario we are mimicking is a very common one: imagine that, in your research project, you have a TEI-encoded text that you want to enrich with semantic markup.

#### How to do it

1. Download the ['incomplete' file](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/blob/main/data/Summer-2026-Session-4/XML/aen_incomplete.xml) of the TEI XML file
    - Use the 'download raw data' button ![download button](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/gitbhub-download-detail.png), top right
2. Save the file in a folder of your computer where you will be able to find it later
3. Open it with your XML editor to check if the download worked
4. Keep it open in your XML editor, for the next step

### What to do if anything goes wrong

You need this starting file for the next steps. So call on us instructors, and we'll help you to download it.


<!--

### Step 2

#### What you are doing

You are adding the TEI markup relative to people (Picasso, Braque) <!--and places (Paris)--> where it is missing.

With this markup, in the `<teiHeader>` we 'define' people <!--and places-- (with `<person>` and `<place>` elements respectively)--> (with `<person>` elements). Then, in the `<text>`, when we find the name of a person (e.g. in the sentence `Die Auffassung beispielsweise Picasso, Braque...`), then we mark that name with `<name>` and a `@ref` attribute that points to the definition of the relevant `<person>` in the `<tehiHeader>`.

More specifically:

- The `<teiHeader> / <fileDesc> / <listPerson> / <person>` element for ***Picasso*** is already in the file
    - ***You add*** the `<teiHeader> / <fileDesc> / <listPerson> / <person>` element for ***Braque*** (without the actual LOD URIs from DBPedia and VIAF, at this step)
<!--- The `<teiHeader> / <fileDesc> / <listPlace> / <place>` element for ***Paris***-->
- The `<text> / <body> / ... / <name>` elements for Picasso and Braque <!--Picasso, Braque and Paris--> in the ***English*** translation are already in the file
    - ***You add*** the `<text> / <body> / ... / <name>` elements for Picasso and Braque <!--Picasso, Braque and Paris--> in the ***German*** original text


#### Why you are doing it

Because this 'internal' semantic markup strategy, pointing from `<name>` to `<person>` <!--or `<place>`--> *within* your TEI document, is a common practice. 

A side note: the markup you are creating can be defined as 'semantic', since it refers to entities of the (supposedly) real world (people, places etc.). Yet, it's not yet connected to the Semantic Web (LOD) *external* to your document. For this, you need to link our `<person>` <!--and `<place>`--> elements to the Semantic Web by using LOD URIs: you will do this in the next steps.




#### How to do it

##### Step 2/A

1. Open your initial TEI XML document
2. Scroll down to `<teiHeader> / <fileDesc> / <listPerson> / <person xml:id="p_picasso_pablo">`
3. Take a look at the markup strategy (ask us any questions)
4. Create another `<person>` element for Georges Braque just after the one for Pablo Picasso (where the comment `<!-- insert-braque-person-element-after-this-comment -->` is). Use the Picasso `<person>` element as a model (copy/paste, then edit)
5. As value of the `@xml:id` attribute of `<person>`, use: `xml:id="p_braque_georges"` (`id`'s are arbitrary, but the `<name>` element further down in the TEI file will point to this specific `xml:id`)
6. Type the relevant textual content into the `<forename>` and `<surname>` elements for Georges Braque
7. As you see, the `<idno>` elements include placeholders (`insert-...-here`). Leave them as they are, since we'll replace those placeholders in the next steps:

```
            <idno type="dbpedia">insert-dbpedia-uri-here</idno>
            <idno type="VIAF">insert-viaf-id-here</idno>
```

- → Save the XML file


##### Step 2/B

1. Scroll down to the `<text> / <body> / ... / <name>` elements for Picasso and Braque in the *English* translation. The relevant text is: "The view, for example, of Picasso, Braque, and today's School of Paris"
2. Note the markup strategy (ask us any questions)
3. Apply the same markup to the corresponding *German* original text (use the markup in the English translation as model; copy/paste tags, then edit ***if*** needed). The relevant text is: "Die Auffassung beispielsweise bei Picasso, Braque und den jetzigen Parisern"
4. Topic for discussion: in the original German text, Klee does not say "and today's school from Paris" but
"und den jetzigen Parisern" (literally, "and today's Parisians"), i. e. the group of inhabitants/people, not the city *per se*. Should our semantic markup point to a `<persGroup>` (as we do in the German text) or a `<place>` element (as we do in the English translation)? Why?
5. Save the XML file





#### Shorter/longer version

Longest version
: Insert both `<person>` (step 2/A) and `<name>` (step 2/B) elements

Shorter version
: Only insert one of them, i.e. either  `<person>` (step 2/A) *or* one of the `<name>` elements (step 2/B)

Shortest version
: Skip this step and see *What to do if anything goes wrong* below



#### What to do if anything goes wrong

Download the [Step 2 version](xml/step02/klee.xml) of the TEI XML file (`right click / save as`), in which all `<person>` and `<name>` markup has been already included, so you are ready for the next steps.

Please note where you downloaded this file. You can replace the previous version.


-->









### Step 2

#### What you are doing

You find out the LOD URIs for:

Entity   | Latin      | Type   | Required URI | Optional URIs
---      | ---        | ---    | ---          | ---
Juno     | *Iuno*     | person | DBPedia      | Wikidata, VIAF, Katalog der Deutschen Nationalbibliothek (D-NB)
Troy     | *Troia*    | place  | DBPedia      | VIAF
Lavinium | *Lavinium* | place  | DBPedia      | VIAF
Italy    | *Italia*   | place  | DBPedia      | VIAF



#### Why you are doing it

So, in the next steps, you can replace the "§" placeholders with the relevant URIs in the TEI XML file (thus linking our 'internal' semantic markup, i. e. `<personName> → <person>` and `<placeName> → <place>`, to the Semantic Web).


#### How to do it

#### Manually, via DBPedia lookup (recommended for this exercise)

1. Use the search function in <https://lookup.dbpedia.org/>
    - You will see that DBPedia URIs look like `https://dbpedia.org/resource/School_of_Paris`

##### Geek approach (SPARQL)

1. Go to <https://dbpedia.org/sparql>
2. Paste a SPARQL query like this, after replacing `Paris` with the 'label' you are searching, and hit 'Execute Query':

```
SELECT ?uri ?label
WHERE {
?uri rdfs:label ?label .
filter(?label="Paris"@en)
}
```

##### "Production" approach: Recogito

1. Use a NER (Named Entity Recognition) tool such as [Recogito](https://recogito.pelagios.org)
2. Register by creating a free account, or login
3. Upload your TEI XML document: click on 'New' (top left) ![](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/recogito1.jpg){height=40}
4. Double click on the file in the list to open it
5. Click on highlighted words/phrases to review/edit the semantic markup
    - ...Recogito fails to recognize entities. Why?
6. Click on the 'Search' button and search for a lemmatized/normalized form of the name (e.g.: *Troiae* → *Troia* or *Troy*; *Laviniaque* → *Lavinium*)
7. Once finished, click on the 'Download' button on the top horizontal menu and choose 'TEI/XML' as format (last row, 'Annotated document / TEI / TEI/XML')
8. Open the downloaded TEI file with your XML editor: is the `ref` markup strategy the same of our TEI file?


#### What to do if anything goes wrong

Find the relevant URIs in the *How to do it* section of the next step and skip to it.










### Step 3

#### What you are doing

Add the relevant URIs to your TEI markup (`<place>` and `<person>` elements).


#### Why you are doing it

So the semantic markup of your TEI XML file is actually linked to the Semantic Web.

#### How to do it

1. Find the `§020 Insert persons` and the `§030 Insert places` bookmarks in the 'incomplete' TEI XML file (`aen_incomplete.xml`)
2. Replace the "§" placeholders (e. g the "§" in `<idno type="dbpedia">§</idno>`) the relevant LOD URIs, i.e.:

Entity   | URI      | URI
---      | ---      | ---
Iuno     | DBPedia  | <http://dbpedia.org/resource/Pablo_Picasso>
Iuno     | Wikidata | <http://www.wikidata.org/entity/Q125046>
Iuno     | VIAF     | <http://viaf.org/viaf/47558229>
Iuno     | D-NB     | <http://d-nb.info/gnd/118800574>
Troia    | DBPedia  | <http://dbpedia.org/resource/Troy>
Troia    | VIAF     | <http://viaf.org/viaf/241435491>
Lavinium | DBPedia  | <http://dbpedia.org/resource/Lavinium>
Lavinium | VIAF     | <http://viaf.org/viaf/243024149>
Italia   | DBPedia  | <http://dbpedia.org/resource/Italy>
Italia   | VIAF     | <http://viaf.org/viaf/152361066>

*Note*: DBPedia URIs should start with `http`, not with `https`, and include `resource`, not `page`. For example, <http://dbpedia.org/resource/Italy> is OK, but <https://dbpedia.org/page/Italy> is not.



#### What to do if anything goes wrong

Download the ['complete' version](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/blob/main/data/Summer-2026-Session-4/XML/aen_complete.xml) of the TEI XML file, in which all URIs have been included, so you are ready for the next steps.
    - Use the 'download raw data' button ![download button](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/gitbhub-download-detail.png), top right
    - Please note in which folder you are downloading this file. You can replace the previous version and resume work from the 'complete' file











### Step 4

#### What you are doing

You upload the updated TEI XML file to the website <https://summer-lod.fusi-soft.com>, which includes software that will process it.



#### Why you are doing it

The [website](https://summer-lod.fusi-soft.com/) starts from a default version of our TEI XML file, that it finds in its server, but you may provide it with your own version.

#### How to do it

1. Make sure that you have a working, valid and complete TEI XML file
2. If you're not sure, or if anything is wrong or missing in your TEI XML file, download the ['complete' version](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/blob/main/data/Summer-2026-Session-4/XML/aen_complete.xml)
3. Visit the website <https://summer-lod.fusi-soft.com> and locate the button bar, just behind the XML and XSLT code windows: ![button bar](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-all.jpg){height=25}
4. Upload the updated TEI XML file by clicking on the *Load XML from file* button: ![load from XML button](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-upload-xml.jpg){height=20}


#### What to do if anything goes wrong

Call on us.





### Step 5

#### What you are doing

You re-generate the HTML visualization based on your updated XML, and the XSLT.

#### Why you are doing it

To see the typical XML → XSLT → HTML pipeline in action.

#### How to do it

1. Click on the *Transform XML with XSLT* button: ![](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-transform.jpg){height=20}
2. Check the visualization that appears in the *HTML* window of the [companion app](https://summer-lod.fusi-soft.com/)

#### What to do if anything goes wrong

This step is not directly relevant to LOD: just skip to the next step.






### Step 6

#### What you are doing

You run the "Parse XML entities" function of the [website](https://summer-lod.fusi-soft.com/), which pulls data about our entities from the Semantic Web (namely, from DBPedia: this is why in our exercise only the DBPedia URI was mandatory, and other URIs were optional).

#### Why you are doing it

So you can see the power of LOD in action!

#### How to do it

1. Click on the *Parse XML entities* button: ![](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-parse.jpg){height=20}
2. Check the entities list in the new window that has appeared just above the map
3. Click on the *Fly to this location* button in the Lavinium row (or in any other row of a place) ![](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-fly.jpg){height=20} and check the map. Where does the geographical information (latitude, longitude) come from? Is it encoded in the TEI XML file?
4. Click on the *View details* button for each entity ![](https://raw.githubusercontent.com/SunoikisisDC/SunoikisisDC-2025-2026/main/data/Summer-2026-Session-4/button_images/button-info.jpg){height=20} and check the *Details* window that appears. Where does this information come from? Is it encoded in the TEI XML file?
5. Switch the language of the abstract in the dropdown menu
6. Does the system show any geographical information for people (Juno)? Why?

#### What to do if anything goes wrong

Call on us.
