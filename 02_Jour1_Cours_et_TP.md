# JOUR 1 — Sécurité, Anatomie des Ricoh, Schéma synoptique & Gamme commerciale

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Schéma synoptique, règles de sécurité, identification d'équipements.  
> **Objectifs du jour** :  
> - Respecter les règles de sécurité strictes de l'atelier.  
> - Nommer et repérer les principaux blocs d'une multifonction laser couleur Ricoh.  
> - Compléter un schéma synoptique en 4 grands blocs.  
> - Lire une plaque signalétique et différencier une **A4 (MP C307)** des **A3 (MP C3003 / MP C4503 / MP C5503)**.

---

## PARTIE 1 — COURS COMPLET DU JOUR 1

### 1.1 Règles de sécurité strictes de l'atelier

Avant de toucher une machine, il est indispensable de connaître les dangers et les interdictions :

| Zone / Sujet | Règle obligatoire | Pourquoi ? |
|---|---|---|
| **Four (unité de fusion)** | Toujours attendre le **refroidissement complet** avant toute approche ou observation. | Le four chauffe entre **160 °C et 190 °C** : risque de brûlure grave. |
| **Bloc laser, carte d'alimentation et secteur 220 V** | **Strictement interdits** aux stagiaires. Ne jamais ouvrir ces capots. | Risque d'électrocution et de lésion oculaire (faisceau laser). |
| **Mode service (SP) et remise à zéro des compteurs** | Strictement réservés au **technicien / tuteur**. | Une erreur en mode SP peut bloquer ou endommager la machine. |
| **Multimètre** | Utilisation **uniquement hors tension** (continuité/résistance sur câble, interrupteur ou fusible retiré) ou en **très basse tension continue (DC)** (pile, petit adaptateur). | Sécurité électrique et protection de l'appareil de mesure. |
| **Toner renversé** | **Ne pas utiliser d'aspirateur et ne pas souffler.** Essuyer avec un chiffon sec puis légèrement humide. Se laver les mains à l'**eau froide**. | La poudre très fine traverse les filtres, se disperse dans l'air et l'eau chaude fait fondre/coller le toner sur la peau. |
| **Périmètre de travail** | Tout le stage se déroule **exclusivement à l'atelier**, sur les machines de formation. | Interdiction formelle de manipuler les machines appartenant aux clients ou de consulter leurs documents. |

> **Engagement de sécurité (à lire et signer dès le matin du Jour 1)**  
> Je soussigné(e) **_______________________________** reconnais avoir pris connaissance des règles de sécurité ci-dessus et m'engage à les respecter pendant toute la durée du stage à l'atelier.  
> **Date** : ____ / ____ / 202__ &nbsp;&nbsp;&nbsp;&nbsp; **Signature du stagiaire** : _______________________

---

### 1.2 Le métier (Vente & Dépannage) et le rôle du Cahier de Maintenance

