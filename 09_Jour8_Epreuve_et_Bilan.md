# JOUR 8 — Épreuve pratique complète, Simulation « Client » & Bilan final

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Date** : ____ / ____ / 202__ &nbsp;&nbsp;&nbsp;&nbsp; **Lieu** : Exclusivement à l'atelier  
> **Lien avec le programme** : Synthèse globale, mise en service complète, communication technique.  
> **Objectifs du jour** :  
> - Préparer, câbler, configurer et tester une multifonction Ricoh de A à Z.  
> - Résoudre **2 à 3 pannes simulées** et tenir correctement le **cahier de maintenance**.  
> - Présenter clairement la machine au « client » (joué par le tuteur).  
> - Réaliser le **bilan pratique individuel** et ranger l'atelier.

---

## Parcours de la journée finale

![Parcours de mise en service complète à l'atelier (Jour 8)](schemas/j8_parcours_mise_en_service.png)

---

## PARTIE 1 (MATIN) — Épreuve pratique complète à l'atelier

> **Consigne** : Les 3 stagiaires réalisent l'épreuve **tous ensemble** sur une Ricoh de formation choisie par le tuteur (par exemple `MP C307` ou `MP C3003`). Chaque stagiaire participe activement à chaque bloc. Les règles de sécurité restent strictement obligatoires (four refroidi, 220 V / laser / mode SP interdits, toner sans aspirateur ni soufflage).

### Bloc A — Préparation de la machine avant mise en service
- **Modèle Ricoh attribué** : ___________________ &nbsp;&nbsp; **N° de série** : _______________________
- **Compteurs relevés** : N&B : __________ &nbsp; Couleur : __________ &nbsp; Total : __________
- [ ] Inspection visuelle extérieure et vérification de tous les bacs papier / guides latéraux.
- [ ] Nettoyage complet : grande vitre, fente de lecture du chargeur (ADF), rouleaux accessibles, carrosserie.
- [ ] Vérification des niveaux des **4 toners CMJN** et du **bac récupérateur de toner usagé**.
- [ ] 1 copie test depuis la grande vitre + 1 copie test depuis le chargeur ADF (propres).

### Bloc B — Câblage RJ45, Réseau IP fixe & Web Image Monitor
- [ ] Sertir (ou contrôler et tester) **1 câble droit RJ45 (norme T568B)**.
- [ ] Relier la Ricoh et le PC sur **2 ports LAN** du routeur d'atelier *(voyants LED vérifiés)*.
- [ ] Relever la configuration du PC avec **`ipconfig`**, choisir une **IP fixe libre** : `________________`
- [ ] Configurer l'IP fixe, le masque et la passerelle sur le panneau tactile Ricoh.
- [ ] Valider la liaison avec **`ping <IP>`** (réponse OK).
- [ ] Ouvrir **Web Image Monitor** (`http://<IP>`) et vérifier l'état machine, les toners et les compteurs.

### Bloc C — Impression PC & Mobile (`Ricoh Smart Device Connector`)
- [ ] Vérifier / configurer le **pilote Ricoh** sur le PC via le **port TCP/IP standard (port 9100)**.
- [ ] Tester depuis le **PC** : page N&B A4 + page couleur A4 + recto-verso *(+ A3 si machine A3)*.
- [ ] Connecter le **smartphone de test** au **Wi-Fi du routeur d'atelier** *(données mobiles 4G coupées)*.
- [ ] Dans **Ricoh Smart Device Connector**, tester : **1 impression mobile** + **1 scan de la Ricoh vers le téléphone**.

### Bloc D — Dépannage de 2 à 3 pannes simulées & Cahier de maintenance
Le tuteur prépare **2 à 3 pannes sans risque** (issues de sa boîte à outils). Appliquez la **méthode en 5 étapes** (*Observer → Reproduire → Isoler → Corriger & tester → Consigner*) :

| Panne | Symptôme observé | Diagnostic & cause trouvée | Action corrective & test final | Inscrit au cahier de maintenance |
|---|---|---|---|---|
| **Panne 1** | | | | [ ] Oui (visa : ______) |
| **Panne 2** | | | | [ ] Oui (visa : ______) |
| **Panne 3** *(si prévue)* | | | | [ ] Oui (visa : ______) |

---

## PARTIE 2 (APRÈS-MIDI) — Simulation de remise en main au « Client »

Le tuteur joue le rôle d'un **client qui vient de recevoir sa machine**. Chaque stagiaire présente à l'oral (de manière claire, polie et simple, sans jargon inutile) les **4 points suivants** :

1. **Présentation rapide de la machine** : format maximum (`A4` ou `A3`), bacs papier, différence entre la grande vitre et le chargeur automatique (ADF).
2. **Changer un toner CMJN proprement** : où ouvrir la trappe avant, respecter la couleur/détrompeur, agiter doucement la cartouche neuve, rappeler quoi faire si de la poudre tombe *(pas d'aspirateur, pas de soufflage, chiffon sec puis humide, mains à l'eau froide)*.
3. **Dégager un bourrage papier en sécurité** : lire le schéma affiché à l'écran / dans la porte, attendre si proche du four chaud, tirer doucement **dans le sens normal de passage** sans déchirer.
4. **Imprimer et scanner au quotidien** : imprimer depuis le PC (Noir & Blanc / Couleur / Recto-verso) et utiliser **Ricoh Smart Device Connector** sur smartphone (rappeler qu'il faut être sur le **même Wi-Fi**).

### 4 questions que le « client » (tuteur) peut poser pour tester les stagiaires
1. *« Pourquoi j'ai un trait noir sur toute la longueur quand j'utilise le chargeur du haut, mais pas quand j'imprime depuis mon PC ? »*
2. *« Mon téléphone ne trouve plus l'imprimante ce matin, que dois-je vérifier en premier ? »*
3. *« Je peux utiliser un aspirateur de maison si j'ai renversé un peu de poudre de toner ? »*
4. *« Pourquoi ne faut-il pas laisser mon imprimante changer d'adresse IP toute seule ? »*

---

## PARTIE 3 — Grille individuelle d'évaluation pratique (réservée au Tuteur)

> **À remplir une fois par stagiaire** (1 grille pour chacun des 3 élèves).

- **Nom & Prénom du stagiaire** : _____________________________________
- **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp; **Dates du stage** : du ____ / ____ au ____ / ____ / 202__

| N° | Compétence pratique évaluée | Non acquis | En cours | Acquis | Remarque rapide |
|---|---|---|---|---|---|
| **1** | Respect strict des **règles de sécurité** (four, 220 V, laser, SP, toner) | [ ] | [ ] | [ ] | |
| **2** | **Anatomie Ricoh**, schéma synoptique & gamme **A4 / A3** | [ ] | [ ] | [ ] | |
| **3** | **Trajet du papier**, capteurs & parallèle **système d'alarme** | [ ] | [ ] | [ ] | |
| **4** | Utilisation sécurisée du **multimètre** (hors tension / pile DC) | [ ] | [ ] | [ ] | |
| **5** | **Entretien préventif** (vitre, fente ADF, rouleaux, copie avant/après) | [ ] | [ ] | [ ] | |
| **6** | **Sertissage RJ45 (T568B)** & distinction **ports LAN / WAN** | [ ] | [ ] | [ ] | |
| **7** | **IP fixe**, `ipconfig`, **`ping`** & lecture **Web Image Monitor** | [ ] | [ ] | [ ] | |
| **8** | **Pilote PC (TCP 9100)** & **Ricoh Smart Device Connector** | [ ] | [ ] | [ ] | |
| **9** | **Méthode de dépannage (5 étapes)** & familles de **codes SC** | [ ] | [ ] | [ ] | |
| **10** | Tenue du **cahier de maintenance** & **présentation au « client »** | [ ] | [ ] | [ ] | |

### Rangement final de l'atelier (à valider ensemble avant le départ)
- [ ] Multimètre éteint (**`OFF`**) et cordons rangés proprement.
- [ ] Pince à sertir, câbles et testeur rangés ; plan de travail nettoyé.
- [ ] Toutes les machines de formation remises dans leur état normal (portes fermées, sans défaut simulé laissé actif).
- [ ] **Cahier de maintenance** complet, visé et rangé.

**Appréciation générale du tuteur** :  
_____________________________________________________________________________  
_____________________________________________________________________________

**Signature du tuteur** : _______________________ &nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__
