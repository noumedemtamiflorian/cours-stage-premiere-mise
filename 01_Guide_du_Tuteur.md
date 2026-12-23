# Guide Complet du Tuteur — Formation sur tous les thèmes du stage

> **Document de préparation réservé au tuteur — Étape 2**  
> **Public encadré** : 3 stagiaires de Première MISE, **tous ensemble en même temps (sans rôle ni poste)**  
> **Parc de formation** : Ricoh **MP C307**, **MP C3003**, **MP C4503**, **MP C5503**, 1 PC, 1 routeur (LAN/WAN + Wi-Fi), pince à sertir RJ45, 1 multimètre, 1 smartphone (**Ricoh Smart Device Connector**), 1 cahier de maintenance.

---

## 1. Mode d'emploi rapide du tuteur

### Comment encadrer les 3 stagiaires (sans rôles ni postes)
- **Ne distribuez aucun poste fixe.** Les 3 élèves écoutent ensemble, posent leurs questions ensemble, et **passent chacun leur tour** sur la même manipulation (câble RJ45, multimètre, configuration IP, test PC, test smartphone, nettoyage).
- Pendant qu'un stagiaire manipule, les deux autres observent attentivement, repèrent les erreurs éventuelles et remplissent leur propre fiche.
- **Rythme conseillé chaque jour** :
  1. **Matin (20 à 30 min)** : lire le module correspondant ci-dessous avant l'arrivée des stagiaires, puis faire la démonstration simple devant les 3 élèves.
  2. **Pratique (matin & après-midi)** : laisser chaque stagiaire faire le geste technique sur les machines de formation.
  3. **Fin de journée (15 min)** : vérifier les fiches remplies, faire un tour oral de 5 questions et ranger l'atelier.

### Rappel des règles de sécurité à faire respecter à chaque instant
- **Four (unité de fusion)** : toujours attendre le **refroidissement complet** avant toute approche.
- **Bloc laser, carte d'alimentation et secteur 220 V** : **strictement interdits** aux stagiaires.
- **Mode service (SP) et remise à zéro des compteurs** : réservés au tuteur / technicien.
- **Multimètre** : uniquement **hors tension** (continuité / résistance sur câble, interrupteur ou fusible retiré) ou **très basse tension continue (DC)** (pile, petit adaptateur).
- **Toner renversé** : **ne pas utiliser d'aspirateur et ne pas souffler** — essuyer au chiffon sec puis légèrement humide, et se laver les mains à l'eau froide.
- **100 % à l'atelier** : aucune manipulation sur les machines appartenant aux clients, aucun déplacement en clientèle.

---

## 2. Mini-formations du Tuteur — Tous les cours expliqués simplement

> Chaque module ci-dessous est rédigé en langage simple pour que vous maîtrisiez **100 % du contenu** avant de l'enseigner aux stagiaires.

---

### Module 1 (Jour 1) — Anatomie d'une Ricoh, Schéma synoptique & Gamme A4/A3

#### Comment expliquer le schéma synoptique en 2 minutes
Une imprimante multifonction ressemble à un petit ordinateur relié à un scanner et à une imprimante. On la découpe toujours en **4 grands blocs** :
1. **Bloc Alimentation** : transforme le courant du secteur pour fournir l'énergie à la machine *(zone interne réservée au technicien)*.
2. **Bloc Commande (le « cerveau »)** : cartes électroniques qui reçoivent les demandes, lisent les capteurs et donnent les ordres aux moteurs.
3. **Blocs Entrées / Sorties mécaniques** :
   - *Entrée document* : **chargeur de documents (ADF)** et **vitre du scanner**.
   - *Sortie papier* : **bacs papier**, **système d'impression laser (toners CMJN + tambours + courroie de transfert)** et **four (fixation)**.
4. **Bloc Interface** : **écran/panneau tactile** pour l'utilisateur et **port réseau RJ45** pour l'ordinateur et le routeur.

