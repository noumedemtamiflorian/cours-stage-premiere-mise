# JOUR 4 — Sertissage RJ45 (T568B), Couches OSI 1 & 2, Routeur (LAN/WAN) & Cycle Laser Couleur

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Modèle OSI (couches 1 et 2), câblage RJ45, principe d'impression laser couleur.  
> **Objectifs du jour** :  
> - Comprendre simplement les **couches 1 et 2** du modèle OSI appliquées à une imprimante réseau.  
> - Sertir, vérifier et étiqueter un **câble droit RJ45 (norme T568B)**.  
> - Distinguer les **ports LAN** et le **port WAN** sur le routeur d'atelier.  
> - Expliquer les **5 étapes du cycle laser couleur (CMJN)** et situer l'origine d'un défaut d'image.

---

## PARTIE 1 — COURS COMPLET DU JOUR 4

### 1.1 Modèle OSI — Couches 1 et 2 appliquées à l'atelier

Pour qu'un ordinateur et une imprimante Ricoh puissent communiquer sur un réseau, les techniciens découpent la communication en **couches** (modèle OSI). Aujourd'hui, on étudie les deux premières :

| Couche OSI | Nom | Ce qu'elle représente concrètement à l'atelier | Exemple de panne |
|---|---|---|---|
| **Couche 1** | **Physique** | Tout ce qu'on peut toucher : **câble Ethernet (4 paires torsadées)**, connecteurs **RJ45**, signal électrique dans les fils. | Fil coupé, connecteur mal serti, câble débranché → **voyant LED éteint**. |
| **Couche 2** | **Liaison** | Échange direct entre appareils voisins sur le réseau local (via les ports LAN du routeur/switch), **adresse MAC** unique de la carte réseau Ricoh, **voyants de lien/activité**. | Mauvais port (câble sur WAN), port désactivé, mauvaise négociation de lien. |

> *Astuce* : avant d'accuser un ordinateur ou un pilote, le technicien vérifie **toujours en premier** la couche 1 (câble bien enclenché et sain) puis la couche 2 (voyant LED allumé sur le port LAN).

---

### 1.2 Sertissage d'un câble droit RJ45 (Norme T568B)

Un câble réseau Ethernet contient **8 fils** regroupés en **4 paires torsadées** (Orange, Vert, Bleu, Marron).  
Pour un **câble droit** (utilisé pour relier un PC ou une Ricoh au routeur), les **deux extrémités** doivent avoir **exactement le même ordre** de couleurs.

#### Orientation du connecteur RJ45
Tenez la fiche RJ45 transparente **languette (clip de verrouillage) vers le bas** (cachée derrière), fils face à vous, et lisez les broches de **gauche à droite (1 à 8)** :

![Sertissage câble droit RJ45 — norme T568B](schemas/j4_rj45_t568b.png)

#### Tableau exact des couleurs — Norme T568B

| Broche | Couleur du fil | Mémo |
|---|---|---|
| **1** | **Blanc-Orange** | Paire orange |
| **2** | **Orange** | Paire orange |
| **3** | **Blanc-Vert** | Paire verte (séparée) |
| **4** | **Bleu** | Paire bleue (au milieu) |
| **5** | **Blanc-Bleu** | Paire bleue (au milieu) |
| **6** | **Vert** | Paire verte (séparée) |
| **7** | **Blanc-Marron** | Paire marron |
| **8** | **Marron** | Paire marron |

