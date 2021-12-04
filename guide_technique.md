Cette page est une notice technique ayant pour but de décrire le fonctionnement de chaque composant.

**Base de donnée H2**

dossier : h2-2019-10-14
il faut lancer h2.bat qui se trouve dans sous-dossier h2/bin/
Se connecter avec le compte sa (mot de passe vide)
Attention : il faut se reconnecter pour que l'application puisse fonctionner. (la base de peut pas gérer deux accès concurrentiels)


**web service REST**

Projet java qui se trouve dans le dossier webservice

Pour lancer le service depuis Eclipse, il faut le lancer "Run" as > "Maven build"

l'application tourne sur le port 8182
Le chemin du web service est le suivant : http://localhost:8182/webservice/rest/


**client web REST**

Projet java qui se trouve dans le dossier webclient

Pour lancer cette application web depuis Eclipse, il faut lancer "Run as"->"Spring boot App"

L'application tourne sur le port 8080


**module tensor-flow**

Dossier reconnaissance vocal. Les commandes vocales seront reçu depuis le client web et prédit par un module python (exemple : down ralentit la vitesse). Si la prédiction est supérieur ou égale à 50, on le transmet à l'arduino.
