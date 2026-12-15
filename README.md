# Automatisation d'un Chariot de Suspension et de Manutention — Siemens S7-315-2 DP

Projet d'automatisation industrielle développé en langage **LADDER (CONT)** sous **TIA Portal** pour une CPU **Siemens S7-315-2 DP** (gamme SIMATIC S7-300). Le programme implémente la conduite complète d'un **chariot de suspension et de manutention** à travers une architecture logicielle modulaire fondée sur des affectations directes (`-( )-`), des transitions d'états (`MOVE`), des temporisations (`TON`) et un comptage de pas (`CTU`).

---

## 1. Présentation du système

Le système automatisé est composé de deux sous-ensembles mécaniques complémentaires :
- **Partie 1 — Saisie et maintien :** un élévateur vertical (vérin double effet) équipé d'un préhenseur à deux pinces (vérin simple effet) assurant la prise et la dépose de pièces avec un maintien temporisé de `10 s`.
- **Partie 2 — Translation horizontale :** un chariot mobile entraîné par un moteur à courant continu à deux sens de marche (`80 V / 500 W`), se déplaçant à gauche et à droite selon un nombre de pas défini.

---

## 2. Architecture logicielle (TIA Portal)

Le programme est structuré autour d'un bloc d'organisation cyclique (`OB1`), d'un bloc de données global (`DB_Chariot`) et de fonctions spécialisées séparant la sélection des modes, le traitement séquentiel/manuel et la commande des sorties physiques :

- **`OB1` (Exécution cyclique) :** orchestre l'appel séquentiel des blocs à chaque cycle automate.
- **`DB_Chariot` (Bloc de données global) :** centralise les variables d'état (`Systeme_OK`, `Mode_Manu`, `Mode_Auto`), le numéro d'étape (`Etape`), les paramètres de pas (`Pas_Cible`, `Pas_Courant`) ainsi que les registres de commandes (`Cmd_...` et `Man_...`).
- **`FC_SelectMode` (Gestion des modes et sécurité) :** évalue les sélecteurs (`sel_auto`, `sel_manu`), l'arrêt d'urgence (`aur`), les boutons de conduite (`Bp_dcy`, `Bp_ar`) et valide l'état `Systeme_OK` ainsi que le mode actif.
- **`FB_ModeManu` / `FC_ModeManu` (Mode Manuel) :** actif lorsque `Mode_Manu = 1`, permet le pilotage individuel des mouvements de l'opérateur (montée/descente élévateur, ouverture pinces, translation gauche/droite).
- **`FB_ModeAuto` / `FC_ModeAuto` (Mode Automatique) :** actif lorsque `Mode_Auto = 1`, exécute le cycle automatique par machine d'états (`Etape` mise à jour par `MOVE`), intégrant les temporisations de `10 s` (`TON`) et le comptage de pas (`CTU` sur `detec_pas`).
- **`FC_Actionneurs` (Centralisation et verrouillages des sorties) :** consolide les demandes issues des modes Automatique et Manuel, applique les verrouillages de sécurité et commande **exclusivement** les sorties physiques `%Q0.3` à `%Q0.7`.

---

## 3. Fonctionnement général et cycle automatique

### Position initiale (`REF`) et modes de conduite
- **Position de référence (`REF`) :** chariot positionné en haut (`élev_H = 1`) et en butée gauche (`fc_Ga = 1`).
- **Arrêt d'urgence (`aur`) :** coupe l'alimentation des actionneurs tout en maintenant la pièce si elle est saisie ; la remise en service exige le déverrouillage de `aur` suivi d'une action volontaire d'initialisation (`Init`).
- **Arrêt de cycle / passage en manuel :** l'action sur `Bp_ar` ou le basculement sur `sel_manu` permet de terminer le cycle en cours et de ramener le chariot en position initiale `REF`.

