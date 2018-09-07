Le projet utilise [composer](https://getcomposer.org/) pour gérer les dépendances et notamment les dépendances de DEV. Composer est également utilisé pour gérer les tests.

Pour le moments les tests sont les suivants :

* [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)

Une fois votre code poussé sur GitHub (dépôt principal ou pull request), [https://travis-ci.org/Jeedom-Zigate/jeedom-plugin-zigate](Travis effectuera les mêmes tests).

Installation des outils  & tests
--------------------------------

1. Installer les dépendances de DEV:
```
cd CHEMIN/VERS/LE/PLUGIN
composer install
```
2. Lancer les tests:
```
composer run-script test
```