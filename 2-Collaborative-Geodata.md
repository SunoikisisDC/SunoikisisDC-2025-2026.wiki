# Collaborative Cultural Heritage Geodata

## SunoikisisDC Digital Approaches to Cultural Heritage: Session 2

**Date**: Thursday 22nd January, 2026. 16:00-17:30 GMT.

**Convenors**: Anne Chen (Bard College), Sebastian Heath (New York University), Emily Helm (Yale University)

**Youtube link**: https://youtu.be/WHxq0YJU-OM

**Slides**: tba

## Outline

This session is the first of a few on the subject of spatial and geographical technologies, focusing on linked open data and collaborative research. We start with a brief introduction to linked geodata (data and metadata about historical places that is connected to the semantic web cloud) and some of the communities and tools that produce and use such data, including the [Pelagios Network](https://pelagios.org/) and [Wikidata](https://wikidata.org/). We then present two concrete case studies: the [International Digital Dura-Europos Archive](https://duraeuroposarchive.org/) (IDEA) and [Global Approaches to Early Representations of the Human Figure](https://gaerhf.org/) (GAERHF). We end with a suggested practical exercise, in which you may contribute to one or both of these projects, Wikidata or Wikipedia.

## Required readings

* tba

## Further readings

* Blaney, Jonathan, "Introduction to the Principles of Linked Open Data." In The Programming Historian (2017). Available: https://programminghistorian.org/lessons/intro-to-linked-data
* Blumenkron, A., Goodall, A. & Panesar, L. 2022. "Decolonising Wikipedia: opportunities for digital knowledge activism." _Spark: UAL Creative Teaching and Learning Journal_ 5.1, 95-100. Available: https://sparkjournal.arts.ac.uk/index.php/spark/article/view/159
* Regine Heberlein. 2019. "On the Flipside: Wikidata for Cultural Heritage Metadata through the Example of Numismatic Description." _IFLA WLIC 2019 - Athens, Greece - Libraries: dialogue for change in Session 206 - Art Libraries with Subject Analysis and Access._ Available: http://library.ifla.org/id/eprint/2492
* Randa El Khatib. 2019. "Laying the Foundation for Community-Driven, Open Cultural Gazetteers." KULA: knowledge creation, dissemination, and preservation studies 3.1, pp. 21–. Available: https://kula.uvic.ca/articles/10.5334/kula.53/
* Martin L. Poulter. 2017. "Probing Parliament(s) with Wikidata." _Wiki Playtime_ 2017-02-07. Available: https://medium.com/wiki-playtime/probing-parliament-s-with-wikidata-8cdb54e5221b
* Martin Poulter & Waqas Ahmed. 2021. "Representation of Non-Western Cultural Knowledge on Wikipedia: The Case of the Visual Arts" (preprint). Available: https://www.preprints.org/manuscript/202104.0770/v1
* Schmidt, S. C., F. Thiery, and M. Trognitz. 2022. “Practices of Linked Open Data in Archaeology and Their Realisation in Wikidata.” _Digital_ 2(3): 333–64. https://doi.org/10.3390/digital2030019* Alexander Stinson, Sandra Fauconnier & Liam Wyatt. 2018. “Stepping Beyond Libraries: The Changing Orientation in Global GLAM-Wiki.” JLIS.it 9.3, 16–34. Available: http://dx.doi.org/10.4403/jlis.it-12480
* Thornton, K., K. Seals-Knutt, and A. Chen. 2023. “Dura-Europos Stories: Developing Interactive Storytelling Applications Using Knowledge Graphs for Cultural Heritage Exploration.” _Semantic Web_ 14(2). Available: https://www.semantic-web-journal.net/system/files/swj3552.pdf
* Vitale, Valeria. “Searching Maps by Words: How Machine Learning Changes the Way We Explore Map Collections.” Journal of Cultural Analytics, vol. 8, no. 1, Apr. 2023. Available: https://culturalanalytics.org/article/74293-searching-maps-by-words-how-machine-learning-changes-the-way-we-explore-map-collections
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
   1. …
1. (_Optional_) You may find it useful to improve (or even create) the Wikipedia page for your object, in order for GAERHF to point to it.

**Part 2**

1. Fork the Git repository for [GAERHF data](https://github.com/gaerhf/gaerhf) from Github into your own account. Clone your copy of the repository to your personal computer, and make sure you are able to edit it there.
1. Look at the file [gaerhf.ttl](https://github.com/gaerhf/gaerhf/blob/main/gaerhf.ttl) in your local filesystem to get a sense of what the RDF for one object's metadata looks like. (Note the objects start about 300 lines into the file: see for example the [Venus of Hohle Fels](https://github.com/gaerhf/gaerhf/blob/main/gaerhf.ttl#L308-L320) as one entry.
   1. `:hohle-fels-figurine a :human-figure ;`
   1. `rdfs:label "Female Figurine from Hohle Fels" ;`
   1. `:described-by <https://en.wikipedia.org/wiki/Venus_of_Hohle_Fels> , <https://www.urmu.de/digitale-sammlung/objekt/frauenstatuette-1977-0119-0030-9000> , <https://www.nature.com/articles/nature07995> ;`
   1. `:earliest-date -40000 ;`
   1. `:latest-date -35000 ;`
   1. `:in-modern-country-note "Germany" ;`
   1. `:note "Translated from the Museum Blaubeuren site: “The statuette is 40,000 years old and was carved from a mammoth tusk. It broke apart over time in the ground. Six fragments were pieced together to form an almost complete figure. Instead of a head, there is a loop in the neck area. The female figure was once worn as an amulet or piece of jewelry.”" ;`
   1. `:material-note "Mammoth ivory" ;`
   1. `:art-historical-culture-or-tradition :aurignacian ;`
   1. `:representative-latlong-point (48.379167 9.755556) ;`
   1. `:wikimedia-commons-image-page <https://commons.wikimedia.org/wiki/File:VenusHohlefels2.jpg>`

_draft_

The exercise is to create entries for submission to Global Approaches to Early Representations of the Human Figure. You'll have seen how to do this in class. For the exercise, fork the github repository at https://github.com/gaerhf/gaerhf-SunoikisisDC , edit the file gaerhf.ttl by adding 5 entries and create a pull request. You can also edit any wikipedia pages you link to if you think they need improvement.

### Option 2

* [Exercise: Explore Wikidata editing](https://docs.google.com/document/d/1mnVkfa8UFp7y-yp6afhDK2oDVP6FQKsjIynvKTgHROI/)