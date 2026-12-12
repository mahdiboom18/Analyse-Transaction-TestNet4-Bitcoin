# 04 — Vérification pas à pas

## Vérifier une transaction soi-même

N'importe qui peut vérifier notre analyse en quelques minutes, sans installer de logiciel. Il suffit d'un navigateur et de l'explorateur mempool.space.

### Étape 1 — Ouvrir l'explorateur TestNet4

Aller sur https://mempool.space/testnet4. On y voit les derniers blocs, les dernières transactions et l'état du mempool. Bien vérifier qu'on est sur **testnet4** et pas sur le réseau principal : les adresses commencent par `tb1q` et les montants sont en tBTC.

### Étape 2 — Chercher la transaction

Coller le TXID dans la barre de recherche :

`18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94`

Lien direct : https://mempool.space/testnet4/tx/18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94

### Étape 3 — Vérifier le statut

La page indique « Confirmed » (confirmée), le bloc **166119** et la date (12 décembre 2026). Si la transaction n'était pas confirmée, on verrait « Unconfirmed » et sa position dans le mempool.

### Étape 4 — Lire les entrées et les sorties

La page montre 1 entrée (6 000 000 sats) et 2 sorties (9 999 sats et 5 989 925 sats). On peut cliquer sur l'adresse de chaque sortie pour voir son historique.

### Étape 5 — Calculer les frais

Frais = entrées − sorties = 6 000 000 − 9 999 − 5 989 925 = **76 sats**. L'explorateur affiche aussi les frais et le taux (environ 0,5 sat/vB).

### Étape 6 — Compter les confirmations

Confirmations = hauteur actuelle − hauteur du bloc + 1. Au moment de notre consultation, le dernier bloc était le 166124, donc 166124 − 166119 + 1 = **6 confirmations**.

### Étape 7 — Suivre la monnaie

En cliquant sur la sortie de 5 989 925 sats, on voit qu'elle a été dépensée par la transaction `e1c11424...`, dans le même bloc. C'est comme ça qu'on a retrouvé la deuxième transaction et qu'on a compris la chaîne des deux paiements de 9 999 sats.

### Étape 8 — Regarder le bloc

En cliquant sur le bloc 166119, on voit ses 8 transactions, sa taille (5 726 octets), ses frais totaux (763 sats) et la transaction coinbase qui a créé 50 tBTC.
