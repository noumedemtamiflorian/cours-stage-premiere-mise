# JOUR 6 — Pilote PC (TCP 9100), Préférences & Mobile (Ricoh Smart Device Connector)

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : Couche application, ports réseau, périphériques mobiles.  
> **Objectifs du jour** :  
> - Installer et configurer un **pilote Ricoh** sur le PC via un **port TCP/IP standard (TCP 9100)**.  
> - Régler les **préférences d'impression** utiles (N&B par défaut, recto-verso, A4/A3, choix du bac).  
> - Imprimer et **scanner vers le smartphone** avec **Ricoh Smart Device Connector**.  
> - Diagnostiquer et corriger **2 blocages réseau / mobile simples** et consigner l'intervention dans le **cahier de maintenance**.

---

## PARTIE 1 — COURS COMPLET DU JOUR 6

### 1.1 Architecture globale : PC + Mobile + Ricoh

![Architecture impression PC (TCP 9100) et mobile (Ricoh Smart Device Connector)](schemas/j6_impression_pc_mobile.png)

---

### 1.2 Le Pilote d'impression (driver) et le Port TCP/IP standard (TCP 9100)

Pour imprimer depuis un ordinateur Windows vers une imprimante réseau Ricoh, deux éléments sont indispensables :

1. **Le pilote d'impression (driver)** : c'est le **traducteur** entre les logiciels du PC (Word, PDF, navigateur, photo) et la langue comprise par la machine Ricoh. Il permet aussi d'afficher les options réelles du modèle (format A3, recto-verso, choix des bacs, couleur ou Noir & Blanc).
2. **Le port TCP/IP standard (port TCP 9100)** : c'est la **porte numérique** par laquelle le PC envoie directement les pages à imprimer vers l'**adresse IP fixe** de la Ricoh (exemple : `192.168.1.50`, port `9100` en mode *RAW*).

#### Étapes générales d'installation sur PC Windows
1. Vérifier d'abord que la Ricoh répond bien au **`ping <IP>`** (vu au Jour 5).
2. Ouvrir **Paramètres → Bluetooth et appareils → Imprimantes et scanners** *(ou Panneau de configuration → Périphériques et imprimantes)*.
3. Cliquer sur **Ajouter une imprimante** → *« L'imprimante que je veux n'est pas répertoriée »*.
4. Choisir **Ajouter une imprimante à l'aide d'une adresse TCP/IP**.
5. Saisir l'**adresse IP fixe** de la Ricoh (type de périphérique : *TCP/IP*), et décocher la détection automatique si nécessaire.
6. Sélectionner le **pilote Ricoh** adapté au modèle (`MP C307`, `MP C3003`, `MP C4503` ou `MP C5503`).
7. Donner un nom clair (ex. `Ricoh MP C307 - Atelier`) et imprimer une **page de test**.

---

### 1.3 Les préférences d'impression utiles à configurer

Un bon technicien ne se contente pas d'installer la machine : il règle aussi les **préférences d'impression par défaut** pour éviter le gaspillage :

| Préférence | Réglage conseillé par défaut | Intérêt concret pour l'utilisateur / le client |
|---|---|---|
| **Couleur / Noir & Blanc** | **Noir & Blanc (N&B)** par défaut *(couleur à la demande)* | Économise fortement les toners Cyan, Magenta et Jaune sur les documents ordinaires. |
| **Recto / Recto-verso** | **Recto-verso** (si souhaité par l'utilisateur) | Divise jusqu'à par 2 la consommation de papier. |
| **Format papier** | **A4** par défaut *(A3 choisi au besoin)* | Évite les blocages « Format papier inadapté » sur les machines A3. |
| **Sélection du bac** | **Auto** (ou bac dédié) | Permet à la machine de prendre automatiquement le bon tiroir selon le format. |

---

### 1.4 Impression et Scan mobile avec `Ricoh Smart Device Connector`

L'application gratuite **Ricoh Smart Device Connector** permet d'utiliser directement une multifonction Ricoh depuis un smartphone (sans ordinateur).

#### Condition réseau indispensable
- La **Ricoh** est branchée par **câble RJ45 sur un port LAN** du routeur d'atelier, avec son **IP fixe**.
- Le **smartphone** est connecté au **Wi-Fi de ce même routeur d'atelier**. *(Si le téléphone reste en 4G/5G ou sur un autre Wi-Fi, il ne verra jamais l'imprimante.)*

#### Les 2 manipulations essentielles
1. **Ajouter la machine dans l'application** : ouvrir **Ricoh Smart Device Connector**, lancer la recherche sur le réseau (ou saisir directement l'**adresse IP fixe** de la Ricoh).
2. **Imprimer depuis le téléphone** : choisir **Imprimer** → sélectionner une photo ou un document PDF → vérifier format/couleur → lancer l'impression.
3. **Scanner depuis la Ricoh vers le téléphone** : placer une feuille sur la vitre ou dans le chargeur ADF → dans l'application, choisir **Scanner** → enregistrer le PDF ou l'image directement dans la mémoire du téléphone.

---

### 1.5 Les 4 pannes réseau / mobile les plus courantes

