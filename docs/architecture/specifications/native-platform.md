# Spécification — Plateforme native

## 0. Statut, portée, marqueurs

**Proposée le 2 janvier 2027, soumise à validation.** Une fois validée, elle est normative pour la Plateforme native. Elle ne modifie aucune ADR : en cas de divergence, les documents fondateurs et les ADR adoptées priment.

Elle est l'emplacement de référence de la séparation adaptateur / Backend (G1), de l'assemblage A′ et du déroulement d'une progression côté Plateforme. Elle **renvoie** aux ADR pour la composition de la représentation de frame, sa durée de vie, sa lecture et sa politique de réception, sans les redéfinir. Les renvois aux addenda du 2 janvier 2027 supposent leur adoption.

Elle ne fixe ni signature, ni type concret, ni bibliothèque, ni nom de crate.

| Marqueur | Sens |
|---|---|
| **[ADR]** | règle portée par une ADR ; renvoi |
| **[Arb]** | arbitrage retenu, porté ici |
| **[Csq]** | conséquence nécessaire d'une règle **[ADR]** ou **[Arb]** |
| **[Prop]** | proposition d'implémentation, non normative |
| **[Ouvert]** | non décidé (§ 8) |

Arbitrages d'origine : G1 et A′ (25 novembre 2026, `notes/native-platform-architecture-investigation.md`) ; Q1 à Q4 (1er janvier 2027, `notes/frame-arbitration-file.md`). Ces notes restent non normatives.

## 1. Vocabulaire

| Terme | Définition |
|---|---|
| **Assemblage** | Code qui instancie et raccorde les éléments, une fois, avant la boucle. Une partie nomme les types du jeu et réside dans l'Application (ADR-S02, point 5 et addendum). |
| **Adaptateur natif** | Partie de la Plateforme qui relie la bibliothèque de fenêtrage au Shell : il tient le rôle de pilote événementiel (ADR-S02, point 3). |
| **Backend graphique** | Infrastructure qui reçoit la représentation de frame, la convertit en état retenu et présente cet état (ADR-R03). |
| **Réception**, **présentation** | ADR-R03, point 3, addendum du 28 novembre 2026. |
| **État retenu** | Données propres au Backend, issues de la dernière réception, suffisantes pour présenter sans accès au `World`. |
| **Opération de remise** | Opération d'assemblage, fournie par l'Application, qui lit la `Frame` et la passe au Backend. |

## 2. Responsabilités

| Acteur | Responsabilités | Ne connaît pas |
|---|---|---|
| **Modèle ECS** | Produit les contributions et compose l'unique `Frame` (ADR-S01, point 3, addendum ; ADR-R02, point 3) **[ADR]** | Shell, adaptateur, Backend |
| **Application** | Systèmes, contrats, capacités, paramètres de politique temporelle (q, K, M) ; construction de ce qui nomme les types du jeu, dont la fermeture d'infrastructure et l'opération de remise **[Arb]** | — |
| **Adaptateur natif** (rôle Shell) | Assemblage de la Plateforme, événements natifs, demande de progression, attente, arrêt, décision de réception, appel de la présentation **[Arb]** | Types du jeu et du modèle ; intérieur d'une itération (ADR-S02, point 11) ; interprétation métier des signaux (ADR-S01, point 2) |
| **Cœur du Shell** | Itération, progression, politique temporelle (ADR-S02, ADR-S04) **[ADR]** | Fenêtrage, graphique |
| **Backend graphique** | Ressources graphiques, réception, état retenu, présentation **[Arb]** | Fenêtrage événementiel, Shell, `World`, Scheduler, `ProgressState` |

## 3. Ownership et frontières

### 3.1 G1 — adaptateur et Backend physiquement séparés **[Arb]**

L'adaptateur natif et le Backend graphique sont deux unités de compilation distinctes.

| Dépendance de production | Règle | Marqueur |
|---|---|---|
| Adaptateur → Shell, bibliothèque de fenêtrage, Backend | autorisée | **[Arb]** |
| Backend → représentation de frame (`verbum-render`), API graphique | autorisée | **[Arb]** |
| Backend → adaptateur, Shell, bibliothèque de fenêtrage, `ecs`, `schedule` | interdite | **[Arb]**, **[Csq]** d'ADR-R03, point 1 |
| `verbum-render`, noyau → adaptateur ou Backend | interdite | **[ADR]** ADR-000, point 3 |

Le moyen par lequel le Backend obtient une cible de présentation sans dépendre de la bibliothèque de fenêtrage est **[Ouvert]**. G1 n'implique ni trait générique de Backend, ni substituabilité du couple.

### 3.2 A′ — assemblage **[Arb]**

