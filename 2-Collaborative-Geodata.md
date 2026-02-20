# Collaborative Cultural Heritage Geodata

## SunoikisisDC Digital Approaches to Cultural Heritage: Session 2

**Date**: Thursday 22nd January, 2026. 16:00-17:30 GMT.

**Convenors**: Anne Chen (Bard College), Sebastian Heath (New York University), Emily Helm (Yale University)

**Youtube link**: https://youtu.be/WHxq0YJU-OM

**Slides**: [Combined slides](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/raw/main/slides/SunoikisisDC-Spring-02-Collaborative-Geodata.pdf) (PDF)

## Outline

This session is the first of a few on the subject of spatial and geographical technologies, focusing on linked open data and collaborative research. We start with a brief introduction to linked geodata (data and metadata about historical places that is connected to the semantic web cloud) and some of the communities and tools that produce and use such data, including the [Pelagios Network](https://pelagios.org/) and [Wikidata](https://wikidata.org/). We then present two concrete case studies: the [International Digital Dura-Europos Archive](https://duraeuroposarchive.org/) (IDEA) and [Global Approaches to Early Representations of the Human Figure](https://gaerhf.org/) (GAERHF). We end with a suggested practical exercise, in which you may contribute to one or both of these projects, Wikidata or Wikipedia.

## Required readings

* Schmidt, S. C., F. Thiery, and M. Trognitz. 2022. “Practices of Linked Open Data in Archaeology and Their Realisation in Wikidata.” _Digital_ 2(3): 333–64. DOI: https://doi.org/10.3390/digital2030019
* Vitale, Valeria. “Searching Maps by Words: How Machine Learning Changes the Way We Explore Map Collections.” _Journal of Cultural Analytics_, 8.1, Apr. 2023. Available: https://culturalanalytics.org/article/74293-searching-maps-by-words-how-machine-learning-changes-the-way-we-explore-map-collections

## Further readings

* Blaney, Jonathan, "Introduction to the Principles of Linked Open Data." In The Programming Historian (2017). Available: https://programminghistorian.org/lessons/intro-to-linked-data
* Blumenkron, A., Goodall, A. & Panesar, L. 2022. "Decolonising Wikipedia: opportunities for digital knowledge activism." _Spark: UAL Creative Teaching and Learning Journal_ 5.1, 95-100. Available: https://sparkjournal.arts.ac.uk/index.php/spark/article/view/159
* Regine Heberlein. 2019. "On the Flipside: Wikidata for Cultural Heritage Metadata through the Example of Numismatic Description." _IFLA WLIC 2019 - Athens, Greece - Libraries: dialogue for change in Session 206 - Art Libraries with Subject Analysis and Access._ Available: http://library.ifla.org/id/eprint/2492
* Randa El Khatib. 2019. "Laying the Foundation for Community-Driven, Open Cultural Gazetteers." KULA: knowledge creation, dissemination, and preservation studies 3.1, pp. 21–. Available: https://kula.uvic.ca/articles/10.5334/kula.53/
* Martin L. Poulter. 2017. "Probing Parliament(s) with Wikidata." _Wiki Playtime_ 2017-02-07. Available: https://medium.com/wiki-playtime/probing-parliament-s-with-wikidata-8cdb54e5221b
* Martin Poulter & Waqas Ahmed. 2021. "Representation of Non-Western Cultural Knowledge on Wikipedia: The Case of the Visual Arts" (preprint). Available: https://www.preprints.org/manuscript/202104.0770/v1
* Alexander Stinson, Sandra Fauconnier & Liam Wyatt. 2018. “Stepping Beyond Libraries: The Changing Orientation in Global GLAM-Wiki.” JLIS.it 9.3, 16–34. Available: http://dx.doi.org/10.4403/jlis.it-12480
* Thornton, K., K. Seals-Knutt, and A. Chen. 2023. “Dura-Europos Stories: Developing Interactive Storytelling Applications Using Knowledge Graphs for Cultural Heritage Exploration.” _Semantic Web_ 14(2). Available: https://www.semantic-web-journal.net/system/files/swj3552.pdf
* Vitale, Valeria, Pau de Soto, Rainer Simon, Elton Barker, Leif Isaksen and Rebecca Kahn. 2021. "Pelagios – Connecting Histories of Place. Part I: Methods and Tools." _International Journal of Humanities and Arts Computing_ 15:1-2. DOI: https://doi.org/10.3366/ijhac.2021.0260
* Kahn, R., Leif Isaksen, Elton Barker, Rainer Simon, Pau de Soto and Valeria Vitale. 2021. "Pelagios – Connecting Histories of Place. Part II: From Community to Association." _International Journal of Humanities and Arts Computing_ 15:1-2. DOI https://doi.org/10.3366/ijhac.2021.0263
* Watson, B.M., Provo, Alexandra & Burlingame, Kathleen. 2023. "Ethics in Linked Data Checklist." In _Ethics in Linked Data_, ed. B.M. Watson, A. Provo & K. Burlingame, pp. 437–58. Series on Critical Information Organization in LIS 1. Litwin Books. DOI: https://doi.org/10.5281/zenodo.10258208

## Resources

* [Pelagios Network](https://pelagios.org/)
* [International Digital Dura-Europos Archive](https://duraeuroposarchive.org/)
* [WikiProject IDEA](https://www.wikidata.org/wiki/Wikidata:WikiProject_IDEA)
* [Global Approaches to Early Representations of the Human Figure](https://gaerhf.org/)

## Exercise

### Option 1

**Part 1**

1. Find (at least one) image of a classical or other ancient artefact that depicts a human figure, and which is not yet represented in the [GAERHF](https://gaerhf.org/) website. The object to be included should have an open access or open licensed image associated with it, and a public-facing web page describing the object. You also need to know the (approximate) date and original location of the object. Good sources of information pages might include:
   1. [Wikipedia](https://en.wikipedia.org/wiki/Category:Ancient_art) (Category "Ancient art"), [Wikidata](https://www.wikidata.org/wiki/Special:WhatLinksHere/Q2277510) (What links to "Ancient art") or [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Ancient_art)
   1. [British Museum collections](https://www.britishmuseum.org/collection/)
   1. [Yale Museum collections](https://artgallery.yale.edu/collection) for Dura Europos.
   1. [Smarthistory.org](https://smarthistory.org/). GAERHF frequently links to this.
1. (_Optional_) You may find it useful to improve (or even create) the Wikipedia page for your object, in order for GAERHF to point to it.

**Part 2**

1. Fork the Git repository for [GAERHF data](https://github.com/gaerhf/gaerhf) from Github into your own account. Clone your copy of the repository to your personal computer, and make sure you are able to edit it there.
1. Look at the file [gaerhf.ttl](https://github.com/gaerhf/gaerhf/blob/main/gaerhf.ttl) in your local filesystem to get a sense of what the RDF for one object's metadata looks like. (Note the objects start about 300 lines into the file: see for example the [Venus of Hohle Fels](https://github.com/gaerhf/gaerhf/blob/main/gaerhf.ttl#L308-L320) as one entry.
   1. `:hohle-fels-figurine a :human-figure ;` – the RDF "type" declaration. The first part is a unique identifier for the object, which you will have to come up with for your entry. The second part may also read "`:group-of-human-figures`", as appropriate
   1. `rdfs:label "Female Figurine from Hohle Fels" ;` – the title of your record; keep it short
   1. `:described-by <https://en.wikipedia.org/wiki/Venus_of_Hohle_Fels> , <https://www.urmu.de/digitale-sammlung/objekt/frauenstatuette-1977-0119-0030-9000> , <https://www.nature.com/articles/nature07995> ;` — one or more webpages at which you found information about the object
   1. `:earliest-date -40000 ;` — start of the date range you want to assign the object in the timeline. Use '-' for BCE dates
   1. `:latest-date -35000 ;` – end of the date range you want to assign the object in the timeline. Use '-' for BCE dates
   1. `:in-modern-country-note "Germany" ;` – modern country corresponding to the area the object is from or in
   1. `:note "Translated from the Museum Blaubeuren site: “The statuette is 40,000 years old and was carved from a mammoth tusk. It broke apart over time in the ground. Six fragments were pieced together to form an almost complete figure. Instead of a head, there is a loop in the neck area. The female figure was once worn as an amulet or piece of jewelry.”" ;` — a paragraph of description of the object and/or figure; may be copied from the source website **if** it is open licensed to permit this!
   1. `:material-note "Mammoth ivory" ;` – the material or materials the object is made from
   1. `:art-historical-culture-or-tradition :aurignacian ;` – the culture who created the object (from a list at the top of the TTL file). (Note from Sebastian: This is somewhat aspirational so do not worry if you don't see a 'culture' listed. Really, it's a hint of initial planning and where GAERHF might go.)
   1. `:representative-latlong-point (48.379167 9.755556) ;` – coordinates of the point on the map where you want the object to be represented; this may be at the level of a modern city or similar, rather than 1m² accurate findspot.
   1. `:wikimedia-commons-image-page <https://commons.wikimedia.org/wiki/File:VenusHohlefels2.jpg>` — link to the image information if it is at Wikimedia commons. If not, you may use "`:thumbnail-image`" to link to an image elsewhere on the web instead.
1. Copy this structure, and populate with the relevant information for your image. Keep a note of any data that you could not find or create, and ask for help in the [Issuetracker](https://github.com/SunoikisisDC/SunoikisisDC-2025-2026/issues/2) if you need to.
1. Commit your changes to your local Git repository frequently. When it is more or less complete, push changes to your fork on Github.
1. If you are happy with the quality and completeness of your contribution, go ahead and issue a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) to send your modified TTL file to Professor Heath. If you are unsure, wait until you have resolved any problems before issuing the PR.

<!-- The exercise is to create entries for submission to Global Approaches to Early Representations of the Human Figure. You'll have seen how to do this in class. For the exercise, fork the github repository at https://github.com/gaerhf/gaerhf-SunoikisisDC , edit the file gaerhf.ttl by adding 5 entries and create a pull request. You can also edit any wikipedia pages you link to if you think they need improvement. -->

### Option 2

* [Exercise: Explore Wikidata editing](https://docs.google.com/document/d/1mnVkfa8UFp7y-yp6afhDK2oDVP6FQKsjIynvKTgHROI/)

In this "choose your own adventure" introduction to Wikidata, consider editing/enriching statements based on expert-contributed completed [Roman Provinces Project (RPP)](http://romanprovinces.org/) guides to key archaeological sites, edit (or plan for editing) something you know, or practice adding citations from a print resource. Tutorials and helpful tips listed in the appendices for those who want to dive deeper.