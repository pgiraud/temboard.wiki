## Nom des services ##

J'ai noté que le nom de checks (ou en tous cas les services d'alerting) ne correspondent pas nécessairement au nom des services de monitoring. C'est le cas par exemple pour load average, appelé dans un cas "loadavg" dans un autre "loadaverage".

Il faudrait que les noms correspondent pour que ce soit le plus automatique à gérer côté client.

## Seuils ##

L'idée est de pouvoir afficher les seuils sur les graphs du monitoring. Cela permettrait de comparer les courbes avec ces valeurs de seuil visuellement.

Pour l'instant, quels problèmes se posent :
 - les données pour les seuils sont dans un service différent du monitoring : il serait certainement plus judicieux de transférer ces données en même que les données pour les charts. Les unités sont les mêmes. Nous n'aurions par ailleurs pas besoin du state.
 - la précision des données d'historique d'alerting reste toujours la même. Toutes les données enregistrées sont retournées pour la période donnée. Ça peut représenter beaucoup de données si la période choisie est grande. Ne pourrait-on pas réduire la précision comme on le fait pour le monitoring ? Ou à défaut, ajouter un service qui retourne uniquement les changements de seuil.

Il faudrait certainement distinguer l'historique des alertes (changement de state) et l'historique des seuils.

## Annotations ##

Dygraph permet d'ajouter des annotations.

Pros :

 - On peut styliser les annotations dans une certaine mesure.

Cons :
 - les annotations doivent être attachées à une série : problème potentiel pour choisir la série à laquelle rattacher l'annotation (ex. loadaverage -> load1 ?)

 - les annotations doivent correspondrent à une donnée de la série. Si la série n'a pas de donnée pour la valeur de x de l'annotation, cette dernière ne s'affiche pas. On peut tricher en cherchant le point le plus proche et en lui attribuant la même date.


Un premier POC : https://bl.ocks.org/pgiraud/raw/498159e32b3d14a5702fc854cafcf272/