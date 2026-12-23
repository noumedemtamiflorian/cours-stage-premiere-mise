# JOUR 3 — Initiation au Multimètre (100 % sécurité), Consommables & Entretien préventif

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Mesures électriques de base, maintenance préventive, traçabilité.  
> **Objectifs du jour** :  
> - Utiliser un **multimètre en toute sécurité** (hors tension ou très basse tension continue DC).  
> - Manipuler proprement les **toners CMJN** et le **bac récupérateur de toner usagé**.  
> - Réaliser un **entretien préventif complet** (vitre, fente de lecture, rouleaux, carrosserie) avec copie avant/après.  
> - Lire les **compteurs** et remplir une **première fiche d'intervention du cahier de maintenance**.

---

## PARTIE 1 — COURS COMPLET DU JOUR 3

### 1.1 Initiation au multimètre (100 % sécurité)

Le **multimètre** est l'outil de base du technicien pour vérifier si un fil/fusible est coupé ou si une pile fournit encore de l'énergie.

#### Schéma simple d'un multimètre

![Prise en main du multimètre — 100 % sécurité](schemas/j3_multimetre_securite.png)

#### Branchement des cordons
- **Cordon NOIR** → toujours dans la borne **`COM`**.
- **Cordon ROUGE** → toujours dans la borne **`VΩmA`** (ou **`VΩ`**) pour tous les tests du stage.
- **Borne `10A` (ou `A`)** → **INTERDITE** pendant tout le stage.

#### Les 3 seuls réglages utiles à l'atelier

| Symbole sur la molette | Nom de la fonction | Condition obligatoire | Ce qu'on lit à l'écran |
|---|---|---|---|
| **`)))` ou `▶\|`** | **Continuité / Bip** | **HORS tension uniquement** | **BIP + valeur proche de 0** = le courant passe (bon). **Silence + `OL` ou `1`** = coupé. |
| **`Ω`** | **Résistance** | **HORS tension uniquement** | Valeur faible (proche de **0 Ω**) = bon contact. **`OL` ou `1`** = circuit ouvert / coupé. |
| **`V⎓` (calibre 20 V)** | **Tension continue (DC)** | **Très basse tension uniquement** (pile, petit adaptateur) | Ex. **`1.5 V`** (pile AA/AAA), **`9 V`** (pile carrée). Un signe **`-`** indique simplement que le rouge et le noir sont inversés. |

#### Les 4 règles strictes de sécurité avec le multimètre
1. **Jamais** sur une prise murale **220 V**, ni sur la carte d'alimentation interne d'une machine.
2. **Jamais** en mode **Bip (`)))`)** ou **Résistance (`Ω`)** sur un appareil branché ou sous tension (risque de détruire le multimètre).
3. **Jamais** le cordon rouge dans la borne **`10A`** pour mesurer une tension ou une pile.
4. Toujours **remettre la molette sur `OFF`** dès que la mesure est terminée.

---

### 1.2 Consommables Ricoh (Toners CMJN & Bac récupérateur)

Dans une multifonction laser couleur Ricoh, deux éléments sont manipulés régulièrement :

1. **Les 4 cartouches de toner (CMJN)** : **C**yan (bleu), **M**agenta (rouge), **J**aune et **N**oir.
   - Ne jamais forcer à l'insertion : chaque couleur possède son emplacement et un **détrompeur** mécanique.
   - Pour une cartouche neuve, l'agiter **doucement à l'horizontale** quelques fois avant de la poser afin de bien répartir la poudre.
   - Ne jamais toucher ni exposer longtemps à la lumière la surface brillante des **tambours**.
2. **Le bac récupérateur de toner usagé** :
   - Collecte la poudre en excès qui n'est pas transférée sur le papier.
   - Lorsqu'il est plein, la machine affiche un message et il faut le **remplacer proprement** (le garder droit, ne pas le secouer, ne pas le vider dans une poubelle ouverte).

