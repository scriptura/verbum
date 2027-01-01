# Verbum — Plateforme native : investigation

Nov 28, 2026 · @Olivier C

**Statut : dossier d'investigation, non normatif. Révision ciblée du 1er décembre 2026** (accès à la `Frame`, ADR-005, provenance des arbitrages du 25 novembre, corrections de précision). Référence de code : commit `73b6361`.

## 1. Synthèse architecturale

**Le graphe d'exécution est implémenté jusqu'au compte rendu de progression ; tout ce qui suit (adaptateur de fenêtrage, réception, présentation, Application) est absent du code, et la spécification de la Plateforme bute sur des arbitrages que les ADR laissent explicitement ouverts.**

| Zone | État | Preuve principale |
| --- | --- | --- |
| Boîte de réception, cœur d'itération, politique temporelle, pilote bloquant | Implémenté | `verbum-shell` : `inbox.rs`, `shell.rs`, `progressor.rs`, `driver.rs` |
| Exécution ECS d'un tick | Implémenté | `verbum-schedule` : `Scheduler::run_tick` |
| Types de représentation de frame | Implémenté ; les systèmes de vidage et de composition n'existent que dans les tests et exemples | `verbum-render`, `examples/headless_frame.rs` |
| Pilote événementiel | Adopté (ADR-S02) ; présent seulement comme harnais de test | `tests/temporal_drivers.rs` |
| Réception après progression, présentation | Adopté (ADR-R03, addendum) ; non implémenté | aucun code ne lit la `Frame` après `progress()` |
| Fenêtre, GPU, crates de Plateforme | Non implémenté | aucun `winit` ni `wgpu` dans `Cargo.lock` |

**Invariants qui contraignent toute solution**

