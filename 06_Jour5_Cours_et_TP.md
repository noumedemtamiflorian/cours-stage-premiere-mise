# JOUR 5 — Adressage IPv4, IP fixe vs DHCP, `ipconfig`, `ping` & Web Image Monitor

> **Stage pratique en atelier — Élèves de Première MISE**  
> **Nom** : _______________________ &nbsp;&nbsp; **Prénom** : _______________________  
> **Classe** : Première MISE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Date** : ____ / ____ / 202__  
> **Lien avec le programme** : TCP/IP, adressage IPv4, diagnostic et administration réseau.  
> **Objectifs du jour** :  
> - Comprendre le rôle de l'**adresse IPv4**, du **masque de sous-réseau** et de la **passerelle**.  
> - Expliquer la différence entre **DHCP** et **IP fixe** (et pourquoi fixer l'IP d'une Ricoh).  
> - Utiliser **`ipconfig`** et **`ping`** pour configurer et valider **2 Ricoh en IP fixe** sans conflit.  
> - Consulter **Web Image Monitor** pour lire l'état des bacs, les toners et les compteurs.

---

## PARTIE 1 — COURS COMPLET DU JOUR 5

### 1.1 Adressage IPv4 expliqué simplement (Analogie de l'adresse postale)

Sur un réseau local (TCP/IP), chaque appareil doit posséder une **adresse unique** pour envoyer et recevoir des données :

