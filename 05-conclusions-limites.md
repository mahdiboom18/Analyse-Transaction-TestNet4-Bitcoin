# 05 — Conclusions et limites

## Ce que l'analyse nous a appris

- Le modèle UTXO se voit concrètement : une pièce de 0,06 tBTC est dépensée en entier, le paiement part d'un côté, la monnaie revient de l'autre.
- Les frais sont minuscules sur TestNet4 (76 et 70 sats, environ 0,5 sat/vB) parce que le réseau est vide.
- Une transaction peut dépenser une sortie créée dans le même bloc : les deux transactions de notre exemple sont dans le bloc 166119.
- Les confirmations s'accumulent vite : 6 confirmations au moment de la consultation.
- SegWit est visible partout : adresses en `tb1q...`, signatures dans le témoin, champ scriptsig vide.

## Limites de l'analyse

- **C'est un réseau de test.** Les tBTC n'ont pas de valeur, les frais ne reflètent pas le marché du réseau principal, et la difficulté retombe à 1 dès qu'il n'y a pas de bloc pendant 20 minutes.
- **On ne connaît pas les personnes.** Les adresses sont pseudonymes : on voit les montants et les liens entre transactions, mais pas qui les a envoyées ni pourquoi. Les deux paiements de 9 999 sats ressemblent à des tests, mais on ne peut pas le prouver.
- **L'échantillon est petit.** Deux transactions liées et un bloc presque vide : c'est parfait pour apprendre, mais ça ne décrit pas un réseau chargé comme le mainnet.
- **Les chiffres bougent.** Le nombre de confirmations augmente avec chaque nouveau bloc. Les valeurs relevées ici sont celles du 12 décembre 2026.

## Sources

- Satoshi Nakamoto (2008), *Bitcoin: A Peer-to-Peer Electronic Cash System*.
- Documentation Bitcoin Developer (developer.bitcoin.org).
- mempool.space, explorateur TestNet4 (mempool.space/testnet4).
- Documentation GitHub (docs.github.com).
- Cours Blockchain, Master Fintech, A. Elbasri, Université Cadi Ayyad, 2026-2027.
