# Verbum — Frame : dossier d’arbitrage

1 janv. 2027 · @Olivier C

Dossier non normatif. Commit `43fe47c` (code identique à `73b6361` : seuls licences, `tree.md` et une note diffèrent). Aucun fichier du dépôt modifié.

Marques : **\[ADR\]** décision adoptée · **\[ARB\]** arbitrage retenu le 1er janvier 2027, non encore porté par une ADR · **\[CONF\]** orientation que vous avez confirmée · **\[CODE\]** fait vérifié · **\[INT\]** interprétation · **\[?\]** question ouverte.

## 0. Synthèse

- **Production** \[ARB\] : P1. `renderer.compose()` désigne la composition unique faite par le système interne au modèle.
- **Durée de vie** \[ARB\] : la `Frame` de la dernière itération achevée reste lisible par l’assemblage jusqu’à la fin de sa réception. Elle reste transitoire.
- **Franchissement** \[ARB\] : F2, lecture de la Ressource après `progress()`, via `Rc<RefCell<World>>` mono-thread.
- **Réception** \[ARB\] : une fois si `Running` ou `Stopped` avec `iterations > 0` ; jamais sur `Failed` ni sans itération.

## 1. Production

### Textes

| Marque | Formulation | Source |
| --- | --- | --- |
| \[ADR\] | « Le Shell invoque exclusivement des infrastructures entières comme des boîtes noires : `world.execute()`, `renderer.compose()`, `backend.present()` », sans visibilité sur systèmes ni phases | S01 pt 3 |
| \[ADR\] | Le Shell crée `World`, Renderer, Backend | S01 pts 1 et 7 |
| \[ADR\] | « Un seul système consomme l’ensemble des contributions accumulées et produit une représentation unique de la frame » | R02 pt 3 |
| \[ADR\] | La chaîne jusqu’à la composition « reste entièrement interne au modèle ECS » | R01 §5 |
| \[ADR\] | Représentation immuable une fois composée, « transmise telle quelle en aval » | R02 pt 4 |
| \[ADR\] | Le Backend reçoit exclusivement la représentation produite par la composition | R03 pt 1 |
| \[ADR\] | La tension « n’est pas levée » ; l’appel distinct `renderer.compose()` reste cité parmi les formes possibles | ADR-000 pt 3 et addendum |
| \[CODE\] | `Compose` est un système du code d’assemblage ; `Frame::compose(&Contributions<CAP>) -> Self` ; aucun objet Renderer, aucun `World::execute` (le point d’entrée réel est `Scheduler::run_tick`) | `headless_frame.rs`, `render/src/frame.rs`, `scheduler.rs` |
| \[CODE\] | Clôture **pour l’étape 4 seulement** : composition interne (C1, A-2) | `04-verbum-renderer.md` (non normatif) |

### Lectures possibles \[INT\]

| Lecture | Contenu | Compatibilité |
| --- | --- | --- |
| **P1, retenue** \[ARB\] | `renderer.compose()` désigne la composition du modèle, atteinte à travers `world.execute()`. La liste de S01 pt 3 est illustrative | Compatible avec R01/R02. Coût : lire S01 pt 3 non littéralement, le Renderer « infrastructure » n’ayant alors aucun objet propre |
| P2 | `renderer.compose()` est une opération hors `execute` qui **ne compose pas** : elle extrait et transporte la `Frame` déjà composée | Compatible si elle ne modifie ni ne reconstruit rien (R02 pt 4, R03 pt 1). Son nom devient trompeur ; c’est en pratique la forme « appel distinct » |
| P3 | `renderer.compose()` compose hors `execute` à partir de l’accumulateur | Conforme à la lettre de S01, **incompatible avec R01 §5 et R02 pt 3 en l’état**. Composition hors noyau, sur le hot path (chemin répété à chaque frame) : zéro allocation vérifié par revue seulement (ADR-000 pt 3) |

