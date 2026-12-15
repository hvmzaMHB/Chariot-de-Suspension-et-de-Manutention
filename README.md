# Automatisation d'un Chariot Élévateur à Pinces — Siemens S7-315-2 DP

Projet d'automatisation modulaire développé en langage **LADDER (CONT)** sous **TIA Portal** pour une CPU **Siemens S7-315-2 DP**.

---

## Fonctionnement général

Le système pilote un **chariot mobile équipé d'un élévateur vertical et d'un préhenseur (pinces)** selon deux modes d'exploitation (**Manuel** et **Automatique**), tout en intégrant la surveillance des conditions de sécurité et des capteurs de position.

### 1. Organisation de l'exécution cyclique (`OB1`)
À chaque cycle de la CPU **S7-315-2 DP**, le programme exécute les blocs selon une séquence structurée :
1. **Sélection du mode :** évalue les sélecteurs et les conditions générales (`Systeme_OK`) afin d'activer `Mode_Manu` ou `Mode_Auto`.
2. **Mode Manuel :** actif lorsque `Mode_Manu` est vrai, il permet de piloter individuellement les mouvements de l'opérateur (montée/descente de l'élévateur, actionnement des pinces, translation gauche/droite) via les consignes manuelles (`Man_...`).
3. **Mode Automatique :** actif lorsque `Mode_Auto` est vrai, il déroule un cycle séquentiel piloté par variable d'étape (`Etape` mise à jour via `MOVE`), combinant temporisations de `10 s` et comptage de pas sur `detec_pas` pour élaborer les commandes automatiques (`Cmd_...`).
4. **Centralisation des sorties (`FC_Actionneurs`) :** regroupe les commandes issues des modes Automatique et Manuel, applique les verrouillages de sécurité (`Systeme_OK`, capteurs de fin de course, exclusion mutuelle des mouvements opposés) et commande **exclusivement** les sorties physiques `%Q0.3` à `%Q0.7`.

### 2. Cycle séquentiel en Mode Automatique
Une fois le cycle automatique engagé (`Etape = 0` → `10`), l'enchaînement des opérations s'effectue comme suit :
- **Étape `10` (Descente 1) :** descente de l'élévateur jusqu'à la détection de la butée basse (`elev_B`), puis passage à l'étape `20`.
- **Étape `20` (Action pince 1 — `10 s`) :** maintien de l'action sur les pinces pendant `10 s`, puis passage à l'étape `30`.
- **Étape `30` (Montée 1) :** remontée de l'élévateur jusqu'à la butée haute (`elev_H`), puis passage à l'étape `40`.
- **Étape `40` (Translation vers la droite par pas) :** déplacement vers la droite avec comptage des impulsions de `detec_pas` jusqu'à atteindre le nombre de pas requis (ou la fin de course droite `fc_Dr`), puis passage à l'étape `50`.
- **Étape `50` (Descente 2) :** descente de l'élévateur jusqu'à `elev_B`, puis passage à l'étape `60`.
- **Étape `60` (Action pince 2 — `10 s`) :** temporisation de `10 s` sur les pinces, puis passage à l'étape `70`.
- **Étape `70` (Montée 2) :** remontée de l'élévateur jusqu'à `elev_H`, puis passage à l'étape `80`.
- **Étape `80` (Retour position initiale `REF`) :** retour vers la gauche jusqu'à la fin de course gauche `fc_Ga`, puis réinitialisation de `Etape` à `0` pour un nouveau cycle.

### 3. Sécurité et pilotage des sorties physiques (`%Q0.3` – `%Q0.7`)
- **Affectation centralisée :** chaque sortie physique (`%Q0.3` à `%Q0.7`) est pilotée depuis un point unique (`FC_Actionneurs`), garantissant la clarté de la logique et la facilité de maintenance.
- **Verrouillages et interdictions :** chaque commande est subordonnée à `Systeme_OK`, limitée par les capteurs de fin de course correspondants (`elev_H`, `elev_B`, `fc_Ga`, `fc_Dr`) et protégée contre l'activation simultanée de mouvements opposés (montée/descente et gauche/droite).

---

## Architecture des blocs
- **`DB_Chariot`** : centralise les variables d'état, modes de marche, consignes manuelles/automatiques, numéro d'étape et paramètres de cycle.
- **Bloc de sélection de mode** : gère l'aiguillage entre `Mode_Manu` et `Mode_Auto` ainsi que l'état `Systeme_OK`.
- **Bloc Mode Manuel** : traite les commandes manuelles de l'opérateur.
- **Bloc Mode Automatique** : assure la gestion des étapes (`0` à `80`), les temporisations (`10 s`) et le comptage de pas (`detec_pas`).
- **`FC_Actionneurs`** : consolide les demandes Auto/Manu, applique les verrouillages et commande les sorties `%Q0.3` à `%Q0.7`.

---