> **Rappel obligatoire — Toner renversé**  
> **Ne pas utiliser d'aspirateur et ne pas souffler** sur la poudre. Essuyer doucement avec un **chiffon sec**, puis un **chiffon légèrement humide**. Se laver ensuite les mains à l'**eau froide** (l'eau chaude fait coller le toner sur la peau).

---

### 1.3 Entretien préventif d'une multifonction

La **maintenance préventive** consiste à nettoyer régulièrement une machine pour éviter les défauts de copie et les bourrages papier.

| Zone à nettoyer | Avec quoi nettoyer ? | Pourquoi ? | Précautions |
|---|---|---|---|
| **Grande vitre d'exposition** | Chiffon doux non pelucheux légèrement humidifié (produit vitre **sur le chiffon**, jamais sur la vitre) | Éliminer poussières, traces de doigts et correcteur qui apparaissent sur les copies. | Sécher ensuite avec un chiffon sec pour éviter les traces. |
| **Fente de lecture du chargeur (ADF)** | Même chiffon doux (bien insister sur la bande étroite à gauche) | **Cause n° 1 des traits noirs verticaux** en copie depuis le chargeur automatique. | Vérifier en passant délicatement le doigt (propre) ou à la lumière qu'il n'y a plus de point de colle/saleté. |
| **Rouleaux de prise papier (pick-up)** | Chiffon légèrement humide (eau tiède / produit adapté) — **machine éteinte et froide** | Enlever la poussière de papier qui rend le caoutchouc glissant (cause de patinage / « pas de prise papier »). | Laisser bien sécher avant de remettre du papier et de rallumer. |
| **Carrosserie & panneau tactile** | Chiffon doux sec ou très légèrement humide | Présenter une machine propre (indispensable avant livraison / vente). | Ne jamais pulvériser de liquide directement sur l'écran ou les grilles de ventilation. |

---

### 1.4 Compteurs & Fiche d'intervention du Cahier de Maintenance

#### Comment lire les compteurs sur une Ricoh ?
Sur le panneau de commande, appuyer sur la touche **Compteur** (*Counter* / icône dédiée) pour afficher :
- **Total** : nombre global de pages produites par la machine depuis sa mise en service.
- **Noir & Blanc (N&B)** et **Couleur** : permet de suivre la consommation réelle.

> **Interdiction stricte** : la **remise à zéro des compteurs** et le **mode service (SP)** sont formellement réservés au technicien / tuteur.

#### La règle d'or après chaque intervention
**Pas d'intervention sans trace écrite !** Dès qu'un entretien préventif, une configuration ou un dépannage est terminé, on remplit la **fiche d'intervention du cahier de maintenance** (date, machine, numéro de série, compteurs, travaux effectués, validation et signature).

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 3)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. Chacun réalise à tour de rôle les manipulations au multimètre et le nettoyage, puis remplit **sa propre fiche**.

### Exercice 1 — Mesures sécurisées au multimètre (100 % hors tension ou pile)

Rappel : cordon **NOIR sur `COM`**, cordon **ROUGE sur `VΩmA`**. Complétez le tableau après chaque test :

| N° | Test réalisé | Position de la molette choisie | Affichage / Bip observé | Conclusion (Prêt / Bon / Usé / Coupé) |
|---|---|---|---|---|
| **1** | Faire toucher les pointes rouge et noire ensemble *(vérification du multimètre)* | | | |
| **2** | Mesurer la tension d'une **pile** (1,5 V ou 9 V) | | | |
| **3** | Tester la continuité d'un **câble ou fil débranché** | | | |
| **4** | Tester la continuité d'un **fusible démonté** posé sur la table | | | |

**Question de sécurité** : Pourquoi ne doit-on **jamais** utiliser le mode Bip (`)))`) sur un appareil encore branché au secteur ?  
→ __________________________________________________________________________

---

### Exercice 2 — Entretien préventif complet (avec copie test avant / après)

Choisissez une Ricoh de formation avec votre tuteur (`MP C307`, `MP C3003`, `MP C4503` ou `MP C5503`) :

1. **Avant le nettoyage** :
   - Faites **1 copie test depuis la grande vitre** (écrire `AVANT - VITRE` au dos).
   - Faites **1 copie test depuis le chargeur ADF** (écrire `AVANT - CHARGEUR` au dos).
   - Notez les défauts visibles (traces, points, traits verticaux, salissures) :  
     → ______________________________________________________________________
2. **Nettoyage méthodique** (cochez chaque étape réalisée) :
   - [ ] Nettoyage de la **grande vitre d'exposition** (chiffon sur produit, puis séchage).
   - [ ] Nettoyage soigné de la **fente de lecture du chargeur (ADF)**.
   - [ ] Observation des **toners CMJN** et du **bac récupérateur** (sans ouvrir les tambours).
   - [ ] Machine **éteinte et froide** : nettoyage des **rouleaux de prise papier** accessibles.
   - [ ] Nettoyage de la **carrosserie** et du **panneau tactile**.
