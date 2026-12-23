# Accès du Lecteur de partitions

Ce dépôt **public** contient seulement la liste des appareils autorisés à utiliser les copies
**partagées** du Lecteur de partitions : le fichier **`acces.json`**.

- Il ne contient **aucun code** et **aucun secret** : juste des numéros d'appareils.
- La liste est **signée** avec une clé secrète qui reste sur l'ordinateur du propriétaire.
  Les copies partagées vérifient cette signature : personne ne peut donc fabriquer un faux accès,
  ni modifier la liste à la main (une modification casse la signature et bloque tout).

## Comment ça marche
Chaque copie partagée (PC, Mac, Android) affiche à la personne un **numéro d'appareil**.
Le propriétaire ajoute ce numéro à la liste avec son outil (`outils/acces.py` dans le dépôt privé),
ce qui réécrit et re-signe `acces.json`, puis l'envoie ici. Au prochain lancement (dans la journée),
la copie relit la liste et s'autorise, ou se bloque si le numéro a été retiré.

**Ne modifiez pas `acces.json` à la main** : il doit être écrit par l'outil, sinon la signature
n'est plus valable et toutes les copies partagées se bloquent.
