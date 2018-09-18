# Documention et page de démonstration de composants

## Documentation d'un composant

### Système d'annotations pour la documentation
La documentation d'un composant *my-component* Polymer est réalisée dans le fichier *my-component.html* lui même à l'aide d'un [système d'annotation html](https://www.polymer-project.org/1.0/docs/tools/documentation). 

Ces annotations permettent de générer automatiquement une page de documentation standardisé consultable depuis github. [Exemple de page de documentation](https://reveries-project.github.io/prefixed-textarea). On pourra se référer [au code suivant](https://github.com/REVERIES-project/prefixed-textarea/blob/master/prefixed-textarea.html) qui génère cette documentation pour comprendre le système d'annotation.

### Rendre la documentation accessible depuis github

La page de documentation est elle même générée par deux composants natifs Polymer, *iron-component-page* et *iron-demo-helper*. Lors de la création d'un composant en ligne de commande via polymer-cli : 

`$ polymer init`
 
Les composants *iron-component-page* et *iron-demo-helper* sont installés par défaut, ce qui permet de consulter la documentation en localhost via : 

`$ polymer serve`

Cependant, **ces composants ne sont pas listés par défaut dans le fichier de dépendances bower.json**. Ceci est regrettable car il faut alors intégrer manuellement ces dépendances dans *bower.json* pour que la documentation soit accessible lors de la publication du composant sur github.

**En pratique, afin de rendre la documentation accessible depuis github, ajouter dans les dependances bower.json les deux composants:**

`"dependencies": {`

`  ...  `

`  "iron-component-page": "PolymerElements/iron-component-page#^1.0.0",`

`  "iron-demo-helpers": "PolymerElements/iron-demo-helpers#^1.0.0",`

`  ...  `

`  },`

Utiliser ensuite le script *gp.sh* situé dans le repository documentation-webcomposant que vous consultez.

Récupérer le script :

`$ git clone https://github.com/REVERIES-project/documentation-webcomposant.git`

**Utilisation** : une fois le composant publié sur github, créer un dossier temp. Depuis ce dossier, executer :

`../pathToGp/gp.sh REVERIES-project my-component`

Il vous sera demandé vos identifiants et une page *gh-page* (spécifique à github) sera créée avec la démo du composant.

L'URL de cette page est du type : https://reveries-project.github.io/my-component


## Page de démonstration du composant

La page de démonstration n'est pas obligatoire, elle permet cependant d'illustrer l'utilisation du composant telle que prévue à la conception. Cette page est rendue accessible via l'annotation 

`<!--`

`@demo demo/index.html`

`-->`

Placée avant le tag `<dom-module>`

La démonstration est éditable depuis le fichier `demo/index.html` généré par polymer-cli. La ligne à éditer est située entre les tags `<demo-snippet>`:

`<demo-snippet>`

` <template>`

`  <my-component my-property1="value1" my-property2="value2"></my-component>`

` </template>`

`</demo-snippet>`


