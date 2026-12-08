# Corpus HAS — Recommandations de bonne pratique

> **Liste remplacée.** Le corpus de référence de l'agent HAS est [`bayesimpact/has-dataset`](https://github.com/bayesimpact/has-dataset) : la liste y est reconstruite depuis les métadonnées open data de la HAS, avec les documents en Markdown et les scripts qui les produisent. Cette liste de l'été 2026 n'est plus mise à jour : elle ne gardait que les PDF intitulés « Recommandations » ou « Argumentaire », si bien qu'il y manquait une centaine de recommandations publiées en fiche mémo, synthèse ou RBPP, et, pour près de deux cents recommandations, le texte même de la recommandation. Elle reste ici pour le pipeline d'extraction Q/R qui s'en sert.

Ce fichier référence les documents sources du corpus, avec leurs liens de téléchargement officiels, plutôt que de committer les PDF binaires directement dans le repo.

## Contenu

325 documents "Recommandations de bonne pratique" publiés par la Haute Autorité de Santé (HAS), toutes disciplines confondues — voir [`liens_telechargement.txt`](./liens_telechargement.txt) pour la liste complète (titre, item HAS associé, nom de fichier et lien de téléchargement officiel pour chacun).

Généré à partir du manifeste de téléchargement local (`manifeste.csv`) constitué en scrapant [has-sante.fr](https://www.has-sante.fr).

Le fichier [`perimetre_medical.txt`](./perimetre_medical.txt) classe ces 325 documents par grand domaine, d'après leur intitulé, et liste ceux qui sortent du périmètre clinique strict (médico-légal, médico-social, organisationnel).

## Utilisation prévue

Corpus source pour le pipeline d'extraction Q/A gradée (`bayesimpact/notebooks`, dossier `HAS/`, ex `evaluation_llm_has_sfar/`) — voir [`dataset_extraction_has_sfar.ipynb`](https://github.com/bayesimpact/notebooks) qui transforme un sous-ensemble de ces PDF en paires question/réponse gradées (grade GRADE/AVIS D'EXPERTS + argumentaire + polarité).

## Limites connues

- Le champ `year` n'existe pas dans cet export — pas de filtre d'ancienneté possible directement depuis ce fichier.
- Certains liens HAS (recommandations anciennes, ex. 2005) passent par une page intermédiaire plutôt qu'un lien PDF direct — signalé au cas par cas si besoin.
- Ce corpus recoupe partiellement le corpus consolidé SFAR documenté dans `bayesimpact/bayes-bench/docs/corpus-sfar.md` (voir `bayesimpact/internal-issues#70` pour la décision de migration en attente).
