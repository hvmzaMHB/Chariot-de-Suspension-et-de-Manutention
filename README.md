# Automatisation d'un Chariot Élévateur à Pinces — Siemens S7-315-2 DP

Projet d'automatisation modulaire développé en langage **LADDER (CONT)** sous **TIA Portal** pour une CPU **Siemens S7-315-2 DP**. Le programme applique une règle stricte **sans bobines `Set / Reset`** en utilisant uniquement des **bobines simples `-( )-`**, des instructions `MOVE`, des temporisations (`TON`) et un comptage de pas (`CTU`).

---

## Fonctionnement général

Le système gère un **chariot mobile équipé d'un élévateur vertical et d'un préhenseur (pinces)** selon deux modes de marche (**Manuel** et **Automatique**) sous surveillance des conditions de sécurité et des capteurs de fin de course.

### 1. Organisation de l'exécution cyclique (`OB1`)
À chaque cycle de la CPU **S7-315-2 DP**, le programme exécute les blocs dans un ordre structuré :
1. **Sélection du mode :** évalue les sélecteurs et conditions générales (`Systeme_OK`) pour déterminer l'état actif (`Mode_Manu` ou `Mode_Auto`).
2. **Mode Manuel :** actif lorsque `Mode_Manu` est à `1`, il permet de commander individuellement les mouvements de l'opérateur (montée/descente élévateur, pinces, déplacement gauche/droite) via les demandes manuelles (`Man_...`).
3. **Mode Automatique :** actif lorsque `Mode_Auto` est à `1`, il exécute un cycle séquentiel complet par étapes (`Etape` mise à jour par `MOVE`), intégrant des temporisations de `10 s` et un comptage de pas sur `detec_pas` pour générer les commandes automatiques (`Cmd_...`).
4. **Centralisation des sorties (`FC_Actionneurs`) :** regroupe les demandes du mode Automatique et du mode Manuel, applique les verrouillages (`Systeme_OK`, capteurs de butée, interdiction de mouvements opposés) et pilote **exclusivement** les sorties physiques `%Q0.3` à `%Q0.7`.

### 2. Cycle séquentiel en Mode Automatique
Lorsque le cycle automatique est lancé (`Etape = 0` → `10`), le système enchaîne les opérations suivantes :
- **Étape `10` (Descente 1) :** activation de la descente de l'élévateur jusqu'à détection de la butée basse (`elev_B`) → passage à l'étape `20`.
- **Étape `20` (Action pince 1 — `10 s`) :** maintien de l'action sur les pinces pendant `10 s` → passage à l'étape `30`.
- **Étape `30` (Montée 1) :** remontée de l'élévateur jusqu'à la butée haute (`elev_H`) → passage à l'étape `40`.
- **Étape `40` (Translation vers la droite par pas) :** déplacement vers la droite en comptant les impulsions de `detec_pas` jusqu'à atteindre la consigne de pas (ou la fin de course droite `fc_Dr`) → passage à l'étape `50`.
- **Étape `50` (Descente 2) :** descente de l'élévateur jusqu'à `elev_B` → passage à l'étape `60`.
- **Étape `60` (Action pince 2 — `10 s`) :** temporisation de `10 s` sur les pinces → passage à l'étape `70`.
- **Étape `70` (Montée 2) :** remontée de l'élévateur jusqu'à `elev_H` → passage à l'étape `80`.
- **Étape `80` (Retour position initiale `REF`) :** déplacement vers la gauche jusqu'à la fin de course gauche `fc_Ga` → retour de `Etape` à `0`, prêt pour un nouveau cycle.

### 3. Sécurité et pilotage des sorties physiques (`%Q0.3` – `%Q0.7`)
- **Unicité d'écriture :** chaque sortie physique (`%Q0.3` à `%Q0.7`) n'est écrite qu'à un seul endroit dans tout le projet (`FC_Actionneurs`), ce qui facilite le diagnostic et évite les conflits de commande.
- **Verrouillages actifs :** toute action est conditionnée par `Systeme_OK`, arrêtée sur les capteurs de fin de course correspondants (`elev_H`, `elev_B`, `fc_Ga`, `fc_Dr`) et protégée contre l'activation simultanée de mouvements opposés (montée/descente et gauche/droite).

---

## Architecture des blocs
- **`DB_Chariot`** : variables d'état, modes, commandes manuelles/automatiques, numéro d'étape et paramètres de cycle.
- **Bloc de sélection de mode** : gestion de l'aiguillage `Mode_Manu` / `Mode_Auto` et `Systeme_OK`.
- **Bloc Mode Manuel** : traitement des commandes manuelles de l'opérateur.
- **Bloc Mode Automatique** : machine d'états (`0` à `80`), temporisation (`10 s`) et comptage de pas (`detec_pas`).
- **`FC_Actionneurs`** : consolidation Auto/Manu, verrouillages et affectation des sorties `%Q0.3` à `%Q0.7`.

---

## État d'avancement
- Logique modulaire en bobines simples `-( )-` et architecture des blocs structurées sous TIA Portal.
- Validation complète en simulation sous **S7-PLCSIM** à finaliser.