| Symptôme constaté | Cause la plus fréquente | Vérification & solution |
|---|---|---|
| **Le téléphone ne trouve pas la Ricoh** | Le smartphone est resté en **données mobiles (4G/5G)** ou en mode avion. | Activer le **Wi-Fi** et vérifier qu'il est connecté au routeur d'atelier. |
| **Le téléphone est en Wi-Fi mais ne voit rien** | Connecté à un **autre réseau Wi-Fi** (ex. Wi-Fi invité ou autre box). | Reconnecter le smartphone au **même réseau local** que la Ricoh. |
| **Impression PC bloquée (« hors connexion »)** | L'**adresse IP** de la Ricoh a changé ou est **mal saisie** dans le port TCP/IP du PC (ou dans l'appli). | Comparer l'IP affichée sur le panneau Ricoh avec celle du port PC / appli, tester au `ping`, corriger. |
| **Ni le PC ni le téléphone ne voient la machine** | Câble RJ45 **débranché**, **défectueux**, ou branché sur le port **WAN** du routeur. | Vérifier les voyants LED (couches 1 & 2) et rebrancher sur un port **LAN**. |

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 6)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. Chacun réalise à tour de rôle les tests sur le PC et sur le smartphone, puis complète **sa propre fiche**.

### Exercice 1 — Installation et paramétrage du pilote Ricoh sur le PC

Sur le poste PC de l'atelier, travaillez sur une Ricoh déjà configurée en IP fixe au Jour 5 (ex. `MP C307` ou `MP C3003`) :

- [ ] Vérifier avec **`ping <IP>`** que la machine répond bien avant d'installer.
- [ ] Vérifier (ou créer) le **port TCP/IP standard** avec l'adresse IP fixe exacte et le **port 9100**.
- [ ] Vérifier que le **pilote Ricoh** correspondant au modèle est installé et bien nommé.
- [ ] Ouvrir les **Préférences d'impression** : régler **Noir & Blanc** et **A4** par défaut.
- [ ] Lancer une **page de test Windows** et vérifier sa sortie papier.

**Modèle configuré** : ___________________ &nbsp;&nbsp; **IP du port TCP/IP** : `____________________`

---

### Exercice 2 — Batterie de tests complets (PC + Smartphone)

Réalisez ensemble les **6 tests** ci-dessous et notez le résultat de chacun :

| N° | Test réalisé | Depuis | Réglages demandés | Résultat | Observation |
|---|---|---|---|---|---|
| **1** | Page texte / test simple | **PC** | A4 — **Noir & Blanc** | [ ] OK / [ ] Échec | |
| **2** | Page couleur | **PC** | A4 — **Couleur** | [ ] OK / [ ] Échec | |
| **3** | Document de 2 pages | **PC** | A4 — **Recto-verso** | [ ] OK / [ ] Échec | |
| **4** | Document grand format *(machine A3 uniquement)* | **PC** | **A3** — bac adapté | [ ] OK / [ ] N/A | |
| **5** | Impression d'une photo ou d'un PDF | **Smartphone** | **Ricoh Smart Device Connector** | [ ] OK / [ ] Échec | |
| **6** | **Scan d'une feuille** posée sur la Ricoh | **Smartphone** | Enregistré dans le téléphone | [ ] OK / [ ] Échec | |

---

### Exercice 3 — Résolution de 2 blocages réseau / mobile simulés + Cahier de maintenance

Le tuteur va préparer **2 pannes simples et sans risque** à l'atelier (sans vous dire lesquelles). Diagnostiquez chaque panne méthodiquement, réparez-la, testez à nouveau, puis **reportez chaque intervention dans le cahier de maintenance de l'atelier**.

| Panne | Symptôme observé | Vérifications réalisées (`ping`, LED, Wi-Fi, port...) | Cause trouvée | Solution appliquée & test final |
|---|---|---|---|---|
| **Panne 1** | | | | |
| **Panne 2** | | | | |

- [ ] **Panne 1** reportée dans le cahier de maintenance (visa tuteur : ________).
- [ ] **Panne 2** reportée dans le cahier de maintenance (visa tuteur : ________).

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Quel est le rôle d'un **pilote d'impression** (driver) installé sur un PC ?  
   → ________________________________________________________________________
2. Quel numéro de **port réseau** est utilisé par défaut pour un port **TCP/IP standard** d'imprimante ?  
   → ________________________________________________________________________
3. Quelle **préférence d'impression** conseille-t-on de laisser par défaut pour économiser les toners couleur ?  
   → ________________________________________________________________________
4. Quelle condition est obligatoire pour que le smartphone voie la Ricoh dans **Ricoh Smart Device Connector** ?  
   → ________________________________________________________________________
5. Un PC ne parvient plus à imprimer alors que le `ping` vers la Ricoh répond bien. Que devez-vous vérifier en priorité sur le PC ?  
   → ________________________________________________________________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 6

### Idées de 2 pannes simples à simuler (sans risque, 2 min)
- **Panne 1 (Mobile)** : désactiver le Wi-Fi du smartphone (ou le basculer sur un autre réseau). → Attendu : vérifier le réseau du téléphone, reconnecter au Wi-Fi d'atelier, re-tester impression/scan.
- **Panne 2 (PC ou Routeur)** : modifier le dernier chiffre de l'IP du **port TCP/IP** dans Windows (ex. `.50` → `.99`) — *le `ping` répond mais l'impression échoue* — **ou** déplacer le câble de la Ricoh du port **LAN** vers le port **WAN**.

### Corrigé Mini-quiz (5 questions)
1. C'est le **traducteur** entre l'ordinateur (Word, PDF, images) et la machine Ricoh ; il gère aussi les options d'impression (bacs, recto-verso, couleur/N&B, A4/A3).
2. Le port **TCP 9100**.
3. Le mode **Noir & Blanc (N&B)** par défaut (couleur uniquement quand l'utilisateur en a besoin).
4. Le smartphone doit être connecté au **même réseau Wi-Fi du routeur d'atelier** que la Ricoh (elle-même câblée sur un port **LAN**), et ne pas être en 4G/5G ni sur un autre Wi-Fi.
5. Vérifier que l'**adresse IP configurée dans le port TCP/IP du pilote** sur le PC correspond exactement à l'**adresse IP fixe actuelle** de la Ricoh (et que l'imprimante n'est pas en pause / hors connexion).