| Élément | Construit par | Détention, cycle de vie ou prise en charge ensuite |
|---|---|---|
| Systèmes, Scheduler, `World` | Application | accessibles à la fermeture d'infrastructure ; `World` aussi à l'opération de remise |
| Fermeture d'infrastructure (itération) | Application | le `Progressor` |
| Opération de remise | Application | l'adaptateur |
| Valeurs de politique temporelle (q, K, M) | Application (provenance de q : ADR-S04, point 2) | le `Progressor`, via la politique |
| Horloge, demande d'arrêt, boîte de réception, `Progressor` | adaptateur | l'adaptateur (`Progressor` : ADR-S02, point 10) |
| Fenêtre | adaptateur | cycle de vie : l'adaptateur ; détention : O-12 |
| Backend | adaptateur | l'adaptateur |
| Ressources graphiques et état retenu | Backend | Backend |

**Fenêtre.** Trois notions sont distinctes :

| Notion | Contenu | Marqueur |
|---|---|---|
| Responsabilité | L'adaptateur crée la fenêtre et en gouverne le cycle de vie | **[Arb]** A′ |
| Validité | La cible de présentation que le Backend utilise reste valide tant que sa surface existe | **[Csq]** |
| Mécanisme | Transmission de la cible, partage ou non de la propriété (par exemple `Arc<Window>`) | **[Ouvert]** O-12 |

La responsabilité de l'adaptateur n'impose ni propriété exclusive ni propriété partagée au sens du langage.

*Provenance.* L'arbitrage A′ du 25 novembre confiait déjà à l'adaptateur la construction de la fenêtre et son cycle de vie (`notes/native-platform-architecture-investigation.md`, § 3.11). L'investigation du 1er décembre (`notes/native-platform-investigation.md`, D3 et § 5.6) avait conservé ce point ouvert, sans révoquer l'arbitrage. La présente spécification retient explicitement l'arbitrage antérieur.

- Le Shell reste le point logique unique de composition de la Plateforme. Le code d'assemblage résidant dans l'Application n'en crée pas un second **[ADR]** (ADR-S01, point 7 ; ADR-S02, addendum).
- La fermeture d'infrastructure et l'opération de remise accèdent au même `World`. Le mécanisme de partage appartient à l'assemblage et n'entre ni dans l'API du Shell, ni dans celle du Scheduler, ni dans le noyau **[Arb]**.
- **[Prop]** `Rc<RefCell<World>>` sur un seul fil : faisabilité vérifiée sur les crates réels (`notes/frame-arbitration-file.md`, § 3, hors fenêtre et GPU). Il n'est pas un contrat.

### 3.3 Données

- Le Backend ne détient aucune référence vers le `World` ni vers la `Frame` après le retour de la réception **[ADR]** (ADR-R03, addendum du 2 janvier 2027).
- Les données du modèle et l'état retenu sont disjoints : modifier ou détruire le premier n'affecte pas le second **[Csq]**.
- Aucune donnée ne retourne du Backend vers le `World` (ADR-R03, point 5) **[ADR]**.

## 4. Déroulement d'une progression

Le chemin décrit est celui du pilote événementiel. `run_blocking` est hors périmètre (§ 8).

1. L'adaptateur demande la progression après le traitement du lot courant de signaux, avant l'attente (ADR-S02, point 8) **[ADR]**.
2. Le Shell exécute 0..K itérations ; chacune publie son lot, exécute le modèle et, dans celui-ci, compose la `Frame` (ADR-S02, point 2 ; ADR-S04, point 4) **[ADR]**.
3. `progress()` rend `Progress` : itérations, réveil, état. Aucune `Frame` n'est transportée par `run_tick`, l'itération ou `Progress` **[ADR]** (ADR-000, point 3, addendum du 2 janvier 2027).
4. L'adaptateur évalue la réception sur `state` et `iterations` selon **ADR-R03, addendum du 2 janvier 2027**, seule table de référence.
5. Si la réception est due, il invoque une fois l'opération de remise : emprunt de lecture du `World`, lecture de la Ressource `Frame`, réception synchrone, fin de l'emprunt.
6. L'adaptateur traite le réveil (ADR-S02, point 6) ou l'état terminal.

L'ordre entre la demande de présentation (§ 5) et la programmation de l'attente n'est pas fixé.

**Obligations d'assemblage**

- Aucun emprunt du `World`, partagé ou exclusif, ne subsiste quand une itération peut s'exécuter **[Arb]**.
- La remise n'est invoquée ni depuis un système, ni depuis la fermeture d'infrastructure, ni pendant une itération **[Csq]** (ADR-R03, addendum du 28 novembre 2026).
- La remise ne retourne aucune donnée au modèle **[ADR]**.

