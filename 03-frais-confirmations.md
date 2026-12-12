# 03 — Frais, mempool et confirmations

## Comment sont calculés les frais

Dans Bitcoin, il n'y a pas de champ « frais » dans une transaction. Les frais sont simplement ce qui reste quand on soustrait les sorties aux entrées :

**Frais = total des entrées − total des sorties**

- Transaction 1 : 6 000 000 − 5 999 924 = **76 sats**
- Transaction 2 : 5 989 925 − 5 989 855 = **70 sats**

Les frais vont au mineur du bloc. Ils l'encouragent à inclure la transaction.

## Le taux de frais : environ 0,5 sat/vB

Ce qui compte pour un mineur, ce n'est pas le montant total des frais, mais le **taux de frais** : le nombre de satoshis par octet virtuel (sat/vB). Un mineur a une place limitée dans un bloc, donc il choisit les transactions qui paient le plus par octet.

| Transaction | Frais | Taille virtuelle | Taux |
| --- | --- | --- | --- |
| 1 (`18c71861...`) | 76 sats | ~152 vB | ~0,5 sat/vB |
| 2 (`e1c11424...`) | 70 sats | ~140 vB | ~0,5 sat/vB |

La taille virtuelle se calcule à partir du poids : poids ÷ 4. Pour la transaction 1, 609 ÷ 4 = 151,25, soit environ 152 vB. Donc 76 ÷ 152 ≈ 0,5 sat/vB.

0,5 sat/vB, c'est très faible. Sur le réseau principal, quand le réseau est chargé, les taux montent à plusieurs dizaines de sat/vB. Sur TestNet4, le réseau est presque vide, donc même des frais minuscules suffisent pour être confirmé dans le bloc suivant.

## Le mempool : la salle d'attente

Avant d'être confirmée, une transaction attend dans le *mempool*, la mémoire des nœuds. Les mineurs y piochent les transactions avec les meilleurs taux de frais. Sur TestNet4, le mempool est presque toujours vide : il n'y a pas de concurrence, donc les transactions sont confirmées vite, même avec 0,5 sat/vB.

## Le bloc 166119

Nos deux transactions sont dans le bloc 166119 :

| Champ | Valeur |
| --- | --- |
| Hash du bloc | `0000000007d12d509b44ce7db62669813303fadfddce14d17db23c7822f63ca4` |
| Hauteur | 166119 |
| Date | 12 décembre 2026 |
| Transactions | 8 (dont la coinbase) |
| Taille | 5 726 octets — poids 13 313 |
| Frais totaux | 763 sats |
| Mineur | ckpool |
| Récompense coinbase | 50 tBTC + 763 sats de frais |

Le bloc est presque vide : 5 726 octets, alors qu'un bloc peut peser jusqu'à 4 000 000 unités de poids. Les 7 transactions non-coinbase ont payé en moyenne 109 sats de frais. La coinbase, la première transaction du bloc, crée 50 tBTC nouveaux (la récompense de bloc) plus les 763 sats de frais, vers l'adresse du mineur `tb1qx9ly5mks0tzzne7gxxvsxuzphz58dq976qk273`.

## Les confirmations

Une transaction est « confirmée » dès qu'elle est dans un bloc. Chaque bloc ajouté après elle ajoute une confirmation. Au moment de notre consultation (12 décembre 2026, dernier bloc 166124), le bloc 166119 avait **6 confirmations** (166124 − 166119 + 1).

Pourquoi on parle souvent de 6 confirmations ? Parce que plus une transaction est « enterrée » sous des blocs, plus il devient difficile de l'annuler. Refaire 6 blocs demanderait une puissance de calcul énorme. Pour un petit montant sur un réseau de test, 1 confirmation suffit déjà. Pour un gros montant sur le réseau principal, on attend en général 6 confirmations.

## Deux détails techniques : locktime et RBF

- **Locktime** : la transaction 1 a un locktime de 166113 et la transaction 2 de 166115. Le locktime est une hauteur de bloc : la transaction n'est valide qu'à partir de ce bloc. Les portefeuilles le règlent en général sur la hauteur du dernier bloc connu au moment de la création.
- **RBF** (*Replace-By-Fee*) : les deux transactions ont un numéro de séquence `4294967293` (0xFFFFFFFD), ce qui veut dire que l'émetteur autorisait le remplacement de sa transaction par une autre avec des frais plus élevés, tant qu'elle n'était pas confirmée. C'est utile si le réseau se charge et qu'on veut être confirmé plus vite.

## Le temps de bloc sur TestNet4

En théorie, Bitcoin vise un bloc toutes les 10 minutes. Sur TestNet4, c'est très irrégulier : si aucun bloc n'est trouvé pendant 20 minutes, la difficulté retombe à 1 et n'importe quel ordinateur peut miner. On voit donc des séries de blocs rapides, puis de longues pauses. Les horodatages des blocs peuvent aussi être un peu décalés par rapport à l'heure réelle, parce que les mineurs règlent l'horloge de leurs blocs librement dans une certaine limite.

## Ce qu'on retient

- Les frais = entrées − sorties ; le taux (sat/vB) décide de la priorité.
- Sur TestNet4, 0,5 sat/vB suffit parce que le réseau est vide.
- 6 confirmations, c'est la référence classique pour considérer une transaction comme définitive.
- Le bloc 166119 était presque vide : 8 transactions, 763 sats de frais au total.
