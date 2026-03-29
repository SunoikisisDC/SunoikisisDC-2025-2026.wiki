#  Ancient Languages and Artificial Intelligence

### SunoikisisDC Digital Scholarly Editions in Classics, Byzantine, and Medieval Studies: Session 8

**Date**: Tuesday June 16, 2026 - 16:30–18:00 BST = 17:30–19:00 CEST

**Convenors**:  Edward Ross (University of Reading), Chiara Zanchi (University of Pavia)

**Youtube link**: TBA

**Slides**: TBA (PDF)

## Outline

This session will explore the use of LLMs in the semi-automatic synonim generation for Ancient Greek with the aim of populating the Ancient Greek WordNet. Several approaches are investigated: zero-shot, few-shots, and fine-tuning. The results are compared against an English baseline. Zero-shot approach yields the highest accuracy, while fine-tuning leads to the highest number of potential synonyms. Our experiment also reveals that polysemy and PoS play a role in the model’s performance, as the highest scores are registered for polysemous words and for verbs and nouns. 
In addition, I will present work in progress regarding the automated synset attribution to the Ancient Greek groups of synonyms. In this work, two complementary strategies for synset selection are investigated. The former leverages the hierarchical organization of WordNet by constructing bounded hypernym trees and ranking candidate roots according to the portion of the retrieved semantic space they organize. The latter relies on semantic comparison between candidate glosses and a derived metadefinition, using LLMs to perform pairwise preference judgments aggregated through an Elo ranking scheme.

## Required readings

* Beatrice Marchesi, Annachiara Clementelli, Andrea Maurizio Mammarella, Silvia Zampetta, Erica Biagetti, Luca Brigada Villa, Virginia Mastellari, Riccardo Ginevra, Claudia Roberta Combei, and Chiara Zanchi. 2025. [Towards the Semi-Automated Population of the Ancient Greek WordNet](https://aclanthology.org/2025.clicit-1.62/). In Proceedings of the Eleventh Italian Conference on Computational Linguistics (CLiC-it 2025), pages 647–658, Cagliari, Italy. CEUR Workshop Proceedings.
* Daniela Santoro, Beatrice Marchesi, Silvia Zampetta, Marco Del Tredici, Erica Biagetti, Eleonora Litta, Claudia Roberta Combei, Stefano Rocchi, Tullio Facchinetti, Riccardo Ginevra, and Chiara Zanchi. 2025. [Exploring Latin WordNet synset annotation with LLMs](https://aclanthology.org/2025.gwc-1.8/). In Proceedings of the 13th Global Wordnet Conference, pages 66–76, Pavia, Italy. Global Wordnet Association.

## Further readings

* Erica Biagetti, Martina Giuliani, Silvia Zampetta, Silvia Luraghi, and Chiara Zanchi. 2024. [Combining Neo-Structuralist and Cognitive Approaches to Semantics to Build Wordnets for Ancient Languages: Challenges and Perspectives](https://aclanthology.org/2024.cogalex-1.18/). In Proceedings of the Workshop on Cognitive Aspects of the Lexicon @ LREC-COLING 2024, pages 151–161, Torino, Italia. ELRA and ICCL.
* Erica Biagetti, Chiara Zanchi, and William Michael Short. 2021. [Toward the creation of WordNets for ancient Indo-European languages](https://aclanthology.org/2021.gwc-1.30/). In Proceedings of the 11th Global Wordnet Conference, pages 258–266, University of South Africa (UNISA). Global Wordnet Association.
* Yuri Bizzoni, Federico Boschetti, Harry Diakoff, Riccardo Del Gratta, Monica Monachini and Gregory R. Crane. 2014. The Making of Ancient Greek WordNet. In: Nicoletta Calzolari et al. (eds.), Proceedings of the Ninth International Conference on Language Resources and Evaluation (LREC, vol. 2014), Reykjavik, Iceland, may 2014, 1140-1147. Accessed online at https://www.aclweb.org/anthology/L14-1054/.
* Christiane Fellbaum (ed.). 1998. WordNet: An electronic lexical database. MIT Press, Cambridge, MA.
* Stefano Minozzi. 2009. The Latin WordNet Project. In: Peter Anreiter and Manfred Kienpointner (eds.), Latin Linguistics Today. Akten des 15.
Internationalem Kolloquiums zur Lateinischen Linguistik, Innsbrucker Beiträge zur Sprachwissenschaft 137, Innsbruck, AUT, 707- 716.

## Resources

GitHub repos related to the required readings: 
* https://github.com/unipv-larl/llms-ag
* https://github.com/unipv-larl/mapping-for-agwn

## Exercise