## 5. Réception et présentation

- La réception actualise l'état retenu ; la présentation exécute cet état. Une présentation ne requiert ni réception, ni progression, ni accès au `World` **[Csq]** (ADR-R03, addenda).
- Un même état retenu peut être présenté plusieurs fois, par exemple sur une demande de redessin de l'OS **[ADR]**. Aucune cadence n'en découle.
- Une demande de redessin traitée avant la progression du même lot présente l'état antérieur (ADR-S02, point 8) **[ADR]**. Le déclencheur de présentation est **[Ouvert]**.
- **[Prop]** Demander un redessin après chaque réception.

## 6. Cycle de vie et états terminaux

- La réception selon l'état est fixée par ADR-R03. Aucune réception sans itération.
- Une demande d'arrêt de la Plateforme, dont la fermeture de la fenêtre, passe par le moyen fourni au Shell et est observée avant la coupure suivante (ADR-S02, point 7) **[ADR]**. Sa latence dépend de l'échéancier : une progression où rien n'est dû ne consulte pas la demande.
- Sur `Stopped` avec `iterations > 0`, la réception due a lieu **avant** que l'adaptateur mette fin à la boucle de plateforme **[Csq]**. Elle ne garantit aucune présentation avant l'arrêt **[ADR]**.
- Sur `Failed`, aucune réception. La cause se retire une fois du `Progressor` ; sa propagation est **[Ouvert]**. Le Backend conserve son dernier état reçu avec succès, s'il en existe un ; le présenter encore avant la sortie est **[Ouvert]**.
- Après un état terminal, toute progression rend zéro itération (ADR-S02, point 4) : aucune nouvelle réception **[Csq]**.

## 7. Invariants de coût et frontières technologiques

### 7.1 Mémoire et CPU

Modèle de coût structurel, déduit des types et des contrats ; aucune mesure.