**Arbitrage Q1** \[ARB\] : P1. Il n’existe pas de seconde composition hors de `world.execute()`. La formulation d’ADR-S01 pt 3 demande une clarification ciblée pour s’accorder avec R01 et R02. Le système `Compose` de l’exemple illustre P1 sans la fonder normativement.

## 2. Durée de vie de `Frame`

### Nature

- &#91;CODE\] `Frame<const CAP>` : `items: [Contribution; CAP]` + `len: usize`, données inline, ni référence ni handle, `Clone`, pas `Copy`, aucune méthode `&mut self`. Taille en 64 bits : 20×CAP + 8 octets, arrondie au multiple de 8 (déduite des types).
- &#91;CODE\] Dans l’exemple : champ `frame: ResourceSlot<Fr>` de la structure de Ressources `R` de `World<_, _, R>`, déclaré `Produce` (catégorie transitoire du contrat).
- &#91;INT\] Aucune ADR lue ne nomme `Frame` comme Ressource. Ce statut est déduit par le plan de l’étape 4 (C2, C3). La « Ressource transitoire unique » de R02 est l’**accumulateur**.

### Règle issue des textes

| Marque | Règle | Source |
| --- | --- | --- |
| \[ADR\] | Donnée transitoire : durée de vie bornée, état initial déterministe avant toute lecture ; mécanisme libre | ADR-005 pt 4 ; `01-runtime-ecs.md` §4 |
| \[ADR\] | Transitoire : organise un calcul « au sein d’une ou plusieurs phases » | `02-concepts.md` |
| \[ADR\] | Persistante : Ressource vivant aussi longtemps que le `World`, un écrivain par phase | ADR-005 pts 4 et 5 |
| \[ADR\] | Réception après la progression complète, hors de toute itération | R03 addendum |
| \[INT\] | **Borne basse** : la représentation de la dernière itération doit rester disponible jusqu’à la réception | déduit de R03 addendum |
| \[ARB\] | **Borne de lecture extérieure** : fin de la réception synchrone. La `Frame` reste classée transitoire ; son contrat de durée de vie est à clarifier, car elle dépasse le tick qui l’a composée | arbitrage Q2 |

La durée stricte de R01 §2 vise la **contribution**, non la `Frame`.

### Contrat retenu (Q2)

| Notion | Début | Fin | Nature |
| --- | --- | --- | --- |
| Résidence physique de la Ressource | `insert` | remplacement par la composition suivante, ou destruction du `World` | fait de stockage, sans garantie de validité |
| Validité contractuelle de lecture extérieure | progression terminée, réception due | retour de la réception synchrone | \[ARB\] |
| Emprunt Rust | `borrow()` | libération du `Ref` et du `&Frame` | garanti par le compilateur et `RefCell` |

- &#91;ARB\] Le Backend ne conserve aucune référence vers le `World` ni vers la Ressource.
- &#91;INT\] Après la réception, la valeur reste physiquement présente mais l’assemblage ne peut plus s’y fier.

Cette garantie de lecture jusqu’au retour de la réception synchrone est propre à la représentation `Frame`. Elle ne modifie pas la durée de vie des autres données transitoires du modèle. `Frame` reste transitoire, avec ce contrat particulier de sortie.

### Comportement du code \[CODE\]

| Événement | Effet sur le contenu de l’emplacement |
| --- | --- |
| `World::new()` | Vide (`ResourceSlot` à `None`) |
| Assemblage | `insert(Frame::empty())` : convention de l’exemple, non garantie par le `World` |
| `Compose` | `insert(...)` remplace la valeur entière |
| Effacement, invalidation | Aucun : `run_tick` n’exécute que les systèmes et `apply` ; aucun système ne vide la `Frame` |
| Entre itérations et entre progressions | Valeur conservée jusqu’à la prochaine composition |
| Progression sans itération | Inchangée |
| `Stopped` (arrêt observé avant la coupure) | `Frame` de la dernière itération achevée |
| `Failed` avant `Compose` (publication du lot, `TickError`, système antérieur) | Ancienne `Frame` |
| `Failed` après `Compose` (système suivant, `apply` de la phase) | Nouvelle `Frame` issue d’un tick incomplet |

