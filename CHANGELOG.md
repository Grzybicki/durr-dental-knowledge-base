# Journal des modifications

Toutes les modifications notables de ce dépôt sont documentées ici.
Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).
Versionnage : [Semantic Versioning 2.0](https://semver.org/lang/fr/).

## [0.33.5] — 2026-12-22

### Mis à jour — Firmware VistaScan R1.8.2, Tyscor V 20 et VistaSoft Monitor

`vistascan-combi-view` et `vistascan-gamme` : firmware **R1.8.2** (novembre 2026) pour le
VistaScan Combi View (remplace R1.8) et le VistaScan Mini View 1.0 (remplace R1.8.1) ; tableau
« Firmware par modèle » daté décembre 2026. (Ce paragraphe figurait par erreur sous une seconde
section 0.33.3, alors que les fiches n'étaient pas publiées : corrigé ici.)

`tyscor-aspiration` : firmware Tyscor V 20 **V2.5.1** (juin 2026, remplace V2.3.1) dans le tableau
« Firmware par modèle ». `vistasoft-monitor` : dernière version connue **2026.11.0.940**
(novembre 2026). Version et date seulement, sans fichier ni lien portail.

## [0.33.4] — 2026-12-22

### Ajouté — Données structurées des textes réglementaires

`recuperateurs-amalgame` : `subjectOf` complété de 3 `Legislation` (règlements (UE) 2017/852 et
2024/1849, arrêté du 30 mars 1998) — nom officiel, URL, identifiant CELEX / Légifrance, ELI,
type, date, juridiction (EU / FR), modification 2024/1849 → 2017/852.

## [0.33.3] — 2026-12-22

### Ajouté — Liens vers la réglementation de la récupération d'amalgame

`recuperateurs-amalgame` : « Contexte réglementaire » — liens vers le règlement (UE) 2017/852
(art. 10 : séparateur ≥ 95 % depuis 2019), le règlement (UE) 2024/1849 (fin de l'usage de
l'amalgame au 1er janvier 2025, sauf nécessité médicale) et l'arrêté français du 30 mars 1998
(Légifrance) ; 2 sources ajoutées.

## [0.33.2] — 2026-12-22

### Précisé — Sociétés de collecte des amalgames en France

`recuperateurs-amalgame` : étape « Éliminer le récipient » — lien vers la page de collecte
d'Alliatech Dental (société citée par Dürr Dental France), autre société agréée citée en exemple
(Service Action Santé), renvoi aux listes régionales des ARS (Île-de-France) et contrat de collecte
à signer par le cabinet ; 3 sources ajoutées.

## [0.33.1] — 2026-12-22

### Ajouté — Données structurées des 3 vidéos

`recuperateurs-amalgame` : `subjectOf` avec 3 `VideoObject` sur le modèle de VistaPano (nom, URL,
description, `embedUrl`, vignette, `uploadDate` avec heure et fuseau horaire relevés sur YouTube,
langue, éditeur Dürr Dental SE).

## [0.33.0] — 2026-12-22

### Ajouté — Cassette de récupération d'amalgame : emplacement et retrait

`recuperateurs-amalgame` : nouvelle section et question-réponse (texte + JSON-LD) sur
l'emplacement de la cassette (grise ou blanche, en bas de l'appareil) — VSA 300 S entre les pieds
noirs, CA 1 / CAS 1 / CA 2 sur la base, CA 4 en bas avec poignée à abaisser ; CS 1 sans cassette.
Repère de terrain du mainteneur, en réponse aux requêtes Bing « où se trouve le réservoir à
amalgame » (relevé du 22/12), complété par la procédure officielle de changement (page Dürr Dental
France « Élimination des récipients d'amalgame » : 6 étapes, 30 ml d'Orotol, collecte en France), les
3 vidéos officielles par appareil (CAS / CA 1, CA 4, VSA 300 S) et le flux VistaSoft Monitor à 95 %.
Revue factuelle 2026-12-22.

## [0.32.4] — 2026-12-22

### Corrigé — Passage de 2 à 4 praticiens sur Tyscor (Tandem / Tridem)

`guide-choix-aspiration` : le guide indiquait qu'« un V/VS 2 s'étend à 4 praticiens par clé de
licence », en contradiction avec l'architecture moteurs décrite dans la fiche Tyscor (V/VS 2 = un
seul moteur). Corrigé : seul le **VS 2 Plus** (matériel du VS 4, bridé) se débride par licence ; un
**VS 2** simple se complète par **un second VS 2 en Tandem** (kit `7186100200`), équivalent d'un
VS 4 — sans jamais remplacer l'appareil. Tandem de deux VS 4 = 8 praticiens, Tridem de trois VS 4 =
12 (section Évolutivité, FAQ texte + JSON-LD). `tyscor-aspiration` : Tandem VS 2 ≈ VS 4 (4
praticiens), Tandem VS 4 = 8, Tridem VS 4 = 12 (liste et tableau). Revue factuelle 2026-12-22.

## [0.32.3] — 2026-12-20

### Ajouté — Installation automatique et mises à jour de VistaSoft Monitor

`vistasoft-monitor` : nouvelle sous-section « Installation automatique avec VistaSoft et mises à
jour » d'après le portail d'aide officiel (notice « version 06/2025 or higher ») — installation
automatique au premier démarrage de VistaSoft ≥ 3.0.20, un seul serveur par réseau (même
sous-réseau que les appareils), incompatibilité Tyscor Pulse, mises à jour automatiques, service
« VSM Server (VS Monitor Legacy) » ; FAQ correspondante (texte + JSON-LD). Revue factuelle 2026-12-20.

## [0.32.2] — 2026-12-19

### Précisé — Filtre bactériologique de la gamme Silver Airline

`silver-airline` : nouvelle sous-section « Filtre bactériologique : emplacement et versions
concernées » — filtre `1650100172` dans le dessiccateur à membranes (même filtre que le Tornado) ;
toutes les références actuelles avec dessiccateur et ULPA U16 de série (brochure `P007-158-03/T04`) ;
pas de conformité ISO 22052 sans dessiccateur ; parc ancien (notice 2019) : filtre fin possible,
mise à niveau par kit bactériologique. Revue factuelle 2026-12-19.

## [0.32.1] — 2026-12-19

### Précisé — Emplacement du filtre bactériologique du Tornado

`tornado` : le filtre bactériologique se place dans le boîtier du dessiccateur à membranes, à la
place du filtre fin (notice `5180300004L03` § 13.5) ; même filtre `1650100172` que la Silver Airline
(où il est de série). Conformité ISO 22052 possible uniquement sur les versions avec dessiccateur.

## [0.32.0] — 2026-12-19

### Corrigé — Filtre bactériologique du NEW Tornado (revue factuelle)

La FAQ officielle Dürr Dental (pages Tornado EN et FR) précise que le NEW Tornado est livré
d'usine avec un **filtre fin seulement** ; la conformité ISO 22052 suppose un **dessiccateur à
membranes** et un **filtre bactériologique installé a posteriori**.

- `tornado` : « ULPA U16 de série » retiré ; la conformité ISO 22052 est désormais conditionnelle
  partout (description, JSON-LD, statut réglementaire, caractéristiques, FAQ, filtration 3 niveaux).
- `filtres-hepa-ulpa-compresseurs` : NEW Tornado sorti de la liste « de série » (kits `5180-980-61`
  / `4280-980-61`).
- `durr-dental-entreprise` : phrase « tous les compresseurs livrés de série avec un filtre HEPA H14 /
  ULPA U16 » retirée (non sourcée, contredite par la FAQ Tornado).
- `guide-choix-compresseur` : joint de piston du Tornado tous les **10 ans** (notice `5180300004L03`),
  et non « ~5 ans » ; dessiccateur à membrane signalé en option sur le Tornado.

## [0.31.9] — 2026-12-19

### Amélioré — Première phrase des descriptions lisible dans Google

Google affiche environ 155 caractères de la description. Sur 28 fiches, la première phrase était
plus longue et se trouvait coupée en plein milieu. Elle est redécoupée pour se terminer avant
155 caractères, sans rien retirer ni ajouter (mêmes informations, mêmes termes ; quelques mots
de liaison changés). Descriptions de longueur inchangée pour les IA ; `llms.txt` régénéré.

## [0.31.8] — 2026-12-19

### Amélioré — Mot-clé dans le titre Google des fiches au nom court

Demande du mainteneur (« VC 65 — aspiration chirurgicale ») : 37 fiches dont le titre Google
se réduisait au nom (« VC 65 », « Variosuc », « Hygosonic »…) reçoivent un champ `title_keyword`,
mot-clé court **repris de leur sous-titre** (aucune information nouvelle). `<title>` =
« nom — mot-clé » quand « nom — sous-titre » dépasse 65 caractères. Page, H1 et sous-titre
inchangés. Les 18 fiches au nom déjà descriptif (guides, accessoires, désinfection…) gardent le nom seul.

## [0.31.7] — 2026-12-19

### Modifié — Titre = nom de l'appareil ou de la gamme, description en sous-titre

Décision du mainteneur : ce qui suit le « — » dans le titre des fiches passe en sous-titre.
- 71 fiches : `title` = nom de l'appareil, de la gamme ou du guide ; nouveau champ `subtitle` =
  le reste. Le titre de la page (H1) suit le même découpage, sous-titre affiché en italique
  dessous (texte inchangé). Aucune information retirée.
- `<title>` (résultats Google) = « nom — sous-titre » quand il tient en 65 caractères (16 fiches),
  sinon le nom seul (57 fiches) ; plus aucun titre coupé par Google sauf `integration-pms` (72).
- JSON-LD `WebPage.name`, `llms.txt` et `llms-full.txt` gardent le titre complet « nom — sous-titre ».
- Gabarit de fiche et `CONTRIBUTING.md` alignés sur la convention.
- Non concernées (pas de « — ») : `systemes-cliniques`, `integration-pms`.

## [0.31.6] — 2026-12-19

### Amélioré — Titres et aperçus de partage (audit SEO)

- **Image d'aperçu** (`og:image`, 1200 × 630) pour toutes les pages : `assets/og-default.png`,
  visuel neutre sans logo ni charte Dürr (initiative indépendante), pour les partages LinkedIn et
  réseaux. Carte X en grand format.
- **Titres sans suffixe** « | Dürr Dental Knowledge Base » (29 caractères) : Google coupe vers
  60 caractères, le suffixe était tronqué sur 82 pages sur 83. `<title>` = titre de la page.
- Nettoyage : `twitter:site` vide (« @ ») et `og:locale` en double supprimés.
- `last_modified_at` des 84 pages passé au 2026-12-19 (titre affiché par Google modifié).

Audit du site en ligne (83 pages) : PageSpeed mobile 100/100 (performances, accessibilité,
bonnes pratiques, SEO), aucun lien cassé, canonical, H1, langue, JSON-LD et redirections conformes.

## [0.31.5] — 2026-12-19

### Corrigé — Dates de modification périmées dans le sitemap

Le `<lastmod>` du sitemap et le `dateModified` du JSON-LD `WebPage` lisaient
`last_factual_review` : 49 fiches modifiées en décembre (JSON-LD, mise en forme) affichaient
encore une date de mai à novembre, ce qui retarde la réexploration par les moteurs.
- Nouveau champ `last_modified_at` (date de dernière modification) sur les 84 pages datées,
  renseigné d'après l'historique git ; `sitemap.xml` et `dateModified` le lisent en priorité.
- `last_factual_review` et les pieds de page inchangés (pas de revue factuelle sur ces
  modifications techniques), sauf `air-clinic` : 2026-08-31 → 2026-09-01 (références des
  modules ajoutées le 2026-09-01, CHANGELOG 0.16.3).
- `scripts/validate.py` : `last_modified_at` obligatoire et jamais antérieure à
  `last_factual_review` (règle `modified-before-review`). Règle documentée dans `CONTRIBUTING.md`.

## [0.31.4] — 2026-12-19

### Corrigé — Date de mise en ligne des vidéos VistaPano (suggestion Search Console)

`uploadDate` des 3 `VideoObject` de `vistapano-2-0` passé d'une date seule à la date et heure
complètes avec fuseau horaire, relevées sur les pages YouTube (`2016-04-26T05:16:09-07:00`,
`2021-09-10T06:05:54-07:00`, `2024-04-29T06:05:00-07:00`). Google signalait « fuseau horaire
manquant » et « valeur de date et heure incorrecte » (problèmes non critiques).

## [0.31.3] — 2026-12-17

### Corrigé — Description des vidéos VistaPano (suggestion Search Console)

Ajout du champ `description` aux 3 `VideoObject` de `vistapano-2-0`.

## [0.31.2] — 2026-12-16

### Corrigé — Données structurées bloquant les résultats enrichis Google

Google exige un prix, des avis ou une note pour tout élément `Product` (erreur « Extraits de
produits » dans Search Console) ; la base ne publie ni prix ni note et n'en inventera pas.
- `Product` retiré des types composés : 36 fiches `MedicalDevice`, 11 `SoftwareApplication`,
  1 `MobileApplication`.
- 8 fiches en `Product` seul (accessoires, DürrConnect, filtres HEPA/ULPA, support de tuyaux,
  désinfection des mains, Connect Box, Smart Reader) : `@type: Thing` +
  `additionalType: https://schema.org/Product` (nature de produit conservée pour les LLM).
- VistaPano S 2.0 et VistaVox S : le renvoi `isRelatedTo` vers VistaSoft n'est plus un
  `SoftwareApplication` incomplet mais un lien vers la fiche VistaSoft 4.0.

## [0.31.1] — 2026-12-16

### Corrigé — Données structurées vidéo (VistaPano S 2.0)

Les 3 `VideoObject` de la fiche `vistapano-2-0` étaient signalés « non valides » par Google
Search Console (champs obligatoires manquants). Ajout de `thumbnailUrl` (miniature YouTube),
`embedUrl` et `uploadDate` (date de mise en ligne relevée sur chaque page YouTube :
2016-04-26, 2021-09-10, 2024-04-29).

### Ajouté — Indexation

`sitemap.txt` (format texte, en complément de `sitemap.xml`) déclaré dans `robots.txt` ;
README : liens directs vers les fiches principales.

## [0.31.0] — 2026-12-16

### Ajouté — Fiche « VistaSoft — questions courantes » (73 fiches)

Nouvelle fiche `imagerie/vistasoft-questions-courantes` (FAQPage) : 13 réponses courtes, chacune
renvoyant à la fiche détaillée sourcée — lien Dürr Dental / VistaSoft, gratuité et mises à jour,
téléchargement, configuration PC, Cloud View / Exchange / Drive, AID, fonctions IA incluses,
VistaSoft Monitor, Image Bridge, logiciel de gestion du cabinet, bibliothèque d'implants,
modules. Questions choisies d'après les recherches relevées dans Bing Webmaster Tools.
Le dépannage est volontairement exclu (chantier dédié à venir). Accueil (73 fiches, imagerie
37) et index imagerie mis à jour.

## [0.30.4] — 2026-12-16

### Corrigé — « VS 250 S » retiré

`guide-choix-aspiration` : le « VS 250 S » (tableau de sélection, 1 praticien) n'existe pas
dans la gamme ni dans le document de planification `9000-617-03/03` ; retiré (confirmé par le
mainteneur). Plus aucune mention dans le dépôt.

## [0.30.3] — 2026-12-16

### Corrigé — V 250 = prédécesseur du V 300 S

Le V 250 était présenté comme modèle d'entrée de gamme actuel : c'est le **prédécesseur du
V 300 S** (information du mainteneur). Fiches `tyscor-aspiration`, `guide-choix-aspiration`,
index conventionnel ; tableau des longueurs de conduite (`vsa`, `power-tower`, `durrconnect`,
`accessoires-aspiration`, guide) : V 250 rattaché à la ligne V 300 S (10 m).

## [0.30.2] — 2026-12-16

### Corrigé — Longueurs maximales de conduite d'aspiration, harmonisées sur toutes les fiches

Relevé complet du document de planification `9000-617-03/03` (2512V004, chapitres 17 et 19) :
sec V 300 S / Tyscor V 1 Plus = 10 m, autres = 30 m ; humide VS 300 S / VSA 300 S = 6 m
(horizontale), Tyscor VS 1 Plus = 10 m, autres = 30 m. Power Tower = règles du moteur intégré.

- `guide-choix-aspiration` : retrait de modèles absents du document (« VS 250 S », « VS 2400 »,
  V 250 sans longueur documentée) ; source précisée.
- `tyscor-aspiration` : noms Plus et paragraphes du document précisés.
- `vsa`, `power-tower`, `durrconnect`, `accessoires-aspiration` : section *Longueur maximale de
  conduite fauteuil ↔ moteur* ajoutée (tableau commun + renvoi au guide).
- Hors périmètre : systèmes cliniques (autre document de planification), Variosuc et VC 65
  (unités mobiles, sans conduite fixe).

## [0.30.1] — 2026-12-16

### Ajouté — Vidéos officielles de positionnement du patient

Fiches `vistapano-2-0` (positionnement 2D) et `vistavox-s` (positionnement 3D) : section
*Vidéos de positionnement du patient* avec liens FR + EN vers les pages e-learning
officielles duerrdental.com (VistaSoft e-learning, radiographie extra-orale) + question FAQ
(texte et FAQPage). Liens vérifiés (HTTP 200) le 2026-12-16.

## [0.30.0] — 2026-12-16

### Ajouté — Bibliothèque d'implants VistaSoft (67 fabricants)

Fiche `vistasoft-implant-guide` : section *Bibliothèque d'implants — fabricants disponibles*
(packages `.ddi` publiés par Dürr Dental, relevé du 2026-12-13, date de dernière mise à jour
par fabricant) + question FAQ (texte et FAQPage). Répond aux recherches « bibliothèque
implant VistaSoft » relevées dans Bing Webmaster Tools.

- `scripts/validate.py` : un bloc `<!-- compat-list:start -->` … `<!-- compat-list:end -->`
  est exempté du contrôle « règle d'or » (liste de compatibilité factuelle, sans
  comparaison — décision du mainteneur). Hors bloc, les noms interdits restent bloquants.

### Ajouté — Smart Reader : pas de pilote à installer

Fiche `smart-reader` : ligne « Pilote » + question FAQ. Le Smart Reader est reconnu par
Windows comme périphérique USB standard ; aucun pilote Dürr Dental à installer
(information du mainteneur, Service Dürr Dental France). Répond aux recherches
« driver vistascan smart reader ».

### Vérifié — Distances maximales des conduites d'aspiration

Guide `guide-choix-aspiration` conforme au document de planification `9000-617-03/03`
(2512V004). Tyscor VS 1 maintenu à **10 m** (§ 19.4), malgré la règle générale « humide
≤ 6 m » (p. 24) qui vise les monopostes classiques.

## [0.29.0] — 2026-12-16

### Corrigé — Lettre « C » des CS 1 / CAS 1 : plus de décodage non sourcé

**Revient sur la décision d'octobre** (« Lettre C = Centrifugation confirmée par le
mainteneur », section *Faux positifs écartés* plus bas) après vérification des documents
officiels consultés : notice CS 1 `7117100094L03` (« CS 1 Combi-Sepamatic »), notice CAS 1
`7117100018L30` (« Combi-séparateur CAS 1 »), plan de maintenance CS 1 et brochure
Systèmes de séparation FR. Aucun de ces documents ne décode la lettre C ; les noms
officiels sont « Combi-… ». Le décodage « C = Centrifugation » est donc retiré.

- Fiches `recuperateurs-amalgame` et `vsa` : décodeur ramené à V·S·A ; CS 1 et CAS 1
  présentés sous leurs noms officiels, avec mention explicite qu'aucun décodage du C n'est
  publié. Les principes physiques restent décrits d'après les notices : rotor de séparation
  centrifuge (CS 1), centrifugeuse de récupération d'amalgame (CAS 1).
- `recuperateurs-amalgame` : description corrigée (le CAS 1 n'est pas un « Combi-Sepamatic » ;
  CS 1 / CAS 1 = aspiration **sèche**, pas humide) ; notices CS 1 / CAS 1 ajoutées aux sources.

### Corrigé — Classe DM : récupérateur seul (I) ≠ système VSA (IIa)

- `conventionnel/index` : la ligne récupérateurs d'amalgame affichait « DM IIa » alors que la
  fiche (et `sources/certificates.md`) indiquent **classe I** → « DM I MDR (système VSA
  complet : IIa) ».
- Fiches `recuperateurs-amalgame` et `vsa` : encadré explicite « récupérateur seul / CS 1 =
  classe I, système VSA = IIa ». CS 1 en classe I confirmé par la DoC UE « Separators »
  (D.No 5063610 rév. D, 2026-09-29, MDA 0311).

### Ajouté

- Fiche `vistascan-mini-easy-2-0` : section *Statut réglementaire* (scanner = classe I,
  auto-déclaration ; écrans IQ = IIa) + question FAQ (texte et FAQPage), comme Mini View 2.0.
- Pied de page : liens vers `llms.txt` et `llms-full.txt`.

- Accueil : une seule date (l'en-tête indiquait 2026-11-02, le bas de page 2026-11-26) →
  2026-12-16 aux deux endroits.
- `sources/certificates.md` : DoC « Separators » (CS 1) ajoutée à la ligne récupérateurs.

### Faux positifs écartés du test IA de décembre

YAML brut sur l'accueil et JSON-LD WebSite/Person absent : déjà présents et valides dans le
HTML servi (voir 0.21.x).

## [0.28.0] — 2026-11-26

### Ajouté — Guide « Arrêt prolongé du cabinet » (hygiène-chimie)

Nouvelle fiche `hygiene-chimie/arret-prolonge-cabinet`, sourcée sur la check-list officielle
Dürr Dental *Practice break – what do I need to do?* (08/04/2020, copie archivée Wayback
Machine du PDF publié sur duerrdental.com) : mise au repos de l'aspiration (MD 555, Orotol
plus, filtres, séparateur d'amalgame, séchage 30 min), purge du compresseur, Hygoclave,
Hygowater, imagerie (VistaScan, VistaPano, VistaVox, VistaIntra, VistaCam, VistaRay),
MyLunos et Vector. FAQ + FAQPage ; entrée « Guides pratiques » dans l'index hygiène.

## [0.27.0] — 2026-11-26

### Ajouté — Retraitement des mordus VistaVox S et VistaPano S 2.0 (notices, chapitre 9)

Fiches `vistavox-s` et `vistapano-2-0` : nouvelle section *Retraitement des mordus et
accessoires patient*, sourcée sur le chapitre 9 « Préparation » des notices d'utilisation
publiques VistaVox S `2210200845L03` (`2606V010`) et VistaPano S 2.0 `2208100006L03`
(`2507V012`) :

- **pièce à mordre = semi-critique** : nettoyage et désinfection (manuels ou en laveur-désinfecteur
  EN ISO 15883), **puis stérilisation à la vapeur** (≥ 20 min à 121 °C ou ≥ 5 min à 134 °C,
  jamais au-delà de 138 °C) ; support de mordu, mentonnières, rembourrages = non critiques ;
- produits de validation Dürr : FD 350 (pré-nettoyage), ID 215 (nettoyage), ID 212 (désinfection) ;
- interdits : chlore, solvants, bases fortes (pH > 11), agents oxydants ; respecter le temps
  d'action du fabricant ; « seuls les processus spécifiés » ;
- les mordus sont communs aux deux appareils : même procédure.
- note explicite sur les **mentonnières** : non critiques et sans stérilisation selon la notice,
  « autoclavables » selon le portfolio 01/2026 ; mentonnière universelle `2210201157` et support
  « socket » `2210201108` absents du chapitre 9 (question en cours auprès de Dürr Dental).
- FAQ + FAQPage : « Comment retraiter les mordus ? » sur les deux fiches.

### Ajouté — Nettoyage et désinfection VistaRay 7, VistaIntra DC et gamme VistaScan (notices)

Section *Nettoyage et désinfection* + question FAQ/FAQPage sur 9 fiches, sourcées sur les
chapitres hygiène des notices d'utilisation publiques :

- **VistaRay 7** (`9000-618-197/03`, ch. 10) : sachet à usage unique ; essuyage FD 322 / FD 333 /
  FD 333 forte / FD 366 sensitive / FD 350 ; immersion du capteur seul dans ID 212 / ID 212 forte
  à 2 % ; ni vapeur, ni ultrasons, ni liquide sur la prise USB. La mention non sourcée « directives
  RKI » est retirée.
- **VistaIntra DC** (`2202100028L03`, ch. 10-11) : surface FD 322 / FD 333 / FD 350, pas de
  pulvérisation sur l'appareil, nettoyage quotidien et à chaque patient. **FD 366 sensitive**
  ajouté avec mention explicite : absent de l'édition 2007V019 de la notice, signalé comme oubli
  par le mainteneur.
- **VistaScan Mini Easy 2.0, Mini View 2.0, Nano Easy, Combi View, Ultra View** : surface,
  pièce d'entrée (immersion ID 212 / ID 213 / ID 212 forte selon le modèle, jamais de
  thermo-désinfection ni de vapeur), sachet de protection contre la lumière à usage unique,
  écrans à mémoire, rangement (tapis ≤ 134 °C), housse.
