### 1. Tableau de bord Eureka
Cette interface montre le serveur Eureka (Discovery Service) avec les instances des microservices (CLIENT-SERVICE, SERVICE-VOITURE) enregistrées et actives.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/9245f9be-112c-4639-b684-44a381a10830" />

### 2. Liste des Voitures
**Endpoint :** `http://localhost:8082/api/cars`
Cet écran affiche la réponse JSON contenant la liste complète des voitures gérées par le Service Voiture.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/10a4e5a0-e751-4863-9a88-1f6d04fdfddf" />

### 3. Voitures par Client
**Endpoint :** `http://localhost:8082/api/cars/byClient/1`
Cet endpoint permet de filtrer et d'afficher uniquement les voitures associées au client ayant l'ID 1.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/1daeb31b-56f5-48d1-9e80-11c2b2d60ec1" />

### 4. Récupération Client depuis Service Voiture (Feign Client)
**Endpoint :** `http://localhost:8082/api/test/client/3`
Démonstration de la communication inter-service : le Service Voiture utilise un Client Feign pour récupérer les informations du Client ID 3 depuis le Service Client.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/8d5db0bf-3600-4316-865e-2695fb2e81c3" />

### 5. Liste des Clients
**Endpoint :** `http://localhost:8081/api/client`
Affiche la liste de tous les clients enregistrés dans la base de données du Service Client.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/01287090-4184-4fd3-80c1-86cd3b04edcb" />

### 6. Détails d'un Client
**Endpoint :** `http://localhost:8081/api/client/2`
Récupère les informations spécifiques du client portant l'identifiant 2.
<img width="631" height="313" alt="image" src="https://github.com/user-attachments/assets/99e08bd8-fada-4570-b80b-9ddb5c5dd654" />
