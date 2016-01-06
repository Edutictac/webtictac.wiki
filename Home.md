# Benvingut a la wiki del projecte

> **Recorda** aprendre GIT no és gens fàcil al principi, cal que tingues paciència i vages fent a poc a poc

Descarrégat GIT des dels repositoris

    $ sudo apt-get install git

Instal·la l'etidor web `atom`

    $ sudo apt-get install atom
[https://atom.io/](https://atom.io/)

Clona el repositori

    $ git clone https://github.com/Edutictac/webtictac.git

Actualitza el repositori local des del repositori remot

    $ git pull

Edita amb `atom` el repositori

    $ atom

Edita els canvis que cregues convenitents, després caldrà que inclogues els canvis

    $ git add *

Ara cal que informes dels canvis que has fet

    $ git commit -m "He editat el repositori i he fet..."

Puja els canvis a GITHub

    $ git push origin master

Ja està tot compartit

### Generar claus públiques i privades

    $ ssh-keygen -t rsa

Ens genera un parell d'arxius:

```
Clau privada: ~/.ssh/id_rsa
Clau pública: ~/.ssh/id_rsa.pub
```

Podem llistar la nostra clau pública

    $ cat ~/.ssh/id_rsa.pub
