# Notes — index et statuts

Ce dossier conserve les investigations, dossiers d'arbitrage et rapports de travail qui ont accompagné la conception de Verbum.

Ces notes sont des documents de provenance. Elles ne remplacent ni les documents fondateurs, ni les ADR adoptées, ni les spécifications qui portent les contrats courants. Une note conservée ici n'est pas nécessairement un travail encore ouvert.

**État de l'index : 2 janvier 2027.**

## Statuts

| Statut | Sens |
|---|---|
| **Archive de travail** | Travail achevé ; conservé pour expliquer les arbitrages et vérifications réalisés. |
| **Dossier de provenance** | Conserve le raisonnement, les preuves ou les arbitrages ayant alimenté les documents de référence. |
| **Audit historique** | Décrit fidèlement un état antérieur du code ou de la conception ; ses constats ne décrivent pas nécessairement l'état courant. |
| **Préparation remplacée** | Page d'axes antérieure à la rédaction ou à l'adoption des ADR concernés ; ne constitue plus une liste de décisions à prendre. |
| **Candidat provisoire** | Orientation technique réversible, qui demande encore validation dans l'intégration réelle. |

## Index

| Document | Statut | Objet et rôle actuel |
|---|---|---|
| [`adr-w01-workspace-report.md`](adr-w01-workspace-report.md) | **Archive de travail** | Compte rendu des arbitrages et vérifications ayant accompagné ADR-W01, adoptée le 7 novembre 2026. ADR-W01 fait autorité ; cette note conserve les éléments de travail écartés de l'ADR. |
| [`frame-arbitration-file.md`](frame-arbitration-file.md) | **Dossier de provenance** | Dossier du 1er janvier 2027 sur la production, la durée de vie, le franchissement et la réception de `Frame` (Q1–Q4). Conserve les preuves et le raisonnement ; les décisions portées depuis dans les ADR et la spécification prévalent. Les anciennes sections de suivi ne sont pas un backlog courant. |
| [`native-platform-architecture-investigation.md`](native-platform-architecture-investigation.md) | **Dossier de provenance** | Investigation consolidée du 25 novembre 2026. Source historique des arbitrages G1 et A′, notamment de la responsabilité de l'adaptateur dans la création et le cycle de vie de la fenêtre. La spécification de Plateforme native expose désormais ces règles et leur statut ; cette note en conserve la provenance. |
| [`native-platform-investigation.md`](native-platform-investigation.md) | **Audit historique** | Audit du 28 novembre, révisé le 1er décembre 2026, sur l'état du moteur avant les arbitrages finaux et la spécification native. Ses matrices de points ouverts décrivent cet état ancien : ne pas les reprendre comme backlog courant. |
| [`page-axes-shell-boucle-presentation.md`](page-axes-shell-boucle-presentation.md) | **Préparation remplacée** | Page d'axes révision 2 du 10 novembre 2026, préparatoire à S02, S04 et à une éventuelle S05. Les contrats adoptés et la spécification courante priment ; les options rejetées ou questions anciennes ne sont pas à réexaminer sans motif concret. |
| [`page-axes-shell-s-temporal-policy.md`](page-axes-shell-s-temporal-policy.md) | **Préparation remplacée** | Page d'axes révision 4 du 11 novembre 2026, préparatoire à ADR-S04. Elle conserve les comparaisons et le raisonnement antérieurs à l'ADR ; elle ne constitue plus une liste de décisions temporelles à prendre. |
| [`technology-selection-note.md`](technology-selection-note.md) | **Candidat provisoire** | Sélection expérimentale réversible de `winit + wgpu`, établie les 8–9 novembre 2026. Ce n'est ni un ADR ni une validation de l'intégration. Revoir versions, compatibilité avec la toolchain et adéquation au Shell réel avant d'ajouter ces dépendances. |

## Lire les notes avec les documents de référence

Pour la conception native, commencer par :

- [Spécification — Plateforme native](../architecture/specifications/native-platform.md) : document de conception central, encore proposé et soumis à validation au 2 janvier 2027.
- Les ADR adoptées auxquelles cette spécification renvoie : elles priment sur les notes en cas de divergence.

Puis consulter une note uniquement pour son rôle propre :

- **Comprendre la provenance de G1, A′ ou de la fenêtre :** `native-platform-architecture-investigation.md`.
- **Retrouver les preuves et le raisonnement Q1–Q4 :** `frame-arbitration-file.md`.
- **Comprendre pourquoi un ancien point semblait ouvert ou pourquoi une option a été écartée :** les investigations et pages d'axes historiques.
- **Réexaminer la pile graphique candidate :** `technology-selection-note.md`, en la confrontant au code et à la toolchain actuels.

Ce dossier n'est pas le suivi des tâches en cours. Les questions encore ouvertes pour la Plateforme native sont recensées dans le § 8 de la spécification, avec leurs dépendances ; il faut utiliser cette liste plutôt que les anciennes matrices des investigations.
