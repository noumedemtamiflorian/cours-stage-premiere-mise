# JOUR 2 — Trajet du papier, Capteurs, Sécurités & Parallèle Système d'Alarme

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Détecteurs, capteurs, signalisation, architecture d'alarme.  
> **Objectifs du jour** :  
> - Suivre et expliquer le **trajet complet du papier** dans une Ricoh (et repérer les zones de bourrage **A, B, C, Z**).  
> - Reconnaître les **5 grandes familles de capteurs** d'une multifonction et leur rôle.  
> - Expliquer la chaîne **Capteur → Carte électronique → Message / Action** et la comparer à un **système d'alarme**.

---

## PARTIE 1 — COURS COMPLET DU JOUR 2

### 1.1 Rappel de sécurité avant toute ouverture de porte

- Pour **observer le trajet du papier**, la machine doit être **éteinte et complètement froide** (attendre le refroidissement du four).
- **Ne forcez jamais** sur les petits leviers ou bras en plastique à l'intérieur : ce sont des **capteurs fragiles** et des guides de papier.
- **Ne touchez ni au bloc laser, ni à la carte d'alimentation, ni aux pièces du four chaud.**
- Tout se fait **exclusivement à l'atelier** sur les machines de formation.

---

### 1.2 Le trajet du papier étape par étape

Lorsqu'une impression ou une copie est lancée, la feuille suit toujours un **chemin précis** de son bac jusqu'au bac de sortie :

![Trajet complet du papier dans une Ricoh](schemas/j2_trajet_papier.png)

#### Explication simple de chaque étape
1. **Bac papier** : contient la pile de feuilles (format A4 ou A3).
2. **Prise papier (rouleau de pick-up)** : rouleau en caoutchouc qui pousse la feuille du dessus vers l'intérieur.
3. **Séparation (patin ou rouleau de séparation)** : freine les feuilles suivantes pour éviter les doubles prises.
4. **Synchronisation (rouleaux de registre)** : la feuille s'arrête une fraction de seconde pour s'aligner parfaitement, puis repart **exactement** au moment où l'image est prête.
5. **Transfert d'image** : la courroie de transfert dépose le toner **CMJN** sur la feuille.
6. **Four (unité de fusion)** : deux rouleaux chauds pressent la feuille pour fixer définitivement la poudre.
7. **Sortie papier / Unité recto-verso (duplex)** : la feuille sort imprimée — ou, en mode recto-verso, est déviée vers un chemin de retour qui la retourne et la renvoie au niveau de la synchronisation.