#### Ce que vous montrez physiquement sur les 4 Ricoh (éteintes et froides)
- **Chargeur automatique (ADF)** : avale les feuilles à copier/scanner une par une (attention : contient une petite vitre étroite appelée **fente de lecture**).
- **Vitre d'exposition** : grande vitre plate pour les livres, cartes d'identité ou feuilles épaisses.
- **Bacs papier** : tiroirs qui contiennent les feuilles (format A4 ou A3 selon le modèle) + **bac bypass** (plateau latéral pour papier épais ou petite quantité).
- **Trappe avant (toners CMJN)** : 4 cartouches (**C**yan/bleu, **M**agenta/rouge, **J**aune, **N**oir) + **bac récupérateur de toner usagé** qui collecte la poudre en surplus.
- **Porte latérale (trajet papier + four)** : chemin où passe la feuille jusqu'au **four** (deux rouleaux qui chauffent et pressent la poudre pour la coller définitivement au papier).
- **Plaque signalétique** (souvent à l'arrière) : donne le modèle exact, le **numéro de série** (unique pour chaque machine, indispensable dans le cahier de maintenance) et la puissance électrique.

#### Différences commerciales simples à expliquer entre vos 4 modèles
- **MP C307** : format **A4 maximum**, **30 pages/min**, compacte → idéale pour un petit bureau ou un poste de proximité.
- **MP C3003** : format **A3**, **30 pages/min** → polyvalente, petit ou moyen bureau qui a besoin de plans/tableaux A3.
- **MP C4503** : format **A3**, **45 pages/min** → plus rapide et robuste, équipe moyenne / secrétariat actif.
- **MP C5503** : format **A3**, **55 pages/min** → gros volumes, bureau très sollicité ou service de reprographie.

---

### Module 2 (Jour 2) — Les différents Capteurs d'une imprimante & le parallèle Système d'Alarme

> **L'essentiel à retenir pour vous** : un capteur ne « réfléchit » jamais. C'est un simple **interrupteur ou œil électronique** qui dit à la carte électronique : *« Oui / Non »* (ou *« Chaud / Froid »*).

#### Les 5 grandes familles de capteurs présents dans vos Ricoh

| Type de capteur | À quoi il ressemble dans la machine | Comment il fonctionne | Ce qu'il détecte (exemple concret) |
|---|---|---|---|
| **1. Capteur mécanique (micro-interrupteur)** | Petit bouton/contact en plastique ou métal près d'une porte | La porte appuyée ferme le contact ; porte ouverte, le contact s'ouvre | Porte latérale ouverte, porte avant ouverte, bac non enclenché |
| **2. Capteur optique à fourche + bras (« drapeau »)** | Petit U en plastique noir avec un levier fin qui bascule | Un faisceau lumineux invisible traverse le U. Quand le papier pousse le petit bras, il **coupe la lumière** → la carte sait que la feuille est là | Passage de feuille dans le trajet papier, **détection de bourrage** (feuille bloquée devant le capteur ou qui n'arrive pas à temps) |
| **3. Détecteurs de bac (présence & format papier)** | Petit bras/tige qui touche la pile de papier + languettes de position | Si la pile disparaît, le bras descend et coupe le signal. Les guides latéraux poussent des contacts différents selon A4 ou A3 | **Bac vide**, format papier sélectionné (A4, A3, etc.) |
| **4. Sonde de température (thermistance) & thermostat** *(four)* | Petit composant fixé près du rouleau chauffant du four *(ne jamais toucher chaud)* | La thermistance mesure la chaleur en continu pour garder le four vers **160–190 °C**. Le thermostat coupe tout en cas de surchauffe | Four prêt à imprimer, surchauffe ou défaut de chauffe (**code SC5xx**) |
| **5. Capteurs de toner & de densité couleur** | Petite fenêtre optique ou capteur interne près des toners / de la courroie | Mesure s'il reste assez de poudre et vérifie la richesse des couleurs sur une mire interne | **Toner presque vide / vide**, bac toner usagé plein, dérive de couleur |

#### Comment faire le parallèle exact avec un Système d'Alarme (cours Première MISE)
Expliquez aux stagiaires : *« Une imprimante fonctionne exactement comme une alarme de maison ! »*

| Élément d'une alarme | Équivalent dans la Ricoh | Rôle dans la chaîne |
|---|---|---|
| **Détecteur d'ouverture** (contact de porte/fenêtre) | **Capteur de porte** (micro-interrupteur) | Détecte qu'une porte est ouverte |
| **Détecteur de passage / présence** (infrarouge) | **Capteur optique à fourche** sur le trajet papier | Détecte le passage (ou le blocage) d'une feuille |
| **Détecteur de fumée / chaleur** | **Sonde thermique (thermistance) & thermostat** du four | Surveille la température et coupe en cas d'anomalie |
| **Centrale d'alarme** | **Carte électronique de commande** | Reçoit le signal du capteur et décide quoi faire |
| **Sirène / voyant / message** | **Message sur l'écran tactile + voyant + arrêt moteur** | Alerte l'utilisateur et protège la machine |

**La phrase clé à faire retenir** : **Capteur (information) → Carte (décision) → Message / Action (signalisation ou arrêt).**

#### Manipulation simple et sans risque à montrer au Jour 2
Machine allumée et **froide** (sans lancer d'impression) :
1. Ouvrir la porte avant ou latérale → l'écran indique immédiatement quelle porte est ouverte *(capteur de porte)*.
2. Retirer toutes les feuilles d'un bac puis refermer → l'écran signale *« Pas de papier »* *(capteur de présence papier)*.
3. Déplacer le guide latéral d'un bac (vide) → observer que la machine détecte le changement de format *(détecteur de format)*.

---

### Module 3 (Jour 3) — Le Multimètre de A à Z (Spécial grand débutant, 100 % sécurité)

> **Votre objectif** : être 100 % à l'aise avant le Jour 3 avec **seulement 3 fonctions simples et sans danger**.

#### 1. Reconnaître les 3 trous (bornes) en bas du multimètre
- **`COM` (Common / Masse)** : le **cordon NOIR** va **TOUJOURS** ici. On ne le bouge jamais.
- **`VΩmA` (ou `VΩ`)** : le **cordon ROUGE** va ici pour **tous** nos tests du stage.
- **`10A` (ou `A`)** : **ON N'Y TOUCHE PAS** pendant tout le stage (mesure d'intensité risquée en cas d'erreur de branchement).

#### 2. Les 3 seuls réglages utiles à l'atelier (sur la molette centrale)
1. **Continuité / Bip** (symbole d'onde sonore `)))` ou diode `▶|`)  
   *À quoi ça sert ?* Savoir si le courant peut passer d'un bout à l'autre (fil continu = **BIP**, fil coupé = **rien / `OL` ou `1`**). **Uniquement HORS tension.**
2. **Résistance (`Ω`)**  
   *À quoi ça sert ?* Mesurer la résistance d'un fil ou d'un petit composant démonté (0 Ω = contact parfait, `OL` ou `1` = circuit ouvert/coupé). **Uniquement HORS tension.**
3. **Tension continue (`V⎓` ou `DCV`)** — calibre **20 V** (ou automatique `V⎓`)  
   *À quoi ça sert ?* Mesurer le voltage d'une **pile (1,5 V ou 9 V)** ou d'un petit adaptateur basse tension.

#### 3. Vos 3 exercices d'entraînement (10 minutes seul avant le Jour 3)
1. **Test 1 — Mesurer une pile (tension continue)** :
   - Noir sur `COM`, Rouge sur `VΩ`. Molette sur **`V⎓` (calibre 20 V)**.
   - Touchez le **`+`** de la pile avec la pointe **rouge**, le **`-`** avec la pointe **noire**.
   - *Résultat attendu* : environ **1,5 V** (pile AA/AAA neuve) ou **9 V** (pile carrée). Si un signe **`-`** apparaît devant le chiffre, rien de grave : vous avez juste inversé rouge et noir.
2. **Test 2 — Tester un câble ou un fil électrique débranché (continuité)** :
   - Câble **débranché de toute prise**. Molette sur **Bip (`)))`)**.
   - Avant de commencer, **faites toucher les pointes rouge et noire ensemble** → ça doit **bipper** (votre multimètre est prêt).
   - Touchez une extrémité du fil avec la rouge et l'autre avec la noire.
   - *Résultat attendu* : **BIP + valeur proche de 0** = le fil est bon. **Silence + `OL` ou `1`** = le fil est coupé.
3. **Test 3 — Tester un fusible démonté (hors machine)** :
   - Fusible posé sur la table (jamais dans la machine). Molette sur **Bip (`)))`)**.
   - Touchez les 2 embouts métalliques du fusible.
   - *Résultat attendu* : **BIP** = fusible bon. **Silence** = fusible grillé (à remplacer).

#### 4. Les 4 erreurs strictement interdites
- **Jamais sur le 220 V / prise murale / carte d'alimentation.**
- **Jamais en mode Bip ou `Ω` sur un appareil branché ou sous tension** (risque d'abîmer le multimètre).
- **Jamais le fil rouge dans `10A` pour tester une pile ou une tension.**
- **Toujours remettre la molette sur `OFF`** après utilisation.

---

### Module 4 (Jour 4) — Câblage RJ45 (T568B), Couches OSI 1 & 2, Routeur (LAN/WAN) & Cycle Laser Couleur

#### 1. Couches OSI 1 & 2 expliquées simplement
- **Couche 1 (Physique)** : c'est tout ce qu'on peut toucher : le **câble RJ45**, les connecteurs, le signal électrique dans les fils. Un câble mal serti ou coupé = panne de couche 1.
- **Couche 2 (Liaison)** : c'est la communication directe dans le local (les voyants qui clignotent sur le port LAN du routeur / switch, l'adresse physique **MAC** de la carte réseau de la Ricoh).

#### 2. Mémo visuel du câble droit RJ45 (norme T568B)
Tenez la fiche RJ45 **languette (clip) vers le bas**, fils face à vous, et lisez de **gauche à droite (broche 1 à 8)** :

| Broche | Couleur du fil |
|---|---|
| 1 | **Blanc-Orange** |
| 2 | **Orange** |
| 3 | **Blanc-Vert** |
| 4 | **Bleu** |
| 5 | **Blanc-Bleu** |
| 6 | **Vert** |
| 7 | **Blanc-Marron** |
| 8 | **Marron** |

- Pour un **câble droit**, les **deux extrémités** doivent avoir exactement ce même ordre.
- Vérification avant de sertir : la gaine grise entre un peu **à l'intérieur** de la fiche (pour tenir solidement), et les 8 fils arrivent **bien au fond** contre le bord transparent.

#### 3. Différence entre ports LAN et port WAN du routeur d'atelier
- **Ports LAN (souvent 4 ports jaunes ou groupés)** : créent votre **réseau local**. On y branche **l'ordinateur** et **les imprimantes Ricoh** pour qu'ils se parlent entre eux.
- **Port WAN (souvent 1 port seul, couleur différente, ex. bleu)** : sert uniquement à recevoir l'**arrivée Internet** (depuis un modem/box). **Erreur fréquente** : si on branche la Ricoh sur le port WAN, le PC ne la verra jamais.

#### 4. Les 5 étapes du cycle d'impression laser couleur (CMJN)
Expliquez que le laser couleur mélange 4 poudres (**Cyan, Magenta, Jaune, Noir**) en **5 étapes successives** :
1. **Charge** : un rouleau applique une charge électrique uniforme sur le **tambour** (cylindre photosensible).
2. **Exposition (Laser)** : le faisceau laser « dessine » l'image invisible en déchargeant les zones à imprimer.
3. **Développement** : le **toner** (poudre chargée) se colle uniquement sur les zones dessinées par le laser.
4. **Transfert** : l'image des 4 couleurs est déposée sur la **courroie de transfert**, puis transférée sur la **feuille de papier**.
5. **Fixation (Four)** : la feuille passe entre les rouleaux chauds du **four** qui font fondre et écrasent le toner dans le papier.

#### Clé rapide pour lire un défaut d'image sur une page de test
- **Défaut présent en copie seulement (pas en impression PC)** → la panne vient du **scanner** (vitre sale ou fente de lecture du chargeur).
- **Défaut sur 1 seule couleur** (ex. le Magenta manque) → problème sur la cartouche, le tambour ou le bloc de **cette couleur**.
- **Trait ou point qui se répète à distance régulière** sur la feuille → saleté ou marque sur un **rouleau/tambour** qui tourne.

---

### Module 5 (Jour 5) — Adressage IPv4, Masque, Passerelle, `ping` & Web Image Monitor

#### Analogie simple de l'adresse postale
- **Adresse IP** (ex. `192.168.1.50`) = **le numéro de la maison** (unique sur le réseau — deux appareils ne doivent **jamais** avoir la même IP = conflit).
- **Masque de sous-réseau** (ex. `255.255.255.0`) = **la taille du quartier** (dit quels appareils sont voisins directs).
- **Passerelle** (ex. `192.168.1.1`) = **la porte de sortie du quartier** (l'adresse IP du routeur).
- **DHCP vs IP fixe** :
  - *DHCP* = le routeur prête une adresse au hasard (bien pour un téléphone, **risqué** pour une imprimante car son adresse peut changer).
  - *IP fixe* = on choisit une adresse libre permanente sur la Ricoh (obligatoire pour que le PC retrouve toujours la machine).

#### Commandes utiles sur le PC Windows
1. Ouvrir l'invite de commandes (touche Windows → taper `cmd` → Entrée).
2. Taper **`ipconfig`** → noter l'*Adresse IPv4*, le *Masque* et la *Passerelle par défaut* du PC.
3. Choisir pour la Ricoh une **IP libre** dans la même famille (ex. si le PC est en `192.168.1.10`, proposer `192.168.1.50`).
4. Tester que l'adresse n'est pas déjà prise avant, puis la régler sur la Ricoh.
5. Tester la liaison en tapant **`ping 192.168.1.50`** :
   - *« Réponse de 192.168.1.50… »* = **réseau OK !**
   - *« Délai d'attente dépassé »* ou *« Impossible de joindre l'hôte »* = vérifier le câble, le port LAN (pas WAN !) et l'IP.

#### Menu de réglage IP sur Ricoh (repère général)
Sur les MP C307 / C3003 / C4503 / C5503 : **Outils utilisateur (bouton engrenage / User Tools)** → **Paramètres système** → **Paramètres interface** → **Réseau** → **Adresse IPv4 machine** (désactiver DHCP / auto, saisir **Spécifier** puis IP + masque + passerelle). *(Les libellés peuvent varier légèrement entre MP C307 et la série Cxx03.)*

#### Web Image Monitor (l'interface web intégrée à la Ricoh)
- Ouvrir le navigateur du PC (Chrome/Edge) et taper simplement **`http://192.168.1.50`** (l'IP de la Ricoh).
- Ce qu'il faut montrer (sans modifier les réglages avancés) : **État du périphérique** (prête ou erreur), **niveaux des toners CMJN**, **état des bacs papier**, **compteurs** (Noir & Blanc / Couleur).

---

### Module 6 (Jour 6) — Pilote PC (TCP 9100) & Mobile (Ricoh Smart Device Connector)

#### Rôle du pilote PC et du port TCP 9100
- **Le pilote (driver)** est le **traducteur** entre l'ordinateur (Word, PDF, image) et la langue comprise par la Ricoh.
- **Le port TCP/IP standard (port 9100)** est la « porte numérique » directe entre le PC et l'adresse IP fixe de l'imprimante.
- **Réglages utiles à montrer dans les préférences d'impression** : *Noir & Blanc* par défaut (économise les toners couleur), *Recto-verso* (économise le papier), choix du *format (A4/A3)* et du *bac papier*.

#### Impression & Scan mobile avec **Ricoh Smart Device Connector**
- Condition indispensable : le **smartphone** doit être connecté au **même Wi-Fi du routeur d'atelier** que la Ricoh (elle-même câblée sur un port **LAN** du routeur).
- Actions à montrer : ajouter la machine dans l'application (par adresse IP ou recherche réseau), **imprimer un document/photo** du téléphone, puis **scanner un document** posé sur la vitre/chargeur vers le téléphone.
- **Les 4 causes d'échec les plus courantes à faire chercher aux stagiaires** :
  1. Le téléphone est resté en **données mobiles (4G/5G)** au lieu du Wi-Fi.
  2. Le téléphone est connecté à un **autre réseau Wi-Fi**.
  3. L'**adresse IP** de la Ricoh a changé ou est mal saisie dans l'application.
  4. Le câble RJ45 de la Ricoh est **débranché** ou sur le port **WAN**.

---

### Module 7 (Jour 7) — Méthode de dépannage, Familles de codes SC & Argumentaire Vente

#### Méthode de dépannage en 5 étapes (à appliquer à chaque panne)
1. **Observer** : lire exactement le message ou le code affiché à l'écran, écouter s'il y a un bruit anormal, vérifier l'état des voyants.
2. **Reproduire** : faire un test simple pour voir la panne par soi-même.
3. **Isoler** : se poser 3 questions clés :
   - *Copie seule ou impression PC aussi ?* (Copie seule = scanner)
   - *Une seule couleur ou toutes les couleurs ?*
   - *Toutes les machines ou une seule ? Câble ou réseau ?*
4. **Corriger** : agir sur la cause trouvée (nettoyage, bourrage, câble, IP, pilote, Wi-Fi), puis **refaire un test complet**.
5. **Consigner** : remplir proprement la **fiche d'intervention du cahier de maintenance**.

#### Grandes familles de codes SC Ricoh (comprendre sans jamais entrer en mode SP)
Lorsqu'une Ricoh affiche un code **`SCxxx`**, les stagiaires apprennent simplement à **identifier la zone concernée** pour la noter sur la fiche d'intervention et **appeler le technicien** :

| Famille | Zone concernée | Ce que fait le stagiaire |
|---|---|---|
| **SC1xx** | **Scanner / Numérisation** (lampe, optique, moteur scanner) | Note le code exact et prévient le technicien |
| **SC2xx** | **Bloc laser** *(interdit d'ouvrir)* | Note le code exact, éteint si demandé et prévient le technicien |
| **SC3xx** | **Image : tambour, charge, développement** | Note le code exact et prévient le technicien |
| **SC4xx** | **Transfert / nettoyage image** | Note le code exact et prévient le technicien |
| **SC5xx** | **Alimentation papier ou Four (fusion)** *(attention chaleur !)* | Vérifie qu'il n'y a pas de bourrage visible (machine froide), note le code et prévient le technicien |
| **SC6xx / SC7xx / SC8xx** | **Communication interne, chargeur/finisseur ou carte contrôleur** | Note le code exact et prévient le technicien |

> **Rappel strict** : aucun stagiaire n'a le droit d'entrer en **mode service (SP)** ni d'effacer un compteur ou un code SC de four.

#### Argumentaire commercial — Quelle Ricoh conseiller à un acheteur ?
| Profil d'acheteur fictif | Modèle conseillé | Pourquoi ? (arguments simples) |
|---|---|---|
| Petit bureau / cabinet / commerce (peu de place, besoin A4) | **MP C307** | Compacte, économique en place, 30 ppm, suffisante pour factures/courriers A4 |
| École, PME, bureau d'études débutant (besoin A3 occasionnel) | **MP C3003** | Polyvalente A3/A4 à 30 ppm, bon équilibre coût / capacité |
| Entreprise moyenne, secrétariat chargé (plusieurs utilisateurs) | **MP C4503** | 45 ppm plus rapide pour éviter l'attente, format A3, plus endurante |
| Gros service administratif / centre de reprographie (gros volumes) | **MP C5503** | Très rapide (55 ppm), conçue pour les forts volumes mensuels A3/A4 |

---

## 3. Boîte à outils des 8 pannes simulées sans risque (pour J6, J7, J8)

> Toutes ces pannes sont **100 % réversibles**, sans danger électrique ni risque d'abîmer une Ricoh.

| N° | Nom de la panne | Préparation (tuteur, en 1–2 min) | Symptôme vu par les stagiaires | Diagnostic & action attendus | Remise en état |
|---|---|---|---|---|---|
| 1 | **Trait vertical en copie** | Coller discrètement un tout petit morceau de post-it / scotch opaque sur le bord de la **fente de lecture** du chargeur | Trait noir vertical en copie depuis le chargeur, **absent** en impression PC | Comparer copie vs impression → isoler le scanner → nettoyer/enlever l'obstacle sur la fente | Retirer le bout de papier et essuyer |
| 2 | **Bac mal enclenché** | Laisser un bac papier légèrement tiré (1 cm) | Machine refuse d'imprimer / message bac ouvert | Lire le message écran → vérifier le capteur mécanique/enclenchement → repousser le bac | Refermer le bac à fond |
| 3 | **Porte entrouverte** | Déverrouiller légèrement la porte latérale ou avant | Message porte ouverte, arrêt sécurité | Identifier la sécurité (*capteur → carte → arrêt*) → refermer proprement | Fermer et verrouiller la porte |
| 4 | **Câble sur port WAN** | Déplacer le câble RJ45 de la Ricoh d'un port **LAN** vers le port **WAN** | `ping` échoue, PC et smartphone ne voient plus la machine | Vérifier couche 1/2 → repérer le mauvais port sur le routeur → rebrancher sur un port **LAN** | Rebrancher sur LAN |
| 5 | **Mauvaise IP dans le port PC** | Changer le dernier chiffre de l'IP du port TCP/IP sur le PC (ex. `.50` → `.99`) | Impression PC bloquée, alors que le `ping` vers la Ricoh répond bien | Vérifier `ping`, comparer l'IP de la Ricoh et l'IP du port PC → corriger le port PC | Remettre la bonne IP |
| 6 | **Câble RJ45 défectueux** | Garder de côté un câble volontairement défectueux (fil coupé ou mal serti, **étiqueté hors TP**) | Voyant LAN éteint, pas de `ping` | Tester la continuité au multimètre/testeur → remplacer par un câble T568B sain | Remettre le câble sain |
| 7 | **Smartphone hors Wi-Fi** | Désactiver le Wi-Fi du smartphone (ou le passer en mode avion / autre réseau) | L'application **Ricoh Smart Device Connector** ne trouve plus l'imprimante | Vérifier le réseau du téléphone → reconnecter au Wi-Fi du routeur d'atelier | Réactiver le bon Wi-Fi |
| 8 | **Format papier inadapté** | Mettre du papier A4 dans un bac mais régler le pilote PC sur **A3** (ou l'inverse) | La machine clignote et demande un autre format de papier | Lire le message panneau → vérifier le bac et les préférences d'impression PC | Remettre A4 partout |

---

## 4. Trame officielle — Fiche d'intervention du Cahier de Maintenance

> À reproduire dans le cahier de maintenance de l'atelier (et à remplir par les stagiaires à partir du **Jour 3** après chaque entretien ou dépannage).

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
Adresse IP   : ___ . ___ . ___ . ___

TYPE D'INTERVENTION
[ ] Entretien préventif (nettoyage)
[ ] Installation / Configuration réseau ou mobile
[ ] Dépannage / Résolution d'anomalie

1. SYMPTÔME CONSTATÉ (ou code SC affiché) :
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
