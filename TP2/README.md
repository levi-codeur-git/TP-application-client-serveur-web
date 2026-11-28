# TP2 — Réponses aux questions

**Question 1 :**
La présentation regroupe le menu, les input() et les print(). La logique métier inclut SEUIL_VALIDATION = 10.0, le calcul de la moyenne pondérée, la décision (VALIDÉ / NON VALIDÉ), le tri et le comptage des admis. L'accès aux données couvre la connexion pymysql, les SELECT et Bytes_sent. Tout s'exécute sur le poste client (Windows ou VM Linux).

**Question 2 :**
L'étudiant voit en clair l'adresse du serveur MariaDB (port 3306), la base scolarite, l'identifiant, le mot de passe et la structure des tables via les requêtes SQL. En dehors du programme, il peut se connecter directement au SGBD pour lancer ses requêtes, lire d'autres notes, modifier des données selon ses droits ou contourner les règles en éditant le script.

**Question 3 :**
Il aurait fallu installer Python 3 et pymysql sur les 300 postes, déployer et configurer client_lourd.py, autoriser l'accès au port 3306 de VM1, puis répéter la mise à jour sur chaque machine à chaque évolution.

**Question 4 :**
Oui, en version 1.0, les deux architectures donnent les mêmes résultats (13,65/20 pour ESP260001 et 8 admis sur 12 sur la maquette). C'est indispensable pour isoler l'effet de l'architecture : toute différence observée ensuite vient bien de l'architecture et non d'un écart de calcul.

**Question 5 :**
Rien à installer sur le poste Windows : un navigateur suffit. Contrairement à la Q3 (installation sur 300 postes), tout se déploie côté serveur (VM2 pour le web et VM1 pour la base).

**Question 6 :**
La requête renvoie HTTP/1.1 200 OK avec un corps vide (Content-Length: 0). Apache exécute le script .php côté serveur sans renvoyer son code source ni d'affichage, et le mot de passe reste dans la connexion VM2–VM1 : le navigateur ne reçoit que du HTML.

**Question 7 :**
En 3-tiers, un seul compte MariaDB (app_scolarite limité au serveur d'application) suffit quel que soit le nombre d'utilisateurs. En 2-tiers, il faut soit un compte partagé ouvert aux postes clients (avec mot de passe présent sur chaque poste), soit un compte par poste/utilisateur (jusqu'à 300).

**Question 8 :**
Non, on ne voit ni requête SQL ni règle de calcul dans le source de la page. Le navigateur reçoit uniquement le HTML (et le style) déjà généré côté serveur avec les moyennes et décisions calculées.

**Question 9 :**
En 2-tiers, le poste en v1.0 valide ESP260011 (15,05/20, 7,00 < 8 ignoré) et affiche 8 admis sur 12, alors que le poste en v1.1 le met en NON VALIDÉ et affiche 7 admis sur 12. Pour une scolarité, cela créerait des relevés ou procès-verbaux contradictoires, des décisions fausses et des litiges.

**Question 10 :**
En 3-tiers, un seul fichier (inc/metier.php) sur une seule machine (VM2) a été modifié. Tous les utilisateurs en profitent immédiatement dès le rechargement des pages, sans toucher aux postes clients.

**Question 11 :**
En 2-tiers, la règle s'ajoute dans le code Python de client_lourd.py (fonction de validation utilisée pour le relevé et le classement) et doit être répercutée sur chaque poste. En 3-tiers, elle se place dans inc/metier.php côté serveur (par exemple en vérifiant aussi MIN(note) >= 8) en un seul point.

**Question 12 :**
Avec volume.sql (20 000 étudiants, 120 000 notes), le 2-tiers rapatrie toutes les notes brutes (~120 000 lignes / ~3 Mio) et calcule sur le client, tandis que le 3-tiers calcule côté serveur et n'envoie que la page HTML du classement. Sur 300 postes à 10 Mbit/s (~900 Mio / ~7,2 Gbit), un accès simultané saturerait le lien pendant environ 12 minutes, et sur mobile cela ferait exploser data et temps d'attente.

**Question 13 :**
Bytes_sent compte les octets envoyés par MariaDB au client sur la connexion. La différence avant/après requête est fiable car elle est mesurée par le serveur au niveau du protocole, et non estimée par le client.

**Question 14 :**
Quand ufw bloque le port 3306 sur VM1 hors de VM2, le 2-tiers échoue sur les postes clients tandis que le 3-tiers fonctionne toujours. On ne peut pas fermer ainsi l'accès en 2-tiers puisque chaque poste client doit se connecter directement au SGBD.

**Question 15 :**
D'abord, les identifiants BDD sont exposés sur le poste client en 2-tiers, alors qu'ils restent dans config.php sur le serveur en 3-tiers. Ensuite, la logique métier et les requêtes peuvent être contournées côté client en 2-tiers, alors que le 3-tiers garde le calcul sur le serveur et restreint l'accès à la base.

**Question 16 :**
Le 2-tiers reste acceptable quand il y a peu de postes, un réseau local fiable, des utilisateurs habilités, peu de volume et des règles stables (caisse, poste de saisie, administration BDD). Pour une scolarité universitaire, le 3-tiers s'impose : zéro installation client, règle identique et immédiate pour tous, volume réseau limité et base protégée derrière le serveur d'application.
