# JOUR 7 — Diagnostic méthodique, Codes SC, Cahier de maintenance & Vente / Conseil

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Diagnostic méthodique, traçabilité technique, conseil et relation client.  
> **Objectifs du jour** :  
> - Appliquer la **méthode de dépannage en 5 étapes** pour isoler une panne sans deviner.  
> - Reconnaître la **zone concernée par une famille de codes SC** *(sans jamais entrer en mode SP)*.  
> - Rédiger une **fiche d'intervention complète** dans le cahier de maintenance.  
> - Conseiller la bonne Ricoh (`MP C307`, `MP C3003`, `MP C4503`, `MP C5503`) et utiliser la **check-list de préparation avant vente**.

---

## PARTIE 1 — COURS COMPLET DU JOUR 7

### 1.1 Méthode de dépannage en 5 étapes & Arbre d'isolation

Un bon technicien ne démonte jamais au hasard et ne change pas des réglages « pour voir ». Il suit toujours une **méthode logique en 5 étapes** :

![Méthode de dépannage en 5 étapes et arbre d'isolation](schemas/j7_methode_depannage_5_etapes.png)

1. **Observer** : lire attentivement le message ou le code affiché, vérifier les voyants LED (routeur et machine), écouter les bruits anormaux.
2. **Reproduire** : refaire un test simple pour constater la panne soi-même.
3. **Isoler** : poser les **3 questions d'or** (*copie ou impression ?* / *1 couleur ou les 4 ?* / *réseau ou machine ?*) pour trouver la zone précise.
4. **Corriger & tester** : appliquer l'action corrective (nettoyage, dégagement bourrage, câble, IP, pilote, Wi-Fi), puis **refaire un test complet** pour prouver que la panne a disparu.
5. **Consigner** : remplir proprement la **fiche d'intervention du cahier de maintenance**.

---

### 1.2 Grandes familles de codes d'erreur SC Ricoh

Lorsqu'une Ricoh détecte une anomalie interne importante, elle s'arrête par sécurité et affiche un code commençant par **`SC`** suivi de 3 chiffres.  
Les stagiaires n'ont **pas le droit de réparer les zones internes ni d'entrer en mode service (SP)**, mais ils doivent savoir **lire la famille du code** pour informer clairement le technicien :

| Famille de code | Zone concernée | Ce que doit faire le stagiaire |
|---|---|---|
| **SC1xx** | **Scanner / Numérisation** (lampe, optique, moteur scanner) | Noter le code exact sur la fiche d'intervention et **prévenir le technicien**. |
| **SC2xx** | **Bloc laser** *(zone interdite d'ouverture)* | Ne rien ouvrir, noter le code exact et **prévenir le technicien**. |
| **SC3xx** | **Image : tambour, charge, développement** | Noter le code exact et **prévenir le technicien**. |
| **SC4xx** | **Transfert / nettoyage d'image** | Noter le code exact et **prévenir le technicien**. |
| **SC5xx** | **Alimentation papier ou Four (fusion)** *(risque brûlure !)* | Machine froide uniquement : vérifier qu'il n'y a pas de bourrage visible, noter le code exact et **prévenir le technicien**. |
| **SC6xx / SC7xx / SC8xx** | **Communication interne, chargeur/finisseur ou carte contrôleur** | Noter le code exact et **prévenir le technicien**. |

> **Interdiction stricte** : il est formellement interdit aux stagiaires d'entrer en **mode service (SP)**, de tenter de réinitialiser un code d'erreur de four ou de remettre un compteur à zéro.

---

### 1.3 Règles d'or de la Fiche d'intervention du Cahier de Maintenance

Une fiche d'intervention mal remplie ne sert à rien. Pour qu'elle soit **professionnelle et utile au technicien** :
- Toujours noter le **modèle exact**, le **numéro de série** et les **compteurs** (N&B / Couleur / Total).
- Décrire les faits de façon **précise** :
  - *Mauvais exemple* : « La machine ne marchait pas, c'est réparé. »
  - *Bon exemple* : « Trait noir vertical en copie chargeur (absent en impression PC). Cause : saleté sur la fente de lecture ADF. Action : nettoyage chiffon doux + produit vitre sur chiffon. Copie test avant/après conforme. »
- Ne **jamais** cocher un test « OK » sans l'avoir réellement exécuté.
- Toujours faire **signer / viser par le tuteur**.

---

### 1.4 Volet Vente, Conseil & Check-list de préparation avant vente

Dans notre entreprise, la partie **vente** repose sur une règle simple : **proposer la machine vraiment adaptée au besoin du client** (ni trop petite, ni inutilement surdimensionnée).

![Guide commercial : choisir la bonne Ricoh couleur](schemas/j7_comparatif_vente_ricoh.png)

#### Les 8 points de contrôle avant de livrer une machine vendue
1. **Aspect extérieur** : carrosserie propre, aucun défaut majeur, écrans et capots intacts.
2. **Nettoyage complet** : grande vitre, fente de lecture du chargeur (ADF), rouleaux de prise papier accessibles.
3. **Accessoires complets** : bacs papier présents et fonctionnels, guides latéraux mobiles, câble d'alimentation.
4. **Consommables** : niveaux des 4 toners **CMJN** vérifiés, bac récupérateur non plein.
5. **Traçabilité** : **numéro de série** et **compteurs** (N&B / Couleur / Total) relevés.
6. **Tests copie** : 1 copie propre depuis la vitre + 1 copie propre depuis le chargeur ADF.
7. **Tests impression** : 1 page Noir & Blanc + 1 page Couleur propres (et format A3 si modèle A3).
8. **Test réseau** : câble RJ45 sain sur **LAN**, **IP fixe** valide (`ping` OK), test PC + smartphone prêt si demandé.

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 7)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. Chacun complète **sa propre fiche**, et les 2 interventions de l'Exercice 1 sont **recopiées dans le cahier de maintenance de l'atelier**.

### Exercice 1 — Résoudre 2 pannes simulées + 2 Fiches dans le cahier de maintenance

Le tuteur met en place **2 pannes sans risque** à l'atelier. Appliquez la **méthode en 5 étapes** pour chacune :

| Étape | Panne simulée n° 1 | Panne simulée n° 2 |
|---|---|---|
| **1. Observer** (message / code / voyants) | | |
| **2. Reproduire** (test effectué) | | |
| **3. Isoler** (copie vs impr. / couleur / réseau) | | |
| **4. Corriger & retester** (action + résultat) | | |
| **5. Consigner** (cahier de maintenance) | [ ] Fait (visa : _______) | [ ] Fait (visa : _______) |

---

### Exercice 2 — Atelier Vente : conseiller 3 acheteurs fictifs

En vous aidant du guide visuel de la Partie 1, choisissez la machine la plus adaptée parmi **`MP C307`**, **`MP C3003`**, **`MP C4503`** et **`MP C5503`**, et donnez **2 arguments concrets** pour chaque client :

| Profil d'acheteur fictif | Modèle conseillé | 2 arguments pour justifier votre choix |
|---|---|---|
| **Cas A** : Un petit commerce avec un comptoir étroit qui imprime uniquement des factures et devis en **A4** (faible volume). | | 1. ____________________________________<br>2. ____________________________________ |
| **Cas B** : Une école / PME qui imprime surtout en A4 mais a besoin de **tableaux et affiches en A3** plusieurs fois par semaine (volume modéré). | | 1. ____________________________________<br>2. ____________________________________ |
| **Cas C** : Un grand service administratif de **25 personnes** qui imprime de gros volumes toute la journée en **A3 et A4** et ne veut pas de file d'attente. | | 1. ____________________________________<br>2. ____________________________________ |

---

### Exercice 3 — Contrôle de préparation avant vente sur une Ricoh de l'atelier

Choisissez une Ricoh de formation avec le tuteur (**Modèle** : _____________ / **N° de série** : ________________) et passez-la au crible des **8 points de contrôle** :

| N° | Point de contrôle avant vente | État | Observation / Action à faire |
|---|---|---|---|
| 1 | Aspect extérieur et propreté générale | [ ] Conforme / [ ] À corriger | |
| 2 | Vitre, fente ADF et rouleaux accessibles | [ ] Conforme / [ ] À corriger | |
| 3 | Bacs papier, guides latéraux et câble secteur | [ ] Conforme / [ ] À corriger | |
| 4 | Niveaux des toners CMJN et bac récupérateur | [ ] Conforme / [ ] À corriger | |
| 5 | Relevé compteurs (N&B / Couleur / Total) | [ ] Conforme / [ ] À corriger | |
| 6 | Copie test depuis vitre + depuis chargeur ADF | [ ] Conforme / [ ] À corriger | |
| 7 | Impression test N&B + Couleur (+ A3 si A3) | [ ] Conforme / [ ] À corriger | |
| 8 | Réseau (câble LAN, IP fixe, `ping` OK) | [ ] Conforme / [ ] À corriger | |

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Citez dans l'ordre les **5 étapes** de la méthode de dépannage :  
   1. _____________ → 2. _____________ → 3. _____________ → 4. _____________ → 5. _____________
2. À quelle zone correspond un code erreur de la famille **`SC5xx`** ?  
   → ________________________________________________________________________
3. Que devez-vous faire si une Ricoh affiche un **code SC2xx** (bloc laser) ?  
   → ________________________________________________________________________
4. Quelle machine conseillez-vous à un client qui manque de place et imprime **uniquement en A4** ?  
   → ________________________________________________________________________
5. Citez **3 informations obligatoires** à inscrire sur une fiche d'intervention du **cahier de maintenance** :  
   → 1. _________________ &nbsp; 2. _________________ &nbsp; 3. _________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 7

### Corrigé Exercice 2 (Cas d'acheteurs fictifs)
- **Cas A** : **MP C307** — compacte (peu encombrante), format A4 suffisant, 30 ppm adaptée aux petits volumes.
- **Cas B** : **MP C3003** — polyvalente A3/A4, 30 ppm équilibrée pour un volume modéré. *(Si besoin un peu plus rapide, MP C4503 peut être acceptée si bien argumentée.)*
- **Cas C** : **MP C5503** — très rapide (55 ppm), format A3/A4, conçue pour absorber de gros volumes sans attente.

### Corrigé Mini-quiz (5 questions)
1. **Observer → Reproduire → Isoler → Corriger (& tester) → Consigner**.
2. **Alimentation papier ou Four (unité de fusion)**.
3. **Ne jamais ouvrir le bloc laser**, noter le code exact sur la fiche d'intervention et **prévenir le technicien**.
4. **Ricoh MP C307**.
5. Exemples attendus : date, nom de l'intervenant, modèle, **numéro de série**, **compteurs**, symptôme constaté, cause/diagnostic, intervention réalisée, tests de validation, signature/visa tuteur.