- **Écrans à mémoire VistaScan IQ** (`2130100137L03`, ch. 7) et **sachet de protection contre la
  lumière** (`2130100495L03`) : nettoyage à sec ou lingette `CCB351B1001`, ni désinfection,
  ni immersion, ni vapeur ; lingette à l'isopropanol (FDS orochemie).
- **Gamme VistaScan** : tableau de synthèse des règles communes.
- **Parc VistaScan 1.0** (fiche gamme) : Mini / Mini Plus, Mini View et Mini Easy 1re génération,
  VistaScan Plus Combi / Ceph / Omni (`9000-618-75/30`), Perio / Perio Net, Perio Plus
  (`9000-618-167/30`) ; écrans à mémoire **Plus** (`9000-618-78/03`, ch. 7) sur la fiche écrans.

### Corrigé — Libellés des notices VistaPano S 2.0 inversés

`2208100006` est la **notice d'utilisation** et `2208100028` le **manuel d'installation**
(pages de garde des PDF officiels). Les libellés étaient inversés dans le frontmatter, la
table *Notices publiques*, les liens d'archive de la fiche `vistapano-2-0` et dans
`sources/manuals.md`.

## [0.26.0] — 2026-11-21

### Modifié — VistaSoft Inspect : module installé avec VistaSoft, normes corrigées

Fiche `vistasoft-inspect` réécrite sur la notice publique VistaVox S `2210200845L03`
(chapitre 10 « Contrôle de la qualité »), l'information courte d'installation `2110100052L02`
et les brochures VistaSoft `P007100021L03` / VistaSystem `P007-763-03` :

- VistaSoft Inspect est **installé avec VistaSoft** (« In addition, VistaSoft Inspect is also
  installed… »).
- Trois fonctions : contrôle du moniteur, contrôles d'acceptation et de qualité (constance),
  contrôle de qualité du film (écrans à mémoire).
- Contrôle de qualité avec une VistaVox S : panoramique (Cu 1,8 mm + 6 mm Al), céphalométrie
  (Cu 0,8 mm), CBCT (évaluation automatique, mire installée comme illustré).
- **Correction** : la fiche attribuait tout le module à la DIN 6868-157, qui ne concerne que les
  systèmes de reproduction d'image (moniteurs). Normes reprises de la notice : DIN 6868-151 / -161
  / -157 (acceptation), DIN 6868-5 / -15 / -157 (constance), IEC 61223-3-4 et 61223-3-7 hors
  Allemagne. Glossaire, index imagerie et fiche VistaSoft 4.0 alignés.
