# Trucs

## 1. Clonar totes les branques del repositori remot a GITHub (origin)

Quan clonem un repositori sols es clona la branca **master** si volem clonar altres branques com ara la branca **gh-pages** on roman el blog del projecte cal executar aquest comandament:

    $ git pull branch -r

En local, per canviar de branca caldrà utilitzar el comandament `checkout`, així si ens trobem a la branca **master** canviarem a la branca **gh-pages** així:

    $ git checkout hg-pages

Per veure en quina branca ens trobem caldrà escriure:

    $ git branch

La branca en la qual estem eixirà marcada amb un asterisc.

[Torna a l'inici](Home)