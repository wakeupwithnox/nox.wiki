## Création d'un Plugin ##

### Arborescence et nom des fichiers ###

Tous les plugins seront importés dans le dossier ./plugins
le nom du dossier du plugin doit correspondre avec le nom des fichiers contenu dans ce dossier, Exemple :

> Dossier racine
>> plugins (dir)
>>> YahooFinance (dir)
>>>> lang (dir - pas encore utile pour l'instant)
>>>>> en.json

>>>> YahooFinance.py

>>>> YahooFinance.json

### Création de la class ###

### Entête du fichier *.py ###
Les premières lignes du fichier nom_plugin.py doit commencer par ceci
```
#!python

#!/usr/bin/env python
# -*- coding: utf-8 -*-

import logging
logger = logging.getLogger(__name__)
```
Pour utiliser tes propres paramètres de journalisation commente la ligne suivante et instancie ton propre objet

```
#!python

logger = logging.getLogger(__name__)
```