![Architecture réseau IPv4 de l'atelier (exemple)](schemas/j5_reseau_ipv4_atelier.png)
*(Les chiffres ci-dessus sont un exemple : utilisez toujours la famille d'adresses réelle de votre routeur d'atelier.)*

| Paramètre IPv4 | Exemple | Analogie postale | Rôle concret |
|---|---|---|---|
| **Adresse IPv4** | `192.168.1.50` | **Le numéro de la maison** | Identifie **de manière unique** un appareil. **Deux appareils ne doivent jamais avoir la même IP** (= **conflit d'IP**). |
| **Masque de sous-réseau** | `255.255.255.0` | **La taille du quartier** | Indique quels appareils sont dans le même réseau local et peuvent se parler directement (ici tous ceux qui commencent par `192.168.1.`). |
| **Passerelle par défaut** | `192.168.1.1` | **La porte de sortie du quartier** | Adresse IP du **routeur** par laquelle passent les données pour joindre d'autres réseaux. |

---

### 1.2 Différence entre DHCP et IP fixe

| Mode | Comment ça marche ? | Avantages / Inconvénients | Pour quel appareil ? |
|---|---|---|---|
| **DHCP (automatique)** | Le routeur prête une adresse IP disponible automatiquement. | Facile à brancher, mais **l'adresse IP peut changer** après un redémarrage. | Téléphones, PC portables, visiteurs. |
| **IP fixe (statique / manuelle)** | Le technicien saisit lui-même une adresse IP libre et permanente. | **L'adresse ne change jamais** : les PC et smartphones retrouvent toujours la machine. | **Imprimantes multifonctions Ricoh**, serveurs, équipements réseau fixes. |

> **Règle d'or de l'atelier** : une imprimante réseau doit toujours être configurée en **IP fixe** (dans une plage libre du réseau local, pour éviter tout conflit).

---

### 1.3 Deux commandes Windows indispensables : `ipconfig` et `ping`

Pour ouvrir l'invite de commandes sur le PC Windows : appuyer sur la touche **Windows**, taper **`cmd`**, puis appuyer sur **Entrée**.

#### 1. `ipconfig` — Lire la configuration du PC
Tapez **`ipconfig`** puis **Entrée**. Repérez les 3 lignes sous la carte Ethernet/LAN :
- **Adresse IPv4** : ex. `192.168.1.10`
- **Masque de sous-réseau** : ex. `255.255.255.0`
- **Passerelle par défaut** : ex. `192.168.1.1`

Ces informations vous indiquent **quelle famille d'adresses** utiliser pour les Ricoh (ex. garder `192.168.1.` et choisir un dernier chiffre libre comme `.50` ou `.51`).

#### 2. `ping <IP>` — Tester si une adresse est libre ou si la Ricoh répond
- **Avant** d'attribuer une IP à la Ricoh (ex. `ping 192.168.1.50`) :
  - *« Délai d'attente dépassé »* ou *« Impossible de joindre l'hôte »* → personne ne répond, l'adresse semble **libre**.
  - *« Réponse de 192.168.1.50… »* → **attention**, un autre appareil utilise déjà cette adresse ! Choisissez un autre numéro.
- **Après** avoir configuré la Ricoh (ex. `ping 192.168.1.50`) :
  - **« Réponse de 192.168.1.50 : octets=32 temps=... ms TTL=... »** → **réseau OK !** Le PC et la Ricoh communiquent.
  - **« Délai d'attente dépassé »** / **« Échec »** → vérifier dans l'ordre :
    1. Câble RJ45 bien branché et voyant LED allumé *(couches 1 & 2)*.
    2. Câble branché sur un port **LAN** (et **pas sur WAN** !).
    3. IP, masque et passerelle bien saisis sur la Ricoh.

---

### 1.4 Configurer une IP fixe sur le panneau tactile Ricoh

Chemin général sur les séries **MP C307 / MP C3003 / MP C4503 / MP C5503** *(les intitulés peuvent varier légèrement selon le modèle)* :

1. Appuyer sur la touche **Outils utilisateur** (bouton physique / icône engrenage *User Tools*).
2. Aller dans **Paramètres système**.
3. Ouvrir **Paramètres interface** → **Réseau** (ou *Adresse IPv4 machine*).
4. Désactiver *Obtenir automatiquement (DHCP)* / sélectionner **Spécifier**.
5. Saisir : **Adresse IPv4**, **Masque de sous-réseau** et **Passerelle** (dans la même famille que le PC).
6. Appuyer sur **OK** et quitter le menu.

> **Rappel** : ne jamais modifier les paramètres du **mode service (SP)**.

---

### 1.5 Découverte de Web Image Monitor (l'interface web Ricoh)

**Web Image Monitor** est la page web intégrée directement dans la carte réseau de chaque Ricoh. Aucun logiciel spécial n'est nécessaire :

1. Ouvrir un navigateur web sur le PC (Chrome, Edge ou Firefox).
2. Dans la barre d'adresse en haut, taper **`http://`** suivi de l'IP fixe de la Ricoh (exemple : **`http://192.168.1.50`**), puis **Entrée**.
3. **Ce que vous pouvez consulter facilement** *(en lecture seule, sans modifier les réglages administrateur avancés)* :
   - **État du périphérique** : machine prête, en veille, porte ouverte, bourrage ou toner bas.
   - **Niveaux des toners CMJN** (Cyan, Magenta, Jaune, Noir).
   - **État des bacs papier** (vide / plein, format A4 / A3).
   - **Compteurs détaillés** (Noir & Blanc, Couleur, Total).

---

## PARTIE 2 — FICHE DE TRAVAUX PRATIQUES (TP JOUR 5)

> **Consigne** : Les 3 stagiaires travaillent **tous ensemble à l'atelier**. Chacun manipule à tour de rôle sur le PC et les Ricoh, et complète **sa propre fiche**.

### Exercice 1 — Lire la configuration du PC (`ipconfig`) et choisir 2 IP libres

1. Ouvrez `cmd` sur le PC de test et tapez **`ipconfig`**. Relevez la configuration réelle :
   - **Adresse IPv4 du PC** : `______ . ______ . ______ . ______`
   - **Masque de sous-réseau** : `______ . ______ . ______ . ______`
   - **Passerelle par défaut** : `______ . ______ . ______ . ______`
2. Proposez **2 adresses IP fixes libres** dans le même réseau local (par exemple en terminant par `.50` et `.51`) et testez-les **avant** configuration avec `ping` :
   - IP choisie pour Ricoh 1 : `________________________` → Test `ping` avant réglage : [ ] Libre &nbsp; [ ] Occupée
   - IP choisie pour Ricoh 2 : `________________________` → Test `ping` avant réglage : [ ] Libre &nbsp; [ ] Occupée

---

### Exercice 2 — Configurer 2 Ricoh en IP fixe et valider avec `ping`

Vérifiez que les 2 Ricoh et le PC sont branchés sur les ports **LAN** du routeur d'atelier, saisissez les IP fixes sur les panneaux Ricoh, puis testez chaque machine avec `ping <IP>` :

| Machine | Modèle Ricoh | IP fixe saisie | Masque saisi | Passerelle saisie | Résultat du `ping` (temps en ms) | Statut |
|---|---|---|---|---|---|---|
| **Ricoh 1** | | | | | | [ ] OK / [ ] Échec |
| **Ricoh 2** | | | | | | [ ] OK / [ ] Échec |

**Mini-analyse d'erreurs réseau (2 questions rapides)** :
1. Que risque-t-il d'arriver si vous configurez par erreur **la même adresse IP** sur la `MP C307` et la `MP C3003` ?  
   → ________________________________________________________________________
2. Si `ping` affiche *« Délai d'attente dépassé »*, citez **2 vérifications** à faire immédiatement :  
   → 1. __________________________________ &nbsp;&nbsp; 2. __________________________________

---

### Exercice 3 — Relevé complet dans Web Image Monitor

Sur le PC, ouvrez le navigateur et accédez à **`http://<IP>`** pour chacune des 2 Ricoh configurées. Relevez toutes les informations ci-dessous :

| Information relevée | Ricoh 1 (`______________`) | Ricoh 2 (`______________`) |
|---|---|---|
| **Adresse IP ouverte** | `http://` | `http://` |
| **État affiché de la machine** | | |
| **Niveau toner Cyan (C)** | | |
| **Niveau toner Magenta (M)** | | |
| **Niveau toner Jaune (J)** | | |
| **Niveau toner Noir (N)** | | |
| **État des bacs papier** | | |
| **Compteur Noir & Blanc** | | |
| **Compteur Couleur** | | |
| **Compteur Total** | | |

---

## PARTIE 3 — MINI-QUIZ DE FIN DE JOURNÉE (5 QUESTIONS)

1. Pourquoi ne doit-on **pas** laisser une imprimante réseau en mode **DHCP** ?  
   → ________________________________________________________________________
2. Quelle commande Windows permet d'afficher l'**adresse IP**, le **masque** et la **passerelle** du PC ?  
   → ________________________________________________________________________
3. Que signifie le mot **conflit d'IP** ?  
   → ________________________________________________________________________
4. Quelle commande permet de vérifier que le PC arrive bien à joindre la Ricoh sur le réseau ?  
   → ________________________________________________________________________
5. Que tape-t-on dans la barre d'adresse du navigateur pour ouvrir **Web Image Monitor** sur une machine en `192.168.1.50` ?  
   → ________________________________________________________________________

---

## ANNEXE RÉSERVÉE AU TUTEUR — Corrigé du Jour 5

### Corrigé Exercice 2 (Mini-analyse)
1. **Conflit d'IP** : les deux machines se perturbent mutuellement sur le réseau ; l'impression et l'accès à Web Image Monitor deviennent impossibles ou aléatoires.
2. Vérifier : (1) le **câble RJ45** et le voyant LED du port, (2) que la Ricoh est branchée sur un port **LAN** (et non **WAN**), (3) que l'**IP et le masque** saisis correspondent au réseau du routeur.

### Corrigé Mini-quiz (5 questions)
1. Parce qu'en DHCP, **l'adresse IP peut changer** après un redémarrage du routeur ou de la machine, ce qui coupe le lien avec le PC et le smartphone.
2. **`ipconfig`**.
3. Le fait que **deux appareils possèdent exactement la même adresse IP** sur le même réseau.
4. **`ping <adresse_IP>`** (ex. `ping 192.168.1.50`).
5. **`http://192.168.1.50`**.