#### Les repères de bourrage (A, B, C, Z) et la bonne méthode
Sur les étiquettes vertes/bleues collées à l'intérieur des portes Ricoh, on trouve des lettres qui indiquent **la zone du trajet papier** :
- **A / B / C** : zones internes du trajet papier (porte latérale, synchronisation, transfert, unité recto-verso) ou bacs papier. *(L'affectation exacte des lettres dépend du modèle : toujours lire le schéma collé dans la porte.)*
- **Z** : souvent associé au **four / sortie** ou à la **zone de retournement** selon la série.

> **Règle d'or pour dégager un bourrage (machine froide si près du four)** :  
> Toujours tirer la feuille **doucement, avec les deux mains, dans le sens normal de passage du papier**, sans la déchirer. Si un petit bout reste coincé devant un capteur, la machine continuera d'afficher *« Bourrage »*.

---

### 1.3 Les 5 familles de capteurs d'une imprimante Ricoh

Un **capteur** (ou détecteur) ne « réfléchit » jamais. C'est un simple **interrupteur ou œil électronique** qui envoie un signal *Oui / Non* (ou une valeur de température / niveau) à la carte électronique.

#### Schéma d'un capteur optique à fourche + bras (« drapeau »)
C'est le capteur le plus courant le long du trajet papier :

![Fonctionnement d'un capteur optique à fourche](schemas/j2_capteur_optique_fourche.png)
- **Pas de feuille** : la lumière traverse la fourche → la carte reçoit le signal *« Voie libre »*.
- **La feuille passe** : elle pousse le petit bras qui **coupe la lumière** → la carte reçoit le signal *« Feuille présente »*.
- **Comment la machine détecte un bourrage ?** Par **chronométrage** ! Si la feuille ne coupe pas le capteur à l'heure prévue (elle n'arrive pas), ou si elle reste bloquée devant trop longtemps (elle ne repart pas), la carte déclare un **bourrage papier** et arrête immédiatement les moteurs.

#### Tableau récapitulatif des 5 familles de capteurs

| Famille de capteur | À quoi il ressemble | Comment il fonctionne | Ce qu'il détecte (exemple) |
|---|---|---|---|
| **1. Capteur mécanique (micro-interrupteur)** | Petit bouton/contact en plastique ou métal près d'une porte | Porte fermée = contact fermé. Porte ouverte = contact ouvert. | Porte avant ouverte, porte latérale ouverte, bac mal enclenché. |
| **2. Capteur optique à fourche + bras (« drapeau »)** | Petit U noir avec un fin levier basculant | Le papier pousse le bras qui coupe un faisceau lumineux invisible. | Passage de la feuille, **détection de bourrage** (retard ou blocage). |
| **3. Détecteurs de présence et de format papier** | Petit bras posé sur la pile + languettes latérales dans le bac | Si le bac est vide, le bras descend et coupe le signal. Les guides actionnent des contacts selon le format. | **Bac vide**, format papier chargé (A4 / A3). |
| **4. Sonde thermique (thermistance) & thermostat** *(four)* | Petit composant fixé près du rouleau chauffant *(théorie uniquement)* | La thermistance mesure la chaleur en continu (**160–190 °C**). Le thermostat coupe tout en cas de surchauffe. | Machine prête à imprimer, surchauffe ou panne de chauffe (**code SC5xx**). |
| **5. Capteurs de toner et de densité couleur** | Petite fenêtre optique / capteur interne près des blocs CMJN | Mesure le niveau de poudre restant et la richesse des couleurs sur une mire interne. | **Toner presque vide / vide**, bac toner usagé plein, dérive couleur. |

---

### 1.4 Chaîne d'information & parallèle exact avec un Système d'Alarme

Une imprimante multifonction fonctionne **exactement selon la même architecture qu'un système d'alarme** :

![Chaîne d'information : imprimante Ricoh et système d'alarme](schemas/j2_chaine_alarme.png)

| Élément d'un système d'alarme | Équivalent exact dans une Ricoh | Rôle dans la sécurité |
|---|---|---|
| **Détecteur d'ouverture** (contact de porte / fenêtre) | **Capteur mécanique de porte** | Empêche la machine de tourner porte ouverte. |
| **Détecteur de passage / présence** (infrarouge) | **Capteur optique à fourche + bras** | Suit la feuille et détecte immédiatement un bourrage. |
| **Détecteur de chaleur / fumée** | **Thermistance & thermostat du four** | Surveille la température et coupe en cas de surchauffe. |
| **Centrale d'alarme** | **Carte électronique de commande** | Analyse les signaux et déclenche l'arrêt ou l'alerte. |
| **Sirène / voyant / écran de contrôle** | **Écran tactile + voyant + arrêt moteur** | Informe l'utilisateur du problème et localise la zone. |

> **Phrase clé à retenir** : **Capteur (information) → Carte (décision) → Message / Action (signalisation ou arrêt).**

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 2)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. Chaque stagiaire complète **sa propre fiche**.

### Exercice 1 — Suivi physique du trajet papier (machine éteinte et froide)

Ouvrez délicatement un bac papier et la porte latérale d'une Ricoh **éteinte et froide**. Repérez les éléments ci-dessous (sans forcer sur aucune pièce) :

