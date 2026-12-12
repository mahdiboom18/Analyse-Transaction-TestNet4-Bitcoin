# 02 — Anatomie de la transaction : entrées, sorties et UTXO

## Le modèle UTXO, simplement

Bitcoin ne fonctionne pas comme un compte en banque avec un solde. Il fonctionne avec des « pièces » appelées UTXO (*Unspent Transaction Output*, sortie non dépensée).

Quand on reçoit des bitcoins, on reçoit un UTXO. Quand on veut payer, on dépense un ou plusieurs UTXO en entrée, et la transaction crée de nouveaux UTXO en sortie : un pour le destinataire, et souvent un autre pour soi-même, le rendu de monnaie (*change*). Une fois dépensé, un UTXO disparaît : il ne peut jamais être dépensé deux fois. C'est comme ça que Bitcoin empêche la double dépense.

```mermaid
flowchart LR
    A[UTXO de 0,06 tBTC] --> B[Transaction 1]
    B --> C[Paiement : 9 999 sats]
    B --> D[Monnaie : 5 989 925 sats]
    D --> E[Transaction 2]
    E --> F[Paiement : 9 999 sats]
    E --> G[Monnaie : 5 979 856 sats]
```

## La transaction étudiée

- **TXID :** `18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94`
- **Version :** 2 — **Locktime :** 166113
- **Taille :** 234 octets — **Poids :** 609 — **Taille virtuelle :** environ 152 vB
- **Entrées :** 1 — **Sorties :** 2 — **Frais :** 76 sats
- **Bloc :** 166119 — **Confirmée :** oui

Lien : https://mempool.space/testnet4/tx/18c7186141e56b6d9010886de4361c331d01e2747e3bc8c98a54674720c81c94

## L'entrée : un UTXO de 0,06 tBTC

La transaction a une seule entrée. Elle dépense la sortie n° 1 d'une transaction précédente :

| Champ | Valeur |
| --- | --- |
| Transaction précédente | `1c0e7cd57f7ba8d4996391673785c6b81c50743b4feac732dd9236f4432bb6ab` |
| Sortie dépensée (vout) | 1 |
| Montant | 6 000 000 sats (0,06 tBTC) |
| Adresse | `tb1qy44339y4jvz58gp24d57sm5mgw9fn74y7fhtcp` |
| Type | P2WPKH (SegWit) |

Le champ `scriptsig` est vide : c'est normal pour une transaction SegWit. La signature se trouve dans le *witness* (le témoin), séparé du reste de la transaction. C'est le principe de SegWit : les signatures ne comptent que pour un quart dans le poids du bloc, ce qui laisse plus de place aux transactions.

## Les sorties : un paiement et un rendu de monnaie

| Sortie | Montant | Adresse | Type | Rôle |
| --- | --- | --- | --- | --- |
| 0 | 9 999 sats | `tb1qnehge3ngpt3zmsg4trxwgn5edee2y30t34s28ap3r6tc8csxkysqe5s74n` | P2WSH | Paiement |
| 1 | 5 989 925 sats | `tb1q82p4p430zkm42yy4mm69penacat98fh9auyqcd` | P2WPKH | Monnaie (change) |

L'émetteur devait payer 9 999 sats, mais son seul UTXO valait 6 000 000 sats. On ne peut pas couper un UTXO en deux : il faut le dépenser en entier. La transaction envoie donc 9 999 sats au destinataire et renvoie le reste (5 989 925 sats) à l'émetteur, sur une nouvelle adresse. C'est le rendu de monnaie, comme quand on paie un café de 2 € avec un billet de 10 €.

Les deux sorties sont des adresses SegWit (`tb1q...`). La première est une P2WSH (adresse de script, souvent utilisée par les portefeuilles multisignature ou les contrats), la deuxième une P2WPKH (adresse classique d'un portefeuille).

## Les frais : 76 sats

Les frais ne sont pas écrits dans la transaction. Ils se calculent :

**Frais = entrées − sorties = 6 000 000 − (9 999 + 5 989 925) = 76 sats.**

Ces 76 sats reviennent au mineur qui a inclus la transaction dans le bloc 166119.

## La transaction suivante : la monnaie est redépensée dans le même bloc

La sortie de monnaie (5 989 925 sats) n'est pas restée longtemps sans être dépensée. Elle est l'entrée d'une deuxième transaction, confirmée dans le **même bloc** 166119 :

- **TXID :** `e1c11424c09a4fec3591423f1d46fcf6650fd89326ebc9dadd4a7544f936b02b`
- **Entrée :** 5 989 925 sats (la monnaie de la transaction 1)
- **Sortie 0 :** 9 999 sats vers `tb1qmm8wavj9wh77y7uevwya55q75k9j35je8scxcn` (paiement)
- **Sortie 1 :** 5 979 856 sats vers `tb1qjd6lx23sz30wmckekyxcpqu4nk8lt44mfvv5hn` (nouvelle monnaie)
- **Frais :** 70 sats (5 989 925 − 9 999 − 5 979 856)

C'est possible parce qu'une transaction peut dépenser une sortie créée dans le même bloc : le mineur vérifie simplement que la transaction parente est dans le bloc avant la transaction enfant. On voit ici une petite chaîne : deux paiements de 9 999 sats, l'un après l'autre. Le montant répété (9 999 sats) fait penser à des transactions de test, probablement pour tester un portefeuille ou un service.

## Ce qu'on retient

- Un UTXO se dépense en entier : le surplus revient en monnaie.
- Les frais sont la différence entre ce qui entre et ce qui sort.
- Une sortie créée peut être dépensée dans le même bloc par une autre transaction.
- SegWit sépare les signatures du reste de la transaction (adresses `tb1q...`).