3. **Après le nettoyage** :
   - Rallumez la machine et refaites **1 copie vitre** (`APRÈS - VITRE`) + **1 copie chargeur** (`APRÈS - CHARGEUR`).
   - Comparez les copies **AVANT / APRÈS** : les traces ont-elles disparu ?  
     → ______________________________________________________________________
   - Relevez les **compteurs** sur le panneau :
     - N&B : _______________ &nbsp;&nbsp; Couleur : _______________ &nbsp;&nbsp; Total : _______________

---

### Exercice 3 — Première Fiche d'intervention du Cahier de Maintenance

Complétez cette fiche au propre ci-dessous pour votre entretien du jour, puis **recopiez-la dans le cahier de maintenance de l'atelier** (avec visa du tuteur) :

```text
================================================================
         FICHE D'INTERVENTION — CAHIER DE MAINTENANCE
================================================================
Date : ____ / ____ / 202__        Heure début : ____  Fin : ____
Intervenant(s) : _______________________________________________

MACHINE
Modèle Ricoh : [ ] MP C307  [ ] MP C3003  [ ] MP C4503  [ ] MP C5503
N° de série  : _________________________________________________
Compteurs    : N&B : __________   Couleur : __________   Total : __________
Adresse IP   : ___ . ___ . ___ . ___  (laisser vide si non vu)

TYPE D'INTERVENTION
[ ] Entretien préventif (nettoyage)
[ ] Installation / Configuration réseau ou mobile
[ ] Dépannage / Résolution d'anomalie

1. SYMPTÔME CONSTATÉ (ou état initial avant entretien) :
________________________________________________________________
________________________________________________________________

2. DIAGNOSTIC & CAUSE IDENTIFIÉE :
________________________________________________________________
________________________________________________________________

3. INTERVENTION RÉALISÉE (actions et pièces/consommables) :
________________________________________________________________
________________________________________________________________

4. TESTS DE VALIDATION APRÈS INTERVENTION
[ ] Copie vitre OK       [ ] Copie chargeur OK
[ ] Impression PC OK     [ ] Test réseau (ping) OK
[ ] Impression mobile OK [ ] Scan vers smartphone OK
[ ] Propreté machine et atelier OK

5. OBSERVATIONS / À SIGNALER AU TECHNICIEN :
________________________________________________________________

Signature intervenant(s) : ______________   Visa tuteur : ______
================================================================
```

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Dans quelles bornes du multimètre branche-t-on le **fil noir** et le **fil rouge** pour tester une pile ou un fusible ?  
   → Noir : ___________ &nbsp;&nbsp;&nbsp; Rouge : ___________
2. Que signifie l'affichage **`OL`** (ou **`1`**) sans bip lorsque l'on teste un **fusible démonté** en mode continuité ?  
   → ________________________________________________________________________
3. Où doit-on pulvériser le produit de nettoyage avant de nettoyer la vitre du scanner ?  
   → ________________________________________________________________________
4. Quelle est la **cause n° 1 d'un trait noir vertical** sur toute la hauteur d'une copie passée par le chargeur ?  
   → ________________________________________________________________________
5. À quelle température d'eau doit-on se laver les mains après avoir touché du **toner**, et pourquoi ?  
   → ________________________________________________________________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 3

### Corrigé Exercice 1 (Multimètre)
1. **Pointes rouge + noire** : molette **`)))` / Bip** → **BIP + valeur proche de 0** → *Multimètre prêt et cordons en bon état*.
2. **Pile (1,5 V ou 9 V)** : molette **`V⎓` calibre 20 V** → environ **1,5 V** ou **9 V** (neuve) ; en dessous de ~1,2 V / ~7,5 V → *usée*.
3. **Câble ou fil débranché** : molette **`)))` / Bip** → **BIP** = *fil continu / bon* ; **silence + `OL`** = *fil coupé*.
4. **Fusible démonté** : molette **`)))` / Bip** → **BIP** = *fusible bon* ; **silence + `OL`** = *fusible grillé*.
- **Question de sécurité** : Le mode Bip envoie un petit courant interne ; sur un appareil sous tension, le courant extérieur peut **endommager/griller le multimètre** et créer un **risque électrique**.

### Corrigé Mini-quiz (5 questions)
1. Fil noir sur **`COM`**, fil rouge sur **`VΩmA`** (ou **`VΩ`**).
2. Le circuit est **ouvert / coupé** : le **fusible est grillé** et doit être remplacé.
3. **Sur le chiffon** (jamais directement sur la vitre ni sur la machine, pour éviter les infiltrations dans l'électronique).
4. Une **saleté, poussière ou trace de correcteur sur la fente de lecture du chargeur (ADF)**.
5. À l'**eau froide**, car l'eau chaude fait fondre et coller la poudre de toner sur la peau.
