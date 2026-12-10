Quelle est la différence entre un dépôt local et un dépôt distant ?
  le depot local contient les fichier nouvelles creer et qui est accessible seulement par 
  le proprietaire du depot local tandis que le depot distant contient 
  les fichiers qui y ont ete envoyes et peut etre accessible par plusieurs personnes ayant le droit sur le depot
  
Pourquoi créer develop plutôt que développer directement sur main ?
  on cree la branche develop afi de separer les differentes version du code , 
  pendant que develop sert a contenir le code fonctionnel pendant la phase de develeoppement stable ou pas , 
  main lui il contient la version finale stable et fonctionnel du code qui peut tourner en production 
  
Quel est le rôle de git push -u origin develop ?
  cette commande sert a envoyer le code local ou sur notre index vers vers le depot distant sr la branche develop

Pourquoi F1_GATE_THRESHOLD est-il une variable ordinaire ?
  car c'est une valeur qui doit etre facilement lu dans les workflow et donc pas besoin d'ajouter beaucoup
  de restriction sur sa valeur et donc peut etre ecrit dans les logs
  
Pourquoi une clé d'accès SSH ou un token réel doit-il être stocké comme secret ?
  pour la visibilité, un token doit resté  proteger et puisque son ecriture dans les logs 
  est masquer par des hash afin de reduire la divulgation

Quelle différence existe-t-il entre une branche Git et un environnement de déploiement ?
 la branche sert au Versionnement du code et de l'historique tandis que l'environnement est comme	Cible d'exécution ou de livraison du logiciel ou du modèle; l'env Définit où l'application/le   modèle est déployé, avec ses propres règles.Plusieurs branches peuvent alimenter un même environnement selon les règles du pipeline.	Un même commit/code peut être promu d'un environnement à    un autre.


Pour une exécution, examiner les étapes, leur durée, les logs et le résultat final. Identifier également les jobs ignorés et expliquer pourquoi.

| Événement | `ci` | `ml_validation` | `cd` |
| :--- | :--- | :--- | :--- |
| Push sur `feature/*` | Exécuté en 1min 16s | Ignoré | Ignoré |
| Push sur `develop` | Exécuté en 32s | Exécuté en 48s si `ci` réussit | Ignoré car aucun changement apporter sur ce phase |
| Push sur `release/*` | Exécuté en 36s | Exécuté en 40s si `ci` réussit | Ignoré |
| Push sur `main` | Exécuté en 41s | Exécuté en 43s si `ci` réussit | Exécuté en 5s si `ml_validation` réussit et si l’environnement l’autorise |


Pourquoi faut-il se positionner sur develop avant de commiter le workflow ?
  Pour intégrer la configuration du pipeline dans la branche d'intégration principale de GitFlow et faire hériter le workflow aux futures branches créées à partir de develop.

Pourquoi le job cd n’est-il pas exécuté sur une branche feature/* ?
  Parce qu'une branche feature/* sert uniquement au développement expérimental ou isolé ; une livraison n'a de sens qu'une fois le code validé et fusionné vers la branche de livraison.

Quel est le rôle de needs: ci ?
  Il impose un ordre d'exécution séquentiel c'est a dire le job dépendant attend que ci soit terminé et réussi avant de démarrer, et est ignoré si ci échoue.

Quelle différence existe-t-il entre le cache pip et les artefacts ML ?
  le ache pip accélère l'installation des dépendances Python entre les exécutions tandis que les Artefacts ML conservent et transmettent les sorties générées par le pipeline.

Que se passe-t-il si le F1-score est inférieur au seuil de validation ?
  le job ml_validation est marqué en échec et les jobs en aval qui en dépendent ne s'exécutent pas.

Pourquoi le workflow applique-t-il davantage de contrôles sur release/* que sur feature/* ?
  Parce qu'une branche release/* prépare une version candidate à la livraison et nécessite une validation modèle (ml_validation) plus stricte qu'une simple modification en cours sur feature/*.

Pourquoi faut-il réintégrer les éventuelles corrections de release dans develop ?
  Pour éviter de perdre les correctifs appliqués pendant la phase de release et garder develop synchronisé avec l'état réel du code livré.

Comment ajouter une approbation manuelle avant une livraison en production ?
  Dans GitHub (Settings → Environments), créez ou ouvrez l'environnement cible (ex. production ou staging), activez Required reviewers, puis associez cet environnement au job cd via la clé    environment