#### Les 6 étapes d'un sertissage propre
1. **Dénuder** la gaine extérieure sur environ **2 à 3 cm** (sans entailler l'isolant des petits fils).
2. **Détorsader et trier** les 8 fils bien plats dans l'ordre exact **T568B**.
3. **Couper bien droit** tous les fils à la même longueur (environ **1,3 cm** hors de la gaine).
4. **Glisser dans la fiche RJ45** (languette vers le bas) jusqu'à ce que :
   - les **8 fils touchent le fond** de la fiche ;
   - la **gaine extérieure entre légèrement** sous la petite cale de serrage.
5. **Vérifier par transparence** l'ordre des 8 couleurs avant de serrer.
6. **Sertir fermement** avec la pince à sertir (faire la même chose à l'autre extrémité), puis **tester la continuité** des fils.

---

### 1.3 Le Routeur d'atelier : Ports LAN vs Port WAN

![Routeur d'atelier — ports LAN vs port WAN](schemas/j4_routeur_lan_wan.png)

- **Ports LAN (`LAN 1`, `LAN 2`, `LAN 3`, `LAN 4`)** : forment notre **réseau local**. On y branche **le PC** et **les imprimantes Ricoh** pour qu'ils puissent communiquer entre eux.
- **Port WAN** : sert uniquement à recevoir l'**arrivée Internet** (depuis un modem/box). **Erreur fréquente** : si une Ricoh est branchée sur le port WAN, le PC ne la détectera jamais.
- **Que disent les voyants LED près des ports LAN ?**
  - **Fixe** : lien physique et liaison établis (couches 1 & 2 OK).
  - **Clignotant** : des données circulent actuellement entre les appareils.
  - **Éteint** : câble débranché, défectueux ou appareil éteint.

---

### 1.4 Le Cycle d'impression Laser Couleur (CMJN) — 5 étapes

Une imprimante laser couleur mélange **4 poudres de toner** (**C**yan, **M**agenta, **J**aune, **N**oir) en **5 étapes successives** pour créer une page imprimée :

![Les 5 étapes du cycle d'impression laser couleur CMJN](schemas/j4_cycle_laser_cmjn.png)

1. **Charge** : un rouleau applique une **charge électrique uniforme** sur le tambour (cylindre photosensible).
2. **Exposition (Laser)** : le faisceau laser éclaire et « dessine » l'image invisible en modifiant la charge là où il doit y avoir de l'encre *(bloc laser interdit d'ouverture)*.
3. **Développement** : le **toner** (poudre chargée électriquement) se dépose uniquement sur les zones dessinées par le laser.
4. **Transfert** : les images des 4 couleurs (**C, M, J, N**) sont superposées sur la **courroie de transfert**, puis transférées ensemble sur la **feuille de papier**.
5. **Fixation (Four)** : la feuille passe entre les rouleaux chauds du **four (160–190 °C)** qui font fondre et écrasent le toner pour le fixer définitivement sur le papier.

#### Clé de diagnostic rapide — Les 3 questions d'or sur une page de test couleur
Lorsque vous observez un défaut sur une page (tache, bande, trait, couleur manquante), posez toujours ces **3 questions** :
1. **Le défaut est-il présent uniquement en copie (pas en impression PC) ?**  
   → Si **oui** (copie seule) : la panne vient du **scanner** (vitre ou fente de lecture du chargeur).
2. **Le défaut touche-t-il 1 seule couleur ou les 4 couleurs ?**  
   → **1 seule couleur** (ex. le Magenta manque) : cartouche de toner, tambour ou bloc de **cette couleur**.  
   → **Les 4 couleurs** (ou image délavée/non fixée partout) : transfert, four ou papier humide/inadapté.
3. **Le défaut se répète-t-il à intervalle régulier sur la hauteur de la page ?**  
   → Si **oui** (ex. un point tous les quelques centimètres) : saleté ou marque sur un **rouleau ou tambour** qui tourne.

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 4)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. **Chacun sertit, teste et étiquette son propre câble RJ45** et complète sa propre fiche.

### Exercice 1 — Sertissage, contrôle et test d'un câble droit RJ45 (T568B)

Réalisez **1 câble droit RJ45** selon la norme **T568B**. Faites contrôler chaque étape avant et après sertissage :

| Étape de contrôle | Bout A | Bout B |
|---|---|---|
| [ ] Gaine extérieure entrée légèrement **à l'intérieur** de la fiche | [ ] OK | [ ] OK |
| [ ] Les **8 fils** arrivent bien **au fond** de la fiche | [ ] OK | [ ] OK |
| [ ] Ordre **T568B** exact (languette vers le bas, gauche → droite) | [ ] OK | [ ] OK |
| [ ] Connecteur serti fermement (ne bouge pas en tirant légèrement) | [ ] OK | [ ] OK |
| [ ] Test de continuité (testeur RJ45 ou multimètre sur les broches) | [ ] OK / [ ] À refaire | |
| [ ] Étiquette collée au nom du stagiaire sur le câble | [ ] OK | |

**Visa du tuteur sur le câble** : [ ] Validé &nbsp;&nbsp; [ ] À refaire &nbsp;&nbsp; Signature : _____________

---

### Exercice 2 — Repérage et test sur le Routeur (LAN vs WAN)

1. Repérez à l'arrière du routeur d'atelier le port **WAN** et les ports **LAN**.
2. Avec votre câble validé, reliez une Ricoh (allumée) sur un **port LAN**, et le PC sur un autre **port LAN**.
3. Observez les voyants LED du port LAN de la Ricoh :
   - Couleur / état constaté : _________________________________________________
   - Que signifie un voyant **clignotant** ? _____________________________________
4. Débranchez puis rebranchez le câble *(test couche 1)* : que fait le voyant LED ?  
   → ________________________________________________________________________
5. Que se passerait-il si quelqu'un branchait la Ricoh par erreur sur le port **WAN** ?  
   → ________________________________________________________________________

---

### Exercice 3 — Impression et analyse de 3 pages de test couleur

Imprimez une page de test couleur (ou page de configuration couleur) depuis une Ricoh, réalisez une copie couleur, et analysez **3 pages** (les vôtres ou des exemples remis par le tuteur) :

| Page analysée | Couleur(s) touchée(s) (C / M / J / N / Toutes / Aucune) | Défaut répété à intervalle régulier ? (Oui / Non) | Présent en copie / impression / les deux ? | Origine probable (scanner / bloc couleur / rouleau / OK) |
|---|---|---|---|---|
| **Page 1** | | | | |
| **Page 2** | | | | |
| **Page 3** | | | | |

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. À quelle **couche du modèle OSI** appartient un câble RJ45 coupé ou mal serti ?  
   → ________________________________________________________________________
2. Donnez dans l'ordre les **8 couleurs de la norme T568B** (broche 1 à 8) :  
   1 : _____________ &nbsp; 2 : _____________ &nbsp; 3 : _____________ &nbsp; 4 : _____________  
   5 : _____________ &nbsp; 6 : _____________ &nbsp; 7 : _____________ &nbsp; 8 : _____________
3. Sur quels ports du routeur (**LAN** ou **WAN**) doit-on brancher le PC et les imprimantes Ricoh ?  
   → ________________________________________________________________________
4. Citez dans l'ordre les **5 étapes du cycle laser couleur** :  
   1. _____________ → 2. _____________ → 3. _____________ → 4. _____________ → 5. _____________
5. Un trait noir apparaît en **copie depuis le chargeur**, mais **jamais en impression depuis le PC**. Quelle partie de la machine est en cause ?  
   → ________________________________________________________________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 4

### Corrigé Exercice 2 (Routeur)
- Voyant clignotant : **échange de données en cours** sur le réseau local.
- Câble débranché → voyant **éteint** (coupure couche 1) ; rebranché → voyant se rallume fixe puis clignote (couches 1 & 2 rétablies).
- Câble sur **WAN** : la Ricoh est isolée du réseau local ; le PC ne la détecte plus (pas de communication).

### Corrigé Exercice 3 (Clé d'analyse)
- Si page propre sans défaut → *Aucune / Non / OK*.
- Si défaut présent **en copie seule** → *Scanner (vitre ou fente de lecture du chargeur)*.
- Si **1 seule couleur** manque ou bave → *Cartouche toner, tambour ou bloc de cette couleur*.
- Si **répétition régulière** sur la feuille → *Rouleau ou tambour sale / marqué*.

### Corrigé Mini-quiz (5 questions)
1. **Couche 1 (Physique)**.
2. **1. Blanc-Orange — 2. Orange — 3. Blanc-Vert — 4. Bleu — 5. Blanc-Bleu — 6. Vert — 7. Blanc-Marron — 8. Marron**.
3. Sur les ports **LAN**.
4. **Charge → Exposition → Développement → Transfert → Fixation**.
5. Le **scanner** (plus précisément la **fente de lecture du chargeur ADF**).
