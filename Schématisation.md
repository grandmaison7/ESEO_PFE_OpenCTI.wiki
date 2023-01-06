Schématisation de l'infrastructure de Open CTI

![image](https://user-images.githubusercontent.com/62548038/191680102-ad859295-4bee-4964-b817-42e5b653932c.png)

### GraphQL 
GraphQL est un langage de requête pour les API qui permet aux clients de demander précisément les données dont ils ont besoin, et de recevoir uniquement ces données. Dans le projet Open CTI, GraphQL peut être utilisé pour fournir une interface pour les requêtes HTTP effectuées par l'interface utilisateur ou d'autres applications clientes.

### React 
React est un framework JavaScript utilisé pour développer des interfaces utilisateur interactives et dynamiques. Dans le projet Open CTI, React est utilisé pour développer l'interface utilisateur de l'application.

### Elasticsearch
Elasticsearch est un moteur de recherche en temps réel qui permet de stocker, rechercher et analyser des données à grande échelle. Dans Open CTI, cette solution va nous permettre de collecter, trier et analyser les logs de la solution.

### Redis 
Redis est un système de gestion de base de données en mémoire qui permet de stocker et de traiter rapidement de grandes quantités de données. Dans notre solution, Redis permet de stocker les évènements de l'API GraphQL.

### Minio 
Minio est une solution open source de stockage objet distribué qui permet de stocker et de récupérer des objets de données à grande échelle. Il peut être utilisé comme une alternative à d'autres services de stockage tels que Amazon S3 ou Google Cloud Storage. Cela correspond concrètement à la base de données de Open CTI. 

### RabbitMQ
RabbitMQ est un système de gestion de files d'attente de messages qui permet de transmettre des données de manière asynchrone entre les applications. Dans le projet Open CTI, RabbitMQ peut être utilisé pour gérer la transmission de données en temps réel entre les différentes couches de l'application, comme l'interface utilisateur et l'API, ou entre différents composants de l'application.