### Déroulement séquentiel du cycle (`Etape` `0` → `80` → `0`)
1. **Étape `0` (Attente / `REF`) :** vérification des conditions initiales (`élev_H`, `fc_Ga`, `Systeme_OK`) et attente de l'ordre de départ cycle (`Bp_dcy`) en mode automatique → passage à l'étape `10`.
2. **Étape `10` (Descente 1) :** commande de descente de l'élévateur jusqu'à détection du niveau bas (`élev_B`) → passage à l'étape `20`.
3. **Étape `20` (Saisie pièce — `10 s`) :** actionnement et maintien du préhenseur pendant `10 s` (`TON`) → passage à l'étape `30`.
4. **Étape `30` (Montée 1) :** remontée de l'élévateur jusqu'au capteur haut (`élev_H`) → passage à l'étape `40`.
5. **Étape `40` (Translation vers la droite par pas) :** déplacement vers la droite avec comptage des impulsions de `detec_pas` (`CTU`) jusqu'à atteindre `Pas_Cible` (ou la fin de course droite `fc_Dr`) → passage à l'étape `50`.
6. **Étape `50` (Descente 2) :** descente de l'élévateur jusqu'au niveau bas (`élev_B`) → passage à l'étape `60`.
7. **Étape `60` (Dépose pièce — `10 s`) :** ouverture et maintien temporisé des pinces pendant `10 s` (`TON`) → passage à l'étape `70`.
8. **Étape `70` (Montée 2) :** remontée de l'élévateur jusqu'au capteur haut (`élev_H`) → passage à l'étape `80`.
9. **Étape `80` (Retour position initiale `REF`) :** translation vers la gauche jusqu'à la fin de course gauche (`fc_Ga`) → retour de `Etape` à `0`.

---

## 4. Table d'adressage des Entrées / Sorties

### Entrées API (Capteurs et pupitre)
| Symbole | Adresse | Désignation |
| :--- | :---: | :--- |
| `sel_auto` | `%I10.3` | Sélecteur du mode automatique |
| `sel_manu` | `%I10.4` | Sélecteur du mode manuel |
| `aur` | `%I10.5` | Bouton d'arrêt d'urgence |
| `Bp_ar` | `%I10.6` | Bouton-poussoir arrêt |
| `Bp_dcy` | `%I10.7` | Bouton-poussoir départ cycle |
| `pinc_Ouv` | `%I11.0` | Détecteur d'ouverture de la pince |
| `detec_pas` | `%I11.1` | Détecteur de passage (comptage d'un pas) |
| `élev_H` | `%I11.3` | Détecteur de niveau haut de l'élévateur |
| `élev_B` | `%I11.4` | Détecteur de niveau bas de l'élévateur |
| `fc_Dr` | `%I11.5` | Capteur de fin de course droite |
| `fc_Ga` | `%I11.6` | Capteur de fin de course gauche |

### Sorties API (Actionneurs via `FC_Actionneurs`)
| Symbole | Adresse | Désignation | Verrouillages intégrés |
| :--- | :---: | :--- | :--- |
| `MONT_ELEV` | `%Q0.3` | Montée de l'élévateur | `Systeme_OK`, non `élev_H`, non `DESC_ELEV` |
| `DESC_ELEV` | `%Q0.4` | Descente de l'élévateur | `Systeme_OK`, non `élev_B`, non `MONT_ELEV` |
| `OUV_PINC` | `%Q0.5` | Ouverture des deux pinces | `Systeme_OK` |
| `DEP_GA` | `%Q0.6` | Déplacement du chariot vers la gauche | `Systeme_OK`, non `fc_Ga`, non `DEP_DR` |
| `DEP_DR` | `%Q0.7` | Déplacement du chariot vers la droite | `Systeme_OK`, non `fc_Dr`, non `DEP_GA` |

---

## 5. Structure du dépôt & État d'avancement

```text
s7-315-chariot-manutention/
├── README.md
├── docs/
│   ├── architecture-s7-315.png
│   └── sujet-tp-chariot.pdf
└── tia-portal/
    └── (archive / fichiers sources du programme LADDER)
