# 01 — Introduction et contexte : Bitcoin et TestNet4

## Bitcoin, en quelques mots

Bitcoin est une monnaie électronique de pair à pair, présentée par Satoshi Nakamoto en 2008. Il n'y a pas de banque centrale ni d'autorité qui contrôle le réseau : ce sont les nœuds (les ordinateurs du réseau) qui vérifient les transactions et les regroupent dans des blocs. Chaque bloc est lié au précédent par une empreinte cryptographique, ce qui forme la blockchain.

Une transaction Bitcoin, c'est un transfert de valeur : elle prend des pièces existantes (des sorties non dépensées, les UTXO) et en crée de nouvelles pour le destinataire. C'est ce mécanisme que ce projet analyse sur un exemple réel.

## TestNet4, le réseau de test

TestNet4 est un réseau Bitcoin de test. Il fonctionne avec les mêmes règles que le réseau principal (mainnet), mais ses pièces (tBTC) n'ont aucune valeur réelle. On peut en obtenir gratuitement sur un faucet (un robinet de test) pour faire des essais sans risquer de perdre de l'argent.

On utilise un réseau de test pour :
- tester un portefeuille ou une application sans argent réel ;
- apprendre à lire une transaction et un bloc ;
- faire des erreurs sans conséquence.

TestNet4 a une particularité : si aucun bloc n'est trouvé pendant 20 minutes, la difficulté retombe à 1. Cela rend le minage très facile et les blocs arrivent de façon irrégulière. C'est pour ça qu'on voit parfois plusieurs blocs en quelques minutes, puis plus rien pendant longtemps. Les horodatages des blocs peuvent aussi être un peu décalés par rapport à l'heure réelle.

## Les portefeuilles

Dans le TP2, nous avons manipulé des portefeuilles Bitcoin sur TestNet4. Un portefeuille ne contient pas de pièces : il contient des clés. La clé privée permet de signer une transaction, la clé publique (et l'adresse qui en dérive) permet de recevoir des pièces. Les pièces elles-mêmes sont enregistrées dans la blockchain, sous forme d'UTXO.

Les adresses utilisées dans notre transaction commencent par `tb1q` : ce sont des adresses SegWit (bech32) du réseau de test (`tb` = testnet, `bc` sur le réseau principal).

## Notions de base

- **Adresse** : identifiant qui permet de recevoir des bitcoins (ici en `tb1q...`).
- **Clé privée / clé publique** : la clé privée signe, la clé publique vérifie.
- **UTXO** (*Unspent Transaction Output*) : une sortie de transaction pas encore dépensée. C'est la « pièce » de Bitcoin.
- **Mempool** : la salle d'attente des transactions pas encore confirmées.
- **Bloc** : un groupe de transactions validées par un mineur, ajouté à la chaîne environ toutes les 10 minutes en théorie.
- **Confirmation** : une transaction est confirmée quand elle est incluse dans un bloc. Chaque bloc ajouté après augmente le nombre de confirmations.
- **Frais** : la différence entre les entrées et les sorties d'une transaction. Ils récompensent le mineur.

## La transaction étudiée

Nous avons choisi une transaction réelle du réseau TestNet4 :

- **TXID :** `18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94`
- **Bloc :** 166119 (hash `0000000007d12d509b44ce7db62669813303fadfddce14d17db23c7822f63ca4`)
- **Date :** 12 décembre 2026

Nous l'avons choisie parce que sa structure est simple et parlante : une seule entrée, deux sorties (un paiement et un rendu de monnaie), et elle est suivie d'une deuxième transaction qui dépense sa monnaie dans le même bloc. C'est un très bon exemple pour comprendre les UTXO.

Lien pour la consulter : https://mempool.space/testnet4/tx/18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94

## Méthode

Toutes les données viennent de l'explorateur public mempool.space (réseau TestNet4), consulté le 12 décembre 2026. Nous avons relevé les entrées, les sorties, les frais et le bloc de la transaction, puis nous avons suivi la sortie de monnaie jusqu'à la transaction suivante.

## Plan du projet

- **Partie 01** — Introduction et contexte (ce fichier).
- **Partie 02** — Anatomie de la transaction : entrées, sorties et UTXO.
- **Partie 03** — Frais, mempool et confirmations.
- **Partie 04** — Vérification pas à pas et conclusions.