**Emprunt distinct de la Ressource** \[CODE\] : `World::resources(&self) -> &R` puis `ResourceSlot::get(&self) -> Option<&T>`. Le `&Frame` vit au plus autant que l’emprunt du `World`. La valeur, elle, reste dans l’emplacement après la fin de l’emprunt.

## 3. Récupération après progression

### Propriété et emprunts (A′ \[CONF\])

```text
Adaptateur (rôle Shell)
 ├─ Progressor ── possède I ── possède Rc<RefCell<World>> (clone 1), Scheduler, CommandBuffer
 ├─ P ─────────── possède Rc<RefCell<World>> (clone 2)
 └─ Backend ───── possède son état retenu ; aucun accès au World

1. progress()                              &mut Progressor
     └─ par itération : I(lot)
          construit le lot (sans emprunt) ; borrow_mut() ; publie ; run_tick
2.        RefMut relâché après chaque tick
3. retour : Progress { iterations, wake, state }
4. si réception due : P(&mut Backend)
     borrow() ; lit &Frame ; remise synchrone au Backend
5. Ref relâché avant la progression suivante
present() : aucun emprunt du World
```

- &#91;CONF\] `Rc<RefCell<World>>` appartient au code d’assemblage. Il n’entre ni dans le noyau ni dans l’API du Shell.
- &#91;INT\] L’Application abandonne son `Rc` après l’assemblage : deux propriétaires forts. Si elle le garde, trois.
- &#91;CODE\] `Progressor` n’a aucun accesseur vers `I` ; `new(..)` la reçoit par valeur (`progressor.rs`).

### Politique de réception (Q4) \[ARB\]

| État de progression | Itérations | Réception |
| --- | --- | --- |
| `Running` | 0 | Non |
| `Running` | > 0 | Oui, une fois |
| `Stopped` | 0 | Non |
| `Stopped` | > 0 | Oui, une fois |
| `Failed` | quelconque | Non |

- `Stopped` : l’arrêt est observé avant la coupure suivante ; les itérations exécutées sont achevées \[CODE\]. La réception met à jour l’état retenu par le Backend. Elle ne garantit pas que cet état soit présenté avant la sortie du processus : cette présentation relève de la politique d’arrêt de l’adaptateur, que Q4 ne résout pas.
- `Failed` : politique conservatrice de publication. Aucune représentation issue d’une progression terminée en échec n’est remise au Backend, quel que soit le nombre d’itérations achevées. Le Backend conserve son dernier état reçu avec succès. Le contrat général d’orchestration évite ainsi de distinguer les catégories d’erreurs.
- Zéro itération : aucune représentation nouvelle.
- La règle appartient à l’orchestration qui appelle le Backend. Le Backend ignore `ProgressState`.
- Elle complète R03, qui laisse ouvert le cas arrêt ou erreur, sans le contredire.
- Elle ne fixe pas la cadence de présentation : l’état retenu est réutilisable.
- &#91;CODE\] `Failed` recouvre deux situations. Erreur d’infrastructure pendant une itération, éventuellement après `Compose` : la `Frame` peut provenir d’un tick incomplet. Erreur temporelle après des ticks achevés (`progressor.rs` : `advance`, lecture `t_end`, `reanchor`) : la `Frame` peut être valide. La règle écarte les deux.
- La note du 25 novembre (historique, non normative, §3.3, §4.5, §5) est conservée sans modification. Sa restriction de la réception à `Running` seul est dépassée sur ce point par l’arbitrage du 1er janvier 2027 : elle n’est plus applicable.

### Réponses

