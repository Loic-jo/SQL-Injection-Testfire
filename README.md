Exercice d’injection SQL sur demo.testfire.net
Ce projet documente une expérience d’injection SQL réalisée sur le site de démonstration demo.testfire.net, dans un objectif pédagogique. Cette documentation vise à expliquer et illustrer les principales méthodes d’injection SQL pour que tu puisses comprendre, détecter et expliquer cette vulnérabilité critique.

Introduction à l’injection SQL
L’injection SQL est une technique d’attaque consistant à insérer du code SQL malveillant dans des champs d’un formulaire (comme une page de connexion) pour manipuler la base de données en contournant la sécurité normale. Cela permet souvent d’accéder à des données confidentielles ou de prendre le contrôle sur le système.

Méthodes majeures d’injection SQL
1. Injection SQL classique (ou « tautologie »)
Principe : L’attaquant injecte une condition toujours vraie dans la requête SQL, par exemple ' OR '1'='1'.

Effet : Le serveur accepte la requête car la condition 1=1 est toujours vraie, contournant ainsi la vérification du mot de passe.

Exemple :
Requête normale :

sql
SELECT * FROM users WHERE username='admin' AND password='secret';
Avec injection :

sql
SELECT * FROM users WHERE username='' OR '1'='1' -- ' AND password='';
Ici, -- transforme le reste de la requête en commentaire, donc la vérification du mot de passe est ignorée.

2. Injection SQL par union (Union-based SQLi)
Principe : Utilise l’opérateur SQL UNION pour combiner le résultat d’une requête légitime avec une autre requête malveillante.

Effet : Permet de récupérer des données supplémentaires provenant d’autres tables de la base, comme des mots de passe ou des informations personnelles.

Exemple :

sql
SELECT name, email FROM users WHERE username='admin' UNION SELECT credit_card, expiry FROM payments;
3. Injection SQL « aveugle » (Blind SQL Injection)
Principe : Utilisée quand le site ne retourne pas directement les résultats des requêtes injectées. L’attaquant récolte les informations grâce aux comportements du site (retour vrai/faux, délai de réponse).

Types :

Booléenne : L’attaquant pose des questions vraies ou fausses et observe la réponse.

Basée sur le temps : L’attaquant injecte des délais (ex : WAITFOR DELAY '00:00:05') pour déduire les informations par le temps de réponse.

4. Injection basée sur les erreurs (Error-based SQLi)
Principe : Exploite les messages d’erreur SQL du serveur pour obtenir des informations sur la structure de la base de données.

Effet : Apprend des détails techniques précieux qui facilitent des attaques plus complexes.

Exemple : En injectant une syntaxe incorrecte volontairement et en observant le message d’erreur, l’attaquant peut extraire des noms de tables ou de colonnes.

5. Injection via commentaires (SQL comment injection)
Principe : Utiliser les commentaires SQL (-- ou #) pour ignorer la partie restante de la requête, souvent la vérification du mot de passe.

Exemple :

Username : admin' --

Password : (laisser vide)

La requête devient :

sql
SELECT * FROM users WHERE username='admin' -- ' AND password='';
Le mot de passe n’est plus vérifié.

Recommandations et bonnes pratiques
Ne teste ces méthodes que sur des environnements autorisés et pédagogiques comme demo.testfire.net.

Comprends chaque injection en analysant la requête SQL générée côté serveur.

Documente chaque test : chaîne injectée, réponse obtenue, comportement du site.

Préfère un langage clair, des exemples concrets et des captures d’écran pour illustrer.

