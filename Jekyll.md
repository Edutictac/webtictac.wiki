# Participar en el blog de seguiment

**Jekyll** és una tecnologia escrita en Ruby on Raylls la qual genera un blog estàtic a partir de text pla. Sense bases de dades a les quals connectar.

Es tracta de produir una web en **html** estructurada i fàcil de gestionar mitjançant la producció continuada.

Per fer-ho cal instal·lar [Jekyll](http://jekyllrb.com/), en cas de que no es tinga **Ruby** instal·la caldrà fer-ho, com a pas previ, ja que és necessari, ja que Jekyll treballa sobre Ruby. Per fer-ho visiteu la pàgina d'ajuda de [GITHub](https://help.github.com/articles/using-jekyll-with-pages/) on us guiaran per instal·lar Ruby.

## Primer pas

Generem un primer blog estàtic, d'aquesta manera en generarem l'estructura.

```
$ jekyll new nom_del_blog
```

Llistem, recordeu que aquest llistat inclou posts ja fets que no exirien al principi, sols es genera un post de postra per apredre la sintaxi:

```
.
|-- about.md
|-- CNAME
|-- _config.yml
|-- css
|   `-- main.scss
|-- exit
|   |-- 2016
|   |   `-- 01
|   |       |-- 05
|   |       |   `-- codi-inicial.html
|   |       |-- 08
|   |       |   `-- seccio-jclic-incorporada.html
|   |       `-- 09
|   |           `-- redimensionant-les-imatges.html
|   |-- about
|   |   `-- index.html
|   |-- blog
|   |   `-- 2016
|   |       `-- 01
|   |           `-- 04
|   |               `-- benvinguts.html
|   |-- css
|   |   `-- main.css
|   |-- feed.xml
|   |-- index.html
|   `-- jekyll
|       `-- update
|           `-- 2016
|               `-- 01
|                   `-- 09
|                       `-- welcome-to-jekyll.html
|-- feed.xml
|-- images
|   |-- bkg.png
|   `-- blacktocat.png
|-- _includes
|   |-- footer.html
|   |-- header.html
|   `-- head.html
|-- index.html
|-- javascripts
|   `-- main.js
|-- _layouts
|   |-- default.html
|   |-- page.html
|   `-- post.html
|-- params.json
|-- _posts
|   |-- 2016-01-04-benvinguts.markdown
|   |-- 2016-01-05-codi-inicial.markdown
|   |-- 2016-01-08-seccio-jclic-incorporada.markdown
|   |-- 2016-01-09-redimensionant-les-imatges.markdown
|   |-- 2016-01-15-enllestint-seccions.markdown
|   |-- 2016-01-16-proposta-actualitzacio.markdown
|   `-- _site
|       |-- 2016-01-04-benvinguts.html
|       |-- 2016-01-05-codi-inicial.html
|       |-- 2016-01-08-seccio-jclic-incorporada.html
|       |-- 2016-01-09-redimensionant-les-imatges.html
|       `-- 2016-01-15-enllestint-seccions.html
|-- _sass
|   |-- _base.scss
|   |-- _layout.scss
|   `-- _syntax-highlighting.scss
|-- _site
|   |-- 2016
|   |   `-- 01
|   |       |-- 05
|   |       |   `-- codi-inicial.html
|   |       |-- 08
|   |       |   `-- seccio-jclic-incorporada.html
|   |       |-- 09
|   |       |   `-- redimensionant-les-imatges.html
|   |       |-- 15
|   |       |   `-- enllestint-seccions.html
|   |       `-- 16
|   |           `-- proposta-actualitzacio.html
|   |-- about
|   |   `-- index.html
|   |-- blog
|   |   `-- 2016
|   |       `-- 01
|   |           `-- 04
|   |               `-- benvinguts.html
|   |-- CNAME
|   |-- css
|   |   `-- main.css
|   |-- exit
|   |   |-- 2016
|   |   |   `-- 01
|   |   |       |-- 05
|   |   |       |   `-- codi-inicial.html
|   |   |       |-- 08
|   |   |       |   `-- seccio-jclic-incorporada.html
|   |   |       `-- 09
|   |   |           `-- redimensionant-les-imatges.html
|   |   |-- about
|   |   |   `-- index.html
|   |   |-- blog
|   |   |   `-- 2016
|   |   |       `-- 01
|   |   |           `-- 04
|   |   |               `-- benvinguts.html
|   |   |-- css
|   |   |   `-- main.css
|   |   |-- feed.xml
|   |   |-- index.html
|   |   `-- jekyll
|   |       `-- update
|   |           `-- 2016
|   |               `-- 01
|   |                   `-- 09
|   |                       `-- welcome-to-jekyll.html
|   |-- feed.xml
|   |-- images
|   |   |-- bkg.png
|   |   `-- blacktocat.png
|   |-- index.html
|   |-- javascripts
|   |   `-- main.js
|   |-- params.json
|   `-- stylesheets
|       |-- github-dark.css
|       `-- stylesheet.css
`-- stylesheets
    |-- github-dark.css
    `-- stylesheet.css

```


En generar-se el blog, tot el codi queda contingut en la branca **gh-pages** de manera que amb el comandament caldrà escriure el post en el directori `_posts` amb l'estructura que podeu veure.

## Segon pas

Editeu l'arxiu de configuració `_config.yml`, el qual caldria que tinguera una estructura semblant a aquesta:

```
# Site settings
title: WebTicTac
email: contacte@edutictac.es
description: > # this means to ignore newlines until "baseurl:"
  Ací posem una xicoteta descripció.

baseurl: "/webtictac/" # the subpath of your site, e.g. /blog/
url: "http://edutictac.github.com" # the base hostname & protocol for your site
twitter_username: edutictac
github_username:  edutictac

```

## Tercer pas

Una vegada començat el blog cal afegir un nou post i tornar a construir-lo.

```
$ jekyll build
```

es genera el blog novament.

Per fer un nou post fixeu-se en el títol de post i en l'estructura que té cada post. Recordeu que cal escriure en Markdown.

Per editar els posts cal utiltizar un editor de text pla com ara `vim`, `nano`, `gedit`, `leafpad` o qualsevol altre.

Sols cal crear l'arxiu el títol del qual hauria d'ésser d'aquesta manera:

```
2016-01-09-redimensionant-les-imatges.markdown
```

Finalment pujar un nivell, directori arrel, i executar el comandament que hem nomenat abans:

```
$ jekyll build
```

Si es vol preveure els canvis, en local,  abans de fer el commit i pujar-ho a GITHub es pot utilitzar el comandament:

```
$ jekyl serve
```

[Torna a l'inici](Home)