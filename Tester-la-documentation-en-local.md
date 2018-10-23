La documentation est basée sur le moteur des [pages Github](https://pages.github.com/).

Pour tester en local :
 
1. Installer les dépendances avec [bundler](https://bundler.io) :
```
cd CHEMIN/VERS/LE/PLUGIN/docs
bundler install --path vendor/bundle
```
2. Générer le site :
```
bundle exec jekyll serve --baseurl "/jeedom-plugin-zigate"
```
3. Le site sera visible à l'URL : http://127.0.0.1:4000/jeedom-plugin-zigate/fr_FR/