| N° | Élément à observer | Vu sur la machine |
|---|---|---|
| 1 | Bac papier et guides latéraux de format (A4/A3) | [ ] |
| 2 | Rouleau de prise papier (pick-up) et zone de séparation | [ ] |
| 3 | Étiquette des zones de bourrage (repères **A, B, C, Z** ou schémas) | [ ] |
| 4 | Un petit bras/drapeau de capteur optique sur le passage du papier *(ne pas plier !)* | [ ] |
| 5 | Le contact mécanique de porte (qui s'enfonce quand on ferme la porte) | [ ] |
| 6 | L'emplacement du **four** en haut du trajet papier *(observer seulement)* | [ ] |

**Schéma du trajet papier à compléter** (numéros `[1]` à `[6]`) :  
*Mots à placer* : **Four (fixation)** / **Bac papier** / **Synchronisation** / **Sortie papier** / **Prise papier + séparation** / **Transfert d'image**

![TP Jour 2 — Trajet du papier à compléter](schemas/j2_trajet_papier_exercice.png)

---

### Exercice 2 — Tests de détection sans risque (machine allumée et froide)

**Sans lancer d'impression**, réalisez ensemble ces 4 tests simples et relevez ce qui se passe à l'écran (puis remettez tout en état normal après chaque test) :

| Test réalisé | Message exact affiché à l'écran | Type de capteur sollicité | Action de la machine (prête / bloquée / voyant) |
|---|---|---|---|
| **1.** Ouvrir la porte avant ou latérale | | | |
| **2.** Vider entièrement un bac papier et refermer | | | |
| **3.** Laisser un bac papier tiré d'environ 2 cm | | | |
| **4.** Déplacer un guide latéral dans un bac vide | | | |

---

### Exercice 3 — Parallèle Sécurités Imprimante ↔ Système d'Alarme

Complétez le tableau de correspondance :

| Dans une Ricoh | Dans un système d'alarme | Rôle dans la chaîne |
|---|---|---|
| Capteur mécanique de porte ouverte | | |
| | Détecteur infrarouge de passage | |
| Thermistance et thermostat du four | | |
| | Centrale d'alarme | |
| Message à l'écran + voyant + arrêt moteur | | |

**2 questions courtes de réflexion** :
1. Comment la carte électronique sait-elle qu'un **bourrage papier** s'est produit sur le trajet ?  
   → ________________________________________________________________________
2. Quel serait le risque pour l'utilisateur ou la machine si le **capteur de porte** restait bloqué en position « fermée » en permanence ?  
   → ________________________________________________________________________

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Dans quel sens doit-on tirer une feuille coincée lors d'un bourrage papier ?  
   → ________________________________________________________________________
2. À quoi sert l'étape de **séparation** juste après la prise papier ?  
   → ________________________________________________________________________
3. Comment fonctionne un **capteur optique à fourche + bras** ?  
   → ________________________________________________________________________
4. Quel composant du four coupe la chauffe par sécurité en cas de **surchauffe** ?  
   → ________________________________________________________________________
5. Écrivez la chaîne d'information en **3 mots** reliés par des flèches :  
   → ___________________ → ___________________ → ___________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 2

### Corrigé Exercice 1 (Schéma du trajet papier)
- `[1]` **Bac papier**
- `[2]` **Prise papier + séparation**
- `[3]` **Synchronisation**
- `[4]` **Transfert d'image**
- `[5]` **Four (fixation)**
- `[6]` **Sortie papier**

### Corrigé Exercice 2 (Tests de détection — réponses attendues)
1. **Porte ouverte** → message *« Porte ouverte »* (avec schéma zone) → **capteur mécanique (micro-interrupteur)** → arrêt de sécurité / impossible d'imprimer.
2. **Bac vide** → message *« Charger papier / Ajouter papier »* → **détecteur de présence papier** → la machine signale le bac vide et bloque l'impression sur ce bac.
3. **Bac tiré de 2 cm** → message *« Bac ouvert / Fermer bac »* (ou icône bac non détecté) → **capteur mécanique de bac / détection bac en place** → bac indisponible.
4. **Déplacement guide latéral** → changement de format affiché (ex. A4 → A3 ou autre format) → **détecteur de format papier** → la carte met à jour le format mémorisé.

### Corrigé Exercice 3 (Parallèle Alarme & Analyse)
- Capteur mécanique de porte ouverte ↔ **Détecteur d'ouverture (contact porte/fenêtre)** — détecte une ouverture anormale.
- **Capteur optique à fourche + bras** ↔ Détecteur infrarouge de passage — détecte un passage ou un blocage.
- Thermistance et thermostat du four ↔ **Détecteur de chaleur / fumée** — prévient une surchauffe.
- **Carte électronique de commande** ↔ Centrale d'alarme — reçoit les signaux et décide de l'action.
- Message écran + voyant + arrêt moteur ↔ **Sirène / voyant / écran de contrôle** — alerte et sécurise.
- Question 1 : Par **chronométrage** (la feuille n'atteint pas le capteur optique dans le délai prévu ou reste bloquée devant trop longtemps).
- Question 2 : La machine pourrait continuer de fonctionner porte ouverte (**risque de brûlure au four, de pincement par les rouleaux ou d'exposition interne**).

### Corrigé Mini-quiz (5 questions)
1. **Doucement dans le sens normal de passage du papier**, avec les deux mains, sans la déchirer.
2. À **empêcher deux feuilles de partir en même temps** (éviter les doubles prises et bourrages).
3. Un faisceau lumineux traverse une fourche ; lorsque la feuille passe, elle pousse le **bras/drapeau** qui coupe la lumière et avertit la carte électronique.
4. Le **thermostat** (associé à la sonde/thermistance qui mesure la température en continu).
5. **Capteur** → **Carte électronique** → **Message / Action**.