Notre entreprise assure deux missions complémentaires :
1. **La vente et le conseil** : aider un client à choisir une imprimante adaptée à son besoin (format A4 ou A3, vitesse, volume d'impression), puis préparer et tester la machine avant sa mise en service.
2. **La maintenance et le dépannage** : entretenir les machines (nettoyage, consommables), configurer le réseau, diagnostiquer les pannes et remettre la machine en état de fonctionnement.

#### À quoi sert le cahier de maintenance ?
Après **chaque entretien ou dépannage**, le technicien remplit une **fiche d'intervention dans le cahier de maintenance**. On y note :
- la **date** et le nom de l'intervenant ;
- le **modèle exact** et le **numéro de série** de la machine (pour ne jamais la confondre avec une autre) ;
- les **compteurs** (nombre total de pages imprimées en Noir & Blanc et en Couleur) ;
- le **problème constaté**, la **cause trouvée** et l'**intervention réalisée** ;
- le **résultat des tests** après réparation.

> *À retenir* : le cahier de maintenance est le « carnet de santé » de la machine. Il permet de savoir ce qui a déjà été fait et de suivre son historique technique.

---

### 1.3 Schéma synoptique d'une multifonction en 4 grands blocs

Un **schéma synoptique** représente un système complexe sous forme de **blocs simples reliés par des flèches**, pour comprendre comment circulent l'énergie et les informations.

![Schéma synoptique d'une multifonction Ricoh en 4 grands blocs](schemas/j1_schema_synoptique.png)

- **1. Bloc Alimentation** : transforme le courant de la prise murale en tensions adaptées aux cartes et aux moteurs *(capot interne interdit aux stagiaires)*.
- **2. Bloc Commande** : c'est le « cerveau » de la machine. Il reçoit les informations des capteurs, traite les documents et commande les moteurs et le four.
- **3. Blocs Entrées / Sorties mécaniques** :
  - **Entrée (numérisation)** : le **scanner** et le **chargeur de documents** lisent un papier original pour le transformer en image numérique (copie ou scan).
  - **Sortie (impression)** : le mécanisme **laser couleur** prend une feuille dans un bac, y dépose les poudres de couleur (**CMJN**) et les fixe à chaud dans le **four**.
- **4. Bloc Interface** : permet à l'utilisateur de commander la machine (**panneau tactile**) et de la relier au réseau (**port RJ45** vers le routeur, le PC et le smartphone).

---

### 1.4 Anatomie complète des multifonctions Ricoh couleur

| Organe / Partie | Où le trouver ? | Rôle principal |
|---|---|---|
| **Chargeur de documents (ADF)** | Sur le dessus de la machine | Avale automatiquement plusieurs feuilles originales une par une pour les copier ou les scanner. |
| **Vitre d'exposition** | Sous le capot du chargeur | Grande vitre plate servant à copier ou scanner des feuilles fragiles, épaisses, des livres ou des cartes d'identité. |
| **Fente de lecture du chargeur** | Bande de verre étroite à gauche de la grande vitre | Zone où passent les feuilles envoyées par le chargeur ADF. Une simple saleté ici provoque un **trait vertical sur toute la copie**. |
| **Panneau de commande tactile** | Façade avant (en haut) | Permet de choisir copie/scan/paramètres, lire les messages d'erreur, vérifier les bacs et régler l'adresse IP. |
| **Bacs papier (tiroirs)** | Partie basse avant | Contiennent les piles de papier prêtes à imprimer (A4 ou A3 selon le modèle et le réglage des guides). |
| **Bac bypass (aliment. manuelle)** | Petit plateau rabattable sur le côté | Permet d'insérer quelques feuilles spéciales (papier épais, enveloppes, format différent) sans ouvrir les tiroirs. |
| **Trappe avant — Toners CMJN** | Derrière la porte avant | Contient les 4 cartouches de poudre couleur : **C**yan (bleu), **M**agenta (rouge), **J**aune et **N**oir. |
| **Bac récupérateur de toner usagé** | Zone avant (accessible avec les toners) | Récupère le surplus de poudre qui n'est pas allé sur le papier. À remplacer lorsqu'il est plein. |
| **Porte latérale / Trajet papier** | Sur le côté droit de la machine | Donne accès à l'intérieur du chemin du papier pour **dégager les bourrages** (machine refroidie si proche du four). |
| **Four (unité de fusion)** | En haut du trajet papier (derrière la porte latérale) | Deux rouleaux chauds qui pressent et font fondre le toner pour qu'il reste collé définitivement sur la feuille. **Très chaud en marche !** |
| **Port réseau RJ45** | À l'arrière (ou côté carte réseau) | Prise Ethernet permettant de relier la Ricoh au **port LAN du routeur** avec un câble RJ45. |
| **Plaque signalétique** | Souvent à l'arrière du châssis | Carte d'identité technique de la machine (modèle exact, numéro de série, tension et puissance électriques). |

---

### 1.5 Volet Vente & Gamme : A4 vs A3 et lecture d'une plaque signalétique

#### Que trouve-t-on sur une plaque signalétique ?
- **Nom du modèle** (ex. `MP C307`, `MP C3003`…) : identifie la série commerciale.
- **Numéro de série (Serial No.)** : identifiant **unique** de cet exemplaire précis (à toujours recopier sur le cahier de maintenance).
- **Tension et fréquence** (ex. `220–240 V ~ 50/60 Hz`) : alimentation électrique requise.
- **Puissance / intensité maximale** : aide à vérifier que la prise électrique est adaptée.

#### Les 4 modèles Ricoh de notre atelier
En **vente**, les deux premières questions à poser à un client sont : *« Quel format maximum imprimez-vous (A4 ou A3) ? »* et *« Quel volume / vitesse avez-vous besoin ? »*.  
*(Rappel : **ppm** = pages par minute.)*

| Modèle | Format max | Vitesse nominale | Encombrement | Type de client / besoin adapté |
|---|---|---|---|---|
| **Ricoh MP C307** | **A4** | **30 ppm** | Compacte (pose sur bureau ou petit meuble) | Petit bureau, cabinet, commerce qui manque de place et n'a pas besoin de format A3. |
| **Ricoh MP C3003** | **A3** | **30 ppm** | Multifonction sur pied (armoire/bacs) | PME, école ou bureau nécessitant du format A3 occasionnellement (tableaux, affiches, plans). |
| **Ricoh MP C4503** | **A3** | **45 ppm** | Multifonction sur pied | Équipe moyenne ou secrétariat actif avec des impressions fréquentes et peu de temps d'attente. |
| **Ricoh MP C5503** | **A3** | **55 ppm** | Multifonction sur pied | Gros volumes mensuels, grand service administratif ou atelier de reprographie. |

> *Astuce mémoire* : dans la série **MP C3003 / C4503 / C5503**, les deux premiers chiffres (`30`, `45`, `55`) indiquent la **vitesse en pages par minute**.

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 1)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**, **machines éteintes et froides**. Chaque stagiaire complète **sa propre fiche**. Ne touchez ni au bloc laser, ni à la carte d'alimentation, ni à aucune machine client.

### Exercice 1 — Repérage physique sur les machines (MP C307 + une machine A3)

Avec l'accord du tuteur, localisez physiquement chaque élément sur la **MP C307** puis sur une machine **A3** (`MP C3003`, `MP C4503` ou `MP C5503`). Cochez quand vous l'avez repéré et compris son rôle :

| N° | Élément à repérer | MP C307 (A4) | Machine A3 choisie |
|---|---|---|---|
| 1 | Chargeur automatique de documents (ADF) | [ ] | [ ] |
| 2 | Grande vitre d'exposition | [ ] | [ ] |
| 3 | Fente de lecture du chargeur (bande étroite) | [ ] | [ ] |
| 4 | Panneau de commande tactile | [ ] | [ ] |
| 5 | Bacs papier (tiroirs) | [ ] | [ ] |
| 6 | Bac bypass (alimentation manuelle latérale) | [ ] | [ ] |
| 7 | Les 4 cartouches de toner (C, M, J, N) | [ ] | [ ] |
| 8 | Bac récupérateur de toner usagé | [ ] | [ ] |
| 9 | Porte latérale et emplacement du four *(observer sans toucher si tiède)* | [ ] | [ ] |
| 10 | Port réseau RJ45 et plaque signalétique | [ ] | [ ] |

**Question d'observation** : Citez **2 différences physiques visibles** entre la `MP C307` et la machine A3 observée :
1. __________________________________________________________________________
2. __________________________________________________________________________

---

### Exercice 2 — Schéma synoptique à légender

Complétez les cases numérotées `[1]` à `[6]` du schéma synoptique ci-dessous avec les bons mots :  
*Mots à placer* : **Port réseau RJ45** / **Bloc Commande** / **Four (fixation)** / **Bloc Alimentation** / **Scanner et Chargeur (ADF)** / **Toners CMJN**

![TP Jour 1 — Schéma synoptique à compléter](schemas/j1_schema_synoptique_exercice.png)

---

### Exercice 3 — Tableau comparatif des 4 Ricoh (Relevé terrain & Vente)

Faites le tour des 4 machines de formation à l'atelier, **relevez leurs numéros de série** sur la plaque signalétique, puis complétez le tableau :

| Modèle Ricoh | Format max (A4 / A3) | Vitesse (ppm) | Nb de bacs observés | Numéro de série relevé (plaque signalétique) | Profil d'utilisateur adapté (1 phrase) |
|---|---|---|---|---|---|
| **MP C307** | | | | | |
| **MP C3003** | | | | | |
| **MP C4503** | | | | | |
| **MP C5503** | | | | | |

**Mini-application commerciale (2 questions rapides)** :
1. Un petit commerce avec un comptoir étroit imprime uniquement des factures et devis en **A4**. Quelle machine proposez-vous et pourquoi ?  
   → ________________________________________________________________________
2. Un secrétariat de 12 personnes imprime beaucoup de documents **A3 et A4** chaque jour et ne veut pas attendre devant la machine. Quelle machine proposez-vous parmi nos 4 modèles ?  
   → ________________________________________________________________________

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Que faut-il **absolument éviter** de faire si de la poudre de **toner** est renversée ?  
   → ________________________________________________________________________
2. Quel est le rôle de la **fente de lecture** située à côté de la grande vitre du scanner ?  
   → ________________________________________________________________________
3. Que signifient les 4 lettres **CMJN** ?  
   → C : ___________ &nbsp; M : ___________ &nbsp; J : ___________ &nbsp; N : ___________
4. Pourquoi est-il indispensable de relever le **numéro de série** d'une machine dans le **cahier de maintenance** ?  
   → ________________________________________________________________________
5. Quelle est la principale différence entre une **MP C307** et une **MP C3003 / C4503 / C5503** ?  
   → ________________________________________________________________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 1

### Corrigé Exercice 1 (Question d'observation — exemples de bonnes réponses)
- Taille / encombrement (MP C307 compacte A4 de bureau vs A3 sur pied).
- Dimensions de la vitre et des bacs papier (les bacs A3 sont plus larges/profonds).
- Nombre de tiroirs / capacité papier plus importante sur la série Cxx03.

### Corrigé Exercice 2 (Schéma synoptique)
- `[1]` **Bloc Alimentation**
- `[2]` **Scanner et Chargeur (ADF)**
- `[3]` **Bloc Commande**
- `[4]` **Port réseau RJ45**
- `[5]` **Toners CMJN**
- `[6]` **Four (fixation)**

### Corrigé Exercice 3 (Tableau & Application commerciale)
- **MP C307** : A4 / 30 ppm — petit bureau, commerce, besoin A4 uniquement *(n° série et nb de bacs à vérifier sur la machine réelle)*.
- **MP C3003** : A3 / 30 ppm — PME, école, besoin A3 occasionnel.
- **MP C4503** : A3 / 45 ppm — équipe moyenne, secrétariat actif.
- **MP C5503** : A3 / 55 ppm — gros volumes, grand service administratif.
- Question commerciale 1 : **MP C307** (compacte, format A4 suffisant, 30 ppm).
- Question commerciale 2 : **MP C5503** (ou **MP C4503** si argumenté : format A3 et vitesse élevée 55 ppm pour absorber les gros volumes sans attente).

### Corrigé Mini-quiz (5 questions)
1. **Ne jamais utiliser d'aspirateur et ne jamais souffler** (il faut essuyer au chiffon sec puis légèrement humide, et se laver les mains à l'eau froide).
2. Elle lit les feuilles qui défilent automatiquement par le **chargeur de documents (ADF)** (une saleté provoque un trait vertical sur les copies).
3. **C**yan, **M**agenta, **J**aune, **N**oir.
4. Pour identifier de manière **unique** la machine (même s'il y a plusieurs machines du même modèle) et suivre son historique technique.
5. La **MP C307** imprime au maximum en **A4** (modèle compact), alors que les **MP C3003 / C4503 / C5503** impriment jusqu'au **A3** (gamme sur pied de vitesses 30, 45 et 55 ppm).