- La remise passe une référence : aucune copie de `Frame<CAP>` (`20 × CAP` octets pour le tableau des contributions, plus le champ `usize` de longueur et l'éventuel remplissage, qui dépendent de la cible et du layout Rust) n'est requise pour franchir la frontière **[Csq]**.
- Au plus une réception, donc au plus une conversion vers l'état retenu, par progression **[ADR]**.
- Le code Verbum de la remise, de la réception et de la présentation appartient au chemin chaud (*hot path* : code répété à chaque frame) : aucune allocation, par contrat et revue (ADR-000, points 1 et 3) **[Csq]**. La capacité de l'état retenu est fixée avant la boucle et suffit à toute `Frame<CAP>` valide.
- Le périmètre des allocations internes de l'API graphique est **[Ouvert]**.

### 7.2 Indépendance technologique

- Les règles de cette spécification ne nomment aucun type d'une bibliothèque de fenêtrage ou graphique. Le choix des bibliothèques est une décision d'implémentation (ADR-R03, point 4) ; `notes/technology-selection-note.md` le documente sans valeur normative.
- Les points d'accroche, la conversion des échéances, la création de surface et l'initialisation asynchrone sont des mécanismes d'implémentation. Ils respectent les §§ 2 à 7.1.

### 7.3 Vérifications attendues d'une implémentation

| Propriété | Moyen |
|---|---|
| Aucune réception sans itération ; au plus une par progression ; aucune sur `Failed` | test sans fenêtre, horloge substituée |
| Réception due sur `Stopped` avant la sortie | test du pilote |
| Backend sans dépendance interdite (§ 3.1) | graphe Cargo |
| Aucun emprunt vivant à l'entrée de `progress()` | test et revue |
| Faisabilité d'un assemblage A′ générique sous Rust 1.100.1 | prototype externe utilisant les vraies crates ; preuve non normative ci-dessous |

**Démonstration de faisabilité A′ — 2 janvier 2027 (constat non normatif).**

Un prototype temporaire, hors du workspace et non intégré au dépôt, a été compilé et exécuté avec les quatre crates réelles par dépendances de chemin : `verbum-ecs`, `verbum-schedule`, `verbum-render` et `verbum-shell`. L'exécution a utilisé `rustc 1.100.1` et `cargo 1.100.1`. Le résultat a ensuite été reproduit localement avec `cargo +1.100.1 test`.

Le prototype établit les trois points suivants :

- **Assemblage générique.** `NativeAdapter<Ev, E, C, S, I, P, B>` possède le `Progressor`, l'opération de remise `P` et le Backend. L'adaptateur construit l'`Inbox`, le signal d'arrêt et le Backend de test ; le dispatch est statique.
- **Franchissement F2.** L'Application fournit `I` et `P`. `I` publie les événements et exécute le Scheduler. `P` accède au même `World`, lit la Resource `Frame` après le retour de `progress()` et la remet synchroniquement par référence au Backend. L'adaptateur ne nomme ni `World` ni `Frame`.
- **Politique Q4 et durée des emprunts.** Dix tests d'intégration et deux tests de documentation passent. Les cas couvrent les cinq lignes de Q4, les échecs d'infrastructure et de temps après des itérations achevées, la conservation de l'état précédemment reçu, ainsi que 1 000 cycles successifs sans emprunt du `World` survivant à `step()`. Un test négatif confirme qu'un emprunt maintenu à travers une progression provoque bien un conflit.

Cette preuve ne ferme pas les points suivants :

- Le prototype est une seule crate Cargo : il vérifie la séparation des dépendances au niveau des modules, mais ne démontre pas une séparation G1 imposée par des unités de compilation distinctes.
- Le Backend de test est construit via `B: Default`. Cela prouve la composition générique, pas le constructeur d'un Backend graphique nécessitant une fenêtre, une surface ou une initialisation asynchrone.
- Le type concret de `P` est spécialisé pour `HeadlessBackend<CAP>` dans le code d'assemblage. Ce choix est compatible avec la construction de `P` par l'Application, mais la composition de production entre cette opération et le Backend construit par l'adaptateur reste à préciser dans O-12.
- Les tests injectent une horloge via `with_clock`. Le constructeur `new()` utilisant `MonotonicClock` est vérifié par le typage, mais n'a pas été exécuté.
- Le prototype ne couvre ni fenêtre, ni `winit`, ni `wgpu`, ni présentation graphique réelle ; il ne constitue pas une mesure globale d'absence d'allocation et ne démontre aucune propriété multithread.

Cette démonstration valide la faisabilité de l'assemblage A′ et des contrats de remise exercés. Elle n'adopte pas la présente spécification, ne stabilise aucune signature et ne vaut pas preuve de l'intégration native complète.

## 8. Points ouverts

Aucune règle de ce document ne les tranche. Les orientations antérieures citées par les notes ne sont pas normatives.

| Id | Point | Dépend de / conditionne |
|---|---|---|
| O-1 | État du Backend avant la première réception ; origine d'une couleur de fond | § 5 ; première image |
| O-2 | Déclencheur de présentation ; cadence ; mode de présentation | §§ 4 et 5 |
| O-3 | Politique d'arrêt : présenter ou non après `Stopped` ; conduite de présentation sur `Failed` | § 6 ; cycle de vie |
| O-4 | Ordre de création fenêtre, Backend, première progression ; risque de progression avant l'existence du Backend | O-5 |
| O-5 | Cycle de vie de la fenêtre et des ressources graphiques : redimensionnement, taille nulle, états de surface, suspension, reprise, perte du périphérique, recréation, ordre de destruction. Texte porteur non désigné (ADR-S05 éventuelle ou cette spécification) | § 3.2 |
| O-6 | Exécuteur de l'initialisation graphique asynchrone | O-4 |
| O-7 | Erreurs natives et graphiques : échec de réception ou de présentation, classement, récupération, canal vers le Shell, résultat rendu à `main` | O-3, O-5 |
| O-8 | Conduite si l'emplacement `Frame` est vide alors qu'une réception est due | § 4 |
| O-9 | Lecture d'ADR-S01, point 4 (GPU « au sens pilote » dans le Shell) face au Backend séparé. G1 n'est pas en cause | § 3.1 |
| O-10 | Portée d'ADR-R03, point 1 (« exclusivement ») face aux signaux de contrôle, dont le redimensionnement | O-5 |
| O-11 | Sémantique d'une `Contribution` : unités, origine, couleur, recouvrement (l'ordre d'émission n'est pas contractuel) | critères d'acceptation visuels |
| O-12 | Mécanismes d'ownership, signatures, transmission de la cible de présentation ; articulation de l'opération de remise construite par l'Application avec le Backend construit par l'adaptateur | § 3 ; § 7.3 |
| O-13 | Noms et emplacements des crates ; crate Application | ADR-W01 |
| O-14 | Type d'événement, capacité de la boîte, accès des déposants à la poignée de dépôt | ADR-S03 |
| O-15 | Valeurs de q, K, M et des capacités ; provenance de q sans paquet | ADR-S04 |
| O-16 | Conversion d'une échéance non représentable (addition vérifiée en échec) | adaptateur |
| O-17 | Raccordement de `run_blocking` : il consomme le `Progressor` et ne restitue pas `Progress` à l'appelant | contrat distinct si nécessaire |
