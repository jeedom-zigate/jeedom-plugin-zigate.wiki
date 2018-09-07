Le projet utilise [MarkdownLint](https://github.com/markdownlint/markdownlint) pour gérer la qualité de la syntaxe Markdown de la documentation :

Une fois votre code poussé sur GitHub (dépôt principal ou pull request), [https://travis-ci.org/Jeedom-Zigate/jeedom-plugin-zigate](Travis effectuera les mêmes tests).

Installation de mdl & tests
---------------------------

1. Installer MarkdownLint: https://github.com/markdownlint/markdownlint#installation
2. Lancer les tests:
```
cd CHEMIN/VERS/LE/PLUGIN
mdl -s markdownlint.rb *.md docs/fr_FR/*.md
```