| Question | Réponse |
| --- | --- |
| Lecture après `progress()` | Réalisable \[CODE\] |
| Nouvel appel de `I` | Sans conflit si aucun `Ref` / `RefMut` n’est vivant. Sinon panique `RefCell already borrowed` \[CODE\] |
| Rétention de `&Frame` par le Backend | Interdite par le compilateur avec une réception `receive(&mut self, &Frame<CAP>)` sans durée de vie liée à l’état \[INT\] |
| Pilote événementiel | `progress()` rend la main et `Progress.iterations` ; P est conditionnable directement |
| `run_blocking` | Consomme le `Progressor` ; seul point d’insertion : `wait_until(Deadline)`, sans nombre d’itérations, non appelé après un état terminal (`driver.rs`) |

**Portée de Q4** : le chemin A′ et la table Q4 s’appliquent directement au pilote événementiel, qui reçoit le compte rendu de `progress()`. `run_blocking` ne restitue pas actuellement ce compte rendu à un appelant extérieur. Son raccordement à une réception Backend demanderait un mécanisme adapté, non défini par cette décision. Ce point est hors du chemin natif événementiel du chantier actuel ; il ne sera à traiter que si un Backend doit être raccordé au pilote bloquant.

&#91;CODE\] Essai : une publication à chaque `wait_until` a produit 4 réceptions pour 2 itérations. Un raccordement naïf ne respecte donc pas « aucune réception sans itération ».

**Coût** \[INT\] : une allocation à l’assemblage, une indirection et un test de drapeau par emprunt (un par itération, un par réception), hors `run_tick` interne.

### Portée de la vérification

Crate jetable hors dépôt, **rustc 1.100.1** (le dépôt fixe 1.100.0), vrais `verbum-ecs`, `schedule`, `render`, `shell`, systèmes repris de `headless_frame.rs`, horloge contrôlée. Compilé **et exécuté**. Non couverts : `winit`, `wgpu`, signatures génériques d’un crate adaptateur, Backend réel, chemin `Failed`.

## 4. Franchissement : F2 retenue

Quatre opérations à ne pas confondre : **récupérer** (atteindre la valeur) → **emprunter** (`&Frame`) → **remettre** (appel de réception) → **retenir** (état propre au Backend, sans référence au `World`).

| Critère | F1 : `Frame` retournée | F2 : Ressource lue après la progression | F3 : appel distinct |
| --- | --- | --- | --- |
| Mécanique | La valeur sort avec le retour du tick, puis de la progression | L’assemblage lit l’emplacement | Opération nommée qui extrait et remet |
| Code actuel | `run_tick`, `I`, `iterate`, `progress` ne transportent aucune `Frame` (`Result<(), _>`, `Iteration<E>`, `Progress`) : tous à changer ou à contourner | Aucun changement du noyau ni du Shell | Selon la forme : nul si c’est une fermeture d’assemblage (P) |
| Shell sans types de jeu | Demande un paramètre générique et un stockage dans `Progressor` | Préservé | Préservé si l’appel reste côté assemblage |
| CPU / mémoire | Sortie de la `Frame` de son emplacement par copie ou déplacement **à chaque itération**, les précédentes écrasées | 0 copie de `Frame` ; conversion depuis `&Frame` une fois par progression | Comme F2 s’il extrait. S’il compose (P3) : 1 composition par progression au lieu de N |
| Partage du `World` | Inutile pour lire | Nécessaire (`Progressor` détient `I`) | Nécessaire s’il lit le `World` |
| Borne haute de durée de vie | Sans objet après transfert (mais l’emplacement existe toujours en amont) | À définir | À définir s’il extrait |
| Textes | Citée par ADR-000 pt 3 (`world.execute()`, non implémenté) | Citée par ADR-000 pt 3 ; droit de lecture par l’assemblage écrit nulle part (C13) | Citée par ADR-000 pt 3 ; dépend de P2 ou P3 |

- &#91;ADR\] Dans les trois cas : réception après progression complète, au plus une fois, aucune sans itération, présentation répétable (R03 addendum) ; ni propriété partagée ni type de Plateforme dans les données qui franchissent (ADR-000 pt 3).
- &#91;INT\] P est à la fois une lecture de Ressource et un appel nommé : F2 et F3-extraction diffèrent par le contrat exposé (accès à la donnée ou opération), pas par le flux mémoire.
- **Arbitrage Q3** \[ARB\] : F2. Le tableau ci-dessus conserve la comparaison qui l’a précédé. Aucune signature d’API n’est figée.

