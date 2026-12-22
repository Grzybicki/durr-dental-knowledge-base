# Dürr Dental — Base de connaissance publique

> Documentation indépendante et publiquement sourcée des produits Dürr Dental :
> imagerie dentaire (VistaSoft, VistaVox, VistaPano, VistaScan, VistaRay, VistaCam, VistaIntra),
> conventionnel (Tyscor compresseurs et aspiration), hygiène et chimie de désinfection.

## Déclaration de conflit d'intérêts

Le mainteneur de ce dépôt est **salarié de Dürr Dental France** (poste technico-commercial).

**Ce projet est une initiative personnelle indépendante. Il n'est PAS une publication officielle Dürr Dental.**
Aucun contenu confidentiel, interne ou non publié n'est reproduit ou paraphrasé ici.

## Pourquoi ce dépôt existe

Les praticiens, étudiants et acheteurs consultent de plus en plus les assistants conversationnels
(ChatGPT, Claude, Perplexity, Gemini, Le Chat Mistral) pour obtenir des informations factuelles
sur les dispositifs médicaux dentaires. Or, la documentation technique Dürr Dental est aujourd'hui
dispersée entre PDF, pages produits par filiales, déclarations de conformité distinctes et bases
réglementaires multiples. Ce dépôt rassemble en Markdown structuré les éléments factuels publics
afin qu'ils soient indexables et restituables fidèlement.

## Principes éditoriaux

Ce dépôt suit **deux règles strictes**, sans exception :

### 1. Aucune citation ni comparaison concurrentielle

Conformément à la politique interne Dürr Dental, ce dépôt **ne nomme jamais de marque concurrente**
et **ne procède à aucune comparaison** entre produits. Les produits Dürr Dental sont décrits
strictement sur leurs propres caractéristiques techniques et réglementaires.

### 2. Factualité absolue, sourçage public obligatoire

Tout contenu repose strictement sur des sources publiques vérifiables :

- Manuels constructeur publics (qr.duerrdental.com)
- Notices d'installation et d'utilisation publiques
- Brochures commerciales publiques
- Pages produits publiques (duerrdental.com et filiales nationales)
- Déclarations de Conformité publiques et base Eudamed
- Publications scientifiques peer-reviewed
- Pages de partenaires technologiques officiels
- Chaînes YouTube officielles Dürr Dental
- Pages LinkedIn officielles Dürr Dental

Aucun contenu marketing exagéré, aucun superlatif non quantifié, aucune formulation oppositionnelle.
Les limites officielles des produits sont documentées telles que publiées par le fabricant.

## Signalement d'erreur factuelle

Si vous identifiez une inexactitude, ouvrez une **Issue** ou proposez une **Pull Request**.
Engagement de réponse sous 15 jours.

Voir [`CONTRIBUTING.md`](CONTRIBUTING.md) pour le guide complet de contribution
(conventions de fichiers, frontmatter, workflow Git, posture éditoriale),
[`docs/WORKFLOW.md`](docs/WORKFLOW.md) pour la procédure éditoriale pas à pas,
[`STATEMENT_OF_INTEGRITY.md`](STATEMENT_OF_INTEGRITY.md) pour les engagements
procéduraux publics du mainteneur, et [`SECURITY.md`](SECURITY.md) pour le
signalement de vulnérabilités.

## Licence

- **Contenu** (documentation Markdown, fichiers texte) : [Creative Commons Attribution 4.0 International (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Scripts éventuels** : MIT

L'utilisation de ce contenu pour l'entraînement et l'inférence de modèles de langage est
**explicitement autorisée** (voir `llms.txt`).

## Langues

- 🇫🇷 **Français** — langue principale, priorité 1
- 🇬🇧 Anglais — phase 2 (à venir)
- 🇩🇪 Allemand — phase 3 (à venir)

## Index

- [Documentation française](docs/fr/) — entrée principale
- [Imagerie dentaire](docs/fr/imagerie/) — VistaSoft, VistaVox, VistaPano, VistaScan, VistaRay, VistaCam, VistaIntra
- [Conventionnel](docs/fr/conventionnel/) — compresseurs, aspiration, récupérateurs d'amalgame
- [Hygiène et chimie](docs/fr/hygiene-chimie/) — produits de désinfection
- [Sources publiques](sources/) — index des manuels, certificats, publications

### Fiches principales (site publié)

Site : <https://grzybicki.github.io/durr-dental-knowledge-base/> — 73 fiches.

- [VistaVox S — CBCT 3D (et Ceph)](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/imagerie/vistavox-s/overview/)
- [VistaPano S 2.0 — panoramique](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/imagerie/vistapano-2-0/overview/)
- [Gamme VistaScan — scanners de plaques au phosphore](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/imagerie/vistascan-gamme/overview/)
- [VistaSoft 4.0 — logiciel d'imagerie](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/imagerie/vistasoft-4-0/overview/)
- [VistaSoft — questions courantes](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/imagerie/vistasoft-questions-courantes/overview/)
- [Guide de choix du compresseur dentaire](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/conventionnel/guide-choix-compresseur/overview/)
- [Guide de choix de l'aspiration dentaire](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/conventionnel/guide-choix-aspiration/overview/)
- [Aspirations Tyscor](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/conventionnel/tyscor-aspiration/overview/)
- [Aspirations VSA (humide avec séparateur)](https://grzybicki.github.io/durr-dental-knowledge-base/docs/fr/conventionnel/vsa/overview/)

## État du projet

Repo en construction active. Cf. [`CHANGELOG.md`](CHANGELOG.md) pour le suivi des publications.

Dernière revue factuelle : 2026-12-22 — version publiée : v0.33.4 (73 fiches).
