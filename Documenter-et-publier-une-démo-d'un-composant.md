# Documention et page de démonstration de composants

## Documentation d'un composant
La documentation d'un composant *my-component* Polymer est réalisée dans le fichier *my-component.html* à l'aide d'un [système d'annotation html](https://www.polymer-project.org/1.0/docs/tools/documentation). 

Ces annotations permettent de générer automatiquement une page de documentation standardisé consultable depuis github. [Exemple de page de documentation](https://reveries-project.github.io/prefixed-textarea). On pourra se référer [au code suivant]() qui génère cette documentation pour comprendre le système d'annotation.



Polymer permet d'automatiser ce processus; je recommande d'utiliser le script gp.sh pour éviter les complications. 

Ce script est situé dans le repository documentation-webcomposant que vous consultez.

Récupérer le script et le rendre executable:

`$ git clone https://github.com/REVERIES-project/documentation-webcomposant.git`

`$ cd documentation-webcomposant`

`$ sudo chmod u+x gp.sh`


**Utilisation** : une fois le composant sur github, créer un dossier temp. Depuis ce dossier, executer :

`../pathToGp/gp.sh REVERIES-project my-component`

Il vous sera demandé vos identifiants et une page *gh-page* (spécifique à github) sera créée avec la démo du composant.

L'URL de cette page est du type : https://reveries-project.github.io/my-component