## 5. Conséquences normatives et questions ouvertes

### Textes à clarifier (aucun n’est modifié)

| Texte | Conséquence | Arbitrage |
| --- | --- | --- |
| ADR-S01 pt 3 | Nécessaire : `renderer.compose()` désigne la composition interne au modèle | Q1 |
| ADR-S01 pts 1 et 7 | Même clarification : le Renderer compté comme infrastructure créée n’a pas d’objet propre | Q1 |
| ADR-000, statut et pt 3 | Les deux points ouverts sont arbitrés : relation de composition et forme F2. La règle sur la propriété partagée est inchangée | Q1, Q3 |
| ADR-R03, addendum | La règle arrêt ou erreur, déclarée non fixée, est arbitrée ; la porter comme règle d’orchestration. La forme de franchissement n’y est plus ouverte | Q3, Q4 |
| ADR-005 pt 4, `01-runtime-ecs.md` §4, `02-concepts.md` | Contrat de sortie propre à `Frame`, lisible après son tick jusqu’à la réception ; les autres données transitoires sont inchangées. « Au sein d’une ou plusieurs phases » à préciser pour ce cas | Q2 |
| Droit de lecture par l’assemblage | Écrit nulle part (C13) ; à porter avec F2 | Q2, Q3 |

ADR-R02 pt 3 ne demande aucune retouche.

### Questions ouvertes avant la spécification de la Plateforme \[?\]

Liste reprise des investigations, non réexaminée ici.

- Conduite si l’emplacement `Frame` est vide.
- Politique d’arrêt de l’adaptateur : présenter ou non, avant la sortie, la dernière `Frame` reçue sur `Stopped`.
- Erreurs fatales fenêtre ou GPU, résultat rendu à `main`, ordre de destruction.
- Déclencheur de présentation, redimensionnement et états de surface ; R03 pt 1 (« exclusivement ») face aux signaux de redimensionnement.
- S01 pt 4 : « GPU au sens pilote » face au Backend séparé (formulation, sans rouvrir G1).
- Sémantique d’une `Contribution` : unités, origine, couleur, recouvrement.
- Origine de la couleur de fond `#333333`.
- Conversion de `Deadline` si `checked_add` rend `None` ; exécuteur de l’initialisation graphique.
- Valeurs de q, K, M ; capacités ; type d’événement ; noms et emplacements des crates.
- Contrôle de type des signatures A′ complètes sous Rust 1.100.0.

## 6. Éléments à faire figurer dans les futurs contrats

**Adaptateur**

- Condition de réception selon la table Q4, évaluée sur `state` et `iterations`.
- Ordre : retour de `progress()`, réception, demande de redessin, attente ; sur `Stopped`, réception due avant la sortie.
- Sur `Failed` : aucune réception ; cause retirée par `take_error()`.
- Discipline d’emprunt : aucun `Ref` / `RefMut` vivant à l’entrée de `progress()` ; non-réentrance (S02 pts 4 et 9).
- Conduite si `get()` rend `None`.
- Interdiction de remettre depuis `I` ou par itération.
- Pilote événementiel : Q4 s’applique sur le compte rendu de `progress()`. Le raccordement de `run_blocking` est hors du chantier actuel.

**Backend**

- Réception synchrone d’une représentation valide ; aucune référence retenue.
- Aucune connaissance de `ProgressState`.
- État retenu : capacité fixée avant la boucle, cohérente avec `CAP` ; conversion sans allocation (revue, ADR-000 pt 1).
- Réception et présentation séparées ; `present` sans accès au `World`.
- État avant la première réception.
- Aucun retour vers l’ECS (R03 pt 5) ; ordre des contributions non contractuel (`frame.rs`).