- Une seule définition de l'itération : arrêt, coupure de la boîte, publication et invocation, comptage (ADR-S02 pt 2).
- Le Shell seul décide de l'échéance ; l'adaptateur ne fournit ni temps ni politique (ADR-S02 pts 5 et 13 ; ADR-S04).
- Réception au plus une fois par progression, après elle, hors itération ; aucune réception sans itération (ADR-R03, addendum).
- Aucune allocation dans `world.execute()` ; hors noyau, le chemin chaud (hot path : code répété à chaque frame) reste soumis à l'invariant par contrat et revue (ADR-000 pts 1 et 3).
- Direction des dépendances (ADR-W01 pt 3) : l'Application peut dépendre d'Engine et d'Extensions ; une Extension peut dépendre d'Engine (et d'une autre Extension, sans cycle) ; Engine ne dépend ni d'une Extension ni de l'Application.

**Points à traiter pour le premier chemin vertical** (de la fenêtre au pixel ; nature de chacun en section 7.4)

1. Production et franchissement de la `Frame` : ADR-000 exige l'arbitrage avant l'intégration du Shell et du Renderer.
2. Frontière physique entre adaptateur et Backend, et lecture d'ADR-S01 pt 4 (confinement des dépendances de plateforme).
3. Contrats du Backend : état initial, publication après arrêt ou erreur, déclencheur de présentation, erreurs fatales.
4. Sémantique minimale d'une `Contribution` : unités, origine, espace colorimétrique, ordre.

**Contrainte d'accès constatée, conditionnelle à l'assemblage** : `Progressor` possède la fermeture d'infrastructure et n'expose aucun accesseur. Si cette fermeture capture le `World` par emprunt exclusif, le code extérieur ne peut pas le relire entre deux progressions du même `Progressor` ; il le peut après la dernière utilisation de celui-ci. Les autres modes de capture donnent d'autres résultats (section 2.4).

## 2. Graphe d'exécution

**Seule la branche progression → itération → tick est un appel réel ; les arêtes en pointillés décrivent des obligations adoptées ou des points ouverts.**

| Marque | Sens | Tracé |
| --- | --- | --- |
| **\[I\]** | Implémenté et lu dans le code | contour vert continu, flèche pleine |
| **\[A\]** | Décision adoptée, non implémentée | contour bleu en tirets, flèche pointillée |
| **\[O\]** | Orientation non normative | contour brun en points |
| **\[?\]** | Point ouvert | contour rouge épais |

### 2.1 Graphe de contrôle

```mermaid
flowchart TD
  MAIN["[A] Démarrage et propriété du processus<br/>rôle Shell, S01 pt 1"]:::adopt
  INIT["[?] Création fenêtre et GPU<br/>moment, forme, erreurs"]:::open
  PLT["[A] Boucle de plateforme<br/>distribue les signaux, S02 pt 1"]:::adopt
  ADP["[A] Pilote événementiel<br/>adaptateur, S02 pts 3 et 8"]:::adopt
  PROG["[I] Progressor::progress"]:::impl
  CORE["[I] iterate<br/>arrêt, coupure, invocation"]:::impl
  INFRA["[I] fermeture d'infrastructure<br/>assemblée dans les exemples"]:::impl
  SCH["[I] Scheduler::run_tick"]:::impl
  REP["[I] compte rendu Progress<br/>iterations, wake, state"]:::impl
  RCV["[A] Réception Backend<br/>au plus 1 par progression"]:::adopt
  TRIG["[?] Déclencheur de présentation"]:::open
  PRS["[A] Présentation de l'état retenu"]:::adopt
  WAIT["[A] Attente jusqu'à l'échéance"]:::adopt
  END_["[?] Sortie de boucle et résultat rendu à main"]:::open
  BLK["[I] run_blocking<br/>pilote bloquant"]:::impl
  LOOP["[I] run_loop<br/>boucle historique hors S04"]:::impl

  MAIN -.->|"A : crée les infrastructures"| INIT
  MAIN -.->|"A : possède le cycle de vie"| PLT
  PLT -.->|"A : callbacks"| ADP
  ADP -.->|"A : après le lot de signaux"| PROG
  BLK -->|"I : appelle"| PROG
  PROG -->|"I : 0 à K fois"| CORE
  LOOP -->|"I : en boucle"| CORE
  CORE -->|"I : 1 appel"| INFRA
  INFRA -->|"I : exemples"| SCH
  PROG -->|"I : retourne"| REP
  REP -.->|"A : jamais sans itération"| RCV
  REP -.->|"A : wake"| WAIT
  WAIT -.->|"A : rappel"| PLT
  RCV -.->|"?"| TRIG
  TRIG -.->|"?"| PRS
  REP -.->|"A : Stopped ou Failed"| END_
  classDef impl stroke:#2e7d32,stroke-width:2px
  classDef adopt stroke:#1565c0,stroke-width:2px,stroke-dasharray:8 4
  classDef orient stroke:#8d6e63,stroke-width:2px,stroke-dasharray:2 3
  classDef open stroke:#c62828,stroke-width:4px
```

### 2.2 Graphe de données

```mermaid
flowchart TD
  SIG["[A] Signaux OS"]:::adopt
  TR["[A] Traduction sans interprétation<br/>S03 pt 1"]:::adopt
  DEP["[I] DepositHandle::push"]:::impl
  BOX["[I] Inbox<br/>capacité fixe, Arc Mutex"]:::impl
  LOT["[I] lot de la coupure"]:::impl
  RES["[I] Ressource porteuse du lot<br/>exemples"]:::impl
  SYS["[I] systèmes ECS"]:::impl
  ACC["[I] Contributions CAP<br/>Ressource transitoire"]:::impl
  CMP["[I] composition<br/>système d'exemple"]:::impl
  FR["[I] Frame CAP<br/>Ressource du World"]:::impl
  XING["[?] Forme du franchissement<br/>ADR-000 pt 3"]:::open
  RET["[A] État retenu du Backend"]:::adopt
  SURF["[O] Surface graphique<br/>wgpu"]:::orient
  CLK["[I] MonotonicClock"]:::impl
  POL["[I] TemporalPolicy q K M"]:::impl
  PROG["[I] Progressor<br/>échéance, état, erreur"]:::impl
  ADP["[A] Adaptateur"]:::adopt

  SIG -.-> TR
  TR -.-> DEP
  DEP --> BOX
  BOX --> LOT
  LOT --> RES
  RES --> SYS
  SYS --> ACC
  ACC --> CMP
  CMP --> FR
  FR -.-> XING
  XING -.-> RET
  RET -.-> SURF
  CLK --> PROG
  POL --> PROG
  PROG -.->|"A : Progress"| ADP
  classDef impl stroke:#2e7d32,stroke-width:2px
  classDef adopt stroke:#1565c0,stroke-width:2px,stroke-dasharray:8 4
  classDef orient stroke:#8d6e63,stroke-width:2px,stroke-dasharray:2 3
  classDef open stroke:#c62828,stroke-width:4px
```

### 2.3 Quatre unités d'exécution à ne pas confondre

| Unité | Déclencheur | Cardinalité | Source |
| --- | --- | --- | --- |
| Callback de plateforme | OS ou bibliothèque | libre ; un dépôt ne déclenche pas d'itération | S02 pts 1 et 8 |
| Progression (demande non bloquante d'exécuter ce qui est dû) | pilote | 0 à K itérations | S02 pt 4 ; S04 pt 4 |
| Itération (un tick logique) | cœur `iterate` | 1 coupure, 1 invocation | S02 pt 2 |
| Présentation (exécution graphique de l'état retenu) | non décidé | répétable pour un état déjà reçu ; ni cadence ni cardinalité fixées ; état avant la première réception ouvert | R03, addendum |

### 2.4 Circulation de la `Frame`

Trois questions distinctes. Les ADR fixent des éléments de la première et de la troisième ; aucune forme de franchissement n'est choisie.

| Question | Décidé | Implémenté | Ouvert |
| --- | --- | --- | --- |
| **Production** : qui compose, où | Un système unique dans le modèle (R02 pt 3) | `Frame::compose` appelé par un système `Compose` défini dans l'exemple ; `verbum-render` ne fournit aucun système ni objet Renderer | Relation avec `renderer.compose()` (S01 pt 3) |
| **Récupération et franchissement** | Contrainte seule : les données franchissant la frontière ne portent ni propriété partagée ni référence à un type de la Plateforme (ADR-000 pt 3) | Exemple : lecture de la Ressource après `run_tick`, à chaque itération (`headless_frame.rs`, l. 355-361) | Retour de `execute`, lecture de Ressource ou appel distinct : aucune forme retenue ni écartée (addendum d'ADR-000) |
| **Côté Backend** : réception et présentation | Réception après la progression, au plus une fois ; présentation répétable (R03, addendum) | Rien ; `RecordingBackend::present` est un instrument de test appelé à chaque itération | Appelant après progression, état initial, règle sur arrêt ou erreur, déclencheur |

Conséquences CPU et mémoire, à verser à l'arbitrage :

- `Frame<CAP>` est un bloc inline d'environ 20×CAP + 8 octets, composé par copie ; `Contributions::clear` réécrit tout le tableau.
- Composition dans le modèle : si le système de composition s'exécute à chaque tick, une progression de N itérations l'**invoque** N fois ; la réception reste d'au plus une par progression. Le nombre de représentations matérialisées n'en découle pas : dans le code lu, la `Frame` occupe un emplacement de Ressource, réécrit à chaque composition ; les copies temporaires dépendent du compilateur (non mesurées). Aucune allocation n'en découle dans ces types (`no_std` sans `alloc`).
- Composition hors `execute` : une invocation par progression serait possible, mais le code sort du noyau et l'absence d'allocation y repose sur contrat et revue (ADR-000 pt 3).

#### Accès à la `Frame` après `progress()`

**Faits lus** (`progressor.rs`, `driver.rs`) :

- `Progressor<Ev: Copy, E, C, S, I>` : tous les champs sont privés, dont `infrastructure: I` (l. 106-116). Aucun accesseur vers `I`.
- `Progressor::new(policy, clock, stop, inbox, infrastructure)` reçoit `I` par valeur (l. 128-134), avec la borne `I: FnMut(&[Ev]) -> Result<(), E>` et sans borne `'static`. `progress(&mut self)` ne rend que `Progress`.
- Aucun assemblage du dépôt ne construit un `Progressor` dont la fermeture capture un `World` : les appels à `Progressor::new` se trouvent dans la documentation de `driver.rs`, un test unitaire et les tests `temporal_*`. L'exemple `headless_frame.rs` capture le `World` par emprunt exclusif, mais sous `run_loop`. La capture dans un futur assemblage n'est donc pas un fait.
- S02 pt 10 décrit l'état du Shell comme comprenant « infrastructure (et le `World` qu'elle possède) » et laisse sa représentation non décidée.

**Durée de l'emprunt.** Pour une capture `&mut World`, l'emprunt dure de la création de la fermeture jusqu'à la dernière utilisation du `Progressor` qui la détient (les emprunts Rust s'arrêtent à la dernière utilisation, et non nécessairement à la fin du bloc).

**Contrôle de compilation** (rustc 1.97.0, crate temporaire hors dépôt ; `World<1, (), u32>`, fermeture qui mute les Ressources) :

| Cas | Résultat |
| --- | --- |
| `I` capture `&mut World` ; lecture entre deux `progress()` | refusé, E0502 |
| même capture ; lecture après la dernière utilisation du `Progressor`, encore dans la portée | accepté |
| même capture ; lecture après `drop` du `Progressor` | accepté |
| accès externe au champ `infrastructure` | refusé, E0616 |
| `World` déplacé dans `I` (`move`) ; lecture extérieure | refusé, E0382 |
| `run_blocking`, `I` capture `&mut World` ; lecture dans `wait_until` | refusé, E0502 |
| `run_blocking`, même capture ; lecture après son retour | accepté |

**Prouvé** pour ces formes : les résultats ci-dessus ; le code de `I` lui-même accède au `World`, mais à chaque itération, sans signal de dernière itération. **Conditionnel** : tout autre mode d'accès (propriété partagée, mutabilité intérieure, restitution par un autre canal) dépend d'un assemblage qui n'existe pas dans le dépôt ; ce dossier n'en évalue ni n'en retient aucun.

**Deux points d'intégration distincts.**

- **Pilote événementiel** : l'appelant récupère `Progress` au retour de `progress()` et reprend la main avant l'appel suivant. Un point d'insertion existe donc dans son code ; l'accès au `World` y dépend de la capture.
- **`run_blocking`** : il consomme le `Progressor` et ne rend la main qu'à l'état terminal. Seul point intermédiaire injecté : `wait_until(Deadline)`, appelé après toute progression `Running`, même sans itération, jamais après `Stopped` ou `Failed` ; il ne reçoit ni le nombre d'itérations ni la `Frame` (l. 60-94). Y placer une réception conforme **peut** nécessiter un point d'accroche spécifique ; cela dépend de ce que l'assemblage lui rend observable.

#### Apport d'ADR-005 (Ressources)

| Point | Contenu | Portée ici |
| --- | --- | --- |
| 1 | Une Ressource a une cardinalité de 1 par `World`, sous clé unique | un seul état adressable par type de Ressource |
| 2 et 3 | Les **systèmes** y accèdent par l'interface déclarative, avec les mêmes dépendances que pour les composants | ne régit pas le code d'assemblage |
| 4 | Durée de vie persistante ou transitoire ; une donnée transitoire a une durée de vie bornée et un état initial déterministe | concerne la `Frame` transitoire |
| 5 | Un seul écrivain par phase | unicité par phase, non entre phases |
| Hors décision | Mécanisme concret d'accès en Rust | aucune forme d'accès fixée |

- Après `World::execute()` et à la frontière World–Backend, ADR-005 **n'autorise ni n'interdit** la lecture par l'assemblage. L'analyse du franchissement n'en est pas modifiée.
- Précision apportée : la validité de la `Frame` entre la dernière itération et sa réception relève de sa durée de vie transitoire (ADR-005 pt 4 ; `01-runtime-ecs.md` §4). Aucun texte lu ne définit cette borne pour un lecteur extérieur au modèle (A10).
- `04-verbum-renderer.md` (plan non normatif) relève que ce droit de lecture « n'est prévu nulle part » (C13) et consigne la décision utilisateur du 27 octobre 2026 : lecture de la Ressource après `run_tick`, emprunt `&Frame`, **pour l'étape 4 seulement**, sans fermer la forme de franchissement.

### 2.5 Démarrage, arrêt, erreurs

| Moment | Décidé ou implémenté | Ouvert ou orientation |
| --- | --- | --- |
| Démarrage | Le Shell possède démarrage et création des infrastructures (S01 pts 1 et 7) | Ordre fenêtre, GPU, première progression ; erreurs d'initialisation. Orientation : aucune progression avant l'existence du Backend |
| Première progression | Échéancier initialisé paresseusement, une itération immédiatement due \[I\] | **Risque conditionnel** : si la première itération précédait l'initialisation du Backend et que rien ne conservait ou ne reproduisait la `Frame`, celle-ci pourrait ne pas être reçue. L'ordre d'initialisation n'est pas décidé |
| Demande d'arrêt | Observée avant la coupure de la prochaine itération (S02 pt 7) \[I\] | Une progression sans échéance due ne consulte pas `stop` : latence nominale jusqu'à q, sans borne stricte |
| Échec d'infrastructure ou de temps | `Failed`, cause retirée une fois par `take_error` \[I\] | `World` possiblement modifié en partie : `run_tick` applique phase par phase, sans retour arrière |
| Itérations puis arrêt ou erreur | `iterations` peut être positif \[I\] | Publier ou non cette `Frame` : non fixé (R03, addendum) |
| Erreur fatale fenêtre ou GPU | Aucun canal : `ProgressError` ne porte que `Infrastructure` et `Time` \[I\] | Type de résultat agrégé rendu par l'adaptateur à `main` |
| Fermeture | Le Shell libère les ressources (S01 pt 1) | Ordre de destruction surface puis fenêtre \[O\] ; sortie de boucle laissée à l'implémentation (S02 pt 7) |
| Redessin | La demande de redessin peut précéder la progression du même lot (S02 pt 8) | Redemander un redessin après réception \[O\] |

## 3. Matrice des responsabilités

**Les propriétaires de rôles sont majoritairement fixés par les ADR ; leur emplacement physique ne l'est pas au-delà des crates existants.** Un rôle est une responsabilité ; un crate est une frontière de compilation. Le rôle Shell dépasse le crate `verbum-shell`.

### 3.1 Propriétaire, déclencheur, emplacement

| Responsabilité | Propriétaire (rôle) | Déclencheur | Code actuel | Statut |
| --- | --- | --- | --- | --- |
| Composition des systèmes et du jeu | Application | `main` | exemples et tests de `verbum-shell` | Adopté (W01 pt 2) ; aucun crate Application membre |
| Cycle de vie et assemblage des infrastructures | Shell | `main` | exemples | Adopté (S01 pts 1 et 7 ; S02 pt 5, addendum) |
| Sémantique d'itération et de progression | Shell | pilote | `shell.rs`, `progressor.rs` | Adopté et implémenté |
| Politique temporelle et horloge | Shell | progression | `policy.rs`, `schedule.rs`, `clock.rs` | Adopté et implémenté |
| Décision de l'échéance | Shell | progression | `progressor.rs` | Adopté et implémenté (S02 pt 6 ; S04) |
| Attente et réveil natifs | Adaptateur de plateforme | compte rendu | `sleep_until` (pilote bloquant) ; réveil de fenêtrage absent | Adopté (S02 pts 6 et 8) |
| Traduction, dépôt, boîte | Shell ; stockage côté Plateforme | callbacks | `inbox.rs` ; traduction absente | Adopté (S03) |
| Publication du lot | Shell, via le code d'assemblage | itération | fermeture d'exemple | Adopté (S03 pts 5 et 6) |
| Distribution des signaux | Boucle de plateforme | OS | absent | Adopté (S02 pt 1) |
| Fenêtre et durée de vie | **Ouvert** : S01 pt 4 place la dépendance au fenêtrage dans le Shell ; propriété physique à réconcilier avec les autres documents | non fixé | absent | Ouvert (A2) |
| Exécution du modèle | `World` et Scheduler | infrastructure | `verbum-ecs`, `verbum-schedule` | Adopté et implémenté |
| Production de la `Frame` | Système de composition (R02 pt 3) ; invocation Renderer énoncée (S01 pt 3) | tick | types dans `verbum-render` ; systèmes en exemple | Tension ouverte |
| Franchissement de la `Frame` | non attribué | après progression | lecture de Ressource en exemple | Ouvert (ADR-000 pt 3) |
| Réception, état retenu, présentation | Opérations : Backend (R03). Appelant après progression : non décidé | réception : après progression ; présentation : ouvert | `RecordingBackend` (instrument) | Adopté (R03), non implémenté |
| État graphique, ressources GPU, surface | Backend pour la présentation ; part du Shell à lire dans S01 pt 4 | redimensionnement, démarrage | absent | Ambigu |

### 3.2 État, flux, dépendances, canaux

| Domaine | État possédé et durée de vie | Entrées → sorties | Dépendances | Contrôle et erreurs | Ambiguïté |
| --- | --- | --- | --- | --- | --- |
| Application | choix de composition, types du jeu ; processus | configuration → systèmes, fermeture de publication, q, K, M | Engine, Extensions | reçoit le résultat final (forme ouverte) | `main` physique et rôle Shell dans le même crate |
| Shell (cœur) | `Progressor` : politique, horloge, stop, `Inbox`, fermeture, échéance, état, erreur | lots, temps → `Progress` | aucune dépendance Cargo | `stop` ; `take_error` | aucun type `Shell`, volontairement (S02 pt 10) |
| Adaptateur de plateforme | état du Shell qu'il possède (S02 pt 10) ; poignée de dépôt ; attente native. Propriété de la fenêtre : ouverte | signaux → dépôts ; échéance → réveil natif. Appel de la réception : non attribué | Shell, fenêtrage | demande d'arrêt vers le Shell ; sortie vers `main` | canaux non décidés |
| Scheduler et ECS | modèle immuable, `World`, buffer ; capacités fixes | lot en Ressource → Ressources | `schedule` → `ecs` | `TickError` | état après échec partiel |
| Renderer | accumulateur et `Frame`, Ressources du `World` | contributions → `Frame` | `verbum-render` sans dépendance | `Full` sur l'accumulateur | infrastructure créée par le Shell (S01) ou contenu du modèle (R01, R02) |
| Backend | état retenu, ressources GPU ; de la création à la destruction de la surface | `Frame` → image | représentation de frame, API graphique | aucun retour vers l'ECS (R03 pt 5) ; retour vers l'adaptateur non défini | signaux de redimensionnement face à « reçoit exclusivement » (R03 pt 1) |

Lecture proposée pour R03 pt 1 : la clause porte sur les données du modèle, les signaux de contrôle de Plateforme n'en faisant pas partie. Le texte et l'addendum ne le disent pas.

### 3.3 Plateforme et Backend : périmètre

La colonne « rôle » ne préjuge d'aucun découpage physique.

| Capacité | Rôle | `demo-0` | Plus tard |
| --- | --- | --- | --- |
| Fenêtre, durée de vie | propriété ouverte (S01 pt 4) | création, fermeture | fenêtres multiples |
| Boucle native, callbacks | adaptateur | oui | autres plateformes |
| Horloge et échéance | Shell | oui | comportement pendant la veille |
| Attente et réveil natifs | adaptateur | oui, avec conversion vérifiée de `Deadline` |  |
| Acquisition des signaux | adaptateur | signal de fermeture ; lots possiblement vides mais publiés | catalogue d'événements, traduction clavier et souris |
| Initialisation graphique | Backend, part Shell à arbitrer | oui, exécuteur asynchrone à choisir | sélection d'adaptateur GPU |
| Ressources GPU | Backend | minimum pour des rectangles | textures, caches, atlas |
| Réception, présentation | opérations du Backend ; appelant non décidé | oui | interpolation, cadence |
| Redimensionnement, taille nulle, états de surface | adaptateur et Backend | oui |  |
| Suspension, reprise | adaptateur et Backend | hors cible desktop initiale, à confirmer | mobile, cycle de vie général |
| Perte du périphérique GPU | Backend | sortie sur erreur | reconstruction |
| Demande d'arrêt | adaptateur vers Shell | oui |  |
| Audio | hors périmètre | non | AU01 ; moment d'application ouvert |

Aucune de ces capacités n'établit à ce stade un besoin d'ajout au noyau ECS. L'accès à la `Frame` après progression reste ouvert (section 2.4).

## 4. Graphe des dépendances Cargo

**En production, le graphe actuel respecte ADR-W01 : l'Application peut dépendre d'Engine et d'Extensions, les Extensions peuvent dépendre d'Engine, Engine ne dépend ni des unes ni de l'autre ; il ne contient encore aucune frontière de fenêtrage ni de graphique.**

### 4.1 Graphe réel (manifestes lus)

Flèche pleine : dépendance de production. Pointillé `dev` : tests et exemples, hors périmètre d'ADR-W01 (pt 5).

```mermaid
flowchart BT
  subgraph NOYAU["no_std"]
    ecs["verbum-ecs"]
    schedule["verbum-schedule"]
    render["verbum-render"]
    assets["verbum-assets"]
    verbum["verbum : façade"]
    script["verbum-script : Extension"]
  end
  shell["verbum-shell : aucune dépendance de production"]
  forge["verbum-forge"]
  toml["toml 1"]
  schedule --> ecs
  verbum --> ecs
  verbum --> schedule
  forge --> assets
  forge --> toml
  script --> assets
  shell -.->|"dev"| ecs
  shell -.->|"dev"| schedule
  shell -.->|"dev"| render
  shell -.->|"dev"| assets
  shell -.->|"dev"| forge
  shell -.->|"dev"| script
  render -.->|"dev"| ecs
  render -.->|"dev"| schedule
  forge -.->|"dev"| ecs
```

- Huit membres, édition 2024, `rust-version` 1.100, `unsafe_code = deny` ; chaîne fixée à 1.100.0.
- `Cargo.lock` : 23 paquets, ni `winit` ni `wgpu`.
- La façade `verbum` n'expose que `ecs` et `schedule`.
- `crates/games/demo` n'est pas membre : README vide et images sous `assets/`, absentes de `tree.md` parce que `scripts/tree.sh` élague les dossiers `assets` sans manifeste.
- `tests/temporal_structure.rs` impose au crate Shell une section `[dependencies]` vide et interdit dans ses sources `dyn`, `Box`, `unsafe`, `f32`, `f64`, `winit`, `wgpu` et `pub trait`.

### 4.2 Contraintes sur le graphe cible

Ce tableau décrit des rôles, pas des crates décidés.

| Arête | Verdict | Fondement |
| --- | --- | --- |
| Application → Engine | autorisée ; requise pour les crates Engine que l'Application nomme | W01 pt 3 |
| Application → Extension | autorisée, non obligatoire | W01 pt 3 |
| Extension → Engine | autorisée | W01 pt 3 |
| adaptateur → Shell | nécessaire (`Progressor`, `DepositHandle`) | S02 pt 10 |
| adaptateur → bibliothèque de fenêtrage | nécessaire | S02 pt 1 |
| Backend → représentation de frame | nécessaire si le Backend nomme `Frame` ; dépend du franchissement | R03 pt 1 ; ADR-000 pt 3 |
| Backend → API graphique | nécessaire | R03 pt 4 |
| Shell (cœur) → fenêtrage ou graphique | interdit | S02 pts 11 et 13 |
| `render` → Plateforme | interdit | R01 à R03 ; ADR-000 pt 1 |
| Backend → `ecs` ou `schedule` | interdit | R03 pt 1 ; ADR-000 pt 3 |
| `ecs`, `schedule` → Shell | interdit | ADR-000 pt 3 ; S02 pt 11 |
| Engine → Extension ou Application | interdit | W01 pt 3 |
| Backend → Shell | aucun besoin identifié | non réglé par un texte |

Tout membre du workspace dépendant de `winit` ou `wgpu` sera compilé par les commandes `--workspace` : le coût de compilation et les prérequis système de l'intégration continue changent dès son ajout.

## 5. Écarts et questions ouvertes

**Une seule tension entre décisions adoptées est identifiée, et elle est déjà consignée ; le reste relève de textes incomplets, de documents datés ou de choix jamais pris.** Ce constat porte sur les textes listés en section 8.

### 5.1 Contradiction réelle entre décisions

| Id | Objet | Textes | Code |
| --- | --- | --- | --- |
| C1 | S01 pt 3 range `renderer.compose()` parmi les infrastructures invoquées par le Shell ; R02 pt 3 confie la composition à un système unique du modèle. Contradiction effective si les deux désignent la même composition. | ADR-S01 et ADR-R02, adoptées ; tension reconnue par l'addendum d'ADR-000 pt 3 | `Compose` est un système dans `run_tick` (`headless_frame.rs`) : choix d'assemblage, sans amendement d'ADR |

La relation entre `backend.present()` (S01 pt 3) et la distinction introduite par R03 est classée comme ambiguïté à examiner (A9).

### 5.2 Documents incomplets ou ambigus

| Id | Manque ou ambiguïté | Références |
| --- | --- | --- |
| A1 | Forme du franchissement non fixée ; « à arbitrer avant l'intégration du Shell et du Renderer » | ADR-000, statut et pt 3 |
| A2 | Toute dépendance GPU « au sens pilote » appartient au Shell, tandis que « le Backend ne connaît que le GPU en tant que cible de présentation ». La frontière peut être lue comme un rôle ou comme un crate | S01 pt 4 ; note technologique § 6.3, non normative, qui admet `wgpu` dans l'initialisation et le Backend |
| A3 | « Reçoit exclusivement la représentation de frame » sans mention des signaux de redimensionnement et de cycle de vie | R03 pt 1 ; note technologique § 6.1 |
| A4 | État avant la première réception, publication après arrêt ou erreur, déclencheur de présentation : explicitement non fixés | R03, addendum |
| A5 | La couleur de fond constante dans un Backend Engine (`#333333`) est en tension avec « sans jamais décider de son contenu » et avec l'absence de chemin propre à la démo | `02-concepts.md`, Infrastructure ; R03 pt 2 ; note du 25 novembre et `07-verbum-demo-0.md`, non normatifs |
| A6 | Cycle de vie du Backend et canaux de présentation renvoyés à une éventuelle ADR-S05 non rédigée ; la note du 25 novembre la juge non requise pour sa composition. Reste à dire ce qu'une spécification peut décider seule | S02 pt 12, annotation ; note native § 3 et tableau des arbitrages |
| A7 | `Contribution` : « unités de la cible » sans origine ni espace colorimétrique définis ; ordre d'émission décrit comme observation (R01 pt 3) et déclaré non contractuel dans le code. Aucun critère au pixel près n'est possible en cas de recouvrement ou de conversion sRGB | ADR-R01 ; `contribution.rs`, `frame.rs` |
| A8 | S01 pt 1 compte le Renderer parmi les infrastructures créées par le Shell ; R01 et R02 placent toute la production dans le modèle ; aucun objet Renderer n'existe | rattaché à C1 |
| A9 | S01 pt 3 cite `backend.present()` comme invocation du Shell ; l'addendum de R03 distingue réception et présentation. Aucun texte lu ne dit laquelle, ou lesquelles, cet appel désigne | ADR-S01 pt 3 ; ADR-R03 pt 3 et addendum |
| A10 | Borne de durée de vie de la `Frame` transitoire vis-à-vis d'un lecteur extérieur au modèle, et droit de lecture de l'assemblage : non définis par les textes normatifs lus | ADR-005 ; `01-runtime-ecs.md` §4 ; `04-verbum-renderer.md` C13 (non normatif) |

### 5.3 Écarts entre documentation et code

| Id | Écart | Preuve |
| --- | --- | --- |
| E1 | La réception adoptée suit la progression ; tous les montages remettent la `Frame` à chaque itération, sous `run_loop`, sans notion de progression. Ils précèdent l'addendum du 28 novembre | `headless_frame.rs` ; `frame_loop.rs`, `level_loaded.rs` pour le même motif |
| E2 | `run_blocking` n'expose comme point intermédiaire que `wait_until`, sans nombre d'itérations ni `Frame` : une réception conforme sous ce pilote peut demander un point d'accroche spécifique (conditionnel, section 2.4). Aucun exemple n'utilise `Progressor` | `driver.rs` ; exemples |
| E3 | La note non normative d'ADR-S04 pt 2 (« aucun artefact ne porte de quantum ») est dépassée : VMAN v2 porte `q_ns` | `manifest_v2.rs`, `package.rs` |
| E4 | La description Cargo du Shell annonce une boucle à pas fixe « provisoire » alors que la politique S04 est présente ; la façade n'expose que deux briques | `shell/Cargo.toml` ; `engine/verbum` |
| E5 | Note technologique : cadence et nombre de ticks confiés à l'application hôte et à `FixedStepPacing` (remplacé par S01 pt 5, S02, S04) ; contrat Backend supposé existant ; Rust 1.85 et 1.87. Versions `winit` 0.30.13 et `wgpu` 30.0.1 non revalidées ici | note §§ 1, 2.1, 3.4, 5, 7.2 |
| E6 | Page d'axes (révision 2) : axes A, B, F dépassés ; C et D partiellement dépassés par R03 ; restent utiles le stockage (C), le cycle de vie (E), les crates (G), l'initialisation (H), le périmètre de preuve (I) | `page-axes-shell-boucle-presentation.md` |
| E7 | `07-verbum-demo-0.md` : sortie directe sur fermeture (contraire à S02 pt 7), copie de `Frame` par tick avec redessin sur changement (contraire à la réception de R03), plancher Rust 1.85 | document historique, sans autorité |
| E8 | `tree.md` omet les images de `crates/games/demo/assets` | `scripts/tree.sh` |

Adaptateur, Backend, Application, réception et présentation sont adoptés ou prévus et absents : c'est un état d'avancement, pas un écart.

### 5.4 Décisions architecturales encore nécessaires

| Id | Sujet | Lié à | Nature |
| --- | --- | --- | --- |
| D1 | Production de la `Frame` et rôle du Renderer | C1, A8 | décision architecturale, préalable exigé par ADR-000 |
| D2 | Forme de récupération et de franchissement | A1, A10, E1, E2 | décision architecturale, préalable exigé par ADR-000 |
| D3 | Lecture de S01 pt 4, propriété de la fenêtre, partition physique | A2 | décision architecturale |
| D4 | Publication après arrêt ou erreur ; état initial | A4 | contrat du chemin minimal |
| D4b | Origine de la couleur de fond | A5 | paramètre d'application ou règle du Backend : à qualifier |
| D5 | Déclencheur de présentation, erreurs fatales, destruction | A6, A9 | contrat du chemin minimal ; cycle de vie général : évolution future |
| D6 | Sémantique d'une `Contribution` | A7 | contrat du chemin minimal, limité à ce que la recette vérifie |
| D7 | Arbitrages du 25 novembre | section 5.6 | provenance établie ; articulation avec les points tenus ouverts à préciser |
| D8 | Provenance de q sans paquet ; valeurs de K et M | S04 pts 2 et 5 | paramètres de l'application |
| D9 | Catalogue et niveau du type d'événement | S03 ; W01 pt 1 | évolution future tant que des lots vides suffisent |

### 5.5 Détails délégables à l'implémentation

| Détail | Cadre à respecter |
| --- | --- |
| Conversion de `Deadline` par addition vérifiée et conduite si elle échoue | S02 pt 6 ; documentation de `Deadline` |
| Exécuteur de l'initialisation graphique asynchrone | S01 pt 4 ; dépendance à justifier |
| Moment de la demande de redessin ; traitement des états de surface et de la taille nulle | S02 pt 8 ; R03 |
| Allocation lors de la lecture de la Ressource et de la remise | spécification du Backend (ADR-000, addendum) ; chemin chaud, contrôle par revue |
| Capacité de l'`Inbox` au plus égale à celle du porteur | S03 pt 7 ; vérifiée à l'exécution dans les exemples |
| Ordre de destruction surface puis fenêtre | S01 pt 1 ; contraintes de la bibliothèque à vérifier |

### 5.6 Provenance des arbitrages du 25 novembre (D7)

Statuts : **ADR** (décision adoptée) ; **orientation confirmée** (arbitrage explicite de l'utilisateur, hors ADR) ; **proposition** (de Claude, non validée) ; **ouvert**. Source principale : `docs/notes/native-platform-architecture-investigation.md` (25 novembre ; « note historique et explicative. Non normative » ; étiquette [Arbitrage] = décision de l'utilisateur). La date du 21 et les relevés du 23 et du 25 en journée proviennent de la mémoire de conversation, et non d'un document du dépôt ; leurs formulations sont celles du relevé.

| Sujet | Date, source | Formulation | Statut à cette date |
| --- | --- | --- | --- |
| Séparation adaptateur / Backend | 10 nov., page d'axes | options G1 et G2 ; « aucun découpage de crates décidé » | ouvert |
|  | 21 nov. (date du relevé ; document non daté), `07-verbum-demo-0.md` §5, §9 A-3 | « un seul crate de plateforme » (G2) | proposition, document « non adopté » |
|  | 23 nov., relevé | « G1 retenue comme base » | orientation confirmée |
|  | 25 nov., note §3.6 | « Arbitrage final : G1 retenue [Arbitrage]. G2, recommandée à l'origine, est écartée. » | orientation confirmée |
| Composition 1A / A′ | 25 nov., journée, relevé | « Option 1A retenue […] A′, forme B et Option 2 écartées » | orientation confirmée, remplacée le même jour |
|  | 25 nov., soir, relevé | « arbitrage en cours sur le modèle de composition » | ouvert |
|  | 25 nov., note §3.11, §3.12, §5 | « A′ est retenue [Arbitrage] » ; forme A / 1A « rejeté » | orientation confirmée, avec réserve de compilation |
| Moment et accès de la réception | 10 nov., page d'axes | préférence R-a (transmission au tick, exécution différée), « non adoptée » | orientation validée, non adoptée |
|  | 21 nov., `07-verbum-demo-0.md` A-4 | copie par tick, exécution au redessin (D2) | proposition |
|  | 23 nov., relevé | « solution (b) préférée, à confirmer sur ADR-R03 » : lecture après `progress()` | orientation provisoire |
|  | 25 nov., note §3.4, §5 | « après `progress()`, l'application lit la `Frame` finale et la remet au plus une fois au Backend » ; « Arbitrage complémentaire » | orientation confirmée |
|  | 28 nov., addenda R03 et ADR-000 | réception après la progression, au plus une fois ; formes de franchissement ni retenues ni écartées | **ADR** pour le moment et la cardinalité ; **ouvert** pour la forme |
| Accès au `World` | 25 nov., note §3.5, §5 | « Mécanisme retenu » : `Rc<RefCell<World>>`, « Arbitrage complémentaire », ni API du Shell ni du Scheduler | orientation confirmée ; la forme de franchissement reste ouverte |

- **« Composition dite A′ »** : ce n'est pas un sujet distinct ; A′ est l'option de composition. Aucun document lu ne définit la A′ écartée en journée : son identité avec la A′ retenue ensuite n'est pas prouvée.
- **Réserve consignée par la note** : la forme A′ exacte n'a pas été compilée intégralement ; contrôle de type prévu avant de stabiliser les signatures.
- **Aucun de ces choix n'est à reconfirmer pour établir son historique.** Trois points demanderont une décision explicite avant spécification, car ce dossier les tient ouverts alors qu'une orientation du 25 novembre les couvre :
  1. accès et franchissement : « lecture dans le `World` » et `Rc<RefCell<World>>` restent-ils l'orientation de travail, la forme étant normativement ouverte ?
  2. A′ attribue à l'adaptateur la possession de la fenêtre et du Backend, et l'orchestration de la publication ; ici, propriété de la fenêtre et appelant de la réception sont ouverts.
  3. G1 reste-t-elle la topologie de travail, ou redevient-elle une hypothèse au même rang que les autres ?

## 6. Découpage possible des crates

**Aucun découpage physique n'est établi : les ADR fixent des rôles et des directions de dépendance ; G1 et G2 sont deux hypothèses, sans prétention d'exhaustivité.**

### 6.1 Ce qui est établi, et ce qui ne l'est pas

| Sujet | Établi | Non établi |
| --- | --- | --- |
| Application | responsabilité de composition des systèmes et du jeu (W01 pts 1 et 2) | crate dédié, nom, emplacement |
| Plateforme | une infrastructure constitutive est de nature Engine (W01 pt 2) | que tout le code du rôle d'adaptateur ou lié au Backend réside dans Engine ; le code d'assemblage nommant les types du jeu peut résider dans l'Application (S02 pt 5, addendum) |
| Autres frontières | `verbum-shell` sans dépendance de production (test structurel) | besoin d'autres crates (Shell, Renderer, contrat de Plateforme) |

Le rôle architectural ne détermine pas à lui seul la localisation physique.

### 6.2 Deux hypothèses de topologie

```mermaid
flowchart LR
  subgraph G1["G1 : deux crates de Plateforme"]
    A1["Application"] --> N1["adaptateur"]
    N1 --> S1["verbum-shell"]
    N1 --> W1["winit"]
    N1 --> B1["Backend"]
    B1 --> R1["verbum-render"]
    B1 --> P1["wgpu"]
  end
  subgraph G2["G2 : un crate de Plateforme"]
    A2["Application"] --> N2["plateforme"]
    N2 --> S2["verbum-shell"]
    N2 --> W2["winit"]
    N2 --> R2["verbum-render"]
    N2 --> P2["wgpu"]
  end
```

Hypothèses conditionnelles, non exhaustives. Elles supposent un crate Application, qui dépendrait en outre de `ecs`, `schedule`, `render` et `shell`. La présence d'une arête de l'adaptateur vers `render` dépend de la forme du franchissement : une fermeture de publication fournie par l'Application peut l'éviter.

| Critère | G1 : adaptateur et Backend séparés | G2 : crate unique |
| --- | --- | --- |
| Frontière vérifiée à la compilation | le Backend ne peut nommer ni `winit` ni le Shell | modules et revue seulement |
| Surface publique | API du Backend inter-crates (`pub`, non nécessairement stable) | interne |
| Cible de présentation | passage d'un identifiant natif neutre (`raw-window-handle` : traits exposant les poignées natives d'une fenêtre) \[O\] | passage direct de la fenêtre |
| Propriété de l'état | fenêtre dans l'adaptateur, surface dans le Backend, durée de vie croisée à contractualiser | les deux au même endroit |
| Substitution du Backend (headless) | possible au niveau du crate si l'adaptateur n'en dépend pas nominativement ; sinon dépendance concrète | généricité ou feature interne |
| Lecture requise de S01 pt 4 | oui : GPU pilote hors du rôle Shell au sens strict | moins visible, même question de rôle |
| Maintenance et intégration | deux manifestes, versions `winit` et `wgpu` à accorder par la couture | un manifeste ; `winit` et `wgpu` toujours compilés ensemble |
| Évolution | un second Backend n'affecte pas l'adaptateur si la couture est stable | séparation ultérieure à payer en refonte d'API |

G1 sans trait Backend lie l'adaptateur au Backend concret : la barrière protège le Backend, elle ne rend pas le couple substituable. G1 a fait l'objet d'un arbitrage explicite le 25 novembre, sans valeur d'ADR (section 5.6).

### 6.3 Autres options examinées, non recommandées comme cible

| Option | Conséquence |
| --- | --- |
| G3 : tout dans un exemple de `verbum-shell`, par dépendances de développement | jetable ; non réutilisable ; compilé par les tests du workspace ; contraire à l'intention de placement Engine, bien que les dépendances de développement soient hors périmètre de W01 ; acceptable seulement comme preuve jetable |
| G4 : feature de `verbum-shell` | casse la propriété « aucune dépendance » et `temporal_structure.rs` ; `Progressor` et fenêtrage partagent un graphe de crate |

## 7. Suite proposée

**Arbitrer d'abord la `Frame` (production, franchissement, publication), puis la partition, puis spécifier ; `demo-0` vient en dernier.**

### 7.1 Arbitrages, dans l'ordre

| Rang | Question à trancher | Options en présence | Dépend de |
| --- | --- | --- | --- |
| 1 | D1 : qui compose | système du modèle seul, `renderer.compose()` relu comme désignant ce système ; ou composition hors `execute`, qui impose de reprendre R02 pt 3 | aucun |
| 2 | D2 : comment la `Frame` sort | retour, lecture de Ressource, appel distinct ; accès après progression (section 2.4) | 1 |
| 3 | D4 : quand elle est publiée et ce qui s'affiche avant | publier ou non si `Stopped` ou `Failed` ; fond constant, paramètre d'assemblage ou attribut de `Frame` (ce dernier touche R01 et R02) | 2 |
| 4 | D3 et articulation D7 : lecture de S01 pt 4, fenêtre, topologie | sections 5.6 et 6 | 2 |
| 5 | D5 : déclencheur de présentation, erreurs fatales, destruction | décider dans une spécification ou dans une ADR-S05 limitée | 4 |
| 6 | D6 : unités, origine, couleur, recouvrement | convention minimale pour des rectangles opaques | aucun |
| 7 | D8 : q, K, M de la première application | constante ou paquet vide | aucun |

### 7.2 Textes à produire, si les arbitrages le confirment

| Texte | Nécessité |
| --- | --- |
| Clarification adoptée d'ADR-000 pt 3, S01 pt 3 et R02 pt 3 (D1, D2) | probable : textes normatifs |
| Addendum R03 ou ADR-S05 (D4, D5) | selon que la règle doit valoir pour tout Backend |
| Précision de S01 pt 4 (D3) | si la lecture « rôle » ne fait pas consensus |
| Spécification du Backend : réception, surface, allocation, erreurs | requise |
| Spécification de l'adaptateur : callbacks, réveil, arrêt, sortie | requise |
| Spécification de `demo-0`, réécrite sur ces bases | après les deux précédentes |

Aucun de ces textes n'est rédigé ici.

### 7.3 Unités d'implémentation envisageables

| Unité | Contenu | Preuve attendue | Préalable |
| --- | --- | --- | --- |
| U0 | Contrôle de type de la couture fenêtre, surface, `Progressor` avec Rust 1.100 et versions revalidées | compilation | rangs 2 et 4 |
| U1 | Pilote événementiel et réception après progression, sans fenêtre | tests headless : 0 réception sans itération, 1 au plus par progression, cas arrêt et erreur | rangs 1 à 3 |
| U2 | Backend minimal | rendu vérifiable de rectangles | rangs 3, 4, 6 |
| U3 | Adaptateur natif | fermeture, réveil, redimensionnement, sortie sur erreur | rang 5, U0, U1 |
| U4 | Application `demo-0` | recette visuelle ; aucun chemin propre à la démo dans l'Engine | U2, U3, rang 7 |

### 7.4 Nature des travaux restants

| Catégorie | Contenu | Effet sur le chemin vertical minimal |
| --- | --- | --- |
| Décisions architecturales | D1, D2, D3 | D1 et D2 : préalables normatifs à l'intégration (ADR-000) ; D3 : à fixer pour les parties que le chemin traverse |
| Contrats indispensables | D4, D5 (partie minimale), D6 | à spécifier au périmètre du chemin, sans régler le cas général |
| Paramètres et prérequis de l'application | D4b si paramètre, D8, capacité de `Frame` ; plancher de compilateur pour les nouvelles dépendances | à valeur connue avant `demo-0` |
| Évolutions futures | D9, cycle de vie général (D5), suspension mobile, reconstruction après perte GPU, textures et atlas, interpolation, audio, fil dédié au Shell, second Backend | peuvent attendre |

### 7.5 Prérequis pour rédiger la spécification de `demo-0`

1. Rangs 1 à 4 et 6 arbitrés.
2. Contrats de l'adaptateur et du Backend spécifiés.
3. Provenance de q, valeurs de K et M, capacités.
4. Nom et emplacement de l'Application.
5. Critères d'acceptation compatibles avec D6 : couleur mesurable et géométrie en pixels, avec la conduite en cas de facteur d'échelle.

## 8. Sources examinées et limites

**L'analyse repose sur le dépôt `scriptura/verbum` au commit `73b6361` du 28 novembre 2026, lu sans modification.** Les manifestes fournis en pièces jointes concordent avec ce commit.

### 8.1 Documents

| Étendue | Documents | Statut |
| --- | --- | --- |
| Lus en entier | ADR-000, 004, R01, R02, R03, S01, S02, S03, S04, W01 ; ADR-005 (révision) | adoptés |
| Lus en entier | `00-principes.md`, `01-runtime-ecs.md`, `02-concepts.md` | concepts |
| Lus en entier | page d'axes boucle et présentation ; note de sélection technologique | non normatifs |
| Lus en entier | note d'investigation native du 25 novembre ; `07-verbum-demo-0.md` | historiques, sans autorité normative ; la note consigne des arbitrages de l'utilisateur |
| Lecture ciblée (révision) | `04-verbum-renderer.md` (C1 à C13, A-2, A-3) | plan non normatif |
| Hors dépôt (révision) | mémoire de conversation : date de `07-verbum-demo-0.md`, relevés des 23 et 25 novembre | trace, non document |
| Recherche ciblée | `ROADMAP.md`, `README.md`, ADR-A01 |  |
| Non lus | ADR-001, 002, 003, 006, AU01, N01, SV01, Sc01 ; page d'axes de politique temporelle ; autres documents d'implémentation ; handoffs |  |

### 8.2 Code et tests

Chemins relatifs à `crates/engine/`.

| Chemin | Éléments | Question | Étendue |
| --- | --- | --- | --- |
| `shell/src/lib.rs` | exports | surface publique | exports |
| `shell/src/shell.rs` | `iterate`, `run_loop` | cœur d'itération | entier |
| `shell/src/progressor.rs` | `Progressor`, `Progress`, erreurs | progression, accès, arrêt | entier |
| `shell/src/driver.rs` | `run_blocking`, `sleep_until` | point de réception | entier |
| `shell/src/{clock,inbox,policy}.rs` | horloge, boîte, politique | état et allocations | entiers |
| `shell/src/pacing.rs` | `FixedStepPacing` | cadence historique | partiel |
| `shell/examples/headless_frame.rs` | assemblage complet | circulation de la `Frame` | entier |
| `shell/tests/temporal_structure.rs` | interdits structurels | dépendances | entier |
| `shell/tests/temporal_drivers.rs` | harnais `EventApp`, `FakeEventLoop` | pilote événementiel | partiel |
| `shell/tests/{frame_loop,level_loaded,borrowed_resource}.rs`, `examples/level_headless.rs` | motifs de remise | écart E1 | recherche |
| `render/src/{lib,frame,contribution,accumulator}.rs` | types de frame | données et ordre | types et documentation |
| `schedule/src/{lib,scheduler,system}.rs` | `run_tick`, `Binding` | exécution, erreurs | ciblé |
| `ecs/src/{lib,resource}.rs`, signatures de `world.rs` | `World`, Ressources | accès après tick | ciblé |
| `verbum/src/lib.rs` | façade | exposition | entier |
| `assets/src/{manifest_v2,package}.rs` | `q_ns` | provenance du quantum | recherche |
| manifestes, `rust-toolchain.toml`, `Cargo.lock`, `scripts/tree.sh` (racine) | dépendances | section 4 | manifestes entiers |

### 8.3 Compléments

Les lectures ci-dessus couvrent les constats du dossier, sans exhaustivité sur le corpus. Restent des prérequis : avant d'arrêter D1 et D2, lire ADR-003 (contrat des systèmes et de leurs sorties), non lu ; avant les spécifications, examiner les interfaces de `winit` et `wgpu` aux versions retenues (U0).

### 8.4 Limites

- La chaîne Rust 1.100.0 n'était pas téléchargeable. `cargo test --workspace --locked --ignore-rust-version` avec rustc 1.97.0 : 49 suites, 703 tests réussis, 0 échec. Résultat indicatif ; ni `clippy` ni `fmt`.
- Les tests `temporal_progress`, `temporal_equivalence`, `stop_before_cut`, `acquisition`, `lifecycle`, `pacing` et `acceptance` ont été exécutés, non relus.
- Aucun comportement de `winit` ou `wgpu` n'a été vérifié ici. Les contrôles par maquettes de la note du 25 novembre (rustc 1.97.0, compilation seule) n'ont pas été reproduits, et la composition exacte qu'elle retient n'y a pas été compilée.
- Le contrôle de la section 2.4 est une compilation seule avec rustc 1.97.0, sur un `World` réduit ; il n'est pas reproduit sous 1.100 et n'est pas versionné.
- Les coûts CPU et mémoire sont déduits des types et du code ; aucune mesure.