- **Correction** : section France réécrite sur les textes ANSM (décision du 08/12/2008, guide
  d'application v3 du 12/06/2026, projet de révision en consultation publique en juillet 2026) ;
  l'affirmation non sourcée « largement comparables » est retirée.
- FAQ + FAQPage : « VistaSoft Inspect est-il fourni avec VistaSoft ? », normes, rôles, France.

## [0.25.0] — 2026-11-20

### Ajouté — Pièces à main d'aspiration, douilles, rotules et adaptateurs

Sur `accessoires-aspiration` (fiche thin du backlog P2) :

- Logique de configuration (notice `9000-606-16`) : chaîne adaptateur → rotule → pièce à main →
  douille → canule, branchée sur le fauteuil ou le Support de tuyaux Comfort quel que soit le
  moteur d'aspiration ; règles adaptateur = fauteuil, douille = Ø canule, `?` = A gris / S noir.
- Références disponibles en France (catalogue matériel et tarif pièces détachées Dürr Dental
  France 2026, prix non repris) : pièces à main gros et petit tuyau, rotule, douilles 16/11/9 mm
  (dont douille anti-reflux `7600A010-09`), kits, entonnoir, adaptateurs Y, adaptateur 16-11,
  réducteurs de canule, tuyaux 160/145 cm.
- Adaptateurs par marque de fauteuil (seule exception aux noms de marques tierces, validée par
  le mainteneur : compatibilité de raccordement, non comparative).
- Entretien : démontage + joints, thermodésinfection ou 134 °C, vaseline au remontage.
- FAQ + FAQPage : « Comment choisir une pièce à main d'aspiration pour un fauteuil ? ».

## [0.24.2] — 2026-11-10

### Corrigé — Classe de pureté des compresseurs CAD/CAM : [2:4:2]

- `silver-airline` : la mention de la notation **[2:4:0]** (factsheet CAD/CAM, classe d'huile 0
  sans seuil déclaré — non conforme au sens d'ISO 8573-1) est remplacée par la classe
  **[2:4:2]** de la confirmation officielle signée (20/09/2022), appliquée aux compresseurs
  CAD/CAM en tant que déclinaison Silver Airline (même séchage, même filtration). Validé par le
  mainteneur.

## [0.24.1] — 2026-11-10

### Ajouté — Renvoi générique vers les référentiels ADF

- Index `hygiene-chimie` (« Sources publiques de référence ») : lien vers la page
  **publications de l'ADF** pour les grilles d'évaluation de prévention des infections associées
  aux soins, **sans citer d'édition** — une édition révisée de la grille est annoncée pour le
  congrès ADF (fin novembre 2026) ; les préconisations seront intégrées aux fiches à sa publication.

## [0.24.0] — 2026-11-10

### Ajouté — Qualité de l'air comprimé : études publiées + limites particules classe 2

Sur `qualite-air-comprime-dentaire` :
- **Section « Ce que montrent les études publiées »** : Matos et al. 2008 (huile de pièce à main →
  force d'adhérence réduite, surtout sur dentine ; 14,7 → 5,5 MPa en automordançant/dentine),
  Hubar et al. 2002 (bactéries dans 24 % des échantillons d'air de seringues air/eau), Conte et al.
  2001 (germes élevés dans l'aspiration, l'air du local technique et le réservoir ; rôle du sécheur).
  Chiffres relus sur les **résumés PubMed** (API E-utilities NCBI). Noms commerciaux des adhésifs
  testés non repris.
- **Air aspiré / local technique** (Hygiène) : l'air rejeté par l'aspiration contamine l'air
  aspiré par le compresseur → renvoi vers `local-technique-compresseur`.
- **Traitement avant le réservoir** (sans huile, séchage, filtration).
- **Limites particules ISO 8573-1 classe 2** par tranche de taille dans le tableau [2:4:2].
- **FAQ** (+2, FAQPage 6 questions) : bactéries dans l'air comprimé ; huile et collages.
- 3 études ajoutées à `source_documents` et aux sources publiques.
- Matériau de travail : whitepaper Dürr Dental « Dental Air Quality » (portail média, non cité :
  pas d'URL publique pérenne). Contenus comparatifs et mesures internes non repris.

## [0.23.0] — 2026-11-02

### Ajouté — Orotol ultra + comparatif Orotol Plus / pH 7 / ultra + FAQ

Cluster de requêtes Bing le plus fréquent (« orotol plus ou orotol ultra », « différence orotol
et orotol plus », « orotol plus est-il enzymatique »). Sur `desinfection-aspiration` :
- **Section Orotol ultra** (absente jusqu'ici) : concentré **en poudre** (500 g), percarbonate de
  sodium, **entièrement virucide** (enveloppés + non enveloppés), tuberculocide, mycobactéricide,
  fongicide, sporicide (*C. difficile*), dès 1 %, normes EN listées.
- **Tableau comparatif** des trois (forme, principe actif, spectre, particularité).
- **FAQ** (+2, FAQPage 10 questions) : différence entre les trois ; « enzymatique ? » → aucun Orotol
  n'est présenté comme enzymatique (principes actifs : ammoniums quaternaires / percarbonate).
- Sources : pages produit officielles **Orotol ultra EN + DE** ajoutées ; Orotol Plus / pH 7 déjà
  citées (principes actifs et spectres relus sur les pages en ligne). Brochure distributeur
  `gerl-dental` écartée (lien mort, 404).
- **« Orotol green » = Orotol Plus pH 7** (confirmé par le mainteneur) : rendu explicite dans le
  comparatif, la FAQ « différence » et les mots-clés (requête Bing « orotol plus vs orotol plus green »).

## [0.22.3] — 2026-11-02

### Ajouté — FAQ Orotol : empreintes / usage en bouche → MD 520

Requêtes Bing réelles de mésusage (« orotol pour désinfecter les empreintes », « orotol
désinfection buccale implantologie »). FAQ ajoutée sur `desinfection-aspiration` (visible +
FAQPage, 8 questions) : Orotol Plus est réservé au système d'aspiration ; pour les empreintes,
**MD 520** (lien vers `desinfection-empreintes`). Consigne du mainteneur.

## [0.22.2] — 2026-11-02

### Ajouté — FAQ « odeur, que faire ? » sur toutes les aspirations entretenues à l'Orotol

Même réponse que Power Tower (0.22.1), sur consigne du mainteneur (« même problème sur toutes
les aspirations ») : `desinfection-aspiration` (ancre interne vers le protocole), `tyscor-aspiration`,
`vsa`, `variosuc`, `guide-choix-aspiration`, `systemes-cliniques` (+ renvoi aux consignes propres à
l'installation). **Exclues** : VC 45 / VC 65 (aspiration chirurgicale à consommables à usage
unique, sans Orotol). FAQ visible + FAQPage sur les 6 fiches (JSON-LD valide au build).

**VC 45 / VC 65** (consigne du mainteneur) : FAQ « odeur » dédiée → **remplacer la poche à
sécrétions** (usage unique, ni vidée ni désinfectée), sans Orotol ni MD 555 — cohérent avec la
section hygiène de ces fiches.

## [0.22.1] — 2026-11-02

### Ajouté — Power Tower : FAQ « odeur, que faire ? »

Requête Bing réelle la plus cliquée (« power tower … problème odeur que faire »), sujet absent
de la fiche. Réponse = renvoi vers le **protocole d'entretien Orotol Plus / MD 555** de
`desinfection-aspiration` (valeurs reprises de cette fiche, ancre vers la section protocole),
puis contrôle technicien si l'odeur persiste (consigne du mainteneur). FAQ visible + FAQPage
(6 questions, JSON-LD valide au build). `llms*.txt` régénérés.

## [0.22.0] — 2026-11-02

### Corrigé — constats du suivi IA mensuel (test du 01/11/2026)

- **Accueil** : compteurs alignés sur le dépôt (**71 fiches** ; index 36 / 22 / 12), date de
  revue mise à jour, **15 fiches orphelines reliées** (guides de choix, Mini View 2.0,
  Ultra View, Combi View, VSA, Variosuc, VC 45, Air Clinic, dessiccateur, qualité d'air,
  local technique, Hygosuc).
- **Image Bridge** : la FAQ (visible + FAQPage) répondait « Oui » au support TWAIN, en
  contradiction avec la section Périmètre → corrigée : TWAIN générique = VistaSoft Connect.
- **Silver Airline** : la note « réglable jusqu'à 9,5 bar » contredisait l'encadré
  (9,5 bar = versions CAD/CAM uniquement) → alignée.
- **Pieds de page** : `desinfection-surfaces` (07-22 → 09-13) et `vector-paro`
  (07-19 → 08-05) alignés sur `last_factual_review`.

### Ajouté

- **`sitemap.xml` avec `<lastmod>`** : template personnalisé (remplace celui de
  `jekyll-sitemap`, qui ne lit que `last_modified_at`) alimenté par `last_factual_review`.
  Vérifié par build local : mêmes 81 URL qu'en ligne, toutes datées.
- **`llms.txt`** : ligne « Dernière mise à jour du contenu » (max des `last_factual_review`,
  déterministe pour `--check`).
- **`validate.py`** : règles `footer-date-mismatch`, `home-count-mismatch`, `home-orphan`
  (testées sur l'état précédent : tous les défauts ci-dessus détectés).
- **`robots.txt` racine** : `Claude-SearchBot` et `Claude-User` nommés explicitement.

### Faux positifs écartés du rapport

`llms-full.txt` « tronqué » (fichier en ligne complet, 866 Ko — limite de lecture de l'outil),
YAML brut sur l'accueil et JSON-LD absent (présents et valides dans le HTML servi),
2:4:0/2:4:2 (écart déjà expliqué dans la fiche), classe des récupérateurs (la notice VSA
vise un autre appareil). Lettre **C = Centrifugation** confirmée par le mainteneur.

## [0.21.4] — 2026-10-12

### Corrigé — fiche VistaIntra DC : disponibilité des plaques `2202100xx`

Suppression de la date « depuis 2025 » (non établie pour `2202100035`, absente du catalogue
général 2026 p. 123) : les trois réfs `2202100042`, `2202100043` et `2202100035` sont désormais
indiquées simplement comme disponibles. Aucun nom de modèle concurrent ajouté (règle d'or).
`llms-full.txt` régénéré.

## [0.21.3] — 2026-10-12

### Ajouté — écran IQ taille 4 (occlusal) sur VistaScan Mini Easy 2.0

Cas terrain (demande « référence adaptateur écran IQ taille 4 », Mini Easy 2.0) : la fiche
`vistascan-mini-easy-2-0` décrit désormais les quatre éléments d'une configuration T4 — écran IQ
`2130104450` (ou pack `2130106451`), guide de plaque `2144100194` (alias « adaptateur » / *Plate
Guide* S4, non livré de série), sachet `2130-084-00` (commun IQ et Plus) et protection de mordure
occlusale `2130-074-03` **en plus** du sachet. Précision IQ ≠ Plus : l'écran Plus T4 `2130-044-50`
n'est pas lisible par la série 2.0. Libellés alignés sur le catalogue général 2026 ; mêmes
précisions sur `vistascan-iq-ecrans` et `accessoires-imagerie`. `llms-full.txt` régénéré (71 fiches).

## [0.21.2] — 2026-10-12

### Corrigé — fiche VistaIntra DC : plaque d'adaptation `2202100035`

La réf `2202100035` n'est plus présentée comme « générique » : c'est la plaque d'adaptation d'un
appareil intra-oral tiers spécifique (disponible depuis 2025, comme `2202100042/043`) ; aucune
plaque n'est générique. Revue factuelle 2026-09-18. `llms-full.txt` aligné.

## [0.21.1] — 2026-09-15

### Ajouté — guide de choix imagerie extra-orale (VistaPano vs VistaVox)

Nouvelle fiche `guide-choix-imagerie-extraorale` : dernier chantier de contenu sans doc identifié
depuis plusieurs sessions. Sur cadrage du mainteneur — le choix se résume surtout à la question
du **CBCT en complément du panoramique** — structuré en deux étapes indépendantes :

1. **Panoramique 2D seul (VistaPano S 2.0) ou CBCT hybride (VistaVox S)** : les deux gammes
   partagent la même technologie **S-Pan** (17 programmes panoramiques) — VistaVox S ajoute le
   volume 3D (jaw-shaped Ø 130×85 mm, mono-arcade, sous-volumes locaux, Stitching Tool) sans rien
   retirer côté 2D. Usages du CBCT sourcés sur la documentation officielle déjà consignée sur la
   fiche VistaVox S (planification implantaire/SICAT Implant, évaluation osseuse, dents incluses,
   endodontie/SICAT Endo). Tableau comparatif complet (temps d'acquisition, capteur, statut
   réglementaire — MDD/DNV 2460 pour VistaPano vs MDR direct/DQS 0297 pour VistaVox —,
   encombrement, poids).
2. **Céphalométrie (Ceph) — question indépendante** : les deux gammes ont une version Ceph
   (compatibles VistaSoft Trace), avec le point de vigilance déjà sourcé sur VistaVox : le choix
   Ceph se fait à l'achat, non réversible après coup (deux appareils distincts).

Synthèse à 4 configurations (Pano seul / Pano Ceph / Vox seul / Vox Ceph). Ajoutée à l'index
imagerie (§ Guides de choix) + liens réciproques `vistapano-2-0`/`vistavox-s`.
`llms.txt`/`llms-full.txt` régénérés (71 fiches). Vérifié par un **vrai build Jekyll local**
(nouveau depuis 0.21.0) : page générée au bon permalink, 6 blocs JSON-LD tous valides, entrée
correctement intégrée au `feed.xml` et au `sitemap.xml`.

## [0.21.0] — 2026-09-15

### Ajouté — flux `feed.xml` réel (Option 2) + toolchain Jekyll locale

Ruby 3.2 + Bundler installés localement (`winget install RubyInstallerTeam.RubyWithDevKit.3.2`,
même version que le job CI `jekyll-build`) pour pouvoir tester un vrai build Jekyll avant de
pousser des changements structurels — jusqu'ici seule la CI pouvait le faire. `wdm` (dépendance
Windows `--watch` uniquement) commentée dans le `Gemfile` : échec de compilation natif sur Ruby
3.2/MinGW-UCRT (`rb_thread_call_without_gvl`), sans impact sur `jekyll build` ni sur la CI (gem à
plateforme restreinte, jamais installée sur les runners Linux).

Confirmé par un vrai build local : `jekyll-feed` ne génère un `<entry>` que depuis `site.posts`
— **absent de ce dépôt** (pas de `_posts/`) — donc `feed.xml` était bien un flux Atom valide mais
**vide** (0 entrée), comme diagnostiqué le 2026-09-15 plus tôt dans la journée. Confirmé aussi que
`jekyll-feed` **ne régénère pas** son flux si un fichier `feed.xml` existe déjà à la racine du
dépôt (`next if file_exists?(path)` dans son générateur) — c'est la voie propre pour le
remplacer, sans toucher `_config.yml` ni déclarer de collection (option écartée le 2026-09-15,
risque sur la résolution des permalinks).

**Nouveau `feed.xml`** (racine du dépôt, frontmatter `layout: null` + `permalink: /feed.xml`) :
liste les pages ayant un `last_factual_review` (whatever fiche/page publiée), triées par cette
date décroissante — le vrai signal de fraîcheur de ce projet (pas de date de publication de
« post », mais une date de dernière revue factuelle). Limité à 30 entrées. `sitemap: false` pour
ne pas apparaître dans `sitemap.xml` (déjà couvert par les pages elles-mêmes).

Vérifié en local (build réel, pas juste `validate.py`) :
- XML bien formé, 30 `<entry>`, triées correctement (les fiches éditées le 2026-09-15 en tête).
- Bug de double-échappement HTML corrigé en cours de route : `smartify` échappe déjà les `&` en
  `&amp;` — enchaîner `| xml_escape` après produisait `&amp;amp;` sur les titres avec « & »
  (ex. VistaSoft Implant & Guide). Retiré le filtre redondant.
- `feed.xml` bien absent de `sitemap.xml` généré (82 URLs, cohérent).
- `validate.py --warn-as-error` toujours vert (`.xml` hors périmètre du scanner de contenu).

`docs/WORKFLOW.md` : section « Build Jekyll local » ajoutée (étape 3), documentant la procédure
et le contournement `wdm`. `.gitignore` : `.bundle/` ajouté (config bundler locale, pas de
secret).

## [0.20.9] — 2026-09-15

### Corrigé — clé IndexNow déplacée à la racine de l'hôte (Option 1 recommandée)

Suite au retour du mainteneur (Bing Webmaster Tools → documentation officielle indexnow.org) :
la clé de vérification était déposée sous `/durr-dental-knowledge-base/` (Option 2 du
protocole), qui **restreint les URLs soumissibles au même sous-chemin** que la clé — risque
inutile alors que la documentation recommande explicitement l'**Option 1** (clé à la racine de
l'hôte, sans restriction). Clé déplacée vers le dépôt racine `Grzybicki/grzybicki.github.io`
(déjà utilisé pour `robots.txt`/`llms.txt`/`security.txt` à la racine de l'hôte, même
justification structurelle), bundle `deploy/root-site/` de la KB mis à jour en conséquence, et
`keyLocation` du workflow `.github/workflows/indexnow.yml` repointé vers
`https://grzybicki.github.io/4a7b47ac0bb6c4c625e3715bbb9b1137.txt`. Ancienne clé sous-chemin
retirée de la racine de la KB (devenue redondante).

## [0.20.8] — 2026-09-15

### Ajouté — IndexNow (Bing/Yandex) + audit du flux feed.xml

Nouveau workflow `.github/workflows/indexnow.yml` : soumet le sitemap publié à l'API
**IndexNow** (`api.indexnow.org`) à chaque push touchant `docs/`, `sources/`, `index.md` ou
`llms*.txt`, + filet hebdomadaire et déclenchement manuel. Accélère la réindexation Bing (et
donc Copilot/Bing Chat, qui s'appuient sur cet index) au lieu d'attendre le prochain crawl
périodique — complète la soumission manuelle du sitemap déjà faite sur Bing Webmaster Tools.
Clé de vérification déposée à la racine du dépôt (`4a7b47ac0bb6c4c625e3715bbb9b1137.txt`,
servie sous `/durr-dental-knowledge-base/`, référencée par `keyLocation` dans le payload —
pas besoin de dépôt racine séparé, contrairement à `robots.txt`/`llms.txt`).

**Audit flux `feed.xml`** : le tag `<link rel="alternate" ... href="/feed.xml">` était déjà
présent dans `_layouts/default.html` (aucun ajout nécessaire côté lien). Mais `jekyll-feed`
n'indexe par défaut que la collection `site.posts` — **absente de ce dépôt** (pas de `_posts/`,
uniquement des pages `docs/fr/**/overview.md`) — donc le flux généré est **vide** (XML Atom
valide, zéro entrée). Le rendre réellement utile nécessiterait de déclarer `docs/fr` comme
collection Jekyll et de configurer `jekyll-feed` dessus — changement structurel plus risqué
(impact potentiel sur la résolution des permalinks), **non fait dans cette session**, à évaluer
séparément si le signal de fraîcheur s'avère utile.

## [0.20.7] — 2026-09-15

### Ajouté — statut réglementaire des consommables imagerie (sachets protection, écrans)

Sur fourniture par le mainteneur de 3 Déclarations de Conformité UE officielles Dürr Dental SE
(fichiers locaux, PDF scannés — lus via rendu image MuPDF) :
- **Hygienic Protection Covers** (2025-05-03, technical files CE-220-A/230-A/240-B) — **classe I**,
  auto-déclaration. Couvre les sachets de protection hygiénique VistaRay (`2121-010-50`/`-51`) et
  les protections de mordu VistaPano/VistaVox (`2207-010-50`).
- **Light Protection Cover** (2025-05-03, technical file CE-230-A) — **classe I**, auto-déclaration.
  Couvre les sachets de protection lumière VistaScan (gamme + Plus + Plus White, S0-S4).
- **Image Plates / Speicherfolien** (2026-04-13, MDN 1207) — **classe IIa**, DQS Medizinprodukte
  (0297), certificat `518373 MDR2017Q` (déjà documenté pour les écrans IQ ; confirmé identique
  pour les écrans Plus/Plus ID et les 5 formats extra-oraux pano/céphalo).

`sources/certificates.md` : 2 nouvelles lignes classe I (sachets lumière, sachets hygiéniques) +
1 ligne IIa (écrans extra-oraux, déjà connus mais non classés explicitement). Fiches mises à
jour avec notes de classification courtes : `accessoires-imagerie` (table sachets lumière
complétée — refs de base S0-S4 et variantes Plus White manquantes ajoutées), `vistaray-7`,
`vistapano-2-0`, `vistavox-s`, `vistascan-combi-view`. `llms.txt`/`llms-full.txt` régénérés.

⚠️ Les deux DoC « Hygienic/Light Protection Covers » et « Image Plates » listent aussi des
**éditions rebrandées pour un fabricant concurrent** (plaques et sachets vendus sous marque
tierce via des réfs Dürr dédiées) — **volontairement non publiées** (règle d'or n°2,
`rule-of-gold` vérifié vert). Détail en mémoire interne uniquement.

**Research gap résolu ✅ (même jour)** : les deux familles « Phosphor Storage Plate IDX » et
« Phosphor Storage Plate » (réfs `G36xx`/`7344x`) sont les équivalents **Air Techniques**
(filiale officielle Dürr Dental US) des écrans VistaScan IQ/Plus, sous la marque **ScanX** —
confirmé sur l'infographie produit officielle Air Techniques (« IDX PSPs » avec RFID = écrans
IQ, « PSPs » sans RFID = écrans Plus, logiciel VisionX). Nouvelle section « Équivalent US — Air
Techniques ScanX » ajoutée à `accessoires-imagerie` (+ FAQ/FAQPage), sourcée sur
`airtechniques.com/wp-content/uploads/2022/08/ScanX-Accessories-V3.pdf`.

## [0.20.6] — 2026-09-15

### Ajouté — contexte réglementaire exocad (VistaSoft Implant & Guide reste « à confirmer »)

Sur demande du mainteneur, vérification de `https://exocad.com/company/certifications`
(téléchargé via `curl` avec un User-Agent navigateur ; `WebFetch` renvoie 403 sur ce domaine —
bot-protection, pas un problème de certificat SSL). La page liste 5 certificats téléchargeables ;
récupéré le **certificat MDR (EU) 2017/745** : `MDR 738262 R000`, organisme notifié **BSI Group
The Netherlands B.V.** (code **2797**), fabricant **exocad GmbH** (Darmstadt, Allemagne, SRN
DE-MF-000007341), catégorie « Dental implant planning software / Dental restoration design
software », **classe IIa**, valide jusqu'au **2027-04-07**.

**Contrairement au cas VistaSoft Trace/Audax Ceph (CHANGELOG 0.20.5)**, ce certificat ne
résout **pas** la classe MDR de VistaSoft Implant & Guide : il couvre les **produits exocad
eux-mêmes**, et l'intégration Dürr Dental/exocad documentée sur la fiche est une
**interopérabilité par export STL ouvert** entre logiciels distincts — pas un OEM/marque blanche
où exocad serait le moteur sous-jacent du module Dürr. `sources/certificates.md` : nouvelle
entrée Notified Body **BSI Group Netherlands (2797)** + note¹ explicative sur la ligne VistaSoft
Implant & Guide (reste « à confirmer »). Fiche `vistasoft-implant-guide` : paragraphe de contexte
ajouté dans la section « Intégration avec exocad ». `llms.txt`/`llms-full.txt` régénérés.

## [0.20.5] — 2026-09-15

### Résolu — statut réglementaire VistaSoft Trace (classe IIa, certificat MDR-0029)

Le mainteneur a fourni le certificat CE public d'AUDAX d.o.o. (fabricant du socle logiciel de
céphalométrie) : `https://www.audaxceph.com/uploads/files/ceph-mdr.pdf` (PDF scanné, extrait par
rendu image MuPDF — pas de couche texte). Récupéré via `curl` (le téléchargement direct
fonctionne ; `WebFetch` échoue systématiquement sur `audaxceph.com` avec une erreur de chaîne de
certificats SSL, problème déjà documenté — cf. mémoire `audaxceph-ssl-fetch-issue`).

**VistaSoft Trace = dispositif médical classe IIa** (MDR UE 2017/745, Annexe IX), certificat
**MDR-0029** délivré le 2025-05-23 (valide jusqu'au 2030-05-22) par l'organisme notifié **SIQ
Ljubljana** (code **1304**), au nom d'**AUDAX d.o.o.** (Ljubljana, Slovénie, SRN
SI-MF-000030083) — **pas** au nom de Dürr Dental SE. Le certificat liste nommément
« VistaSoft Trace » (Model 7) parmi les éditions commerciales de la même technologie
logicielle sous-jacente, confirmant le statut **OEM/marque blanche Audax Ceph** déjà pressenti
(CHANGELOG 0.18.6). Standards listés : EN ISO 13485:2016, EN ISO 62304:2006, EN 62366-1:2015,
EN ISO 14971:2019, EN ISO 15223-1:2021, RGPD (UE 2016/679).

`sources/certificates.md` : nouvelle entrée Notified Body **SIQ Ljubljana (1304)**, ligne
VistaSoft Trace de la matrice MDR logiciels résolue (classe + certificat + date, jusqu'ici
« à confirmer »). Fiche `vistasoft-trace` : section **Statut réglementaire** ajoutée (+ FAQ/
FAQPage, `legalStatus` JSON-LD). `llms.txt`/`llms-full.txt` régénérés.

⚠️ Le certificat liste par ailleurs d'autres éditions rebrandées de la même technologie, dont une
porte le nom d'un éditeur concurrent — **volontairement non nommée** dans le dépôt public (règle
d'or n°2, `rule-of-gold` vérifié vert).

## [0.20.4] — 2026-09-15

### Durci — `validate.py` résout les liens internes contre la table des permalinks déclarés

Angle mort restant depuis l'audit P5 (2026-07-19) : `_resolve_internal_link()` dérivait l'URL
attendue d'un lien interne **depuis le chemin fichier** (`docs/fr/x/overview.md` →
`.../x/overview/`), une heuristique correcte tant que le `permalink:` du frontmatter reste
aligné avec le chemin FS — mais qui validerait à tort un lien si un jour un permalink
personnalisé divergeait de son fichier source (Jekyll sert la page à l'URL **déclarée**, pas au
chemin deviné).

Ajouté `build_permalink_index()` (première passe : `permalink` frontmatter → fichier source,
table de vérité identique à celle que Jekyll utilise pour construire le site). Pour toute cible
de lien racine-absolue « de type page » (finit par `/` ou sans extension), la résolution passe
désormais **exclusivement** par cette table — plus de repli sur l'heuristique FS pour ces cas.
Les liens relatifs (docs de dev non publiées) et les assets (images, PDF…) restent résolus comme
avant (aucun changement de comportement pour eux). Détecte en bonus les **collisions de
permalink** (`permalink-duplicate`, ERROR) — deux fichiers déclarant la même URL de sortie,
un échec de build Jekyll silencieux sinon.

Testé sur un corpus synthétique (`scratchpad/`, non versionné) : un fichier dont le permalink
déclaré divergeait de son chemin FS était accepté par l'ancienne logique (fichier trouvé au
chemin deviné) — correctement rejeté par la nouvelle. Collision de permalink également détectée
sur cas synthétique. `validate.py --warn-as-error` toujours vert (0/0) sur le corpus réel — aucun
changement de comportement sur les 98 fichiers actuels, tous alignés par convention.

## [0.20.3] — 2026-09-15

### Ajouté — archivage automatique Wayback Machine

Nouveau workflow `.github/workflows/wayback-archive.yml` : job mensuel (+ déclenchement manuel
`workflow_dispatch`) qui récupère le sitemap publié et soumet chaque URL à l'API **Save Page Now**
de `web.archive.org`, pour constituer un historique de snapshots publics indépendant de GitHub
Pages. Tourne sur les runners GitHub (accès réseau normal à `archive.org`, contrairement à
l'environnement de développement sandboxé qui ne l'atteint pas). Les échecs individuels sont
loggés en warning et ne font pas échouer le job (service tiers, pas de garantie de disponibilité).

Point « suivi Cloudflare (bots IA par nom) » écarté du périmètre de ce projet : le site est servi
en domaine par défaut `grzybicki.github.io` (pas de domaine personnalisé, donc pas de Cloudflare
dans la chaîne).

## [0.20.2] — 2026-09-14

### Ajouté — jalon 1966 (naissance du secteur imagerie) dans la chronologie entreprise

Tâche restée ouverte dans `tasks/todo.md` depuis le 2026-08-05 : la chronologie de
`durr-dental-entreprise` sautait de 1965 à 1974 sans mentionner la naissance du secteur imagerie.
Ajouté **1966 — Procomat**, première développeuse de films de radiographie entièrement automatique
(réalisée pour Siemens), verbatim confirmé sur la page « Étapes de notre histoire » (déjà citée en
source). Section renommée « Fondation et premiers développements (1941-1966) ».

`validate.py --warn-as-error` vert. `llms.txt`/`llms-full.txt` régénérés.

## [0.20.1] — 2026-09-14

### Corrigé — vérification complète des liens externes (~17 liens duerrdental.com morts)

Audit sur demande utilisateur des **378 liens externes uniques** du dépôt (équivalent local du
job CI `lychee`, nouveau script `scripts/check_links.py`, mêmes codes acceptés
200/206/301/302/308/403/429). Après retest des cas ambigus (18 `web.archive.org/web/2026*/...`
inaccessibles depuis cet environnement — vérifié : timeout même sur la racine du domaine, pas un
vrai problème de lien ; 2 timeouts transitoires reconfirmés `200` ; `standards.iteh.ai` transitoire
reconfirmé `200` ; `eur-lex.europa.eu` 202 et `pubmed.ncbi.nlm.nih.gov` 203 = codes non-standard
mais pages bien vivantes), **~17 liens duerrdental.com réellement morts (404)** identifiés et
corrigés — le site a réorganisé son arborescence (`hygiene-appliances` → `hygiene-preparations`,
`fr/produits/` → `fr/FR/produits/` sur plusieurs sections) depuis le sourcing initial :

- **Corrigés avec URL de remplacement confirmée (200)** : Instruments (EN), Hygosuc (FR),
  Canules Universelles III + Protect (FR — **fusionnées en une seule page** chez Dürr, mise à jour
  en conséquence dans 3 fiches), page catégorie imagerie (FR), microsite « 80 ans » →
  page Milestones (EN), PDF Trycare Orotol Plus (citation retirée, doublon avec la source
  Astrodental déjà présente).
- **Remplacés par une page catégorie générale** (pas de page dédiée retrouvée, notée dans chaque
  cas) : Hygopac Plus (→ Hygopac View, successeur), poudre Lunos Gentle Clean (→ catégorie EN),
  Systèmes V secs + console sol/mur VS humide (→ catégorie systèmes d'aspiration FR), Hygosonic
  (→ page DE, aucun équivalent FR retrouvé).
- **Retirés sans remplacement** (aucune page de substitution trouvée, fait non remis en cause) :
  Hygojet (EN), VistaSoft Cloud View « page alternative » (doublon avec la source primaire déjà
  présente), Tyscor Pulse, World of Lunos, actualité Hygoclave 90 (DE, 2016).

`validate.py --warn-as-error` vert. `llms.txt`/`llms-full.txt` régénérés (`build_llms_full.py`).

### Ajouté — `scripts/check_links.py`

Vérificateur de liens externes local (concurrent, `requests`), pour audits ponctuels sans dépendre
du job CI `lychee`. `--include-llms-full` pour couvrir aussi la concaténation (non testée par le
CI officiel). Limite connue : `web.archive.org` inaccessible depuis cet environnement de
développement (pas un défaut du script).

## [0.20.0] — 2026-09-14

### Ajouté — script de régénération `llms.txt`/`llms-full.txt`, 14 fiches manquantes réintégrées

Audit complet sur demande utilisateur : comparaison programmatique de toutes les fiches
`docs/fr/**/overview.md` (70) contre les URLs présentes dans `llms.txt` et `llms-full.txt`.
Résultat : **14 fiches totalement absentes des deux fichiers**, bien au-delà des 4 déjà repérées
en session (`guide-choix-imagerie-intraorale`, `vistascan-mini-view-2-0`, `vistascan-ultra-view`,
`vistascan-combi-view`) — s'y ajoutent 9 fiches `conventionnel` (`air-clinic`,
`aspiration-chirurgicale-vc-45`, `dessiccateur-membrane`, `guide-choix-aspiration`,
`guide-choix-compresseur`, `local-technique-compresseur`, `qualite-air-comprime-dentaire`,
`variosuc`, `vsa`) et `hygosuc`.

- **Ajouté `scripts/build_llms_full.py`** : parse le frontmatter YAML de chaque fiche, strip les
  blocs `<script>` JSON-LD, réécrit tout lien interne absolu (`/durr-dental-knowledge-base/...` ou
  URL complète) en chemin relatif calculé depuis le permalink (`posixpath.relpath`) — validé par
  comparaison avant/après sur plusieurs fiches, y compris un lien inter-catégories réel
  (imagerie → hygiène-chimie, `vistavox-s` → `desinfection-surfaces`). Régénère `llms.txt` (index
  groupé par catégorie, trié par titre complet du frontmatter) et `llms-full.txt` (concaténation).
  Mode `--check` : compare sans écrire.
- **Régénéré les deux fichiers** : 70 fiches désormais présentes et synchronisées avec `docs/fr/`
  (au passage, corrige aussi toute la dérive de contenu déjà repérée en 0.18.x/0.19.x — plus
  besoin de resynchronisation manuelle au cas par cas). `llms-full.txt` passe de ~523 Ko à ~825 Ko.
- **`.pre-commit-config.yaml`** : exclu `llms-full.txt` du hook `check-added-large-files`
  (limite 500 Ko) — fichier volumineux par nature (concaténation de 70 fiches pour ingestion LLM).
- **`docs/WORKFLOW.md`** : ajouté l'étape de régénération après toute édition de fiche.

`validate.py --warn-as-error` vert (inchangé, ne couvre pas ces deux fichiers). **À partir de
maintenant : toujours relancer `python scripts/build_llms_full.py` après une édition de fiche —
ne plus jamais éditer `llms.txt`/`llms-full.txt` à la main.**

## [0.19.2] — 2026-09-14

### Corrigé — même omission « Mini View (1.0) » retrouvée dans 2 endroits supplémentaires

Suite du 0.19.1 (relecture des fiches liées à VistaScan : `smart-reader`, `accessoires-imagerie`) :
le même oubli de **VistaScan Mini View (1.0)** dans les listes du parc série 1.0/Plus est retrouvé
dans `accessoires-imagerie` (section Écrans Plus) et dans une **deuxième table** de
`vistascan-iq-ecrans` (ligne « Scanners concernés » du tableau comparatif IQ vs Plus, distincte de
celle corrigée en 0.19.1). Grep de contrôle sur tout `docs/` : plus aucune occurrence de la liste
incomplète. `smart-reader` relu sans anomalie (déjà cohérent).

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.19.1] — 2026-09-14

### Corrigé — table « Ancienne génération » vistascan-iq-ecrans : plaque native manquante

La table « Ancienne génération (série 1.0) — Compatibilité plaques IQ sans RFID » ne listait que
la compatibilité IQ (colonne unique), donnant l'impression trompeuse que ces scanners étaient des
appareils « IQ » alors que leur plaque **native** est la **Plus** (déjà documentée ailleurs dans
la même fiche, section « Écrans à mémoire Plus »). Ajouté une colonne « Plaque native » (Plus,
sur les 6 lignes) et une phrase de clarification : ces scanners fonctionnent nativement sur Plus,
les plaques IQ n'étant qu'une compatibilité descendante sans RFID.

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.19.0] — 2026-09-14

### Corrigé — relecture complète des 7 fiches VistaScan

Relecture systématique de toutes les fiches VistaScan (`gamme`, `mini-easy-2-0`, `mini-view-2-0`,
`nano-easy`, `combi-view`, `ultra-view`, `iq-ecrans`) pour vérifier la cohérence croisée après les
corrections récentes (PCS, firmware).

- **Corrigé — vrai bug trouvé** : la fiche dédiée `vistascan-ultra-view` affichait encore l'ancien
  firmware **R1.5.2 (mai 2025)** dans sa propre section « Firmware », alors que `vistascan-gamme`
  avait déjà été mis à jour vers **R1.5.3 (avril 2026)** (CHANGELOG 0.18.9) — incohérence
  inter-fiches corrigée.
- **Corrigé — omission** : le tableau « Ancienne génération (série 1.0) » de `vistascan-iq-ecrans`
  listait 5 scanners compatibles plaques IQ sans RFID mais **oubliait VistaScan Mini View (1.0)**,
  pourtant cité dans le reste de la même fiche (section Plus, tableau références). Ajouté.
- **Harmonisé** : dates de référence firmware (« mai 2026 » → « avril 2026 ») sur les 5 fiches
  concernées, cohérentes avec la mise à jour Ultra View. Ajouté une note de plateforme firmware
  partagée Mini Easy 2.0 / Mini View 2.0 (moteur PCS commun) dans les deux fiches dédiées.
- **Vérifié sans changement** : `vistascan-mini-easy-2-0` (hors firmware), `vistascan-combi-view`,
  `vistascan-mini-view-2-0` (hors firmware) — contenu déjà cohérent et bien sourcé.

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

**Constat annexe (déjà noté dans CLAUDE.md)** : `llms-full.txt` est **totalement absent** pour
3 des 7 fiches VistaScan (`mini-view-2-0`, `ultra-view`, `combi-view`) en plus de
`guide-choix-imagerie-intraorale` déjà repérée — confirme le besoin d'un script de régénération
plutôt que des patches manuels au cas par cas.

## [0.18.9] — 2026-09-14

### Mis à jour — firmware VistaScan (Ultra View + Nano Easy manquant + génération précédente)

Liste firmware fournie par le mainteneur (copie du Download Center partenaire `duerrdental.net`,
**portail non public** — même statut que le MediaPortal déjà exclu ailleurs dans cette base ;
seuls les couples version+date sont publiés, sans URL de téléchargement ni nom de fichier, comme
pour le reste du tableau « Firmware par modèle » déjà en place) :

- **VistaScan Ultra View** : R1.5.2 (mai 2025) → **R1.5.3 (avril 2026)**.
- **VistaScan Nano Easy** ajouté au tableau (manquait) : **V1.5.1 (avril 2025)**.
- **VistaScan Combi View** : date précisée « 2022 » → **novembre 2022**.
- Ajouté une note « Mini Easy 2.0 et Mini View 2.0 partagent la même plateforme firmware » (même
  version R1.5.4, cohérent avec le partage de moteur de scan PCS déjà documenté ailleurs).
- Ajoutée une sous-section « Génération précédente (parc installé) » : Mini (R2.7), Mini View
  (R1.8.1), Perio Net (2.4.0) — toujours maintenus, cohérent avec la section « Générations
  précédentes » déjà présente dans la fiche.

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.18.8] — 2026-09-14

### Corrigé — technologie PCS : Ultra View et Combi View manquants

La section « Technologie PCS (modèles 2.0) » de `vistascan-gamme` ne citait que **Mini Easy 2.0**
et **Mini View 2.0**. Vérifié sur les fiches produit dédiées (déjà sourcées) :
**VistaScan Ultra View** et **VistaScan Combi View** intègrent aussi la technologie PCS — la
section a été renommée « Technologie PCS » (retrait de « modèles 2.0 », trompeur puisque Combi
View n'est pas de cette série) et complétée (corps de texte, FAQ JSON-LD + Questions fréquentes,
lignes du tableau comparatif Ultra View/Combi View). Précisé que le **Nano Easy** (série 2.0
également) n'utilise pas PCS. Même correction appliquée au tableau comparatif de
`guide-choix-imagerie-intraorale` (Mini View 2.0 et Ultra View n'affichaient pas PCS alors qu'ils
l'ont).

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt` (constat annexe : la fiche
`guide-choix-imagerie-intraorale` est **absente** de `llms-full.txt` — créée après la dernière
resynchronisation complète, jamais ajoutée ; à traiter séparément lors d'une prochaine
régénération).

## [0.18.7] — 2026-09-14

### Complété — DICOM VistaSoft : stockage interne systématique, quelle que soit la modalité

La fiche `dicom` (et la fiche `vistasoft-4-0`) présentaient le format DICOM presque uniquement
sous l'angle interopérabilité réseau (Modality Worklist, export vers PACS, Print). Le point que
**VistaSoft stocke en interne toute image acquise au format DICOM, quelle que soit la modalité
source** — y compris les types non nativement DICOM (photo, vidéo, mappés vers *Secondary
Capture*) — était techniquement déjà présent dans une phrase (« en gestion interne… ») mais noyé,
pas mis en avant. Élevé en tête de fiche (Description courte + intro « Modalités supportées »)
et ajouté aux FAQ (JSON-LD + Questions fréquentes) des deux fiches.

`vistasoft-4-0` : reformulé le bullet « Export DICOM » en « Stockage DICOM natif » avec renvoi
vers la fiche dédiée, pour ne plus laisser penser qu'il s'agit d'une fonction d'export seulement.

`llms-full.txt` : la section `dicom` avait dérivé au-delà de mes seules modifications (tableaux
SOP Classes import/export et 2 questions FAQ absents de la version synchronisée) — resynchronisée
intégralement depuis le `.md` actuel à cette occasion.

`validate.py --warn-as-error` vert.

## [0.18.6] — 2026-09-14

### Corrigé/complété — VistaSoft Trace : VistaVox S Ceph manquant + bibliothèque de méthodes d'analyse

- **Corrigé** : la fiche ne mentionnait que **VistaPano S Ceph 2.0** comme appareil d'acquisition
  compatible, alors que **VistaVox S Ceph** (fiche `vistavox-s`) le cite déjà explicitement comme
  destiné à être utilisé avec VistaSoft Trace. Les deux appareils à module céphalométrique sont
  désormais listés (corps de texte, FAQ JSON-LD + Questions fréquentes, « Pour aller plus loin »).
- **Ajouté — bibliothèque de méthodes d'analyse céphalométrique** : la technologie Audax Ceph
  sous-jacente propose une **bibliothèque de 200+ analyses** (personnalisables), avec des méthodes
  nommées par l'éditeur (Ricketts, Björk, Yosh Jefferson, Steiner, Tweed, Sassouni, Mahony, Downs,
  VOEK). Source : texte fourni directement par le mainteneur depuis `audaxceph.com` (« Analysis
  type library »), le site officiel n'étant pas accessible en direct via l'outil de fetch web
  (erreur de certificat SSL persistante, y compris via Wayback Machine) — recoupé avec une page
  revendeur (OHI-S) citant le même verbatim. Précisé que ce catalogue est une capacité de la
  techno sous-jacente, sans confirmation Dürr qu'il est exposé à l'identique dans VistaSoft Trace.

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.18.5] — 2026-09-14

### Ajouté — VistaVox S Ceph : position fixe du bras (gauche) + non upgradable après achat

- **Bras céphalométrique monté à gauche, position fixe non réversible** : confirmé visuellement
  sur les schémas techniques officiels de la brochure `P007100059L03/U01` (rendu de page via
  PyMuPDF, vues face/profil concordantes) — précision demandée par le mainteneur. Expliqué le
  lien avec l'empreinte au sol plus large de VistaVox S Ceph (1 941×1 615 mm vs 1 212×1 545 mm).
- **Pas de mise à niveau S → S Ceph après achat** : confirmé par le mainteneur (Dürr Dental
  France). VistaVox S et VistaVox S Ceph sont deux appareils distincts (réfs `2210200726` /
  `2210200728`), pas un module logiciel/kit d'ajout — cohérent avec le contenu de livraison déjà
  documenté (plaque carpus incluse uniquement sur le modèle Ceph) et l'absence de toute réf
  « kit upgrade Ceph » au catalogue. Le choix doit être arbitré à la commande.

Propagé aux FAQ (JSON-LD + Questions fréquentes) et à `llms-full.txt`. `validate.py
--warn-as-error` vert.

## [0.18.4] — 2026-09-14

### Ajouté — VistaVox S, résolution capteur Ceph (théorique vs réelle) + détail 6 programmes Ceph

Nouvelle source exploitée : manuel officiel *VistaVox S and VistaVox S Ceph Operating
Instructions* (EN, réf. `2210200845L02`, `qr.duerrdental.com/2210200845` → Centre de
téléchargements, vérifié fonctionnel).

- **Résolution capteur Ceph ajoutée** : capteur Xmaru 2602CF, **100 µm** natif (200 µm en mode
  binning 2×2). Capteur principal pano/CBCT précisé de la même façon : Xmaru 1404CF, 49,5 µm
  natif (99/198 µm en binning 2×2/4×4).
- **Précision théorique vs réelle** (demande explicite) : ces valeurs sont la **taille physique
  de pixel** (résolution géométrique/nominale), pas une résolution réelle/effective mesurée en
  lp/mm — Dürr Dental ne publie pas cette dernière pour ces capteurs à capture directe,
  contrairement à d'autres produits (ex. VistaScan Mini View 2.0 : 40 LP/mm théorique / 22 LP/mm
  effective, déjà documenté dans sa propre fiche).
- **Ajouté — détail des 6 programmes Ceph** (Tête latérale complète, Tête latérale, Tête PA, SMV,
  Vue occipito-mentale, Main/Carpus) : description et usage clinique de chacun, + mention des
  2 modes qualité SD/HD avec un exemple de paramètres d'exposition (annexe dosimétrique du manuel).

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.18.3] — 2026-09-14

### Corrigé/complété — VistaVox S, relecture complète de la brochure P007100059L03/U01

Relecture exhaustive de la brochure officielle (extraction PyMuPDF, blocks positionnels pour
fiabiliser les tableaux techniques) après la correction 0.18.2, pour vérifier si d'autres
informations manquaient ou étaient inexactes.

- **Corrigé — référence du document** : la fiche citait `P007100059L05` (nom du fichier de
  production interne, `DD_100059L05_VistaVoxSCeph_M6_FR.indd`) ; la **référence réellement
  imprimée en pied de page du document** est `P007100059L03/U01`. Remplacé partout (5 occurrences
  + `llms-full.txt`).
- **Corrigé — surface active du capteur Ceph** : `157,2 × 16,3 mm` → **`259,2 × 15,6 mm`**
  (valeur confirmée par extraction positionnelle du tableau technique, pour éviter un mauvais
  appariement colonne/valeur).
- **Corrigé — nom du mode dose réduite** : « Mode SQ (Standard Quality) » → **« Mode QS (Qualité
  Standard) »** (la brochure nomme explicitely « QS », pas « SQ » — les initiales étaient inversées).
- **Ajouté — intégration SICAT** (absente de la fiche) : flux CBCT VistaVox S → empreinte STL
  ouverte → **SICAT Implant** (DICOM ouvert) → guides chirurgicaux, compatibilité **CEREC Guide**,
  disponibilité de **SICAT Endo**. Renvoi vers la fiche `vistasoft-implant-guide` (SICAT déjà
  documenté en détail là-bas).
- **Ajouté — pièces à mordre « confort »** dans la section Positionnement patient (support plus
  large/souple, immobilisation stable, adapté aux patients édentés) — les références produit
  existaient déjà dans le tableau, la description manquait.
- **Vérifié sans changement** : programmes panoramiques (17 + détail), dimensions/poids/installation,
  générateur HV, IA (MAR, rotation auto, traçage nerveux, pano IA), S-Pan — tout concordait déjà
  avec la brochure.

`validate.py --warn-as-error` vert. Propagé à `llms-full.txt`.

## [0.18.2] — 2026-09-14

### Complété — VistaVox S, volume mono-arcade (maxillaire/mandibule/sinus)

Suite du 0.18.1 : la section ne mentionnait pas que VistaVox S propose aussi un **volume
mono-arcade dédié Ø 130 × 50 mm** (maxillaire, mandibulaire **ou sinus**, au choix), utilisé pour
réduire la dose ou restreindre l'acquisition à une seule mâchoire — distinct des 10 sous-volumes
Ø 50 × 50 mm (plus étroits, ciblés). Ajouté aussi le **mode Qualité Standard (QS, -62 % de dose
vs mode HQ)** et précisé les deux tailles officielles des **volumes cousus** (Stitching Tool) :
Ø 130 × 105 mm et Ø 130 × 120 mm (recoupent les hauteurs 9,2/10,4/10,6/12 cm déjà documentées via
les filiales Dürr India/Italia).

Source : dernière édition de la brochure commerciale officielle VistaVox S/Ceph fournie par le
mainteneur (réf. `P007100059L05`, M6, FR — supersède `P007100059L03/R05` précédemment citée),
extraite intégralement via PyMuPDF. Corrige au passage une hypothèse provisoire (programmes
« CBCT Maxillaire »/« CBCT Mandibule » à 200 µm, tirée de l'aide locale VistaSoft sans dimension
confirmée) par la valeur officielle exacte Ø 130 × 50 mm. Propagé à `llms-full.txt`.

## [0.18.1] — 2026-09-14

### Complété — VistaVox S, volume jaw-shaped maxillo-mandibulaire

La section « Particularité — volume sphérique anatomique » ne précisait pas que le volume
Ø 130 × 85 mm couvre **le maxillaire ET la mandibule en une seule acquisition** (pas de cliché
maxillaire et cliché mandibulaire distincts), ni que les 10 sous-volumes Ø 50 × 50 mm se
répartissent **5 maxillaire + 5 mandibule** (ce détail existait déjà, mais seulement dans le
tableau « Volumes 3D » plus loin dans la fiche). Ajouté un renvoi vers le Stitching Tool pour les
cas dépassant le FOV standard. Confirmé sur la page FOV officielle Dürr Dental (« five each for
the upper jaw and for the lower jaw » ; volume unique « covers the dental region of all
patients »). Propagé à `llms-full.txt`.

## [0.18.0] — 2026-09-14

### Corrigé — Patient Bridge n'implémente pas VDDS-media/BDW/patimport.txt

Erreur factuelle de fond, présente depuis la création des fiches (2026-05-28) dans 3 fiches
cohérentes entre elles mais non sourcées publiquement : `patient-bridge`, `vdds-bdw` et
`integration-pms` affirmaient que le module Patient Bridge « couvre quatre voies d'intégration »
(VDDS-media, BDW, patimport.txt, protocole propre). **Faux** — vérifié par extraction intégrale
(PyMuPDF) du manuel officiel public *VistaSoft PatientBridge EN Manual* (réf. `2110100028L02`,
mirroir public specialcare.cz) et par l'aide locale VistaSoft 4.0.13 installée
(`C:\Program Files\Duerr\VistaSoft\Documents\Help\fr.html`) :

- **VDDS-media, BDW et patimport.txt sont natifs VistaSoft**, configurés directement dans le menu
  *Interfaces* du logiciel — aucun module complémentaire requis. Confirmé par le manuel officiel
  (VDDS Media niveaux 5/6) et par l'aide locale (« Les interfaces disponibles pour le programme de
  gestion de cabinet sont BDW et média VDDS » ; prérequis patimport.txt = seul le répertoire
  d'import configuré dans *Interfaces*, aucune mention de Patient Bridge).
- **Patient Bridge est un module séparé**, installé à part (`Tools\PatientBridge\*.msi`, comme
  Image Bridge), qui **capture les champs affichés à l'écran** d'un logiciel tiers **WinForms ou
  WPF non standardisé** (typiquement un logiciel de facturation) pour les reporter dans VistaSoft.
  Sans rapport avec VDDS/BDW/patimport.txt ni avec DICOM.
- Les deux sources citées pour l'ancienne affirmation ne la soutenaient pas : la page « interfaces »
  officielle ne mentionne ni Patient Bridge ni VDDS/BDW, et le raccourci `qr.duerrdental.com/2110100028`
  était **hors service** (redirige vers une page générique du prestataire de QR codes).

Fiches réécrites : `patient-bridge` (nouvelle description du mécanisme, sources corrigées),
`vdds-bdw` (implémentation native), `integration-pms` (tableau des voies + synthèse standards +
contradiction FAQ résiduelle sur le marché français corrigée dans le même passage). Propagé à
`docs/fr/imagerie/index.md`, `sources/manuals.md`, `llms.txt`, `llms-full.txt`.

### Corrigé — ligne TWAIN hors périmètre dans le tableau de synthèse `integration-pms`

TWAIN n'est pas une voie d'intégration PMS (c'est l'axe imagerie tiers via Image Bridge /
VistaSoft Connect, déjà documenté ailleurs) — retiré du tableau « Standards supportés en synthèse »,
remplacé par une note de clarification.

Découvert lors d'une question utilisateur sur le tableau `integration-pms`, confirmé par
recoupement documentation officielle + terrain (mainteneur, salarié Dürr Dental France).
`validate.py --warn-as-error` vert (98 fichiers, 0 erreur, 0 avertissement).

## [0.17.0] — 2026-09-13

### Corrigé — exemption santé Certibiocide (arrêté du 5 septembre 2025)

**Révise la correction du 2026-07-22** (`0.7.1`, FD 312 = concerné par le Certibiocide) : un
**arrêté du 5 septembre 2025** (JO du 9/09/2025, modifiant l'arrêté du 9 octobre 2013) **exempte
les professionnels de santé** — dont les chirurgiens-dentistes inscrits au tableau de l'Ordre —
de l'obligation Certibiocide « désinfectants », y compris pour les produits à statut biocide
TP2/3/4. Condition : justifier une formation à la DGPR avant le **1er juillet 2027**, réputée
acquise du fait de l'inscription ordinale (aucune démarche active pour un praticien déjà inscrit).

- Le **FD 312** reste bien un double statut **DM MDR IIa + biocide TP2** (classification
  inchangée), mais la conséquence pratique « donc soumis au Certibiocide » ne tient plus pour un
  cabinet dentaire.
- **`sources/certificates.md`** : callout et ligne FD 312 mis à jour, nouvelle ligne dans la table
  des normes/règlements pour l'arrêté du 5 septembre 2025.
- **`familles-id-md-hd-fd`** : section réécrite (« statut biocide vs dispositif médical » +
  exemption santé), table Certibiocide et FAQ/FAQPage mises à jour, sources ajoutées (Légifrance +
  Ordre National des Chirurgiens-Dentistes).
- **`desinfection-surfaces`** : paragraphe FD 312 et FAQ/FAQPage alignés, `source_documents`
  enrichi.
- Découvert lors d'une éval GEO croisée (5 moteurs IA testés sur 24 questions) où 3 moteurs
  donnaient 3 versions contradictoires de la réforme Certibiocide — vérifié sur la page officielle
  de l'Ordre National des Chirurgiens-Dentistes.
- `validate.py --warn-as-error` : 0 erreur, 0 avertissement.

## [0.16.3] — 2026-08-31

### Ajouté — références des modules stations cliniques (réservoir, tank, compresseur)

**Revient sur une exclusion volontaire posée en 0.16.2** : cette entrée-là excluait le volume du
réservoir et les références des modules pris séparément, alors « connus uniquement par documents
internes ». Le statut de la source a changé depuis — les références sont maintenant tirées de la
**Déclaration de Conformité MDR** *Clinic Pressure Systems* (D.No 4233853, Rev. D, 2026-05-18,
document réglementaire téléchargeable via le portail partenaires DuerrDental.Net), pas d'une
simple information commerciale interne. Décision de publication validée explicitement par le
mainteneur (2026-08-31).

- **`air-clinic`** — nouvelle section « **Confirmation réglementaire : trois articles distincts
  depuis mars 2026** » : détaille le découpage MDR en 3 articles (module réservoir / module
  compresseur / réservoir d'air comprimé 500 l) avec leurs références respectives, sourcé sur la
  DoC. Réservoir 500 l : REF `5922310050` (EU) / `5922310060` (CHN) / `5922310070` (SGP) /
  `5942490051` (KOR), DM **IIa**, Basic UDI-DI `++E2471009Y6`.
- **FAQ + FAQPage** mises à jour (les deux blocs) pour refléter les références désormais connues.
- **`sources/certificates.md`** — nouvelle ligne dédiée « Réservoir d'air comprimé clinique 500 l »
  dans la matrice MDR Conventionnel.
- **Non publié** : l'info produit *VistaSoft Monitor — Maintenance Manager 2.0* (nouvelle
  fonctionnalité), reçue la même semaine via un document explicitement marqué « Confidential
  internal information — not for distribution to trade partners or customers » — catégorie
  « Sales Information internes » explicitement exclue du périmètre de ce dépôt. À réintégrer
  seulement si une source publique (page produit, communiqué officiel) devient disponible.
- `last_factual_review` synchronisée (2026-08-31) sur `air-clinic` et `sources/certificates.md`.

## [0.16.2] — 2026-08-06

### Ajouté — stations d'air comprimé cliniques : principe modulaire (réservoir = composant distinct)

Les fiches décrivaient encore les stations **P 6000 – P 12000** comme des ensembles assemblés d'un
seul tenant. La page produit officielle Dürr Dental (versions **FR et EN**, consultées 2026-08-06)
publie désormais le **principe modulaire évolutif**.

- **`air-clinic`** — nouvelle section « **Architecture modulaire : le réservoir est un composant
  distinct** » : réservoir présenté comme **composant distinct** (souplesse de configuration, gain
  de temps et de simplicité à l'installation), **groupes compresseurs ajoutables a posteriori**,
  **intégration de plusieurs systèmes**. **Page produit FR ajoutée aux `source_documents`** et aux
  sources publiques. ⚠️ Contenu rapporté en **discours indirect** : la page a été lue via un outil
  de récupération qui **résume/reformule**, donc **aucune citation verbatim** n'est attribuée au
  fabricant (règle d'or n°1 — un verbatim non vérifié caractère par caractère serait une
  fabrication attribuée à Dürr, d'autant plus dangereuse dans un bloc `FAQPage` conçu pour être
  repris tel quel par les moteurs de réponse).
- **Deux ordres de grandeur explicitement séparés** (anti-contradiction) : **jusqu'à
  80 praticiens** = capacité de **gamme** (page produit) ≠ **P 6000 ≈ 60 postes** = **un modèle**
  (notice de planification `5922100029L03`). Jamais fusionnés en un seul chiffre.
- **Tableau de références annoté** (non supprimé, cf. règle Lunos) : les réfs `5922200053`,
  `5922200050`, `5932200050`, `5942200050` restent celles du **catalogue matériel DDF 2026** ; note
  ajoutée indiquant qu'une configuration réelle peut se commander en **plusieurs articles** et que
  les **références des modules pris séparément ne sont pas publiées**.
- **`systemes-cliniques`** — renvoi croisé posé au-dessus de sa propre table de réfs (même risque de
  divergence inter-fiches).
- **FAQ + FAQPage** : question « Le réservoir d'air comprimé des stations cliniques est-il un
  composant séparé ? » ajoutée aux **deux** blocs.
- **Volontairement non publié** : le **volume du réservoir en litres** et les **références des
  modules** — absents des pages produit publiques (FR comme EN), connus uniquement par documents
  internes. Idem pour toute évolution de statut réglementaire d'un module pris isolément.
- `last_factual_review` + date de pied de page synchronisées (2026-08-06) ;
  `validate.py --warn-as-error` **vert** (98 fichiers, 0 erreur, 0 avertissement).

## [0.16.1] — 2026-08-05

### Corrigé — audit des références produit contre le catalogue 2026

Croisement des **262 références à tirets** publiées dans le dépôt avec les **3832 références**
des tarifs Dürr Dental France 2026 (tarif Matériel + tarif Pièces détachées).

- **234 références confirmées présentes telles quelles au catalogue 2026** → **aucune conversion
  de nomenclature à effectuer**. Les deux formats (avec tirets et 10 chiffres) **coexistent** au
  catalogue : tarif Matériel 346/284, tarif Pièces détachées 2089/270. Une référence à tirets
  encore au tarif **est** la référence de commande valide.
- Les `mpn` JSON-LD `2031-50` (Vector Paro) et `2151-01` (VistaScan Combi View) sont **vérifiés
  corrects** contre le catalogue.
- **Supprimé** : les 5 références `0700-056-50/51/53/54/55` de la fiche `support-tuyaux-comfort`
  (section « Canule universelle III — variante ») — **absentes du catalogue 2026** et **doublon
  exact** de la série `0700-055-5x` (mêmes cinq coloris grise/jaune/rose/bleue/turquoise). Ces
  références fantômes avaient échappé au nettoyage des canules de la version 0.10.0.
- `validate.py --warn-as-error` vert.

## [0.16.0] — 2026-08-05

### Ajouté — Vector Paro : nettoyage, désinfection et retraitement (notice IFU + fiche de retraitement)

Intégration de deux documents officiels Dürr Dental dans la fiche `vector-paro` :
notice d'installation et d'utilisation `2036100044L02` (chap. 12 Nettoyage,
13 Retraitement, 14 Interruptions de traitement) et fiche **Information relative au
retraitement** `2031100073L40`. Comble le principal trou de la fiche, qui ne citait
les produits d'entretien que dans son tableau de références.

- **Quatre chaînes d'entretien distinctes** explicitées (surfaces / circuits internes /
  instruments et pièces à main / circuit après pause > 24 h), avec les **produits Dürr
  validés** : **FD 322, FD 350, FD 366 sensitive** (surfaces), **Vector cleaner**
  `CCA531A6150` (circuits), **ID 215** + **ID 213** (instruments, pré-nettoyage FD 350),
  **Vector/RinsEndo Disinfection** `CDZ501C6150` (pause > 24 h).
- **Cycle CLEAN + RINSE** paramétré : toutes les **4 semaines** ou après > 24 h ;
  CLEAN = 2 bouchons ≈ **40 ml** de Vector cleaner non dilué, **~10 min** ; RINSE =
  réservoir d'eau, **30 s** ; rinçage **impératif** (résidus = irritation patient) ;
  **LED CLEAN bleue au démarrage = cycle jamais mené à terme** (repère de diagnostic).
- **Retraitement** : classification **semi-critique B**, **EN ISO 17664-1** ;
  pré-nettoyage ≤ **15 min** après usage, **3 × 20 ml** d'eau < 20 °C ; procédés validés
  (EN ISO 15883 automatique, EN ISO 17665 vapeur).
- **Précaution majeure ajoutée** : les pièces à main **ne doivent jamais être totalement
  immergées** en bain à ultrasons (mécanisme d'entraînement hors liquide) ; **aucune
  huile** ni système d'entretien huilé ; pas d'agent de rinçage ; sans aldéhyde ;
  en ultrasons sans chlore/solvant/alcalin fort (pH > 11)/oxydant fort.
- **Stérilisation** : **≥ 5 min à 134 °C** (ou ≥ 20 min à 121 °C), **max 138 °C** ;
  EN 13060/EN 285, vide fractionné 3 étapes ; emballage **ISO 11607-1/2** + **EN 868**,
  résistance 138 °C ; **ne pas remonter les composants avant emballage**.
- **Pause > 24 h** : protocole Vector/RinsEndo complet ; la solution **reste dans le
  système** jusqu'au traitement suivant ; rinçage à l'eau obligatoire à la remise en
  service (goût résiduel = gêne patient).
- **FAQ + FAQPage** : 4 questions ajoutées (produits par chaîne, fréquence du cycle,
  paramètres de stérilisation, bain à ultrasons). Liens vers `familles-id-md-hd-fd`,
  `desinfection-surfaces`, `hygosonic`, `hygobox-hygopac-emballage`, `hygoclave-hygopure`
  (également en « Pour aller plus loin »).
- **Règle d'or appliquée** : les **marques tierces** citées par la notice (adaptateurs de
  laveur-désinfecteur, nettoyant machine, brosse de référence) sont **exclues** de la
  publication — conservées hors dépôt. Contrôle `grep` : aucune occurrence dans la fiche.
- `validate.py --warn-as-error` vert (98 fichiers, 0 erreur, 0 avertissement).

## [0.15.0] — 2026-07-30

### Ajouté / Corrigé — VistaPosition PSP enrichi (notice IFU + guide clinique + catalogue accessoires)

Intégration de trois documents officiels Dürr Dental dans la fiche `vistaposition` :
notice d'utilisation `2130100384L03` (RWT01…), guide de positionnement
`DD_L03_Leitfaden_VistaPosition`, catalogue accessoires/consommables `P007100217L02`.

- **Dénomination + réglementaire** : nom complet **VistaPosition PSP Angulateur**,
  modèle **RWT01…** ; les **4 variantes** avec réfs propres (Anterior `RWT01.1D1`/`2130100329`,
  Posterior `RWT01.4D1`/`2130100330`, Bitewing `RWT01.2D1`/`2130100333`, Endo `RWT01.3D1`/`2130100332`) ;
  DoC **RWT01**, classe **I** confirmée par la notice. `certificates.md` complété (DoC + notice).
- **Code couleur précisé** (verbatim catalogue `P007100217L02`, indépendant du code couleur
  chimie ID/MD/HD/FD) : **antérieur = bleu, postérieur = jaune, bite-wing = rouge, endo = vert**.
- **Matériaux du bras** : **titane** (premium, **−40 % de poids** — confirmé sur la page produit
  live) vs **acier inoxydable** (« classic all-rounder »). Lauréat **reddot design award**.
- **Technique des plans parallèles** documentée (workflow commun + repères par région maxillaire/
  mandibule + cas particuliers **digue/endo**, **mâchoire édentée**, **dents de sagesse**), rôle de
  l'**anneau de visée** (fixe la géométrie via l'alignement du cône). **Garde-fou** : le tableau
  d'**angles verticaux par dent** relève de la **technique de la bissectrice** (sans support) → ajouté
  en note « ne s'applique pas à VistaPosition », **pas** présenté comme paramètres du produit.
- **Formats d'écrans S0–S4** (S4 occlusal **sans support**) + mapping supports bite-wing
  (S0/S1, **S2 vertical**, S2 horizontal, S3) et endo (Q1/Q3, Q2/Q4). Compatibilité **VistaScan IQ**
  + **Image Plate Plus**.
- **Retraitement** : **sachet de protection contre la lumière obligatoire** ; classification
  **semi-critique B** (tige-guide + support → stérilisation 134 °C) vs **non critique** (anneau →
  désinfection), les deux matériellement autoclavables ; **paramètres de stérilisation** (132 °C
  1,5 min demi-cycle / 121 °C ≥20 min / 134 °C ≥5 min, ne pas dépasser 138 °C) ; consommable validé
  fabricant = **ID 212** (`CDI212C6150`) — lien recalé vers `familles-id-md-hd-fd` (documente ID 212).
- **Références produit complétées** : tiges acier **bite-wing `2130100428`** et **endo `2130100429`
  (IntraEndo)**, support **bite-wing S2 vertical `2130100346`** (manquants), **kit Universel `2130101800`**.
- **Kit à capteurs VistaRay** (mode d'emploi `9000-618-140`) : nouvelle section — déclinaison **capteur
  filaire** de la technique des plans parallèles, **porte-câble** `2121-981-31` (discriminant capteur),
  **anneaux de visée à collimateur** intégré (collimation rectangulaire, désinfection par essuyage) vs
  sans collimateur (stérilisables) ; tableau de réfs (tiges `2130-981-0x`, porte-films `2121-981-7x`).
- **Générations précédentes « Set Color » + « kit bleu »** (`2130100050L40`/`2130100051L41`) documentées :
  **arrêtées** → renvoi des réfs anciennes (série `2130100016…037`) vers la gamme **VistaPosition PSP**.
  **Non rétro-compatibles** : fixation de tige **carrée** (VistaPosition) vs **ronde** (anciennes gén.) →
  kit bleu ↔ Set Color compatibles entre eux, mais **aucun composant ancien ne s'emboîte sur VistaPosition**
  (remplacer l'ensemble tige+support+anneau). Set Color = technique **angle droit + plans parallèles**,
  code couleur **bite-wing orange** (≠ rouge actuel). **FAQ de remplacement de réf** ajoutée (GEO).
- **OEM tiers non nommé** dans la fiche publique (cohérence pratique projet, cf. VistaIntra DC).
- **Sources** : 6 documents + vidéo officielle (`youtu.be/w0BDn92Oa1A`) + page produit **FR** live.
  `validate.py --warn-as-error` vert.

## [0.14.0] — 2026-07-24

### Ajouté / Corrigé — VistaIntra DC enrichi + distinction ScanManager / Smart Reader

- **VistaIntra DC** (`vistaintra-dc`) enrichi (infos expert + vault pièces détachées) :
  - **Bras horizontal 45 / 60 / 90 cm** (`2202-01 / 02 / 03`).
  - **Options déportées** : le **raccord d'un bouton poussoir externe est inclus de série** (déport sans
    accessoire) ; **pupitre de commande déporté** via kit `2202100012` + faisceau `2202-300-05`
    (connexion LAN Cat 5 ou câble 9 pôles).
  - **Cône long** `2202-102-50` : montage réservé à un **technicien** (resserrage du frein du générateur).
  - **Réducteur de champ** `2202-101-50/51`, **bloc de fixation murale** `2202100030`.
  - **Plaques d'adaptation** (remplacement d'un générateur intra-oral existant) : réfs `2202-303-51..55`,
    `2202100042/043`, universelle `2202-303-50`, générique `2202100035` — **codes article listés sans
    citer les marques concurrentes** (règle d'or, *enforced* par `validate.py`) + renvoi **revendeur** pour
    la réf exacte ; mapping réf↔marque gardé au vault (mémoire `accessoires-remplacement-concurrent`).
  - **Écosystème maillé** (liens réciproques) : source (VistaIntra DC) ↔ récepteur (VistaScan + écrans IQ,
    VistaRay 7) ↔ **positionnement (VistaPosition)** ↔ logiciel (VistaSoft), avec le rôle de chaque maillon.
  - **NB réglementaire laissé « à confirmer »** : la seule DoC disponible est un document **OEM tiers
    confidentiel** → écarté (règle d'or) ; classe **IIb** maintenue.
  - **Correction** : réf `2207-070-51` retirée (= réf **VistaVox**, erronée sur VistaIntra DC).
- **Scanners — distinction ScanManager ≠ Smart Reader** (correction) : l'**Ultra View** possède le
  **ScanManager** (sélection du dossier patient **sur l'appareil**, multi-postes, sans PC) mais **pas** le
  **Smart Reader** (pré-attribution RFID, réservé **Mini Easy 2.0 / Mini View 2.0**). Notes corrigées sur
  Ultra View, Combi View et Mini View 2.0.
- **Questionnaire GEO** (`Eval set v1`, vault) : discriminant **B7** (ScanManager ≠ Smart Reader, ★★) ajouté
  — set porté à **39 Q**.
- `validate.py` 0/0.

## [0.13.0] — 2026-07-24

### Ajouté — 3 fiches scanners dédiées (Mini View 2.0, Ultra View, Combi View)

Ces trois scanners n'existaient que dans la fiche `gamme` — désormais **pages produit propres**
(meilleure granularité GEO). Sourcées pages produit officielles + notices/brochure + catalogue :

- **`vistascan-mini-view-2-0`** (`mpn 2144110101`) — écran en verre (ScanManager + informations
  patient), **fonctionnement autonome**, Wi-Fi, **SmartScan Edition** (2 Smart Reader inclus), plaques IQ,
  S0-S4. **Correction** : l'écran affiche ScanManager/infos patient (pas « aperçu image » — corrigé aussi
  dans `gamme` et l'index).
- **`vistascan-ultra-view`** (`mpn 2170110001`) — **2 fentes** (lecture simultanée, haut débit), écran
  tactile 7" avec aperçu des images, autonome, plaques IQ. Résolution 22 LP/mm effective (= reste de la
  gamme) : se distingue par la **vitesse**, pas la qualité.
- **`vistascan-combi-view`** (`mpn 2151-01`) — **intra + extra-oral** (pano / céphalo 18×24), écran tactile
  4,3" (800×480) avec fenêtre de prévisualisation, **plaques Plus** (sans RFID), jusqu'à 4 plaques simultanées.
- **Classe I** pour les trois (scanner, auto-déclaration ; les écrans IQ/Plus restent IIa séparément).
- Liens **index imagerie** + fiche **gamme** mis à jour vers les fiches dédiées. `validate.py` 0/0 (98 fichiers).

## [0.12.0] — 2026-07-23

### Ajouté — fiche Hygosuc (dernier « produit sans fiche » comblé)

- **Nouvelle fiche `hygosuc`** (désinfection automatisée du circuit d'aspiration), sur **DoC officielle**
  (D.No 4233875, 2026-04-15) + page produit publique : DM **classe IIa** (MDR EU 2017/745 Annexe IX
  ch. I+III), NB **DQS 0297**, cert **518373 MDR2017Q**, dossier **CE-110-H**, Basic UDI-DI
  **`++E2471013XV`**, valide **2027-03-10** ; catégorie MDA 0317.
- Modèles : **basis** `6005100150`, **CDS 1** `6005-100-50` (poste unique), **CDS 60** `6005100600`
  (alimentation Orotol centralisée). Le Hygosuc **automatise** le protocole Orotol plus (renvoi vers
  `desinfection-aspiration`), avec **journalisation logicielle** (VistaSoft Monitor).
- Ajoutée à `certificates.md` (matrice hygiène) + index `hygiene-chimie`. `validate.py` 0/0 (95 fichiers).

## [0.11.4] — 2026-07-23

### Corrigé — propagation des classes MDR issues des certificats maîtres

- **Chimie : FD 333 forte et ID 220 = classe IIb** (étaient IIa) — propagé dans `certificates.md`
  (2 lignes dédiées avec Basic UDI-DI DEKRA `+EORO0003FDNN` / `++EORO0003IDNX`) et dans la fiche
  `familles-id-md-hd-fd` (récap classes). Motif : **endpoint de retraitement / sporicide** (cert DEKRA
  `50090-60-02-03`).
- **Tyscor poste unique (V/VS/VSA 1-4) = IIa confirmé** (catégorie « Suction machines for dental
  applications » de l'annexe du certificat QMS DQS `518373 MDR2017Q`) — **dernière ligne « à confirmer »
  de `certificates.md` levée**.
- `validate.py` 0/0.

## [0.11.3] — 2026-07-23

### Ajouté — certificats QMS maîtres (DQS + DEKRA) + stations air comprimé cliniques résolues

- **Certificat QMS maître DQS** (Dürr Dental SE) intégré à `certificates.md` : `518373 MDR2017Q`
  (Certificate ID **1000275872**, → 2027-03-10, NB **0297**). Son annexe couvre, par catégorie
  MDA/MDN/EMDN — toutes en **IIa** : compresseurs, machines d'aspiration, **stations de pression
  cliniques (P 6000-12000)**, stations d'aspiration cliniques, aspiration mobile (Variosuc), **système
  compresseur + aspiration** (Power Tower), canules, Hygosuc, jets de poudre (Lunos), ultrasons (Vector),
  capteurs intra-oraux (VistaRay), écrans (VistaScan IQ), VistaSoft AID ; en **IIb** : VistaSoft 4.0 +
  radiologie 3D extra-orale (VistaVox).
- **Stations d'air comprimé cliniques P 6000 / P 9000 / P 12000 = IIa confirmé** (catégorie « Clinic
  pressure stations » de l'annexe DQS) → **gap résolu** ; nouvelle ligne dans `certificates.md`.
- **Certificat QMS maître DEKRA** (orochemie) : `50090-60-02-03` (→ 2026-12-14, NB **0124**).
  ⚠️ **Correction de classe** : **FD 333 forte**, **ID 220** et **B 33** = **classe IIb** (endpoint de
  retraitement / sporicide), pas IIa — à propager aux fiches chimie.
- `validate.py` 0/0.

## [0.11.2] — 2026-07-23

### Ajouté — DoC officiel Power Tower (classe IIa confirmée + Basic UDI-DI EUDAMED)

- **Power Tower Silence 120 et Power Tower View = DM classe IIa MDR confirmé** sur la **déclaration de
  conformité officielle Dürr Dental SE** (`DoC_PowerTower` du 2025-07-22, valide jusqu'au 2027-03-10) :
  **MDR (UE) 2017/745 Annexe IX ch. I + III**, NB **DQS Medizinprodukte 0297**, cert **518373 MDR2017Q**,
  dossiers techniques **CE-120-A / CE-120-B**, SRN **DE-MF-000006032** (+ RoHS 2011/65/UE, récipients/
  équipements sous pression 2014/29/UE & 2014/68/UE).
- **Basic UDI-DI (EUDAMED)** : Power Tower Silence 120 = **`++E2471056YF`**, Power Tower View =
  **`++E2471057YH`**. Réfs Silence `0950-52/53/56`, réfs View `A949…000` (déjà en fiche, confirmées).
- Résout la ligne Power Tower « à confirmer » de `certificates.md`. Fiche `power-tower` (statut
  réglementaire) + `certificates.md` alignés. `validate.py` 0/0.

## [0.11.1] — 2026-07-23

### Corrigé — classe MDR des compresseurs CAD/CAM (même certification que Silver Airline)

- **Compresseurs CAD/CAM = DM classe IIa MDR confirmé** (n'était plus « à confirmer ») : étant une
  **déclinaison Silver Airline** (« Silver Airline X CAD CAM »), ils relèvent de la **même déclaration
  de conformité** que les autres compresseurs Silver Airline — **DoC réf `9501-20-100`**, procédure
  **Annexe II**, organisme notifié **DQS Medizinprodukte GmbH n° 0297**. Confirmé par le **certificat
  destiné au cabinet** (« le compresseur installé est certifié DM classe IIa, EU 2017/745 ») et la DoC
  formelle Dürr Dental AG (modèles Duo / Trio / Quattro / Duo-Tandem / Quattro-Tandem / Quattro P 20).
- Précisé : les compresseurs **à dessiccateur à membranes + filtre bactériologique ULPA U16**
  satisfont **ISO 22052** (air comprimé dentaire hygiénique).
- Fichiers : `certificates.md` (lignes Silver Airline + CAD/CAM), fiches `silver-airline` et
  `cad-cam-compresseurs` (statut réglementaire). `validate.py` 0/0.

## [0.11.0] — 2026-07-23

### Ajouté — conditionnements exhaustifs (hygiène/paro) + kits de maintenance Tyscor

- **Passe « tous conditionnements » sur les gammes restantes** (suite de v0.10.0) :
  - **HD (mains)** (`desinfection-mains`) : +7 réfs distributeurs/accessoires (L 400 `6000-049-25`,
    L 1000 `6000-049-26`, RX 5 T `6000049050`, pompes usage unique `6000100007/008`, antivol
    `6000100018`, support bac `6000-049-29`).
  - **Lunos** (`lunos-system`) : +15 réfs — réservoirs de poudre **7 coloris**, poudres Gentle Clean
    **4 senteurs**, pâtes Two in One ×3 + Super Soft ×2, serviette bien-être, canules de réassort.
  - **Vector** (`vector-paro`) : +14 réfs — **tous les inserts individuels** (Paro, maintenance CFK,
    péri-implantite, **Scaler P1-P4** + clé dynamométrique).
  - **Hygobox** (`hygobox-hygopac-emballage`) : +2 réfs (Hygobox `6030-060-00`, Hygoprint double
    encollage `6020-090-51/03`) → 7 coloris Hygobox complets.
- **Kits de maintenance Tyscor** (`tyscor-aspiration`) — mapping kit ↔ modèle ajouté sur le **flyer
  officiel « Save your suction system »** : **`7186985999`** (Tyscor VS 1+ / VS 2), **`7188985999`**
  (VS 2+ / VS 4) ; **cartouche de refoulement `0705-991-05`** (3 500 h / 2 ans) distinguée du corps
  de filtre `0705-991-50` ; contenu du kit précisé (filtre aspiration + raccord vidange anti-retour +
  Orotol Expert cleaner 120 ml + fiche procédure + fiche de suivi DM) ; entretien **annuel obligatoire**
  (DM) par technicien agréé.
- **Kits de maintenance VS classiques** (`vsa`) — même flyer : **`7125985999`** (VS 300 S / VSA 300 S),
  **`7128985999`** (VS 600 avant 2021), **`7133985999`** (VS 600 après 2021 / VS 900 S).
- **Questionnaire GEO** (`Eval set v1`, vault) : **catégorie G « Maintenance / réf à commander »** (8 Q,
  dont G8 kit Tyscor), discriminants G2 (filtre admission = 3 µm) / G5 (MD 550 ≠ MD 555) ; A7 signalé à
  réviser (FD 312 = Certibiocide) ; gap G marqué **résolu**.
- **Validation** : `validate.py --warn-as-error` **0/0** ; contrôle anti-prix négatif.

## [0.10.0] — 2026-07-23

### Ajouté — références article (codes produit Dürr) sur l'ensemble des fiches matériel + chimie

- **Convention de référencement produit** appliquée à ~35 fiches : `mpn` (Manufacturer Part
  Number, schema.org) dans le JSON-LD des fiches **mono-produit** + section
  **`## Références produit et accessoires`** (tableau *Réf | Désignation | Format*, **prix exclus**)
  sur toute fiche décrivant un produit matériel/chimie avec un **code article Dürr public**.
- **Sourcing (règle d'or)** : la réf est citée comme **identifiant public** (résolvable page produit
  officielle + distributeurs), **jamais** le catalogue tarifé (mention « réservé au commerce
  dentaire ») ; **aucun prix repris**. Réfs vérifiées résolvables publiquement (`2144110001`,
  `2144100188` = guide plaque S1…) — double contrôle OCR.
- **Imagerie** : scanners VistaScan (`mini-easy-2-0` `mpn 2144110001` et `nano-easy` `mpn 2160110001`
  avec packs écran+pochettes, tablette murale, liaison **VistaPosition** `2130100500` ; `vistascan-gamme`
  = 5 appareils), **écrans** (`vistascan-iq-ecrans` : IQ unités+packs + **Plus** + Plus ID + extra-oraux +
  supports/cassettes — écrans **Plus** rattachés au **Combi View** et au **parc série 1.0 / Perio /
  Perio Net**), `smart-reader` (`mpn 2162100005`), `vistavox-s`, `vistapano-2-0`, `vistaintra-dc`,
  `vistacam-ix-hd-smart`, `vistacam-proxi` (`mpn 2109130052`), `vistaray-7`, `vistaposition`,
  `accessoires-imagerie`.
- **Conventionnel** : `silver-airline`, `tornado`, `cad-cam-compresseurs`, `power-tower`,
  `filtres-hepa-ulpa-compresseurs`, `air-clinic` ; `tyscor-aspiration`, `vsa`, `aspiration-chirurgicale`
  (VC 65, `mpn 0672500000`), `variosuc`, `recuperateurs-amalgame`, `canules-universelles`, `durrconnect`,
  `support-tuyaux-comfort`, `accessoires-aspiration`, `systemes-cliniques`.
- **Hygiène-chimie** : familles FD/HD/ID/MD, Orotol, `hygoclave-hygopure`, `hygobox-hygopac-emballage`,
  `hygowater-traitement-eau`, `lunos-system`, `vector-paro` (`mpn 2031-50`).
- **Accessoires VistaVox — portfolio mentonnières** (doc Dürr 09/01/2026) : correction des libellés
  (`2210201151` = **Sinus**, `2210201152` = **ATM**, `2210201150` = **Édenté**, `2210201157` =
  **Universelle** — l'OCR catalogue les disait « tige de positionnement »), mapping ancienne→nouvelle
  réf (`2207-05x-50`), **nouvelle Mentonnière Universelle** (nouveau matériau thermodésinfectable +
  **FOV optimisé** : ferme l'espace d'air sous le menton, élargit le FOV en zone sinus), produits de
  nettoyage **FD 366** (`CDF366F0450`) / **ID 212** (`CDI212C6150`). **Prix 70,80 € exclu.**
- **Gabarit** `_drafts/_template_fiche_produit.md` : convention `mpn` + section Références intégrée au
  squelette canonique et à la checklist.

### Non fait (aucune réf inventée — règle d'or)

- Sautés faute de réf produit propre : guides de décision, fiches concept (`qualite-air-comprime-dentaire`,
  `local-technique-compresseur`, `dessiccateur-membrane`).
- Introuvables au catalogue matériel (signalés, non inventés) : `hygosonic`, **VC 45**
  (`aspiration-chirurgicale-vc-45`), Expert cleaner `CDS010A2050`, HD 410/430/440, Hygoclave 50/90,
  unités Hygowater (EOL), plusieurs formats Orotol (colonne réf perdue à l'OCR).

### Corrigé (mêmes travaux, corrections sourcées catalogue)

- **Canules** (`canules-universelles`) alignées sur le **catalogue** : `0700-059-xx` = **Universelle
  Protect** (et non « Petito ») ; **Petito** = `A700056xxx` (Ø 16 mm) + `0700-057-xx` (Ø 11 mm) ;
  suppression des lignes `0700-056-5x` « 2ᵉ série » (absentes du catalogue). Prophylactique `0700-058-50`,
  chirurgicale usage unique `0700-007-50/51` confirmées.
- **Chimie — conditionnements Orotol/MD complétés** : Orotol plus `CDS110P6150` (2,5 l) / `CDS110P5550`
  (1 l) / `CDS110P9599` (30 l), Orotol plus pH 7 `CDS117A6150`, MD 555 cleaner `CCS555C6150`/`CCS555C5550`,
  MD 555 organic `CCS556A6150`, Combi-set `CDS110A9950`, Expert Cleaner `CCH010A2001`, **MD 550**
  `CCS550C4550` (6×750 ml). Formats 1 l pH 7/organic notés **arrêtés**.
- **Mentonnières VistaVox répliquées sur `vistapano-2-0`** (accessoires partagés VistaVox/VistaPano) :
  mêmes corrections de libellés (Sinus/ATM/Édenté/Universelle) + mapping ancienne→nouvelle réf + renvoi
  détail vers la fiche VistaVox S.
- **VC 45** (`aspiration-chirurgicale-vc-45`) : précisé **génération antérieure de la VC 65** (absente
  du catalogue 2026, pas de code article courant ; mêmes canules chirurgicales `0700-007-50/51`).

### Validation

- `validate.py --warn-as-error` **0/0** (94 fichiers) ; contrôle anti-prix (grep `€` / décimales
  tarifaires) **négatif** sur les fiches éditées.

## [0.9.5] — 2026-07-23

### Ajouté — réglementaire Tyscor clinique (DoC V 20/V 30) + gamme complète V 20-V 60 (Planning Info)

- **Fiche `tyscor-aspiration`** : section « Statut réglementaire » enrichie — **Tyscor V 20
  (`1802100510`) et V 30 (`1803100510`) confirmés DM classe IIa** par la **DoC Clinic Suction Systems**
  (2025-07-22, NB DQS 0297, cert 518373 MDR2017Q → 2027-03-10, Basic UDI-DI `++E2471042Y4`, dossiers
  CE-130-B/C). **Gamme radiale clinique complète** (Planning Information `1802100026L02`) : REF
  V 20 `1802100510` / V 30 `1803100510` / V 40 `1808000040` / V 50 `1808000050` / V 60 `1808000060`,
  postes desservis (V 20 → 30, V 30 → 50, V 60 → 100). ⚠️ **La DoC ne certifie que V 20/V 30** ; les
  REF V 40-60 viennent de la Planning Info (classe non reportée sur le DoC fourni). Comble le **gap #3**
  (specs/REF Tyscor V 40-60).
- **Fiche `systemes-cliniques`** : mention Tyscor complétée (REF V 20-V 60) + Planning Information
  ajoutée aux sources.
- **Architecture modulaire de la gamme clinique** (Planning Information `1802100026L02` § 10.1,
  sourcé) : unités d'aspiration (module RV 10) en tours de **3 unités max**, **2 tours** couplées par
  bus CAN (principale + auxiliaires). Composition : **V 20** = 1 tour de 2 unités · **V 30** = 1 tour
  de 3 · **V 40 = 2 × V 20** · **V 50 = V 20 + V 30** · **V 60 = 2 × V 30** (= « niveaux d'aspiration »
  2 à 6). Tableau + Q/R FAQ + FAQPage dans la fiche `tyscor-aspiration`.
- Dates de revue 2026-07-23 (frontmatter + footer Tyscor synchronisés). Prix exclus.

## [0.9.4] — 2026-07-23

### Ajouté — maintenance stations cliniques (notices actuelles V 6000-18000 + P 6000-12000) + upgrade Tyscor

- **Fiche `systemes-cliniques`** : nouvelle section **« Maintenance des stations cliniques »** sourcée
  sur les **notices officielles actuelles** :
  - **Aspiration V 6000-V 18000** (`1806100009L02`, systèmes **secs ET semi-secs**) : plan 12 mois
    (contrôle fonctionnel + **débit grande canule 250-350 l/min** + séparateur de condensat) / 24 mois
    ou 3500 h (**cartouche filtre de refoulement**) / 24 mois (silencieux, clapets, soupape d'air
    auxiliaire).
  - **Compresseurs P 6000-P 12000** (`5922100049L02`) : plan mensuel (condensat cyclone, **grilles du
    sécheur frigorifique**) / 3500 h (**élément filtre bactérien**) / 12 mois / 24 mois (**kit**) ;
    **pièces d'usure + réfs** (kit P 6000 `5922980050`, P 9000-12000 `5932980050`, cartouche
    `0705-991-05`, amortisseurs `5931617001`/`5942980003`, unité cyclone `5922980003`) ; **cut-off
    réglable jusqu'à 9,5 bar**.
  - **Mise à niveau Tyscor V 20 → V 30** (`1800100032L40`) : ajout d'un **étage RV 10** (`1800100100`)
    + clapet DN75 (`1802100060`) + 3ᵉ afficheur, liaison **CAN** — évolutif sans remplacer l'installation.
- Comble les **gaps #1 (notice V clinique actuelle) et #2 (notice P clinique actuelle)** identifiés
  précédemment. Q/R FAQ + FAQPage (maintenance) ; sources complétées (4 notices/DoC). Prix exclus.

## [0.9.3] — 2026-07-23

### Ajouté — statut réglementaire aspiration clinique (DoC) + parc installé 2006

- **Fiche `systemes-cliniques`** : nouvelle section **« Statut réglementaire — aspiration clinique »**
  sourcée sur la **Déclaration de Conformité « Clinic Suction Systems »** (Dürr Dental SE, 2025-07-22) —
  **V 6000 / 9000 / 12000 / 15000 / 18000 + Tyscor V 20 / V 30 = DM classe IIa** (MDR + RoHS), **NB
  DQS 0297**, cert **518373 MDR2017Q** (→ 2027-03-10), **REF par modèle**, Basic UDI-DI `++E2471042Y4`,
  SRN `DE-MF-000006032`, dossiers `CE-130-B / CE-130-C`. Précision : **les cuves CS 20/60 ne figurent
  pas dans cette DoC** (pas de classe MDR déclarée).
- **`sources/certificates.md`** : nouvelle ligne « Systèmes d'aspiration cliniques » + ligne **Tyscor**
  mise à jour (« À confirmer » → **clinique V 20/V 30 confirmés DQS 0297**).
- **Parc installé (génération 2006)** : note sur la notice `9000-606-15` (V 3000 / 6000 / 9000 =
  10 / 20 / 30 praticiens), filtre bactérien de refoulement `0705-991-50` (inserts `0705-991-05`),
  plan de maintenance `9000-606-36`.
- Q/R FAQ + FAQPage (DM clinique), sources complétées. **DoC scannée lue via rendu image** (texte PDF
  vide).

## [0.9.2] — 2026-07-23

### Enrichi — specs V 2400 + cuve de séparation centralisée CS 20 / CS 60 (notices officielles)

- **Fiche `systemes-cliniques`** enrichie depuis deux **notices officielles** :
  - **V 2400** (notice `9000-606-97`) : nouvelle sous-section avec tableau technique complet —
    aspiration **sèche** EN ISO 10637 **Type 1**, **400 V 3~**, **8 postes max**, 2,9/4 kW,
    115 × 80 × 48 cm, 68 kg, 70 dB(A), **DM IIa**, séparateur de condensat + soupape d'air auxiliaire ;
    entretien (Orotol plus `CDS110P6150` ; **filtre bactérien de refoulement `0705-991-50` tous les
    1-2 ans** ; soupape d'air auxiliaire tous les 2 ans).
  - **Cuve CS 20 / CS 60** (notice `A704100035L02`) : nouvelle sous-section — séparation continue
    air/liquide en **système semi-sec** après collecteur, **20 / 60 postes**, **230 V 1~**, dépression
    **−200 mbar**, **prise réseau LAN** (supervision), raccords, dimensions 108×Ø65 / 145×Ø65 cm,
    55 / 95 kg, raccordement **pompe eaux usées + 2 séparateurs CA 4**, variantes rinçage **eau**
    (`A704200068`/`A704400068`) ou **eau + Orotol plus**, **kit maintenance `A704980050`**.
    **La notice n'indique aucune classe MDR pour la cuve** → non affirmée (règle d'or).
- **Anti-duplication** : blockquote CS 60 et ligne « V/VS 2400 » du tableau **redirigées** vers les
  nouvelles sous-sections ; **pointeur** ajouté depuis `guide-choix-aspiration` (séparation
  centralisée) vers les specs détaillées. 2 Q/R FAQ + FAQPage ; sources + date de revue 2026-07-23
  (frontmatter + footer). Consistance vérifiée (filtre `0705-991-50`, CA 4, 300 l/min, 400 V / 230 V).

## [0.9.1] — 2026-07-23

### Ajouté / corrigé — plan de maintenance complet Tornado + terminologie « joint de piston »

- **Fiche `tornado`** : nouvelle section **« Plan de maintenance et pièces d'usure »** sourcée sur la
  **notice officielle `5180300004L03` (§ 13)** — deux plans (avec / sans dessiccateur à membranes),
  **intervalles** (condensat à intervalles réguliers ; filtres tous les ans / 6 mois si forte
  concentration ; **amortisseur de vibrations tous les 5 ans** ; **joint de piston tous les 10 ans** ;
  soupape de sécurité + contrôles périodiques selon directives nationales) et **tableau des références
  de pièces d'usure** (filtre d'admission `5180-982-00`, filtre fin `1610-121-00`, bactéries/virus
  `1650100172`, coalescence `1650200323`, non tissé `4280-982-00`, amortisseurs
  `5180100165`/`5280100033`/`4280100045`, **kit joint de piston `5180100157`**).
- **Correction de terminologie (règle d'or)** : la **« manchette »** (terme de terrain) = **« joint de
  piston »** dans la notice officielle. Harmonisé partout — l'ancien « segments de piston » /
  « manchon du piston » est remplacé par **joint de piston** (terme sourcé), « manchette » conservé
  comme **synonyme de terrain** explicitement non issu de la notice.
- **Diagnostic sourcé (§ 15)** : lien **temps de mise sous pression ↔ usure du joint de piston** —
  chaîne de causes (filtre d'admission encrassé → **ne jamais nettoyer, remplacer** ; dessiccateur
  défectueux ; joint de piston usé → remplacer le joint ou le piston entier).
- **Anti-duplication** : sous-section « Maintenance » de la FAQ web **condensée** en pointeur vers le
  plan complet (pas de double section). Q/R FAQ + FAQPage ajoutée ; note de source `5180300004L03`
  complétée ; date de revue 2026-07-23 (frontmatter + footer synchronisés).

## [0.9.0] — 2026-07-23

### Ajouté — guide de choix imagerie intra-orale (capteur vs plaque, puis quel VistaScan)

- **Nouvelle fiche `guide-choix-imagerie-intraorale`** (type guide de décision, comme les guides
  aspiration / compresseur) : arbitrage en **deux étapes** — (1) **capteur filaire VistaRay 7** vs
  **plaque ERLM VistaScan IQ** (image immédiate vs différée, tailles 1-2 rigides vs S0-S4 souples,
  câble vs sans fil, résolution, mutualisation, complémentarité) ; (2) **choix du scanner VistaScan**
  (Nano Easy / Mini Easy 2.0 / Mini View 2.0 / Ultra View / Combi View), discriminant premier = les
  **formats requis** (Nano Easy plafonne à S2).
- **Point résolution honnête** : Mini/Mini View/Ultra = **22 LP/mm** effective (> capteur 20), mais
  **Nano Easy = 12,5 LP/mm** (**sous** le capteur) — noté explicitement pour ne pas laisser croire
  que « la plaque gagne toujours ».
- **Encombrement vs surface utile (demande utilisateur)** : dimensions **sourcées brochure officielle
  `P007-670-L02`** — capteur **taille 1 « Universal »** = **39 × 27,4 × 6,3 mm hors tout** pour
  **30 × 20 mm actifs** ; taille 2 « Bitewing » = 43 × 33,1 × 6,3 / 36 × 26 mm. Le **repère T2/T0**
  (film argentique) est présenté comme **repère de terrain approximatif** (`≈`), **explicitement non
  issu de la brochure** — les formats de film ne sont pas des cotes officielles et varient selon les
  référentiels (règle d'or : ne pas attribuer à une source ce qu'elle ne contient pas). Argument de
  fond en faveur de la plaque quand le confort prime.
- **Contraintes du filaire (demande utilisateur, sourcé `P007-670-L02` + fiche)** : liaison **USB au
  PC**, rallonge **1 m** + **hub actif** au-delà → câblage qui **complique l'installation** ; **câble
  = pièce d'usure** (remplaçable à prix fixe) ; **risque de chute** (couche absorbeur de choc). Ligne
  tableau + sous-section + Q/R FAQ dédiées.
- **Dé-hedge sourcé** : positionnement du capteur comme **complément des plaques en endodontie /
  implantologie / contrôle de piliers** et **usage sur plusieurs postes** — désormais ancrés sur la
  brochure `P007-670-L02` (et non plus formulés comme inférence).
- **Intégration** : section **Guides de choix** ajoutée à l'index imagerie ; **liens réciproques**
  (« Pour aller plus loin ») sur `vistaray-7`, `vistascan-gamme`, `vistascan-iq-ecrans`,
  `vistascan-nano-easy`, `vistascan-mini-easy-2-0`. Liens internes en **baseurl absolu**. Prix exclus ;
  aucune donnée nouvelle non sourcée (chiffres déjà consignés dans les fiches produit + brochure).

## [0.8.3] — 2026-07-22

### Ajouté — conditions ambiantes (fiche local technique)

- **Fiche `local-technique-compresseur`** : plages ambiantes des **notices officielles** Dürr Dental —
  **fonctionnement +10 à +40 °C** (idéale +10/+25), **humidité relative < 95 %**, **altitude < 2000 m** ;
  **stockage / transport −10 à +55 °C** ; rappel **ventilateur obligatoire si local > 40 °C** (ne jamais
  recouvrir l'appareil). + Q/R FAQ. Sources : notices `5152100003L02` (Silver) et `5180300004L03` (Tornado).

## [0.8.2] — 2026-07-22

### Enrichi / corrigé — caractéristiques techniques compresseurs (notices officielles)

- **Fiches Silver Airline, CAD/CAM, Tornado** enrichies depuis les **notices officielles publiques**
  (`5152100003L02` Silver Primo/Duo/Trio/Quattro, `4252100034L03` Duo/Quattro Tandem, `5180300004L03`
  Tornado 1/2/4 actuel, `9000-610-60` + `9000-610-77` Tornado génération précédente) :
  - **Temps de mise sous pression** (0→7,5 bar, cuve vide) par modèle — valeur de référence du
    diagnostic d'usure des **manchettes** (piston), **propre à la gamme Tornado** ; les Silver Airline
    n'ont pas de manchettes (leur temps de mise sous pression reste une spec de mise en service).
  - **Volume aspiré** ; **débit à 7 bar** (Tornado) et **débit à 9 bar** (CAD/CAM, flyer `P007100024L01`).
  - Corrections d'après notices : Duo 400 V (69×49×47 cm, 66/68 dB), Quattro (69/70 · 53/54 dB),
    Tornado 4 avec sécheur à 5 bar (**214/251**). Tornado documenté sur **3 générations** (actuelle
    série `…300001` + précédente `5180-01` + **historique Tornado 70/130** de 1998).
- **Correction filtre (règle d'or)** : la **finesse d'admission** passe à **3 µm** (4 notices officielles
  concordantes), remplaçant le « 5 µm » qui provenait d'un **document interne** (Excel de synthèse). La
  finesse du **filtre fin `1610-121-00`** (0,22 µm, interne) est **retirée** faute de source publique.
- **Prix exclus** partout ; documents **« Internal Sales News / Information » écartés**.

## [0.8.1] — 2026-07-22

### Ajouté / corrigé — filtres compresseurs (`filtres-hepa-ulpa-compresseurs`)

- **Vue d'ensemble des filtres compresseurs** (flyer public `P007100174L03`) : table par modèle
  (Primo → Quattro P 20, Tornado 1-4, PTS 120/200) × types de filtres — admission Silver
  **`0832-982-00`** / Tornado **`5180-982-00`**, coalescence, fin **`1610-121-00`**, viro-bactérien
  ULPA U16 **`1650100172`**.
- **Filtre à coalescence `1650200323`** (0,01 µm) documenté : **remplace** l'ancien **filtre conique
  `1650-101-00`** (35 µm) dans le dessiccateur à membranes depuis l'été 2022 (kit chambre de collecte
  `1650100147`).
- **Correction admission Tornado** : **`5180-982-00`** (le `5430-982-00` reste un filtre d'admission
  valide pour d'**autres générations**) — **vérifié au Filter Finder officiel Dürr Dental**.
- **Mapping compresseur → kits vérifié au Filter Finder** (**204 REF**) : table complétée avec
  **Quattro P 20** (×4 kits) et **PTS 120** (kit Tornado 1/2) ; note Tandem/P 20 affinée (nb de kits =
  nb de groupes compresseurs).
- **Admission Silver `0832-982-00` confirmée courante** par le Filter Finder ; un changement figurant
  dans un document **« Internal Sales News » écarté** (règle d'or — pas de source publique).

## [0.8.0] — 2026-07-22

### Ajouté — écosystème aspiration (fiches VC 45, Variosuc, VSA)

- **Fiche « Aspiration chirurgicale VC 45 »** (`aspiration-chirurgicale-vc-45`) — implantologie /
  chirurgie buccale, **pompe à membrane** (45 l/min, 910 mbar, 48 dB(A)), bocaux autoclavables
  1,5/3 L ou poche jetable 2 L. Hygiène par **consommables usage unique, sans Orotol/MD 555**
  (distinct de l'aspiration de soin). Source : brochure `P007-522-03`.
- **Fiche « Variosuc »** (`variosuc`) — aspiration de soin **mobile** de brouillard de spray
  (300 l/min), technologie VS 300 / VSA 300 sur roulettes + support Comfort + capot, **filtre
  viro-bactérien HEPA H13**, variantes VS/VSA. S'entretient à l'Orotol/MD 555 + filtres jetables
  (3 mois) / bactérien (annuel). Sources : brochure `P007-177-02`, notice `9000-606-40`, planning
  de maintenance.
- **Fiche « Systèmes VSA »** (`vsa`) — **décodeur V/S/A/C** (Vacuum / Séparation / Amalgame /
  Centrifugation) ; **VSA 300 S monobloc intégré** vs **VSA 600/900/1200 + Tyscor VSA = packages**
  (aspiration VS + récupérateur CA + support Plug & Play ; CA 2 réservoir intégré / CA 4 réservoir
  d'équilibrage via support). Tables techniques canal latéral + radial. Source : brochure
  `P007100068L03`.
- **Navigation** : notes VC 45/65 « salle de chirurgie uniquement → Variosuc pour le spray-mist
  mobile » ; liens « produits d'entretien » ; **index conventionnel** enrichi (VC 45, Variosuc, VSA).

### Corrigé — récupérateurs d'amalgame (brochure P007-619-03/N09)

- **CS 1 = pur séparateur (SANS récupération d'amalgame)** vs **CAS 1 = séparation + récupération**
  (l'ancienne fiche les confondait). Taux alignés sur la brochure (CS 1 = – ; CAS 1 ≈ 98 % ;
  CA 1 = 98 % ; **CA 2 > 95 % = minimum ISO 11143**, pas la perf réelle ; CA 4 = 98,9 %). Puissances
  **CA 2 = 100 W** / **CA 4 = 210 W** (W, pas VA) ; **fréquence CA 4 = 60 Hz**. Ajout du **décodeur
  V/S/A/C** et de l'**appairage sec (V → CS/CAS/CA 1) / humide (VS → CA 2/CA 4 → VSA)**. FAQ corrigée.

## [0.7.1] — 2026-07-22

### Corrigé — statut réglementaire FD 312 (biocide TP2 / Certibiocide)

- **Correction d'une conclusion P4 erronée** : la base affirmait « **aucun produit Dürr n'est
  soumis au Certibiocide** » (seul HD = biocide TP1). C'est **faux** pour le **FD 312**, qui
  présente un **double statut réglementaire** — **dispositif médical (MDR UE 2017/745)** *et*
  **produit biocide de type TP2 (BPR UE 528/2012**, n° d'enregistrement **N-21211)** — attesté par
  sa page produit et son information produit officielles. Le **TP2** relevant du **Certibiocide
  « désinfectants » (TP2/3/4)** depuis le **1er janvier 2024** (arrêté du 9 octobre 2013 modifié le
  23 janvier 2023), le FD 312 **y est soumis**.
- Fiches et matrice mises à jour : **`familles-id-md-hd-fd`** (section Certibiocide + FAQ),
  **`desinfection-surfaces`** (statut réglementaire + Q/R FAQ + sources), **`sources/certificates.md`**
  (point clé + ligne FD scindée + arrêté Certibiocide ajouté). HD (TP1, grand public) et ID/Orotol/MD
  (DM MDR) restent **hors périmètre** — non modifiés. Formulation **positive et sourcée** (pas
  d'affirmation « FD 312 seul concerné » côté public, non vérifiable par source citable).
- Sources : page produit FD 312 (duerrdental.com), information produit FD 312 (PT 2 + N-21211),
  ministère de la Transition écologique (Certibiocide), arrêté du 9 octobre 2013 modifié (Légifrance).

### Enrichi — entretien des systèmes d'aspiration

- **Fiche `desinfection-aspiration`** : protocole complet **Orotol Plus pH 7** (variante « green »
  durable — 2 %, 15-30 min, spectre + normes EN, pH neutre) ; nouvelle section **MD 555 cleaner
  organic** (variante « green » à base d'acide citrique — 5 % ≥ 2×/sem, 10 % biofilm) ; nouvelle
  section **Orotol expert cleaner** (nettoyage de base intensif **réservé aux techniciens**, 6 %) ;
  nouvelle section **entretien annuel obligatoire** (aspiration = DM → révision annuelle par
  technicien agréé ; composition du **kit** : filtre d'aspiration + raccord de vidange anti-retour +
  120 ml Orotol expert cleaner + fiche procédure + fiche de suivi DM ; **références catalogue** par
  modèle VS 300 S / VS 600 / VS 900 S / Tyscor VS 1+/2/2+/4, **prix exclus**). +2 Q/R FAQ + sources.
  Sourcé sur les informations produit publiques Dürr Dental / orochemie (Orotol plus pH 7 2023-06,
  MD 555 cleaner organic 2023-06, Orotol expert cleaner 2025-07) ; références kit = catalogue DDF
  (désignations uniquement).
- **Liens « produits d'entretien »** (Orotol Plus, Orotol Plus pH 7, MD 555, MD 555 cleaner organic)
  ajoutés/enrichis sur toutes les fiches aspiration et amalgame : `tyscor-aspiration`, `power-tower`,
  `systemes-cliniques`, `guide-choix-aspiration`, `recuperateurs-amalgame`.

## [0.7.0] — 2026-07-22

### Ajouté — guide de décision « aspiration »

- **Fiche « Comment choisir une aspiration »** (`guide-choix-aspiration`) — jumeau du guide
  compresseur. Dimensionnement sur le **débit à la canule** (300–350 l/min par praticien
  travaillant **simultanément**), choix **humide (VS/VSA)** vs **sec (V)**, contrainte
  **mono 230 V / tri 400 V** (VS 1200 = tri → Tyscor VS 4 pour rester mono), **distance maximale
  fauteuil-moteur** (10 m sec / 6 m humide en entrée de gamme, 10 m Tyscor VS 1, 30 m au-delà),
  **pose en étoile** vs faisceau, **régulation** classique (moteur permanent + clapet NLV) vs
  Tyscor (Eco/Balanced/Boost, −75 %), **évolutivité** (clé de licence, Tandem, **Tandem Flex**),
  **installation** (meuble/chaleur/bruit + capots), **air de refoulement** (extérieur / filtre
  bactériologique HEPA H14 / couplage de boîtiers / silencieux), **supervision** Tyscor Pulse →
  VistaSoft Monitor, et **cliniques** — gamme radiale **Tyscor V 20–V 60** (30→100 postes,
  20→60 praticiens) et gamme classique canal latéral **V 6000–V 18000** (2→6 moteurs), **cuves de
  séparation CS 20 / CS 60**. Sourcé sur documents publics Dürr Dental (`9000-617-03/03`, brochures
  `DD_100170L03` / `P007-620-03`, flyer filtre `P007100174L03`, brochure Clinics, pages produit
  officielles) ; capacités par modèle clinique **confirmées** sur le catalogue matériel Dürr Dental
  France 2026 (désignations/capacités uniquement, prix exclus).
- Lien du guide mis en avant dans l'**index conventionnel**.

### Enrichi

- **Fiche Tyscor** — ajout de l'**architecture moteurs** (V/VS 1-2 = 1 moteur ; VS 4 = 2 moteurs ;
  VS 2 Plus = même matériel bridé), de la **régulation électronique** (Eco/Balanced/Boost vs
  clapet NLV classique), des **distances maximales** fauteuil-moteur, et de la section **air de
  refoulement + filtre bactériologique** (couplage de boîtiers selon le modèle). Lien vers le guide.

## [0.6.2] — 2026-07-20

### Ajouté

- **Fiche « Air comprimé clinique (clinic) »** — stations centralisées pour grandes structures
  (cliniques, hôpitaux, universités) : **qualité d'air supérieure** avec **point de rosée abaissé**
  via **séchage par réfrigération**, service continu intensif, sans huile, DM classe IIa,
  supervision réseau. (Bâtie sur la page produit publique clinic-systems ; contenu interne écarté.)
- **Guide compresseur — supervision réseau** : compresseurs à commande électronique
  **connectables au réseau Ethernet** et supervisables via **VistaSoft Monitor** (Connect Box
  pour le parc sans interface native).
- **Guide compresseur — évolutivité Tandem généralisée** : Duo Tandem 1 groupe → 2 groupes →
  ajout d'un 2ᵉ Duo Tandem ; **même principe pour Quattro Tandem et Quattro P 20** (montée en
  capacité par étapes, sans remplacer l'installation).

## [0.6.1] — 2026-07-20

### Ajouté — écosystème « air comprimé » (technique & installation)

- **Fiche « Qualité de l'air comprimé dentaire »** — pourquoi un air **sec, sans huile,
  hygiénique** (adhésion des collages, corrosion des instruments, hygiène) et **normes** :
  **ISO 8573-1** (classes de pureté) vs **ISO 22052** (air dentaire), classe **[2:4:2]**
  (point de rosée ≤ +3 °C, huile ≤ 0,1 mg/m³, non lubrifié). Consolide un contenu jusque-là
  éparpillé dans les fiches produit.
- **Fiche « Local technique — température & ventilation »** — conditions d'installation :
  idéal **+10 à +25 °C**, condensation < +10 °C, ventilateur additionnel > +40 °C, ~70 % de
  l'énergie dissipée en chaleur (~40 l/s par kW installé).
- **Section « Renouvellement des filtres »** ajoutée à la fiche filtres — impact du changement
  annuel sur la **qualité d'air** (débit, filtration) **et la longévité** (usure, consommation).
- Liens mis en avant dans l'index conventionnel.

## [0.6.0] — 2026-07-20

### Ajouté — nouveau type de contenu : guides de décision

- **Guide « Comment choisir un compresseur dentaire Dürr Dental »** (premier guide de
  dimensionnement / choix) : dimensionner sur le **débit** et non la cuve, selon le nombre
  de postes et d'opérateurs **simultanés** ; sélection indicative par nombre de postes ;
  **Tornado vs Silver Airline** ; cas **CAD/CAM** (compresseur dédié, dessiccateur à membrane,
  pression de coupure ≥ mini + 0,5 bar) ; conditions d'installation. Synthèse dérivée des
  fiches produit déjà sourcées + pages officielles (sans contenu interne ni comparatif
  concurrent). Répond aux requêtes **« de choix »** que les fiches par produit ne servaient pas.
- **Fiche « Dessiccateur à membrane vs colonne à silicate »** — technologie de séchage à
  fibres membranaires (~1 200 fibres creuses, cycle 100 % sans régénération, sans entretien,
  sans poussière de gel de silice) et comparaison **de technologies** avec le dessiccant à
  adsorption (silicate) : régénération, usage continu, inadaptation au CAD/CAM.
- Liens mis en avant dans l'index conventionnel.

### Corrigé

- Résiduel « HEPA H14 » du Tornado dans le **tableau de l'index conventionnel** (lignes NEW
  Tornado) → **ULPA U16** (le HEPA H14 concerne l'aspiration), cohérent avec la fiche.

## [0.5.5] — 2026-07-20

Résolution du reste de l'audit de cohérence (items non réglementaires), vérifiée sur
sources officielles (catalogue 2026, DICOM Conformance Statement, brochures/PDF produit,
vault, POC firmware).

### Corrigé — contradictions inter-fiches

- **TWAIN** : le support TWAIN générique relève de **VistaSoft Connect** (faire fonctionner
  les appareils Dürr dans tout environnement) ; **Image Bridge** est une intégration
  **co-développée** dédiée à des logiciels d'imagerie tiers spécifiques.
- **VistaSoft Monitor** : **3 profils** (praticien / technicien / gestionnaire de dépôt) ;
  équipements supervisés complétés (scanners **VistaScan**, **Hygopac View**, Hygoclave 50/90).
- **Cloud AID** = exécution cloud de VistaSoft AID (détection caries IA) ; assertion
  « serveur Allemagne » retirée.
- **DICOM** : distinction **import** (large : CR, Digital X-Ray, Digital Intra-Oral X-Ray,
  CT, Enhanced CT, SC) vs **gestion / envoi PACS** (Storage SCU : CR, CT/Enhanced CT, SC).
- **Combi View** : confirmé toujours commercialisé (catalogue réf 2151-01, plaques Plus) ;
  « Combi Plus » (non attesté) retiré.

### Corrigé — erreurs internes et cohérence

- Tornado : économies « 12 % vs génération précédente » (fin du cumul −15/−25 %) ; gain
  acoustique requalifié ; filtre de série = **ULPA U16** (HEPA H14 = filtres d'aspiration).
- CAD/CAM : ordre de la chaîne de filtration ; note dB (variantes standard / CAD-CAM,
  tension, armoire). Amalgame « trois tailles ». Table familles ID : ajout **ID 220**.
- Accessoires imagerie : « sachets de protection contre la lumière » (et non « stériles »).
- VistaSoft AID : « optimisation d'image » retirée des fonctions IA. Cloud View : JSON-LD
  `sameAs`. Lien Hygoclave recorrigé.
- Ajouts : **ISO 8573-1** (matrice normes), section **MD 520** (fiche empreintes), note
  Lunos tréhalose vs MD 555.

### Structurel (GEO)

- **Convention FAQPage harmonisée** sur les **56 fiches** : le bloc JSON-LD FAQPage est
  désormais placé **avant** le titre « Questions fréquentes » partout (18 fiches réalignées
  sur la convention majoritaire). Aucun impact rendu — cohérence structurelle pour le chunking.

### Enrichi

- **VistaScan Nano Easy** : technologie **2D MEMS Scan** brevetée + données techniques
  brochure officielle (S0/S1/S2 avec cassette par format, 4 kg, 231×167×216 mm, laser
  classe 1) — sources brochures `P007100137` et formation Academy.

### Confirmé sans changement (faux positifs de l'audit)

- Canules = **4 familles** (universelle, Protect, Petito, chirurgicale) — catalogue.
- Firmware VistaVox correct (POC : Gen 2 = MCU 7.xx, Gen 1 = 8.xx, lignées indépendantes).
- Décompte « 21 filtres classiques » VistaSoft cohérent (7 + 4 + 8 + 2).

## [0.5.4] — 2026-07-20

### Corrigé — filtration et valeurs sonores (audit, vérifié sur vault produit)

- **Tornado** : le filtre de série est le **bactériologique ULPA U16** (pas « HEPA H14 »).
  Le **HEPA H14** concerne les filtres d'**aspiration** (VS/VSA, Tyscor VS), pas les
  compresseurs — distinction confirmée par les références service (compresseur `1650100172`
  ULPA U16 sur unité de séchage ; aspiration `7119100010` / `0705-991-05` HEPA H14).
- **Valeurs sonores Tandem** : les écarts de 1-2 dB(A) entre fiche Silver Airline et fiche
  CAD/CAM ne sont **pas des contradictions** mais des **variantes** — version standard vs
  **CAD/CAM à commande électronique** (~1 dB plus silencieuse : Quattro Tandem 2 agrégats
  72 vs 73), **tension** 230 V / 400 V (Duo Tandem 1 agrégat 66/68), et armoire (~51-53 dB).
  Note de lecture ajoutée à la fiche CAD/CAM.

## [0.5.3] — 2026-07-20

### Corrigé — pression Silver Airline / CAD/CAM (audit, précision terrain)

- La **pression de 9,5 bar n'existe que sur les versions CAD/CAM** : la gamme
  **Silver Airline standard plafonne à 7,8 bar** (5,5–7,5 bar sur les Quattro Tandem).
  Mentions erronées « 9,5 bar via détendeur » supprimées (fiche Silver Airline : note
  source, tableau accessoires, FAQ ×2).
- **Mécanisme réel** du réglage de pression CAD/CAM : **remplacement de la pièce
  « Jet Set » (réf. 1650-981-00) sur la colonne de dessiccation** selon la pression
  désirée — et non un « réservoir tampon / buffer tank » (interprétation corrigée).
- Le **détendeur** est requalifié en **réducteur** de pression (il abaisse, n'étend pas).

## [0.5.2] — 2026-07-20

Suite de la resynchronisation réglementaire (conventionnel + hygiène) sur les DoC
officielles fournies.

### Corrigé — classes MDR (sur DoC)

- **Récupérateurs d'amalgame** (CA 1/2/4, CAS 1, Combi) : **classe I** (et non IIa) —
  DoC Dürr Dental SE en **auto-déclaration MDR sans organisme notifié** (2026-03-25 /
  2025-05-03). Résout la contradiction « IIa + auto-déclaration » (impossible sous MDR).
  Fiche + matrice + JSON-LD alignés ; agrément DIBt Z-64.1 conservé.
- **VC 65** (aspiration chirurgicale, IIa) : NB / certificat complétés — **DQS 0297**,
  **518373 MDR2017Q** (valide 2027-03-10, DoC 2026-04-15). Le certificat QMS unique
  couvre aussi la ligne aspiration.
- **Hygoclave 40 / 50 / 90** : **IIb** (et non IIa) — stérilisateurs vapeur **classe B**,
  **93/42/EEC Annexe IX Règle 15**. DoC **Hygoclave 50** (Dürr Dental Faro Sterilization,
  NB **CE 0051 / IMQ**) sur dossier ; 40 et 90 alignés (même famille, DoC modèle à joindre).
- **Notified Body** : ajout de **IMQ (0051)** à la liste (stérilisateurs Hygoclave).

Restent sur régime antérieur (non re-déclarés sous nouvelle MDR, entrées inchangées) :
VistaIntra DC, VistaPano S. Documents OEM tiers / confidentiels écartés (règle d'or).

## [0.5.1] — 2026-07-20

Resynchronisation de la matrice réglementaire `sources/certificates.md` sur les
**dernières déclarations de conformité (DoC) officielles Dürr Dental SE** (2025-2026),
suite à l'audit de cohérence (matrice ↔ fiches).

### Corrigé — classes MDR d'imagerie (sur DoC)

- **Inversion corrigée** : les **écrans à mémoire VistaScan IQ** sont **IIa** (et non I) —
  NB DQS 0297, certificat **518373 MDR2017Q** (valide jusqu'au 2027-03-10, DoC 2026-04-13) ;
  les **scanners VistaScan** (Nano, Mini Easy/View 2.0, Combi View…) sont **classe I**
  (auto-déclaration, sans NB) — et non IIa.
- **VistaCam iX HD Smart** (et tête **Proxi**) : **classe I** (auto-déclaration + RoHS),
  et non IIa.
- **VistaVox S / S Ceph** (IIb) et **VistaRay 7** (IIa) : champs NB / certificat / date
  complétés (DQS 0297, 518373 MDR2017Q, DoC 2026-04-13) — n'étaient plus « À confirmer ».
- **VistaSoft AID** (IIa) : certificat renseigné (518373 MDR2017Q, DoC 2026-04-01),
  confirmant que le certificat QMS unique couvre aussi les logiciels et le matériel d'imagerie.
- Paragraphe « Notified Body » mis en cohérence (périmètre du certificat 518373 + validité).

Les appareils **pas encore re-déclarés sous la nouvelle MDR** (ex. VistaIntra DC, VistaPano S)
conservent volontairement leurs entrées antérieures. Le reste des constats d'audit
(non réglementaires) est traité manuellement, élément par élément.

## [0.5.0] — 2026-07-20

Correction de la **navigation interne** (404 systémiques), du **système de couleurs**
de la gamme chimie, et durcissement du validateur — le tout audité par un relecteur
indépendant (modèle Fable, 2 passes).

### Corrigé — liens internes 404 (cause racine)

- Les permalinks Jekyll se terminent par `/` (`.../overview/`), donc un lien relatif
  `../x/overview/` grimpe un cran trop haut côté navigateur → **404**. Un lien absolu
  **sans** baseurl (`/docs/...`) échoue aussi (site servi sous `/durr-dental-knowledge-base/`).
- **~760 liens** convertis en absolus baseurl `/durr-dental-knowledge-base/docs/...`
  (`docs/fr/**`, `sources/*.md`, `index.md` racine). Format prouvé en live (HTTP 200).
- Création de `sources/index.md` (page d'accueil `/sources/` qui manquait → réparait les
  liens « Index sources complet »).
- Corrections de 404 résiduels débusqués par l'audit : `404.html` (liens sans baseurl),
  `vistapano-2-0` (lien `/index/` inexistant), `docs/WORKFLOW.md` (liens vers fichiers du dépôt).

### Corrigé — système d'hygiène 4 couleurs

- Mapping rétabli d'après la brochure officielle `DD_674L02` et l'article Dynamique
  Dentaire : **ID = bleu, MD = jaune, HD = rose, FD = vert**. L'ancien « rouge = aspiration,
  jaune = mains » était erroné (fiches surfaces, mains, index, familles corrigées ;
  MD « variable selon usage » → jaune).

### Corrigé / enrichi — contenu

- **MD 555** : fréquence portée à **2×/semaine minimum, 3× si poudre prophylactique**
  (recommandation de pratique, mention de la source publique 1–2×/sem conservée).
- **Filtre UHD** ajouté dans les 3 tableaux de filtres basiques de VistaSoft 4.0.
- **VistaScan Nano Easy** : contrainte « 1 élément (cassette) par format, à remplacer à
  chaque changement de format » documentée (+ FAQ).
- **`sources/manuals.md`** complété (imagerie, conventionnel, hygiène) à partir des pages
  produit officielles déjà citées dans les fiches (fin des placeholders « À compléter »).

### Modifié — tooling / build

- `scripts/validate.py` **durci** : rejette tout lien racine-absolu sans baseurl depuis une
  page publiée ; n'accepte plus un lien-dossier nu ni le mapping vers un `overview.md` enfant.
  Testé (2 classes de 404 désormais détectées, 0 faux positif sur 84 fichiers).
- `_config.yml` : **exclusion du build** des docs de dev/process servies par erreur
  (`STATEMENT_OF_INTEGRITY.md`, `docs/WORKFLOW.md`, `docs/GITHUB_HARDENING.md`, `scripts/`).

## [0.4.0] — 2026-07-19

Supervision experte (4 domaines) puis corrections **validées sur documents officiels**
(DoC MDR, FDS, notices, factsheets, lettre qualité d'air) + GEO structurel.

### Corrigé — cohérence factuelle (imagerie)

- Compatibilité plaques **IQ/Plus à sens unique** (un scanner série 2.0 refuse les
  plaques Plus) ; **Smart Reader** compatible Mini Easy/View 2.0 uniquement.
- **VistaVox** : 3 temps d'acquisition distincts (CBCT 18 s / pano 7 s / céphalo 1,9 s).
- **VistaSoft** : 6 fonctions IA incluses + **AID sur abonnement**.
- **VistaCam Proof** : détection caries **et** plaque ; échelle de fluorescence réécrite
  sur la notice officielle `618178` (dégradé de couleurs inventé supprimé).

### Corrigé — statut réglementaire (chimie et accessoires)

- La chimie Dürr est **quasi intégralement un dispositif médical MDR** (FD, ID, MD,
  Orotol, Vector = classe I ou IIa) ; **seul HD (mains) = biocide TP1** → **aucun produit
  Dürr n'est soumis au Certibiocide**. Fiches surfaces/mains/aspiration/familles corrigées.
- **Smart Reader** = non-DM (CE au titre RED 2014/53/UE + RoHS) ; **VistaPosition** = DM classe I.
- Catalogue réglementaire complet dans `sources/certificates.md` (NB **DEKRA 0124** ajouté).

### Corrigé — conventionnel

- **Tyscor V4/VS4 = 230 V** monophasé (la fiche indiquait 400 V à tort).
- **Power Tower View = 56 dB(A)** uniforme (correction du 53/55 dB inventé).
- Classes de pureté d'air = **ISO 8573-1** (pas ISO 22052) ; classe **[2:4:2]**.

### Ajouté — enrichissement conventionnel

- Tableaux techniques complets par modèle : Tornado, Tyscor, Power Tower, CAD/CAM,
  récupérateurs d'amalgame (+ **ISO 11143**), systèmes cliniques (stations P + V).
- Qualité d'air ISO 22052 détaillée (point de rosée ≤ +3 °C, huile ≤ 0,1 mg/m³, type 2).
- Notified Body des compresseurs (**DQS 0297**) dans la matrice.

### Ajouté — GEO structurel

- Accueil `index.md` refait (index réel des 56 fiches) ; `llms.txt` refondu (format
  llmstxt.org, 56 fiches, URL absolues) + **`llms-full.txt`** (concaténation pour ingestion).
- Layout JSON-LD : **`publisher` indépendant** (anti-attribution), **`@id`**, `dateModified`
  au build, **`sameAs`** vérifiés (Wikidata Q1272127, registres officiels France + réseaux),
  **SIREN** structuré ; retrait du canonical dupliqué et de la SearchAction fictive.
- JSON-LD `@type` des fiches produit → **`[MedicalDevice/SoftwareApplication, Product]`**
  + **`legalStatus`** (au lieu de `regulatoryClass` inexistant en schema.org).
- Bundle dépôt racine `deploy/root-site/` (prêt à déployer — rend robots.txt/llms.txt
  visibles des crawlers IA).

### Gouvernance

- Règle d'or appliquée : un **e-mail interne** (PII salariés) et un **certificat OEM tiers**
  ont été **écartés**, non cités, non intégrés.

## [0.3.0] — 2026-06-01

Audit structurel du dépôt puis correction priorisée (P0 → P2). Détail interne :
note d'audit `Durr/Developpements/durr-dental-knowledge-base - audit structurel 2026-05-31`.

### Corrigé — validation et CI

- **`scripts/validate.py`** : vérification des liens internes rendue *permalink-aware*
  (helper `_resolve_internal_link`) — un permalink Jekyll `../x/overview/` est désormais
  résolu vers le fichier source `x/overview.md` (et non `x/overview/index.md`). Notices
  `[link-broken]` : **593 → 0**. `validate.py --warn-as-error` (mode CI) repasse au **vert**.
  Dossier `_drafts/` exclu du scan.
- **`docs/fr/glossaire.md`** : lien interne cassé corrigé (`../../../sources/` →
  `../../sources/`).
- **`_config.yml`** : `CLAUDE.md` ajouté aux exclusions Jekyll.

### Ajouté — métadonnées GEO (JSON-LD + FAQ) sur toutes les fiches

- **JSON-LD** : bloc `application/ld+json` (MedicalDevice / Product / SoftwareApplication /
  TechArticle selon le cas) ajouté aux 15 fiches qui n'en avaient pas → **56/56**.
- **FAQ + FAQPage** : section « Questions fréquentes » (3-6 Q/R) + bloc JSON-LD `FAQPage`
  ajoutés aux 36 fiches qui en manquaient → **FAQ 56/56, FAQPage 56/56**. Chaque Q/R est
  dérivée exclusivement des faits déjà sourcés dans la fiche.

### Ajouté — enrichissements depuis pages officielles Dürr Dental

- **VistaScan Nano Easy** : 100 % surface active, lésions D1 + instruments endo jusqu'à
  ISO 06, scan + effacement en 1 étape, pilotes TWAIN, intégration réseau.
- **VistaScan Mini Easy 2.0** : écran en verre, concept Easy Feed, VistaSoft AI (contrôle
  automatique de la qualité d'image), fabrication neutre en CO₂.
- **Désinfection des mains (HD 420 plus)** : principes actifs 2-/1-propanol, normes
  EN 1500 / 12791 / 13727 / 13624 / 14348 / 14476, conditionnements, n° d'autorisation
  orochemie EU-0032838.
- **Désinfection des surfaces (FD 350)** : spectre d'activité, conditionnement 110 lingettes
  14 × 22 cm, variantes Classic/Flower/Lemon + FD 350 green (sans aldéhyde).

### Ajouté — sections installation / réseau (notices officielles)

Données issues des notices d'installation/utilisation officielles (référence interne :
dossier `Durr/` du 2nd cerveau), **filtrées** : faits publics uniquement, à l'exclusion
des notes terrain, menus/outils service et procédures techniciens.

- **VistaVox S** : section « Installation et planning local » (contenu de livraison,
  préparation locale, options de montage — mur porteur 202 kg / non porteur 262 kg,
  tirages, forces par vis).
- **VistaPano S 2.0** : section « Installation et prérequis » (livraison 1 colis +
  dimensions, prérequis PC i5/16 Go/PCI-E, disjoncteur 16 A / 2,2 kVA, RJ-45 Cat 5e,
  voyants porte, IP par défaut 10.100.200.100, ports TCP 31175/54466).
- **Gamme VistaScan** : section « Réseau et installation » (LAN/Wi-Fi, DHCP/AutoIP,
  ports gén. 2.0 TCP 80/443/22 + UDP 1900, calcul dose µGy dès VistaSoft 3.0.20).
- **VistaSoft Monitor** : sections « Installation et ports » (ports pare-feu TCP/UDP)
  et « Messages de statut et alarmes » (codes couleur, acquittement à distance).
- **VistaRay 7** (notice `9000-618-197`) : alimentation 5 V CC / 100 mA, classe DM IIa,
  références produit (2121-100-70 / -71).
- **VistaIntra DC** (notice `2202100028`) : section « Caractéristiques techniques »
  (électrique 100–240 V / 500 W, tube 50–70 kVp / 4–7 mA, foyer 0,4 mm CEI 60336,
  filtration ≥ 2,0 mm Al, champ Ø 60 / 30×40, réglages standard).
- **VistaCam iX HD Smart** (notice `2109100026`) : type de protection IP20, classe
  de protection électrique II.
- **VistaScan Smart Reader** (notice `2162100015`) : poids ≈ 0,13 kg, raccord USB
  type C, consommation en veille 0,16 W.
- **Gamme VistaScan** : résolution sélectionnable (pixel 12,5–50 µm) ; Ultra View
  ≈ 40 LP/mm.
- **Statut réglementaire complété** (notices texte) : VistaScan Nano Easy (DM classe I,
  MDR), VistaScan IQ (DM classe IIa, CE 0297), VistaVox S (marquage CE 0297).
- **VistaSoft 4.0 — section « Configuration système requise »** (réf. `9000-618-148`) :
  CPU/RAM, OS (Windows 10/11 Pro, Server 2019/2022/2025 64 bits), disque, réseau,
  sauvegarde. Comble un manque GEO majeur (compatibilité Windows, très recherchée).
- **Versions logicielles / interfaces minimales par appareil** (réf. `9000-618-148`) :
  gamme VistaScan (Mini Easy/View 2.0, Ultra View — Ethernet/Wi-Fi + VistaSoft ≥ 3.0.13),
  VistaRay 7 (câble USB ≤ 5 m, VistaSoft ≥ 1.0), Smart Reader (VistaSoft ≥ 3.0.13),
  VistaPano S 2.0 (VistaSoft ≥ 3.0.32).
- **VistaSoft 4.0 — mise à niveau gratuite** : note précisant que les appareils
  d'imagerie Dürr Dental vendus depuis mars 2025 (IDS Cologne) bénéficient du passage
  gratuit vers VistaSoft 4.x (annonce officielle IDS 2025).
- **Sections « Firmware » (versions seules, datées, référence mai 2026)** ajoutées à
  10 fiches : VistaScan (Nano Easy V1.5.1, Mini Easy 2.0 R1.5.4, gamme), VistaVox S
  (VVSP 3.2.2, MCU 7.xx/8.xx), Power Tower View V1.4.0, Tornado V1.0.2, Tyscor (par
  modèle), récupérateurs (CA 4 / CAS 1), Hygoclave (V2.1.3), Hygopac View 3.7.1.
  Numéros de version uniquement — sans fichiers ni source non publique.
- **VistaSoft 4.0 — section « Versions et téléchargement »** : version courante 4.0.13
  (branches 3.0.34 / 2.4.13) + **lien de téléchargement officiel public** Dürr Dental.
- **Sections « Dépannage »** ajoutées à 5 fiches (VistaIntra DC, VistaRay 7, gamme
  VistaScan, VistaVox S, VistaPano S 2.0) : pointeur vers les codes d'erreur de la
  notice + démarche générale (noter le code → redémarrer → technicien agréé).
  **Aucune table d'erreurs reproduite** (respect du droit d'auteur).
- **VistaIntra DC — section « Dose et radioprotection »** : récepteurs ERLM (plaque) et
  capteur filaire (pas de film argentique) ; plages de produit dose-surface (PDS)
  adulte/enfant + effet de la collimation, liées au foyer 0,4 mm et à la plage
  50–70 kVp / 4–7 mA (notice `2202100028`).
- **Données réglementaires (OCR des Déclarations de Conformité via Docling)** :
  organisme notifié **DQS Medizinprodukte GmbH (0297)**, certificat MDR **518373 MDR2017Q**,
  SRN fabricant **DE-MF-000006032** ajoutés à VistaVox S et VistaScan IQ (déjà présents
  sur VistaSoft 4.0 et VistaSoft AID — confirmés par l'OCR). DoC OEM/confidentiels exclus.

### Modifié — gabarit et documentation

- **`_drafts/_template_fiche_produit.md`** réaligné sur la pratique réelle : squelette
  canonique (Description courte → Statut réglementaire → Caractéristiques techniques →
  [sections produit] → FAQPage + Questions fréquentes → Sources publiques → Pour aller
  plus loin), JSON-LD et FAQ rendus obligatoires, préférence de sources officielles
  (Dürr Dental / Air Techniques / orochemie / Mytronic) documentée.
- **`CLAUDE.md`** créé : mémoire projet (objectif, règles d'or, conventions, état/backlog
  d'audit), exclu de la publication Jekyll.

## [0.2.0] — 2026-05-29

### Ajouté — nouvelles fiches produits

- **`docs/fr/conventionnel/support-tuyaux-comfort/overview.md`** —
  Support de tuyaux Comfort (modulaire 5-6 composants), brochure
  `P007-173-03`. Inclut **22 références de canules**
  (`0700-054-00`, `0700-055/056-50/51/53/54/55`, `0700-059-00/50/51/54`,
  `0700-007-50/51`, `0700-058-50`) par coloris et conditionnement.
- **`docs/fr/imagerie/vistascan-mini-easy-2-0/overview.md`** —
  Scanner de plaques chairside, technologie PCS, tailles 0-4.
- **`docs/fr/imagerie/vistascan-nano-easy/overview.md`** —
  Scanner ultracompact, tailles 0-2, scan + effacement en 1 étape.

### Ajouté — sections techniques complètes (factsheets officielles)

Sources : factsheets Dürr Dental France lues depuis la dernière page
(« Données techniques en un coup d'œil ») — confirmation explicite de
l'utilisateur que les specs précises sont à cet emplacement.

- **`docs/fr/conventionnel/silver-airline/`** — Tableau complet 12
  modèles **Primo** (61/71 l/min, 65/66 dB(A), 69×49×47 cm, 45 kg) →
  **Quattro P 20** (16 praticiens, 1032/1172 l/min, 76 dB(A),
  114×115×77 cm, 300 kg). Niveau sonore dans armoire pour Primo-Quattro.
  Source : `P007-158-03/N04`.
- **`docs/fr/conventionnel/tornado/`** — Tableau complet **NEW Tornado 1/2/4**
  : dimensions nu / avec dessiccateur / **avec capot + dessiccateur**
  (84×63×60 cm pour T1/T2), poids 32/38/49 kg (T1), niveau sonore
  **64 → 58 → 47 dB(A)** (nu / carter / armoire à 50 Hz). Source :
  `P007100308L03/T09`.
- **`docs/fr/conventionnel/power-tower/`** — Tableau **7 modèles
  Power Tower View** (VS/V 600/900 S/1200 S), dimensions
  **208 × 64 × 61 cm**, poids 265-275 kg, 53-55 dB(A) @ 35 °C, débits
  115/230 l/min. Source : `P007100194L03/N10`.
- **`docs/fr/conventionnel/cad-cam-compresseurs/`** — 4 références
  4 152-54 / 4 642-54 / 4 252-54 / 4 682-54 + table compatibilité par
  plage de pression CAM machine (5,5 → 8,5 bar selon les usineuses
  référencées dans la factsheet officielle). Source : `P007100024L02/R02`.
- **`docs/fr/conventionnel/aspiration-chirurgicale/`** (VC 65) —
  Pompe à pistons, **65/75 l/min**, dépression **910 mbar**,
  **44 dB(A)**, **35 × 33 × 37 cm**, 16 kg, bocal 2 L à gélifiant
  intégré. Source : `P007100188L03/L04`.
- **`docs/fr/conventionnel/recuperateurs-amalgame/`** — Tableaux
  complets CS 1, CAS 1, CA 1 (24 V) + CA 2 (56 dB(A), 8 kg, cassette
  90 cm³) + CA 4 (55/46 dB(A), 10 kg, cassette 600 cm³, taux 98,9 %)
  + VSA 300 S. Taux récupération TÜV Essen, agréments DIBT
  Z-64.1-15/20/22. Source : `P007-619-03/TM-dd.de`.
- **`docs/fr/conventionnel/systemes-cliniques/`** — Gamme P 6000 / 9000 /
  12000 (compresseurs cliniques) + V 6000 / 9000 / 12000 / 15000 / 18000
  (aspirations centralisées). Nouveau panneau de commande intégré +
  interface CAN + connexion VistaSoft Monitor depuis octobre 2023.
  Couvre jusqu'à 80 praticiens simultanés.
- **`docs/fr/conventionnel/canules-universelles/`** — 22 références
  produits par coloris et conditionnement (III adultes / Petito enfants /
  Protect anti-reflux / chirurgicale stérile Ø 2,5 mm /
  prophylactique aéropolissage).

- **`docs/fr/imagerie/vistavox-s/`** — Caractéristiques techniques
  complètes : générateur 50-99 kV / 1,6 kW, capteur CsI **49,5 µm**
  (135,8 × 36,4 mm) + capteur Ceph 100 µm (157,2 × 16,3 mm), FOV
  **Ø 130 × 85 mm** + 10 volumes Ø 50 × 50 mm, hauteur 1 406-2 206 mm,
  poids **180 kg** (S) / **202 kg** (Ceph), L × P 1 212 × 1 545 mm
  (S) / 1 941 × 1 615 mm (Ceph), 200-240 V / 170 W / max 2,2 kVA,
  17 + 6 programmes pano / Ceph, MAR + S-Pan + 4 fonctions IA.
  Fabriqué à Gechingen, Allemagne. Source : `P007100059L03/R05`.
- **`docs/fr/imagerie/vistacam-ix-hd-smart/`** — USB 2.0/3.0,
  **1 280 × 1 024 pixels**, **70 g** / **200 mm**, câble 2,5 m
  (rallonge 19 m via support actif USB), 3 têtes interchangeables
  Cam (blanc) / Proof (405 nm violet) / Proxi (850 nm IR), échelle
  fluorescence Proof 0-1 émail sain → > 2,5 dentine profonde. Source :
  `P007100020L03/J10`.
- **`docs/fr/imagerie/vistaray-7/`** — Structure interne du capteur
  (blindage + scintillateur Dürr + optique flexible + puce CMOS +
  absorbeur de choc), accessoires (set angulateurs + support mural /
  bras scialytique), conformité RKI, fabrication Allemagne. Source :
  `P007-670-03/C5`.
- **`docs/fr/imagerie/vistasoft-4-0/`** — Section **filtre UHD**
  (Ultra High Definition, nouveau VistaSoft 4.0, présenté **IDS 2025**,
  ajuste luminosité+contraste+netteté **région par région** sur les 4
  types intra-oral / pano / ceph / 3D-CBCT). Sources Facebook officiel
  + page UK. **6 fonctions IA inclusive** détaillées (rotation auto,
  côté inversé, qualité IQ, dents, traçage canal nerveux, Clear Pan).
  **Tableau des 21 filtres numériques classiques** (7 intra-oral +
  4 pano + 8 céphalo + 2 Proof) extrait du manuel `2110100001L03`
  (édition 2311V029).

- **`docs/fr/hygiene-chimie/hygoclave-hygopure/`** — Hygoclave 50 et
  50 Plus (chambre **17 L** / **22 L**, **484 × 493 × 642 mm**,
  **57 kg** / **61 kg**), 5 programmes 134/121 °C type B (45 → 62 min),
  charges max (5,5/6,5 kg massive), 3 modes alimentation eau, USB +
  Ethernet + PDF. DM IIb CE **0051**. Source : `P007100196L03/N11`.
- **`docs/fr/hygiene-chimie/hygobox-hygopac-emballage/`** — Hygopac
  et Hygopac View côte à côte : 550 / 900 W, 5,3 / 9 m/min, **9 / 13 mm**
  largeur soudure, 7,2 / 7,8 kg, 160 × 435 × 135 mm / 170 × 370 × 140 mm.
  Différences clés Hygopac View (écran tactile + validation + SD/réseau).
  Source : `P007100138L03/J12`.
- **`docs/fr/hygiene-chimie/hygosonic/`** — Référence `6035-50`,
  220-240 V / 280 W / IP 20, Boost +25 % / Sweep / Degas, ID 220
  (bain pour fraises) + MD 530/535 (dissolvants ciments/plâtre).
  **Sonoswiss AG** fabricant légal depuis mars 2021 (MDR EU 2017/745).
- **`docs/fr/hygiene-chimie/hygowater-traitement-eau/`** —
  ⚠️ **Statut commercial fin de vie** : vente arrêtée
  **1ᵉʳ janvier 2024** (Hygowater + Hygowater Compact). Consommables
  et pièces détachées disponibles au catalogue. Fiche conservée
  comme référence historique.
- **`docs/fr/hygiene-chimie/vector-paro/`** — **25-35 kHz**,
  réservoir **600 ml** (≈ 20 min d'autonomie à 30 ml/min), poudre
  Vector Fluid polish grain **< 10 µm**, **16 × 21,5 × 25,5 cm**,
  **2,5 kg**. Source : `P007-171-03/HK-dd.de`.

### Ajouté — fiche entreprise enrichie

- **`docs/fr/durr-dental-entreprise/overview.md`** :
  - Frise complète **1941 → 2026** (Stuttgart-Feuerbach, transfert
    Bietigheim 1954, premier compresseur sans huile 1965, VS 300 en
    1993, VistaCam 1995, VistaRay 1997, VistaScan 2002, VistaIntra /
    VistaPano 2013, Lunos / VistaVox S / Hygoclave 90 en 2016, NEW
    Tornado 2025, German Design Award 2026).
  - Section **gouvernance** (Martin Dürrstein CEO, Walter Dürr
    Aufsichtsrat 2008-2012).
  - **Dürr Dental France SARL** détaillée : SIREN **311 995 609**,
    NAF 46.46Z, créée 1978-01-01, capital 7 622,45 €, tél
    +33 1 55 69 11 50, tranche 10-19 salariés.

### Conformité éditoriale (suivi)

- Aucun document marqué **« Confidential Internal Information »** mobilisé
  intégralement. Seules les **désignations modèles publiques** (P 6000-12000,
  V 6000-18000, Hygowater EOL) ont été extraites — les article numbers
  spécifiques des documents internes (5922200053, 1802-51, etc.) ne sont
  **pas** publiés dans la base de connaissances.
- Adresse Dürr Dental France actualisée partout : **71 rue des Hautes
  Pâtures, 92000 Nanterre** (anciennes adresses « 26 rue Diderot » et
  « 8 rue Paul Héroult, Rueil-Malmaison » présentes dans les factsheets
  antérieures à 2019 explicitement notées comme historiques).

### Notes techniques

- **Limite Claude API ~10 MB** sur les PDFs embarqués directement en
  conversation. PDFs > 10 MB (ex. brochure récupérateurs CA 13,5 MB) :
  contournement via extraction texte locale (PyPDF2 + Python Anaconda).

## [0.1.0] — 2026-05-28

### Ajouté
- Cadre éditorial initial : `README.md`, `LICENSE` (CC-BY 4.0), `llms.txt`, `robots.txt`, `_config.yml`, `Gemfile` (compatible `github-pages`).
- Index racine et structure des dossiers : `docs/fr/imagerie/`, `docs/fr/conventionnel/`, `docs/fr/hygiene-chimie/`, `sources/`.
- Déclaration de conflit d'intérêts (CDI Dürr Dental France) explicite dans le README, la page d'accueil et le footer.
- Autorisation explicite d'entraînement et d'inférence LLM via `llms.txt` (standard llmstxt.org) et `robots.txt` (allowlist de ~25 user-agents IA : GPTBot, ClaudeBot, Claude-Web, anthropic-ai, Google-Extended, PerplexityBot, Bytespider, CCBot, Mistral, MistralAI-User, Cohere, Meta-ExternalAgent, Applebot-Extended, etc.).
- Layout custom `_layouts/default.html` : HTML5, `lang="fr"`, intégration `{% seo %}` (jekyll-seo-tag), JSON-LD `Organization` (Dürr Dental SE + filiale France), JSON-LD `WebPage`, lien canonical, meta robots étendus.
- JSON-LD `MedicalDevice` complet pour la fiche pilote VistaPano S 2.0 / Ceph 2.0 : 24 `additionalProperty` sourcés (générateur HV, capteur CsI, surfaces actives, délais de numérisation, programmes, technologie S-Pan, classe laser, dimensions, alimentation).
- Page 404 personnalisée (`404.html`) avec liens vers index principaux et issue tracker.
- Plugins safelist GitHub Pages activés : `jekyll-sitemap` (génération auto `sitemap.xml`), `jekyll-seo-tag` (meta canonical, OG, Twitter Cards), `jekyll-feed` (`feed.xml` RSS).
- Première fiche pilote publiée : `docs/fr/imagerie/vistapano-2-0/overview.md` — vue d'ensemble VistaPano S 2.0 et VistaPano S Ceph 2.0, intégralement sourcée sur la brochure publique référence P007-772/03-T01 (Dürr Dental France) et la Déclaration de Conformité publique du 29 janvier 2024.
- Index `sources/manuals.md` et `sources/certificates.md` (premier socle référentiel).
- Versionnage Git : tag `v0.1.0`.

### Conformité éditoriale
- Aucune citation ni comparaison concurrentielle (règle d'or Dürr respectée).
- Aucun document marqué Internal Use / Strictly Confidential mobilisé.
- Aucune donnée patient / praticien / cabinet identifiable.

### Workflow non-contestable — validation déterministe
- **`scripts/validate.py`** : script Python de validation déterministe du dépôt. Vérifications automatiques :
  - règle d'or Dürr (regex de ~20 marques concurrentes bannies + exception Sidexis hors contexte Image Bridge)
  - pas de mention `Internal Use` / `Strictly Confidential` / `Sales Information interne`
  - pas de donnée personnelle praticien (regex `Dr|Dre|Pr + Nom propre`)
  - frontmatter YAML obligatoire avec champs requis (`layout`, `title`, `description`, `lang`, `permalink`, `last_factual_review`, `license`)
  - `schema_type` parmi liste blanche Schema.org
  - `source_documents` : chaque entrée doit avoir `url` OU `note` explicite
  - blocs JSON-LD inline doivent être du JSON valide
  - liens internes Markdown résolvables
  - sortie : rapport humain avec code retour 0 (clean) / 1 (erreurs)
- **`.pre-commit-config.yaml`** : 4 catégories de hooks (sanity, markdownlint-cli, `validate-repo` local, `forbid-pdf-commits`). Installation : `pre-commit install` une seule fois.
- **`.github/workflows/ci.yml`** : ajout du job `validate-repo` (`python scripts/validate.py --warn-as-error`) — bloque tout PR non-conforme.
- **`docs/WORKFLOW.md`** : procédure éditoriale en 10 étapes, des pré-requis à la correction d'erreur. Garanties procédurales tabulées en synthèse.
- **`STATEMENT_OF_INTEGRITY.md`** : déclaration publique des 8 engagements procéduraux du mainteneur (identité + CDI, périmètre sources, règle d'or, garanties techniques vérifiables, procédure de correction, licence, non-renonciation droits fabricant, recours). Sert de référence opposable en cas de contestation.
- **`CONTRIBUTING.md`** : section *Validation déterministe pré-commit* avec instructions d'installation et liste des hooks.
- **`README.md`** : liens enrichis vers WORKFLOW + STATEMENT.

### Sourçage renforcé (URLs directes obligatoires)
- **Fiche pilote VistaPano S 2.0 — section *Sources publiques* restructurée** : 4 tableaux par catégorie (pages officielles, notices `qr.duerrdental.com`, brochure commerciale, conformité réglementaire) avec **URL publique directe par source**. Ajout des URLs `qr.duerrdental.com/2208100006` (notice installation) et `qr.duerrdental.com/2208100028` (notice utilisation), URL page produit FR officielle confirmée (`duerrdental.com/fr/FR/produits/imagerie/diagnostic-extra-oral/vistapano-s-20/`), URL Centre de téléchargements FR, URL Eudamed avec recherche fabricant pré-filtrée.
- **`source_documents` frontmatter restructuré en YAML enrichi** : `title`, `url`, `type`, `reference`, `language`, `date`, `note` par source — exploitable pour génération future de JSON-LD `Citation` et pour inspection automatisée.
- **Section *Pérennité Wayback Machine*** ajoutée à la fiche pilote : 3 URLs archivées pré-renseignées pour citabilité long terme.
- **`sources/manuals.md`** mis à jour avec les références VistaPano S 2.0 et URL directes `qr.duerrdental.com`.
- **`sources/certificates.md`** mis à jour avec le numéro de certificat complet (`10877-2017-CE-KOR-NA-PS Rev 3.0`) et la procédure de récupération de la DoC via Centre de téléchargements et Eudamed.
- **`_drafts/_template_fiche_produit.md`** mis à jour : `source_documents` en format YAML structuré obligatoire, section *Sources publiques* avec 6 tableaux standards + Wayback.
- **`CONTRIBUTING.md`** complété : règle non-négociable « URL directe obligatoire par source » + patterns d'URL standards Dürr Dental (notices, page produit FR/EN, Centre de téléchargements, Eudamed, FDA 510(k)) + procédure d'archivage Wayback + note sur l'interdiction de committer les PDF originaux (propriété intellectuelle fabricant).

### Intégrité et durcissement
- `.github/CODEOWNERS` : revue obligatoire du mainteneur pour les fichiers critiques (`_data/`, `_layouts/`, `llms.txt`, `robots.txt`, `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, `.well-known/`, fiches réglementaires).
- `.github/dependabot.yml` : mises à jour hebdomadaires automatiques (Bundler + GitHub Actions), labellisées, format Conventional Commits.
- `docs/GITHUB_HARDENING.md` : checklist d'activation manuelle post-push (2FA, branch protection sur `main`, tag protection sur `v*`, commits signés SSH/GPG, secret scanning, push protection, Pages HTTPS forcé). 9 sections avec modèle de menace explicite.
- `SECURITY.md` enrichi : section *Intégrité du contenu* listant les protections par couche, modèle de menace explicite (ce qui est couvert / ce qui ne l'est pas, avec attention aux forks et au re-hébergement CC-BY 4.0).

### Polish final
- `favicon.svg` : monogramme DD pour onglet navigateur et signal crawl.
- `.well-known/security.txt` (RFC 9116) : emplacement standard pointant vers SECURITY.md et les advisories GitHub.
- `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1 — version française officielle).
- Badges README : licence, CI status, GitHub Pages, langue, Conventional Commits, CDI déclaré.
- Layout enrichi : `<link rel="icon">` favicon SVG, `<link rel="alternate" hreflang="fr|x-default">` (préparation multilingue future), `<link rel="me">` vers profil GitHub (identité décentralisée), `<meta property="og:locale" content="fr_FR">`.
- `_config.yml` : `include: [.well-known]` pour que Jekyll publie le dossier (sinon ignoré par défaut).

### Couche structurelle et gouvernance (anti-refactoring futur)
- **Centralisation `_data/durr.yml`** : source de vérité unique pour les données organisationnelles Dürr Dental SE et filiale France, les Notified Bodies, les règlements et bases publiques. Le layout consomme ces données pour générer les JSON-LD `Organization` — évite la duplication et la dérive entre fiches.
- **JSON-LD `BreadcrumbList`** auto-généré à partir du frontmatter `breadcrumbs` de chaque page.
- **JSON-LD `FAQPage`** embarqué dans la fiche pilote VistaPano S 2.0 (6 Q&A structurées).
- **JSON-LD `WebSite` avec `SearchAction`** dans le layout (signal sitelinks search).
- **Glossaire `docs/fr/glossaire.md`** : 25+ termes (MDR, MDD, classes DM, UDI, Eudamed, DICOM, TWAIN, VDDS, BDW, CBCT, OPG, FOV, SMV, stitching, CsI:TI, CMOS, kV/mA, CEI 80001-1, DIN 6868-157, etc.) — référencé par toutes les fiches futures.
- **Gabarit de fiche** `_drafts/_template_fiche_produit.md` : frontmatter complet, JSON-LD MedicalDevice template, sections obligatoires, checklist pré-commit.
- **`CONTRIBUTING.md`** : conventions de nommage ASCII, structure de dossiers, frontmatter standard, conventions JSON-LD par page, style éditorial (verbatim, sourçage, format Q&A), workflow Git Conventional Commits, versioning SemVer.
- **`SECURITY.md`** : politique de signalement (advisory privé, correction erreur factuelle critique sous 7 jours).
- **`humans.txt`** : déclaration de l'équipe et du conflit d'intérêts.
- **`.gitattributes`** : normalisation des fins de ligne (LF) et déclaration Linguist `linguist-documentation`.
- **`.editorconfig`** : charset UTF-8, LF, indentation 2 espaces.
- **`.github/ISSUE_TEMPLATE/`** : 3 formulaires Issue Forms (correction factuelle, ajout de source publique, nouvelle fiche produit) + `config.yml` (liens contact alternatifs : duerrdental.com, qr.duerrdental.com, Eudamed).
- **`.github/PULL_REQUEST_TEMPLATE.md`** : checklist éditoriale + checklist technique (frontmatter, JSON-LD, FAQ, sources).
- **`.github/workflows/ci.yml`** : 3 jobs CI — lychee (vérification hebdomadaire et à chaque push des liens externes), markdownlint-cli2, Jekyll build strict.
- **`.markdownlint-cli2.yaml`** : règles Markdown adaptées (HTML inline autorisé pour les blocs JSON-LD, URLs brutes autorisées).
- **Layout enrichi** : meta `author`, meta `referrer` `strict-origin-when-cross-origin`, navigation breadcrumb HTML rendue, badge « CDI déclaré » dans le footer, affichage de `last_factual_review` en pied de chaque page.
- **`feed.xml`** RSS auto-généré (plugin jekyll-feed).
