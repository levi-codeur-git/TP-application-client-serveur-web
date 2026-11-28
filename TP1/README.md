# TP1 — Réponses aux questions

**Question 1 :** La base scolarite contient 6 étudiants, 4 EC et 6 notes. Tables : filiere (code PK, libelle), etudiant (matricule PK, nom, prenom, filiere FK), ec (code PK, intitule, filiere FK), note (id PK, matricule FK, ec FK, valeur).

**Question 2 :** Non, ce ne sont pas le même programme. mariadbd est le serveur en arrière-plan. mariadb est le client en ligne de commande. ps -ef | grep -i mariadb montre les deux processus distincts.

**Question 3 :** L'erreur 10061 indique que la connexion TCP a été refusée. La machine était joignable. MariaDB tournait, mais écoutait seulement en local sur 127.0.0.1.

**Question 4 :** 127.0.0.1 accepte uniquement les connexions locales. 0.0.0.0 accepte les connexions entrantes sur toutes les interfaces IPv4. Ubuntu choisit 127.0.0.1 par défaut pour la sécurité.

**Question 5 :** USER() donne le compte et l'hôte demandés par le client. CURRENT_USER() donne le compte et l'hôte réellement authentifiés et retenus par le serveur.

**Question 6 :** Un compte root autorisé sur un hôte distant permettrait une connexion à distance. Par défaut, root est bloqué à distance. C'est une bonne chose pour limiter les attaques et la compromission du serveur.

**Question 7 :** Chaque client a son adresse IP et un port source éphémère. Le port de destination est 3306. Le système choisit un port source différent pour distinguer chaque connexion TCP.

**Question 8 :** Les actions interdites renvoient une erreur de permission refusée. Les droits sont stockés dans la base mysql du serveur. Le serveur vérifie les droits, pas le client, ce qui empêche de contourner les règles côté client.

**Question 9 :** Oui, le client Windows voit la modification tout de suite. Les données sont centralisées sur un seul serveur. Toutes les lectures et écritures passent par la même base.

**Question 10 :** Les lignes avec > montrent la requête du client (méthode, chemin, version HTTP, puis en-têtes). Les lignes avec < montrent la réponse du serveur (version HTTP, code statut, puis en-têtes).

**Question 11 :** Apache enregistre l'IP du client, la date et l'heure, la requête HTTP, le code statut, la taille envoyée et le User-Agent.

**Question 12 :** Le système utilise le couple adresse IP, port et protocole TCP pour diriger le segment vers le bon service. Le client a besoin de l'IP pour joindre la machine et du port pour cibler le bon programme.

**Question 13 :** MariaDB garde la connexion ouverte : gain de temps sur l'authentification, mais consommation de ressources même inactif. HTTP fait des requêtes indépendantes : libération rapide des ressources, mais plus d'en-têtes répétés. Un site garde la session grâce à un identifiant (cookie ou jeton).

**Question 14 :** Chaque client reçoit une erreur de connexion refusée ou impossible. Tous les clients dépendants sont touchés. On appelle cela un point unique de défaillance (SPOF).

**Question 15 :** Dans la capture sur le port 3306, on voit l'utilisateur, la requête SQL et les données renvoyées. Le mot de passe n'apparaît pas en clair brut, mais le trafic reste en clair. Il faut activer TLS/SSL ou utiliser un tunnel SSH ou VPN.

**Question 16 :** Le modèle client-serveur repose sur un serveur central qui attend des requêtes, gère les données et contrôle l'accès, et des clients qui initient les échanges sans communiquer entre eux. Avantages : cohérence des données et contrôle centralisé des droits. Inconvénients : point unique de défaillance et trafic en clair sans chiffrement.
