<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guide d'Intégration</h1>
<h2>RBER Connect avec Moodle via OpenID Connect</h2>
<p><strong>Version :</strong> 1.0<br>
<strong>Date :</strong> Octobre 2025<br>
<strong>Public cible :</strong> Administrateurs Moodle, Administrateurs Système<br>
<strong>Niveau :</strong> Intermédiaire<br>
<strong>Durée d'installation :</strong> 2-3 heures</p>
<hr>
<h2>Sommaire</h2>
<ol>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#1-vue-densemble">Vue d'ensemble</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#2-pr%C3%A9requis">Prérequis</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#3-architecture-de-lint%C3%A9gration">Architecture de l'intégration</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#4-configuration-keycloak-c%C3%B4t%C3%A9-rber">Configuration Keycloak (RBER)</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#5-configuration-moodle-c%C3%B4t%C3%A9-universit%C3%A9">Configuration Moodle (Université)</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#6-tests-et-validation">Tests et validation</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#7-r%C3%A9solution-des-probl%C3%A8mes">Résolution des problèmes</a></li>
<li><a href="https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#8-annexes">Annexes</a></li>
</ol>
<hr>
<h2>1. Vue d'ensemble</h2>
<h3>1.1 Qu'est-ce que RBER Connect ?</h3>
<p>RBER Connect (connect.rber.bj) est la plateforme centralisée de gestion des identités et des accès pour l'enseignement supérieur au Bénin. Basée sur Keycloak, elle permet aux universités béninoises de bénéficier d'une authentification unique (SSO) pour toutes leurs applications académiques.</p>
<h3>1.2 Pourquoi intégrer Moodle avec RBER Connect ?</h3>
<p>L'intégration apporte plusieurs avantages concrets à votre université :</p>
<p><strong>Pour les utilisateurs :</strong></p>
<ul>
<li>Un seul compte pour accéder à Moodle et aux autres services universitaires</li>
<li>Plus besoin de retenir plusieurs mots de passe</li>
<li>Connexion simplifiée en un clic</li>
</ul>
<p><strong>Pour l'université :</strong></p>
<ul>
<li>Gestion centralisée des comptes (création, modification, désactivation)</li>
<li>Sécurité renforcée (MFA, politiques de mots de passe centralisées)</li>
<li>Réduction des coûts de support (moins de réinitialisations de mot de passe)</li>
<li>Conformité facilitée (audit centralisé des connexions)</li>
</ul>
<p><strong>Pour les administrateurs :</strong></p>
<ul>
<li>Pas de base utilisateurs à maintenir dans Moodle</li>
<li>Synchronisation automatique des informations (nom, prénom, email)</li>
<li>Moins de tâches administratives répétitives</li>
</ul>
<h3>1.3 Comment ça marche ?</h3>
<p>Le processus d'authentification se déroule en quelques étapes simples. Quand un étudiant visite votre plateforme Moodle et clique sur "Se connecter avec RBER Connect", il est automatiquement redirigé vers la page de connexion de RBER Connect. Là, il s'authentifie avec ses identifiants universitaires. Une fois l'authentification réussie, RBER Connect génère un token sécurisé contenant ses informations et le renvoie vers Moodle. Moodle valide ce token, crée ou met à jour le compte de l'utilisateur, puis ouvre sa session automatiquement.</p>
<p>Tout ce processus ne prend que quelques secondes et est totalement transparent pour l'utilisateur.</p>
<hr>
<h2>2. Prérequis</h2>
<h3>2.1 Côté RBER</h3>
<p>Avant de commencer, assurez-vous d'avoir :</p>
<p>✅ Accès à l'interface d'administration de RBER Connect (fourni par l'équipe RBER)<br>
✅ Nom de votre université (ex: UAC, UNSTIM, UP, UNA)<br>
✅ Votre realm Keycloak déjà créé (ex: <code>uac</code> pour l'Université d'Abomey-Calavi)</p>
<p>Si vous n'avez pas encore de realm, contactez support@rber.bj pour demander la création.</p>
<h3>2.2 Côté Moodle</h3>
<p>Vérifiez que votre installation Moodle respecte ces exigences :</p>
<p><strong>Technique :</strong></p>
<ul>
<li>Moodle version 3.8 ou supérieure (recommandé : 4.x)</li>
<li>HTTPS obligatoire avec certificat valide</li>
<li>PHP 7.4+ (recommandé : 8.1+)</li>
<li>Extensions PHP : curl, openssl, json</li>
</ul>
<p><strong>Accès :</strong></p>
<ul>
<li>Compte administrateur Moodle</li>
<li>Accès SSH au serveur (pour certaines configurations avancées)</li>
<li>URL publique de votre Moodle (ex: https://moodle.uac.bj)</li>
</ul>
<p><strong>Si vous n'avez pas de certificat SSL :</strong></p>
<p>Vous pouvez en obtenir un gratuitement avec Let's Encrypt :</p>
<pre><code class="language-bash">sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d moodle.votre-universite.bj
</code></pre>
<h3>2.3 Informations à collecter</h3>
<p>Avant de commencer la configuration, notez ces informations :</p>
<pre><code>Université : _______________________
Realm Keycloak : _______________________
URL Moodle : https://_______________________
Email admin Moodle : _______________________
Email contact technique : _______________________
</code></pre>
<hr>
<h2>3. Architecture de l'intégration</h2>
<h3>3.1 Schéma global</h3>
<p>Voici comment les différents composants interagissent :</p>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                    Flux d'authentification                  │
└─────────────────────────────────────────────────────────────┘

Étudiant            Moodle            RBER Connect        LDAP
                                       (Keycloak)      (UNSTIM)
   │                  │                    │                │
   │ 1. Visite Moodle │                    │                │
   ├─────────────────►│                    │                │
   │                  │                    │                │
   │ 2. Clic "Se connecter avec RBER"     │                │
   │◄─────────────────┤                    │                │
   │                  │                    │                │
   │ 3. Redirection vers RBER Connect     │                │
   ├──────────────────────────────────────►│                │
   │                  │                    │                │
   │ 4. Saisie identifiants UNSTIM        │                │
   ├──────────────────────────────────────►│                │
   │                  │                    │                │
   │                  │         5. Validation LDAP          │
   │                  │                    ├────────────────►
   │                  │                    │                │
   │                  │         6. Confirmation             │
   │                  │                    │◄────────────────
   │                  │                    │                │
   │ 7. Token JWT + Redirection vers Moodle                │
   │◄─────────────────┼────────────────────┤                │
   │                  │                    │                │
   │ 8. Présente le token                  │                │
   ├─────────────────►│                    │                │
   │                  │                    │                │
   │                  │ 9. Valide token    │                │
   │                  ├────────────────────►│                │
   │                  │                    │                │
   │                  │ 10. Confirmation   │                │
   │                  │◄────────────────────┤                │
   │                  │                    │                │
   │ 11. Session créée - Accès à Moodle   │                │
   │◄─────────────────┤                    │                │
</code></pre>
<h3>3.2 Protocole utilisé : OpenID Connect (OIDC)</h3>
<p>Cette intégration utilise OpenID Connect, un protocole moderne et sécurisé qui repose sur OAuth 2.0. C'est le standard recommandé pour les nouvelles intégrations car il offre plusieurs avantages par rapport aux anciennes méthodes comme SAML :</p>
<ul>
<li>Format JSON léger et facile à manipuler</li>
<li>Découverte automatique des endpoints</li>
<li>Support natif dans Moodle sans plugin additionnel</li>
<li>Large adoption dans l'industrie</li>
</ul>
<h3>3.3 Sécurité</h3>
<p>L'intégration respecte les meilleures pratiques de sécurité :</p>
<ul>
<li><strong>HTTPS obligatoire</strong> sur tous les échanges</li>
<li><strong>Authorization Code Flow</strong> (le plus sécurisé pour applications web)</li>
<li><strong>Client Secret</strong> pour authentifier Moodle auprès de Keycloak</li>
<li><strong>Validation des tokens</strong> (signature, expiration, audience)</li>
<li><strong>Mots de passe jamais stockés dans Moodle</strong> (seulement dans LDAP)</li>
</ul>
<hr>
<h2>4. Configuration Keycloak (Côté RBER)</h2>
<p>Cette section est généralement réalisée par l'équipe RBER, mais nous la documentons pour compréhension et référence.</p>
<h3>4.1 Création du Client Moodle</h3>
<p>Un "client" dans Keycloak représente votre application Moodle qui va consommer l'authentification.</p>
<p><strong>Navigation :</strong> Keycloak Admin Console → Realm <code>[votre-universite]</code> → Clients → Create client</p>
<p><strong>Étape 1 - Informations générales :</strong></p>
<pre><code class="language-yaml">Client type: OpenID Connect
Client ID: moodle-unstim
  (Format: moodle-[nom-universite])
  Exemples: moodle-unstim, moodle-uac, moodle-up, moodle-una
Name: Moodle - UNSTIM
Description: Plateforme LMS Moodle de l'UNSTIM
</code></pre>
<p>Cliquez sur <strong>Next</strong>.</p>
<p><strong>Étape 2 - Paramètres de capacité :</strong></p>
<pre><code class="language-yaml">Client authentication: ON
Authorization: OFF
Standard flow: ON
Direct access grants: OFF
Implicit flow: OFF
Service accounts roles: OFF
</code></pre>
<p>Cliquez sur <strong>Next</strong>.</p>
<p><strong>Étape 3 - Configuration des URLs :</strong></p>
<p>Cette partie est cruciale. Remplacez <code>elearning.unstim.bj</code> par votre vraie URL Moodle.</p>
<pre><code class="language-yaml">Root URL: https://elearning.unstim.bj
Home URL: https://elearning.unstim.bj

Valid redirect URIs:
  https://elearning.unstim.bj/admin/oauth2callback.php
  https://elearning.unstim.bj/admin/oauth2callback.php/*

Valid post logout redirect URIs:
  https://elearning.unstim.bj
  +

Web origins:
  https://elearning.unstim.bj
  +
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<h3>4.2 Récupération du Client Secret</h3>
<p>Après la création, vous êtes automatiquement redirigé vers la page du client.</p>
<p><strong>Navigation :</strong> Onglet <strong>Credentials</strong></p>
<p>Vous verrez le Client Secret affiché. <strong>C'est votre "mot de passe" que Moodle utilisera pour s'authentifier auprès de RBER Connect.</strong></p>
<pre><code>Client secret: 8xK9mP2qR7tY3nV6wE4bC1dF5gH8jL0m
              ↑
              Copiez cette valeur précieusement
</code></pre>
<p>⚠️ <strong>IMPORTANT :</strong></p>
<ul>
<li>Sauvegardez ce secret dans un endroit sûr (gestionnaire de mots de passe)</li>
<li>Ne le partagez jamais publiquement</li>
<li>Ne le committez jamais dans Git</li>
<li>Il ne sera plus visible en clair après avoir quitté cette page</li>
</ul>
<h3>4.3 Configuration des Mappers</h3>
<p>Les mappers définissent quelles informations utilisateur sont envoyées à Moodle dans le token.</p>
<p><strong>Navigation :</strong> Client <code>moodle-[université]</code> → Client scopes → <code>moodle-[université]-dedicated</code> → Mappers → Add mapper → By configuration</p>
<p><strong>Mapper 1 : Prénom</strong></p>
<pre><code class="language-yaml">Name: firstname
Mapper Type: User Property
Property: firstName
Token Claim Name: given_name
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<p><strong>Mapper 2 : Nom de famille</strong></p>
<pre><code class="language-yaml">Name: lastname
Mapper Type: User Property
Property: lastName
Token Claim Name: family_name
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<p><strong>Mapper 3 : Email</strong></p>
<pre><code class="language-yaml">Name: email
Mapper Type: User Property
Property: email
Token Claim Name: email
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<p><strong>Mapper 4 : Nom complet</strong></p>
<pre><code class="language-yaml">Name: full-name
Mapper Type: User's full name
Token Claim Name: name
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<p><strong>Mapper 5 : Username</strong></p>
<pre><code class="language-yaml">Name: username
Mapper Type: User Property
Property: username
Token Claim Name: preferred_username
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
</code></pre>
<p>Cliquez sur <strong>Save</strong>.</p>
<h3>4.4 Création des Rôles Keycloak (pour mapping Moodle)</h3>
<p>Si vous voulez que les rôles LDAP/Keycloak soient automatiquement reflétés dans Moodle, créez ces rôles.</p>
<p><strong>Navigation :</strong> Realm <code>[votre-universite]</code> → Realm roles → Create role</p>
<p>Créez les rôles suivants :</p>

Nom du rôle Keycloak | Description | Correspondance Moodle
-- | -- | --
moodle-student | Étudiant | Student
moodle-teacher | Enseignant non-éditeur | Non-editing teacher
moodle-editingteacher | Enseignant éditeur | Teacher
moodle-manager | Gestionnaire | Manager
moodle-admin | Administrateur | Site Administrator


<p><strong>⚠️ Point important sur le username :</strong></p>
<p>Le champ <code>username</code> dans Moodle doit être unique et permanent. Nous recommandons d'utiliser <code>sub</code> (Subject ID) qui est un UUID permanent généré par Keycloak.</p>
<p><strong>Alternative :</strong> Vous pouvez utiliser <code>preferred_username</code> si vous êtes certain que les usernames ne changeront jamais dans votre LDAP, mais c'est moins robuste.</p>
<p><strong>❌ Ne pas utiliser :</strong> <code>email</code> comme username (l'email peut changer).</p>
<p>Cliquez sur <strong>"Enregistrer les modifications"</strong>.</p>
<h3>5.4 Configuration des Paramètres OAuth 2</h3>
<p>Maintenant, configurons le comportement global de l'authentification OAuth 2 dans Moodle.</p>
<p><strong>Navigation :</strong> Administration du site → Plugins → Authentification → OAuth 2</p>
<p><strong>Paramètres recommandés :</strong></p>
<pre><code class="language-yaml"># Création automatique de comptes
Créer les utilisateurs si nécessaire: OUI
Créer ou mettre à jour des utilisateurs lors de la connexion: OUI

# Mise à jour des données
Mapper les données lors de la connexion: OUI
Mapper les données lors de la création: OUI
Mise à jour des informations externes: Mise à jour si nécessaire

# Confirmation email
Confirmer les nouveaux comptes: NON
  (car l'email est déjà vérifié dans RBER Connect)

# Redirection après déconnexion
URL de redirection après déconnexion:
  https://connect.rber.bj/realms/[votre-realm]/protocol/openid-connect/logout

# Sécurité (pour production)
Empêcher la création de comptes manuels: OUI
  (active cette option une fois que l'intégration est validée)
</code></pre>
<p>Cliquez sur <strong>"Enregistrer les modifications"</strong>.</p>
<h3>5.5 Personnalisation de la Page de Connexion (Optionnel)</h3>
<p>Pour améliorer l'expérience utilisateur, vous pouvez personnaliser l'apparence du bouton de connexion RBER.</p>
<p><strong>Navigation :</strong> Administration du site → Apparence → Thèmes → [Votre thème] → Paramètres</p>
<p><strong>Ajouter du CSS personnalisé :</strong></p>
<pre><code class="language-css">/* Mettre en avant le bouton OAuth RBER */
.oauth2-login-button {
    background: linear-gradient(135deg, #0066cc 0%, #004499 100%);
    color: white;
    padding: 15px 40px;
    border-radius: 8px;
    font-size: 18px;
    font-weight: 600;
    box-shadow: 0 4px 12px rgba(0, 102, 204, 0.3);
    transition: all 0.3s ease;
    margin: 20px 0;
}

.oauth2-login-button:hover {
    background: linear-gradient(135deg, #004499 0%, #002255 100%);
    box-shadow: 0 6px 20px rgba(0, 102, 204, 0.5);
    transform: translateY(-2px);
}

/* Optionnel : masquer le formulaire de connexion manuel */
/* Activez ceci seulement après validation de l'intégration */
/*
#page-login-index .login-form {
    display: none;
}
*/
</code></pre>
<p><strong>Ajouter un message d'accueil :</strong></p>
<p>Vous pouvez aussi ajouter un message informatif au-dessus du bouton de connexion pour guider les utilisateurs.</p>
<h3>5.6 Configuration Avancée : Mapping des Rôles (Optionnel)</h3>
<p>Par défaut, Moodle OAuth 2 ne mappe pas automatiquement les rôles depuis les tokens JWT. Si vous avez besoin que les rôles Keycloak soient automatiquement reflétés dans Moodle, vous avez deux options :</p>
<p><strong>Option A : Plugin auth_oidc de Microsoft (Recommandé)</strong></p>
<p>Ce plugin offre plus de fonctionnalités que le OAuth 2 natif, notamment le mapping automatique des rôles.</p>
<p>Installation via l'interface :</p>
<ol>
<li>Administration → Plugins → Installer des plugins</li>
<li>Rechercher "OpenID Connect"</li>
<li>Installer le plugin auth_oidc</li>
<li>Configurer le mapping de rôles dans les paramètres du plugin</li>
</ol>
<p><strong>Option B : Script PHP personnalisé</strong></p>
<p>Si vous ne pouvez pas installer de plugin supplémentaire, vous pouvez créer un script qui écoute l'événement de connexion et assigne les rôles. Cette solution nécessite des compétences en développement PHP et Moodle.</p>
<p>Pour la plupart des universités, l'option A suffit largement.</p>
<hr>
<h2>6. Tests et Validation</h2>
<p>Une fois la configuration terminée, il est temps de tout tester méthodiquement.</p>
<h3>6.1 Test de Connexion Basique</h3>
<p><strong>Étape 1 :</strong> Ouvrez un navigateur en mode navigation privée<br>
(Important pour éviter les caches de session)</p>
<p><strong>Étape 2 :</strong> Accédez à votre Moodle</p>
<pre><code>https://elearning.unstim.bj
</code></pre>
<p><strong>Étape 3 :</strong> Vérifiez la présence du bouton de connexion<br>
Vous devriez voir un bouton "Se connecter avec RBER Connect" ou le texte personnalisé que vous avez configuré.</p>
<p><strong>Étape 4 :</strong> Cliquez sur le bouton<br>
Vous devriez être automatiquement redirigé vers la page de connexion RBER Connect (connect.rber.bj).</p>
<p><strong>Étape 5 :</strong> Authentifiez-vous<br>
Utilisez un compte de test universitaire. Si c'est la première fois que ce compte se connecte et que le mot de passe est temporaire, RBER Connect demandera de le changer.</p>
<p><strong>Étape 6 :</strong> Retour automatique sur Moodle<br>
Après authentification réussie, vous devriez être automatiquement ramené sur Moodle et votre session doit être ouverte.</p>
<p><strong>✅ Si tout fonctionne :</strong> Félicitations, l'intégration de base est opérationnelle !</p>
<p><strong>❌ Si vous rencontrez une erreur :</strong> Consultez la section 7 "Résolution des problèmes".</p>
<h3>6.2 Vérification des Données Utilisateur</h3>
<p>Une fois connecté, vérifiez que les informations de l'utilisateur ont été correctement synchronisées.</p>
<p><strong>Navigation :</strong> Administration du site → Utilisateurs → Parcourir la liste des utilisateurs</p>
<p>Recherchez l'utilisateur qui vient de se connecter et cliquez sur son nom.</p>
<p><strong>Vérifiez :</strong></p>
<ul>
<li>✅ Nom et prénom corrects</li>
<li>✅ Email correct</li>
<li>✅ Méthode d'authentification = "OAuth 2 (RBER Connect)"</li>
<li>✅ Aucun mot de passe stocké localement</li>
</ul>
<h3>6.3 Test du Logout (Déconnexion)</h3>
<p>La déconnexion doit fermer la session dans Moodle ET dans RBER Connect.</p>
<p><strong>Étape 1 :</strong> Dans Moodle, cliquez sur "Déconnexion"</p>
<p><strong>Étape 2 :</strong> Vous devriez être redirigé vers la page de déconnexion de RBER Connect avec un message de confirmation</p>
<p><strong>Étape 3 :</strong> Retournez sur Moodle</p>
<p><strong>Étape 4 :</strong> Vérifiez que la session est bien fermée (page de connexion affichée)</p>
<p><strong>Étape 5 :</strong> Cliquez à nouveau sur "Se connecter avec RBER Connect"</p>
<p>Si la session RBER Connect est toujours active dans votre navigateur, vous serez reconnecté automatiquement sans devoir ressaisir vos identifiants. Sinon, la page de connexion RBER Connect apparaîtra.</p>
<h3>6.4 Test avec Différents Profils</h3>
<p>Pour une validation complète, testez avec plusieurs types de comptes :</p>
<ul>
<li>✅ Un étudiant</li>
<li>✅ Un enseignant</li>
<li>✅ Un administrateur</li>
<li>✅ Un compte nouvellement créé dans LDAP</li>
<li>✅ Un compte dont les informations ont récemment changé dans LDAP</li>
</ul>
<h3>6.5 Checklist de Validation</h3>
<p>Avant de passer en production, assurez-vous que tous ces points sont validés :</p>
<pre><code class="language-yaml">Configuration:
  ✅ Client Keycloak créé avec les bonnes URLs
  ✅ Client Secret sauvegardé de manière sécurisée
  ✅ Mappers configurés dans Keycloak
  ✅ Service OAuth 2 créé dans Moodle
  ✅ Mappage des champs utilisateur configuré
  ✅ HTTPS actif sur Moodle avec certificat valide

Tests fonctionnels:
  ✅ Connexion réussie avec un compte étudiant
  ✅ Connexion réussie avec un compte enseignant
  ✅ Données utilisateur correctement synchronisées
  ✅ Déconnexion fonctionnelle (SSO logout)
  ✅ Reconnexion automatique si session RBER active
  ✅ Pas de possibilité de créer un compte local (si activé)

Sécurité:
  ✅ Pas de mots de passe stockés dans Moodle
  ✅ Tokens JWT validés correctement
  ✅ Redirections uniquement vers URLs autorisées
  ✅ Logs d'authentification activés

Documentation:
  * Guide utilisateur préparé
  * Support informé de la nouvelle méthode de connexion
  * Plan de rollback préparé en cas de problème
</code></pre>
<hr>
<h2>7. Résolution des Problèmes</h2>
<p>Voici les problèmes les plus fréquents et leurs solutions.</p>
<h3>7.1 Erreur : "Invalid redirect_uri"</h3>
<p><strong>Symptômes :</strong>
Après avoir cliqué sur "Se connecter avec RBER Connect", vous voyez un message d'erreur Keycloak : "Invalid parameter: redirect_uri"</p>
<p><strong>Causes :</strong></p>
<ul>
<li>L'URL de callback de Moodle n'est pas correctement enregistrée dans Keycloak</li>
<li>Différence entre HTTP et HTTPS</li>
<li>Slash de fin manquant ou en trop</li>
</ul>
<p><strong>Solutions :</strong></p>
<ol>
<li>
<p>Vérifiez la configuration Keycloak (côté RBER) :</p>
<pre><code>Valid redirect URIs doit contenir EXACTEMENT:
https://elearning.unstim.bj/admin/oauth2callback.php
https://elearning.unstim.bj/admin/oauth2callback.php/*
</code></pre>
</li>
<li>
<p>Assurez-vous que votre Moodle est accessible en HTTPS :</p>
<pre><code class="language-bash">curl -I https://elearning.unstim.bj
# Doit retourner 200 OK, pas d'erreur SSL
</code></pre>
</li>
<li>
<p>Vérifiez le fichier config.php de Moodle :</p>
<pre><code class="language-php">$CFG-&gt;wwwroot = 'https://elearning.unstim.bj';
// Pas de slash à la fin !
</code></pre>
</li>
</ol>
<h3>7.2 Utilisateurs Non Créés Automatiquement</h3>
<p><strong>Symptômes :</strong>
La connexion semble réussir sur RBER Connect, mais ensuite vous voyez une erreur "Votre compte n'existe pas" dans Moodle.</p>
<p><strong>Solutions :</strong></p>
<ol>
<li>
<p>Vérifiez que la création automatique est activée :</p>
<pre><code>Administration → Plugins → Authentification → OAuth 2
"Créer les utilisateurs si nécessaire" = OUI
</code></pre>
</li>
<li>
<p>Consultez les logs Moodle pour voir les détails de l'erreur :</p>
<pre><code>Administration → Serveur → Logs
Filtrer par : auth_oauth2
</code></pre>
</li>
<li>
<p>Vérifiez les permissions PHP :</p>
<pre><code class="language-bash">sudo chown -R www-data:www-data /var/www/moodle
</code></pre>
</li>
</ol>
<h3>7.3 Champs Utilisateur Vides</h3>
<p><strong>Symptômes :</strong>
L'utilisateur est créé mais son prénom, nom ou email sont vides dans Moodle.</p>
<p><strong>Solutions :</strong></p>
<ol>
<li>
<p>Vérifiez les mappers dans Keycloak :</p>
<pre><code>Client → Client scopes → moodle-xxx-dedicated → Mappers

Vérifiez que ces mappers existent:
- given_name → firstName
- family_name → lastName
- email → email

Et que "Add to userinfo" est activé pour chacun
</code></pre>
</li>
<li>
<p>Testez le endpoint userinfo manuellement :</p>
<pre><code class="language-bash"># Dans le navigateur, après authentification, récupérez le token
# Puis testez:
curl -H "Authorization: Bearer [TOKEN]" \
  https://connect.rber.bj/realms/[realm]/protocol/openid-connect/userinfo

# Vérifiez que le JSON contient given_name, family_name, email
</code></pre>
</li>
<li>
<p>Vérifiez le mappage dans Moodle :</p>
<pre><code>Administration → Serveur → OAuth 2 services
Modifier "RBER Connect"
Vérifier l'onglet "Mappage des données utilisateur"
</code></pre>
</li>
</ol>
<h3>7.4 Erreur SSL/HTTPS</h3>
<p><strong>Symptômes :</strong>
Message "OAuth 2 requires HTTPS" ou erreur de certificat.</p>
<p><strong>Solutions :</strong></p>
<ol>
<li>
<p>Installez un certificat SSL valide :</p>
<pre><code class="language-bash">sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d elearning.unstim.bj
</code></pre>
</li>
<li>
<p>Vérifiez la configuration Nginx :</p>
<pre><code class="language-nginx">server {
    listen 443 ssl http2;
    server_name elearning.unstim.bj;
    
    ssl_certificate /etc/letsencrypt/live/elearning.unstim.bj/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/elearning.unstim.bj/privkey.pem;
}
</code></pre>
</li>
<li>
<p>Forcez HTTPS dans Moodle :</p>
<pre><code class="language-php">// config.php
$CFG-&gt;wwwroot = 'https://elearning.unstim.bj';
$CFG-&gt;sslproxy = true; // Si derrière un reverse proxy
</code></pre>
</li>
</ol>
<h3>7.5 Session Expire Trop Vite</h3>
<p><strong>Symptômes :</strong>
Les utilisateurs sont déconnectés fréquemment, doivent se reconnecter souvent.</p>
<p><strong>Solutions :</strong></p>
<ol>
<li>
<p>Augmentez la durée des tokens côté Keycloak (demandez à l'équipe RBER) :</p>
<pre><code>Realm Settings → Tokens
SSO Session Idle: 2 heures
SSO Session Max: 12 heures
</code></pre>
</li>
<li>
<p>Synchronisez la durée de session Moodle :</p>
<pre><code>Administration → Sécurité → Politiques du site
Timeout de session: 7200 (2 heures en secondes)
</code></pre>
</li>
</ol>
<h3>7.6 Où Trouver les Logs ?</h3>
<p><strong>Logs Moodle :</strong></p>
<ul>
<li>Interface web : Administration → Rapports → Journaux</li>
<li>Fichier : <code>/var/www/moodle/error.log</code></li>
</ul>
<p><strong>Logs Keycloak (pour l'équipe RBER) :</strong></p>
<pre><code class="language-bash"># Si Keycloak en Docker
docker logs keycloak -f --tail 100

# Si installation standalone
tail -f /opt/keycloak/data/log/keycloak.log
</code></pre>
<p><strong>Logs Nginx (serveur web) :</strong></p>
<pre><code class="language-bash">tail -f /var/log/nginx/moodle.access.log
tail -f /var/log/nginx/moodle.error.log
</code></pre>
<h3>7.7 Test Manuel du Flow OAuth 2</h3>
<p>Si vous voulez comprendre exactement où le problème se situe, vous pouvez tester le flow OAuth 2 manuellement.</p>
<p><strong>Étape 1 : Authorization</strong>
Ouvrez cette URL dans votre navigateur (remplacez les valeurs) :</p>
<pre><code>https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth?client_id=moodle-unstim&amp;redirect_uri=https://elearning.unstim.bj/admin/oauth2callback.php&amp;response_type=code&amp;scope=openid%20profile%20email
</code></pre>
<p><strong>Étape 2 : Après login</strong>
Vous serez redirigé vers une URL contenant un <code>code</code> :</p>
<pre><code>https://elearning.unstim.bj/admin/oauth2callback.php?code=ABC123...
</code></pre>
<p><strong>Étape 3 : Échanger le code contre un token</strong></p>
<pre><code class="language-bash">curl -X POST \
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/token \
  -d "grant_type=authorization_code" \
  -d "code=ABC123..." \
  -d "redirect_uri=https://elearning.unstim.bj/admin/oauth2callback.php" \
  -d "client_id=moodle-unstim" \
  -d "client_secret=[SECRET]"
</code></pre>
<p>Vous devriez recevoir un JSON avec un <code>access_token</code>.</p>
<p><strong>Étape 4 : Tester le userinfo endpoint</strong></p>
<pre><code class="language-bash">curl -H "Authorization: Bearer [ACCESS_TOKEN]" \
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo
</code></pre>
<p>Vous devriez recevoir les informations utilisateur en JSON.</p>
<p>Si l'une de ces étapes échoue, vous savez où chercher le problème.</p>
<hr>
<h2>8. Annexes</h2>
<h3>8.1 Checklist de Déploiement Production</h3>
<p>Avant de mettre l'intégration en production pour tous les utilisateurs :</p>
<pre><code class="language-yaml">Préparation:
  * Tests validés sur environnement de préproduction
  * Documentation utilisateur finalisée
  * Support technique formé
  * Plan de communication préparé
  * Fenêtre de maintenance réservée

Sécurité:
  * HTTPS actif avec certificat valide
  * Client Secret stocké de manière sécurisée
  * Firewall configuré
  * Logs activés et monitored
  * Backup récent de la base Moodle

Communication:
  * Email d'annonce envoyé aux utilisateurs (J-7)
  * Bannière d'information sur Moodle
  * Guide utilisateur publié
  * FAQ préparée
  * Vidéo de démonstration (optionnel)

Rollback:
  * Procédure de rollback documentée
  * Backup complet avant déploiement
  * Méthode de connexion alternative maintenue (temporaire)
</code></pre>
<h3>8.2 Guide Utilisateur (Modèle)</h3>
<p>Voici un modèle de communication simple à envoyer à vos utilisateurs :</p>
<hr>
<p><strong>Objet : Nouvelle méthode de connexion Moodle - Plus simple et plus sécurisée</strong></p>
<p>Chers étudiants, chers enseignants,</p>
<p>À partir du [DATE], vous pourrez vous connecter à Moodle en utilisant votre compte universitaire unique via RBER Connect.</p>
<p><strong>Qu'est-ce qui change ?</strong></p>
<ul>
<li>Plus besoin de mot de passe séparé pour Moodle</li>
<li>Connexion en un seul clic avec vos identifiants universitaires</li>
<li>Même compte pour accéder à tous les services numériques de l'université</li>
</ul>
<p><strong>Comment se connecter ?</strong></p>
<ol>
<li>Allez sur https://elearning.unstim.bj</li>
<li>Cliquez sur "Se connecter avec RBER Connect"</li>
<li>Authentifiez-vous avec vos identifiants UNSTIM</li>
<li>C'est tout ! Vous êtes connecté automatiquement</li>
</ol>
<p><strong>Besoin d'aide ?</strong></p>
<ul>
<li>Consultez notre guide : [LIEN]</li>
<li>Contactez le support : support@unstim.bj</li>
</ul>
<hr>
<h3>8.3 URLs de Référence Complètes</h3>
<p>Pour votre documentation interne, voici toutes les URLs importantes :</p>
<pre><code class="language-yaml"># RBER Connect
Admin Console: https://connect.rber.bj/admin
Realm UNSTIM: https://connect.rber.bj/realms/unstim
OpenID Discovery: https://connect.rber.bj/realms/unstim/.well-known/openid-configuration

# Endpoints OIDC
Authorization: https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth
Token: https://connect.rber.bj/realms/unstim/protocol/openid-connect/token
UserInfo: https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo
Logout: https://connect.rber.bj/realms/unstim/protocol/openid-connect/logout
JWKS (validation): https://connect.rber.bj/realms/unstim/protocol/openid-connect/certs

# Votre Moodle
Site: https://elearning.unstim.bj
Callback OAuth: https://elearning.unstim.bj/admin/oauth2callback.php

# Autres universités (exemples)
UAC: https://elearning.uac.bj
UP: https://elearning.univ-parakou.bj
UNA: https://elearning.una.bj
</code></pre>
<h3>8.4 Contacts Support</h3>
<p><strong>Support RBER Connect :</strong></p>
<ul>
<li>Email : support@rber.bj</li>
<li>Documentation : https://docs.rber.bj</li>
<li>Hotline : +229 XX XX XX XX (Lun-Ven 8h-17h)</li>
</ul>
<p><strong>Support Moodle :</strong></p>
<ul>
<li>Documentation officielle : https://docs.moodle.org</li>
<li>Forums communauté : https://moodle.org/forums</li>
</ul>
<p><strong>Pour les urgences (24/7) :</strong></p>
<ul>
<li>Email : urgence@rber.bj</li>
</ul>
<h3>8.5 Exemple de Token JWT</h3>
<p>Voici à quoi ressemble un token JWT typique émis par RBER Connect (décodé) :</p>
<pre><code class="language-json">{
  "exp": 1729854323,
  "iat": 1729854023,
  "jti": "a1b2c3d4-e5f6-7890-ab12-cd3456ef7890",
  "iss": "https://connect.rber.bj/realms/unstim",
  "aud": "moodle-unstim",
  "sub": "12345678-90ab-cdef-1234-567890abcdef",
  "typ": "ID",
  "azp": "moodle-unstim",
  "email_verified": true,
  "name": "Jean Kouassi",
  "preferred_username": "jean.kouassi",
  "given_name": "Jean",
  "family_name": "Kouassi",
  "email": "jean.kouassi@unstim.bj"
}
</code></pre>
<p><strong>Explications des champs principaux :</strong></p>
<ul>
<li><code>iss</code> : Émetteur du token (RBER Connect)</li>
<li><code>aud</code> : Audience (votre client Moodle)</li>
<li><code>sub</code> : Identifiant unique permanent de l'utilisateur</li>
<li><code>exp</code> : Date d'expiration du token</li>
<li><code>email</code>, <code>given_name</code>, <code>family_name</code> : Informations utilisateur</li>
</ul>
<h3>8.6 Glossaire</h3>
<ul>
<li><strong>IdP (Identity Provider)</strong> : Système qui authentifie les utilisateurs (RBER Connect)</li>
<li><strong>SP (Service Provider)</strong> : Application qui consomme les identités (Moodle)</li>
<li><strong>SSO (Single Sign-On)</strong> : Authentification unique pour plusieurs services</li>
<li><strong>OIDC (OpenID Connect)</strong> : Protocole d'authentification moderne</li>
<li><strong>JWT (JSON Web Token)</strong> : Format de token d'identité</li>
<li><strong>Realm</strong> : Espace d'isolation dans Keycloak pour une université</li>
<li><strong>Client</strong> : Application enregistrée dans Keycloak (votre Moodle)</li>
<li><strong>Scope</strong> : Permission demandée par l'application (openid, profile, email)</li>
<li><strong>Claim</strong> : Attribut utilisateur dans un token (nom, email, etc.)</li>
<li><strong>Mapper</strong> : Règle de transformation des attributs dans Keycloak</li>
</ul>
<hr>
<p><strong>Document préparé par RBER - Réseau Béninois pour l'Éducation et la Recherche</strong><br>
<strong>Dernière mise à jour :</strong> Octobre 2025<br>
<strong>Version :</strong> 1.0</p>
<p><strong>Pour toute question ou assistance :</strong> support@rber.bj</p></body></html><!--EndFragment-->
</body>
</html># Guide d'Intégration
## RBER Connect avec Moodle via OpenID Connect

**Version :** 1.0  
**Date :** Octobre 2025  
**Public cible :** Administrateurs Moodle, Administrateurs Système  
**Niveau :** Intermédiaire  
**Durée d'installation :** 2-3 heures

---

## Sommaire

1. [[Vue d'ensemble](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#1-vue-densemble)](#1-vue-densemble)
2. [[Prérequis](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#2-pr%C3%A9requis)](#2-prérequis)
3. [[Architecture de l'intégration](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#3-architecture-de-lint%C3%A9gration)](#3-architecture-de-lintégration)
4. [[Configuration Keycloak (RBER)](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#4-configuration-keycloak-c%C3%B4t%C3%A9-rber)](#4-configuration-keycloak-côté-rber)
5. [[Configuration Moodle (Université)](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#5-configuration-moodle-c%C3%B4t%C3%A9-universit%C3%A9)](#5-configuration-moodle-côté-université)
6. [[Tests et validation](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#6-tests-et-validation)](#6-tests-et-validation)
7. [[Résolution des problèmes](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#7-r%C3%A9solution-des-probl%C3%A8mes)](#7-résolution-des-problèmes)
8. [[Annexes](https://claude.ai/chat/73c0f45c-44d0-432a-b57a-b9be651de11a#8-annexes)](#8-annexes)

---

## 1. Vue d'ensemble

### 1.1 Qu'est-ce que RBER Connect ?

RBER Connect (connect.rber.bj) est la plateforme centralisée de gestion des identités et des accès pour l'enseignement supérieur au Bénin. Basée sur Keycloak, elle permet aux universités béninoises de bénéficier d'une authentification unique (SSO) pour toutes leurs applications académiques.

### 1.2 Pourquoi intégrer Moodle avec RBER Connect ?

L'intégration apporte plusieurs avantages concrets à votre université :

**Pour les utilisateurs :**
- Un seul compte pour accéder à Moodle et aux autres services universitaires
- Plus besoin de retenir plusieurs mots de passe
- Connexion simplifiée en un clic

**Pour l'université :**
- Gestion centralisée des comptes (création, modification, désactivation)
- Sécurité renforcée (MFA, politiques de mots de passe centralisées)
- Réduction des coûts de support (moins de réinitialisations de mot de passe)
- Conformité facilitée (audit centralisé des connexions)

**Pour les administrateurs :**
- Pas de base utilisateurs à maintenir dans Moodle
- Synchronisation automatique des informations (nom, prénom, email)
- Moins de tâches administratives répétitives

### 1.3 Comment ça marche ?

Le processus d'authentification se déroule en quelques étapes simples. Quand un étudiant visite votre plateforme Moodle et clique sur "Se connecter avec RBER Connect", il est automatiquement redirigé vers la page de connexion de RBER Connect. Là, il s'authentifie avec ses identifiants universitaires. Une fois l'authentification réussie, RBER Connect génère un token sécurisé contenant ses informations et le renvoie vers Moodle. Moodle valide ce token, crée ou met à jour le compte de l'utilisateur, puis ouvre sa session automatiquement.

Tout ce processus ne prend que quelques secondes et est totalement transparent pour l'utilisateur.

---

## 2. Prérequis

### 2.1 Côté RBER

Avant de commencer, assurez-vous d'avoir :

* Accès à l'interface d'administration de RBER Connect (fourni par l'équipe RBER)  
* Nom de votre université (ex: UAC, UNSTIM, UP, UNA)  
* Votre realm Keycloak déjà créé (ex: `uac` pour l'Université d'Abomey-Calavi)

Si vous n'avez pas encore de realm, contactez support@rber.bj pour demander la création.

### 2.2 Côté Moodle

Vérifiez que votre installation Moodle respecte ces exigences :

**Technique :**
- Moodle version 3.8 ou supérieure (recommandé : 4.x)
- HTTPS obligatoire avec certificat valide
- PHP 7.4+ (recommandé : 8.1+)
- Extensions PHP : curl, openssl, json

**Accès :**
- Compte administrateur Moodle
- Accès SSH au serveur (pour certaines configurations avancées)
- URL publique de votre Moodle (ex: https://moodle.uac.bj)

**Si vous n'avez pas de certificat SSL :**

Vous pouvez en obtenir un gratuitement avec Let's Encrypt :

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d moodle.votre-universite.bj
```

### 2.3 Informations à collecter

Avant de commencer la configuration, notez ces informations :

```
Université : _______________________
Realm Keycloak : _______________________
URL Moodle : https://_______________________
Email admin Moodle : _______________________
Email contact technique : _______________________
```

---

## 3. Architecture de l'intégration

### 3.1 Schéma global

Voici comment les différents composants interagissent :

```
┌─────────────────────────────────────────────────────────────┐
│                    Flux d'authentification                  │
└─────────────────────────────────────────────────────────────┘

Étudiant            Moodle            RBER Connect        LDAP
                                       (Keycloak)      (UNSTIM)
   │                  │                    │                │
   │ 1. Visite Moodle │                    │                │
   ├─────────────────►│                    │                │
   │                  │                    │                │
   │ 2. Clic "Se connecter avec RBER"     │                │
   │◄─────────────────┤                    │                │
   │                  │                    │                │
   │ 3. Redirection vers RBER Connect     │                │
   ├──────────────────────────────────────►│                │
   │                  │                    │                │
   │ 4. Saisie identifiants UNSTIM        │                │
   ├──────────────────────────────────────►│                │
   │                  │                    │                │
   │                  │         5. Validation LDAP          │
   │                  │                    ├────────────────►
   │                  │                    │                │
   │                  │         6. Confirmation             │
   │                  │                    │◄────────────────
   │                  │                    │                │
   │ 7. Token JWT + Redirection vers Moodle                │
   │◄─────────────────┼────────────────────┤                │
   │                  │                    │                │
   │ 8. Présente le token                  │                │
   ├─────────────────►│                    │                │
   │                  │                    │                │
   │                  │ 9. Valide token    │                │
   │                  ├────────────────────►│                │
   │                  │                    │                │
   │                  │ 10. Confirmation   │                │
   │                  │◄────────────────────┤                │
   │                  │                    │                │
   │ 11. Session créée - Accès à Moodle   │                │
   │◄─────────────────┤                    │                │
```

### 3.2 Protocole utilisé : OpenID Connect (OIDC)

Cette intégration utilise OpenID Connect, un protocole moderne et sécurisé qui repose sur OAuth 2.0. C'est le standard recommandé pour les nouvelles intégrations car il offre plusieurs avantages par rapport aux anciennes méthodes comme SAML :

- Format JSON léger et facile à manipuler
- Découverte automatique des endpoints
- Support natif dans Moodle sans plugin additionnel
- Large adoption dans l'industrie

### 3.3 Sécurité

L'intégration respecte les meilleures pratiques de sécurité :

- **HTTPS obligatoire** sur tous les échanges
- **Authorization Code Flow** (le plus sécurisé pour applications web)
- **Client Secret** pour authentifier Moodle auprès de Keycloak
- **Validation des tokens** (signature, expiration, audience)
- **Mots de passe jamais stockés dans Moodle** (seulement dans LDAP)

---

## 4. Configuration Keycloak (Côté RBER)

Cette section est généralement réalisée par l'équipe RBER, mais nous la documentons pour compréhension et référence.

### 4.1 Création du Client Moodle

Un "client" dans Keycloak représente votre application Moodle qui va consommer l'authentification.

**Navigation :** Keycloak Admin Console → Realm `[votre-universite]` → Clients → Create client

**Étape 1 - Informations générales :**

```yaml
Client type: OpenID Connect
Client ID: moodle-unstim
  (Format: moodle-[nom-universite])
  Exemples: moodle-unstim, moodle-uac, moodle-up, moodle-una
Name: Moodle - UNSTIM
Description: Plateforme LMS Moodle de l'UNSTIM
```

Cliquez sur **Next**.

**Étape 2 - Paramètres de capacité :**

```yaml
Client authentication: ON
Authorization: OFF
Standard flow: ON
Direct access grants: OFF
Implicit flow: OFF
Service accounts roles: OFF
```

Cliquez sur **Next**.

**Étape 3 - Configuration des URLs :**

Cette partie est cruciale. Remplacez `elearning.unstim.bj` par votre vraie URL Moodle.

```yaml
Root URL: https://elearning.unstim.bj
Home URL: https://elearning.unstim.bj

Valid redirect URIs:
  https://elearning.unstim.bj/admin/oauth2callback.php
  https://elearning.unstim.bj/admin/oauth2callback.php/*

Valid post logout redirect URIs:
  https://elearning.unstim.bj
  +

Web origins:
  https://elearning.unstim.bj
  +
```

Cliquez sur **Save**.

### 4.2 Récupération du Client Secret

Après la création, vous êtes automatiquement redirigé vers la page du client.

**Navigation :** Onglet **Credentials**

Vous verrez le Client Secret affiché. **C'est votre "mot de passe" que Moodle utilisera pour s'authentifier auprès de RBER Connect.**

```
Client secret: 8xK9mP2qR7tY3nV6wE4bC1dF5gH8jL0m
              ↑
              Copiez cette valeur précieusement
```

⚠️ **IMPORTANT :**
- Sauvegardez ce secret dans un endroit sûr (gestionnaire de mots de passe)
- Ne le partagez jamais publiquement
- Ne le committez jamais dans Git
- Il ne sera plus visible en clair après avoir quitté cette page

### 4.3 Configuration des Mappers

Les mappers définissent quelles informations utilisateur sont envoyées à Moodle dans le token.

**Navigation :** Client `moodle-[université]` → Client scopes → `moodle-[université]-dedicated` → Mappers → Add mapper → By configuration

**Mapper 1 : Prénom**

```yaml
Name: firstname
Mapper Type: User Property
Property: firstName
Token Claim Name: given_name
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
```

Cliquez sur **Save**.

**Mapper 2 : Nom de famille**

```yaml
Name: lastname
Mapper Type: User Property
Property: lastName
Token Claim Name: family_name
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
```

Cliquez sur **Save**.

**Mapper 3 : Email**

```yaml
Name: email
Mapper Type: User Property
Property: email
Token Claim Name: email
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
```

Cliquez sur **Save**.

**Mapper 4 : Nom complet**

```yaml
Name: full-name
Mapper Type: User's full name
Token Claim Name: name
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
```

Cliquez sur **Save**.

**Mapper 5 : Username**

```yaml
Name: username
Mapper Type: User Property
Property: username
Token Claim Name: preferred_username
Claim JSON Type: String
Add to ID token: ON
Add to access token: ON
Add to userinfo: ON
```

Cliquez sur **Save**.

### 4.4 Création des Rôles Keycloak (pour mapping Moodle)

Si vous voulez que les rôles LDAP/Keycloak soient automatiquement reflétés dans Moodle, créez ces rôles.

**Navigation :** Realm `[votre-universite]` → Realm roles → Create role

Créez les rôles suivants :

| Nom du rôle Keycloak | Description | Correspondance Moodle |
|----------------------|-------------|------------------------|
| `moodle-student` | Étudiant | Student |
| `moodle-teacher` | Enseignant non-éditeur | Non-editing teacher |
| `moodle-editingteacher` | Enseignant éditeur | Teacher |
| `moodle-manager` | Gestionnaire | Manager |
| `moodle-admin` | Administrateur | Site Administrator |

Pour chaque rôle, il suffit de saisir le nom et une description, puis de cliquer sur **Save**.

**Note :** Le mapping automatique des rôles vers Moodle nécessite une configuration supplémentaire côté Moodle (voir section 5.6).

### 4.5 URLs de Configuration à Transmettre

Une fois la configuration Keycloak terminée, notez ces informations qui seront nécessaires pour configurer Moodle :

```yaml
# Informations générales
Realm: unstim
Client ID: moodle-unstim
Client Secret: [le secret copié en 4.2]

# URL de base
Issuer (Base URL): 
  https://connect.rber.bj/realms/unstim

# Découverte automatique OpenID (recommandé)
OpenID Configuration:
  https://connect.rber.bj/realms/unstim/.well-known/openid-configuration

# Endpoints individuels (si découverte automatique échoue)
Authorization Endpoint:
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth

Token Endpoint:
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/token

Userinfo Endpoint:
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo

Logout Endpoint:
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/logout

# Scopes à demander
Scopes: openid profile email
```

**📧 Ces informations doivent être transmises de manière sécurisée** (email chiffré, gestionnaire de mots de passe partagé) à l'administrateur Moodle de votre université.

---

## 5. Configuration Moodle (Côté Université)

Maintenant que Keycloak est configuré, passons à la configuration côté Moodle.

### 5.1 Activation de l'Authentification OAuth 2

Moodle inclut nativement le support OAuth 2, mais il faut l'activer.

**Navigation :** Administration du site → Plugins → Authentification → Gérer l'authentification

Dans la liste des méthodes d'authentification, trouvez la ligne **OAuth 2** et cliquez sur l'icône "œil" pour l'activer. L'œil doit être ouvert (pas barré).

**Optionnel :** Vous pouvez utiliser les flèches pour déplacer OAuth 2 en haut de la liste si vous voulez qu'il apparaisse en premier sur la page de connexion.

### 5.2 Création du Service OAuth 2

C'est ici que nous configurons la connexion vers RBER Connect.

**Navigation :** Administration du site → Serveur → OAuth 2 services

Cliquez sur **"Créer un nouveau service OAuth 2 personnalisé"**.

**Configuration de base :**

```yaml
Nom: RBER Connect
Service base URL: https://connect.rber.bj/realms/unstim
  (Format: https://connect.rber.bj/realms/[votre-realm])
  Exemples pour autres universités:
  - https://connect.rber.bj/realms/uac
  - https://connect.rber.bj/realms/up
  - https://connect.rber.bj/realms/una

Client ID: moodle-unstim
  (celui fourni par l'équipe RBER)

Client secret: [collez le secret fourni par RBER]
```

**Configuration des endpoints :**

La plupart du temps, Moodle découvrira automatiquement les endpoints via l'URL de découverte OpenID Connect. Mais si cela échoue, vous pouvez les saisir manuellement :

```yaml
Authorization endpoint:
https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth

Token endpoint:
https://connect.rber.bj/realms/unstim/protocol/openid-connect/token

Userinfo endpoint:
https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo

End session endpoint:
https://connect.rber.bj/realms/unstim/protocol/openid-connect/logout
```

**Scopes :**

```yaml
Scopes inclus lors de la demande d'autorisation:
openid profile email
```

**Options d'affichage :**

```yaml
Afficher sur la page de connexion: OUI
Afficher le service sur la page de liaison du compte: OUI
Texte de connexion personnalisé: Se connecter avec RBER Connect
Logo personnalisé: [optionnel - uploadez le logo RBER si fourni]
Ordre d'affichage: 1
```

Cliquez sur **"Enregistrer les modifications"**.

### 5.3 Mappage des Champs Utilisateur

Après avoir créé le service, Moodle affiche automatiquement la page de mappage des données utilisateur. C'est ici que vous indiquez comment les informations de RBER Connect doivent être transférées vers les champs utilisateur Moodle.

**Configuration recommandée :**

| Champ Moodle | Claim OIDC | Mise à jour | Verrouillé |
|--------------|------------|-------------|------------|
| username | `sub` | À chaque connexion | NON |
| email | `email` | À chaque connexion | OUI |
| firstname | `given_name` | À chaque connexion | NON |
| lastname | `family_name` | À chaque connexion | NON |

**Point important sur le username :**

Le champ `username` dans Moodle doit être unique et permanent. Nous recommandons d'utiliser `sub` (Subject ID) qui est un UUID permanent généré par Keycloak. 

**Alternative :** Vous pouvez utiliser `preferred_username` si vous êtes certain que les usernames ne changeront jamais dans votre LDAP, mais c'est moins robuste.

**Ne pas utiliser :** `email` comme username (l'email peut changer).

Cliquez sur **"Enregistrer les modifications"**.

### 5.4 Configuration des Paramètres OAuth 2

Maintenant, configurons le comportement global de l'authentification OAuth 2 dans Moodle.

**Navigation :** Administration du site → Plugins → Authentification → OAuth 2

**Paramètres recommandés :**

```yaml
# Création automatique de comptes
Créer les utilisateurs si nécessaire: OUI
Créer ou mettre à jour des utilisateurs lors de la connexion: OUI

# Mise à jour des données
Mapper les données lors de la connexion: OUI
Mapper les données lors de la création: OUI
Mise à jour des informations externes: Mise à jour si nécessaire

# Confirmation email
Confirmer les nouveaux comptes: NON
  (car l'email est déjà vérifié dans RBER Connect)

# Redirection après déconnexion
URL de redirection après déconnexion:
  https://connect.rber.bj/realms/[votre-realm]/protocol/openid-connect/logout

# Sécurité (pour production)
Empêcher la création de comptes manuels: OUI
  (active cette option une fois que l'intégration est validée)
```

Cliquez sur **"Enregistrer les modifications"**.

### 5.5 Personnalisation de la Page de Connexion (Optionnel)

Pour améliorer l'expérience utilisateur, vous pouvez personnaliser l'apparence du bouton de connexion RBER.

**Navigation :** Administration du site → Apparence → Thèmes → [Votre thème] → Paramètres

**Ajouter du CSS personnalisé :**

```css
/* Mettre en avant le bouton OAuth RBER */
.oauth2-login-button {
    background: linear-gradient(135deg, #0066cc 0%, #004499 100%);
    color: white;
    padding: 15px 40px;
    border-radius: 8px;
    font-size: 18px;
    font-weight: 600;
    box-shadow: 0 4px 12px rgba(0, 102, 204, 0.3);
    transition: all 0.3s ease;
    margin: 20px 0;
}

.oauth2-login-button:hover {
    background: linear-gradient(135deg, #004499 0%, #002255 100%);
    box-shadow: 0 6px 20px rgba(0, 102, 204, 0.5);
    transform: translateY(-2px);
}

/* Optionnel : masquer le formulaire de connexion manuel */
/* Activez ceci seulement après validation de l'intégration */
/*
#page-login-index .login-form {
    display: none;
}
*/
```

**Ajouter un message d'accueil :**

Vous pouvez aussi ajouter un message informatif au-dessus du bouton de connexion pour guider les utilisateurs.

### 5.6 Configuration Avancée : Mapping des Rôles (Optionnel)

Par défaut, Moodle OAuth 2 ne mappe pas automatiquement les rôles depuis les tokens JWT. Si vous avez besoin que les rôles Keycloak soient automatiquement reflétés dans Moodle, vous avez deux options :

**Option A : Plugin auth_oidc de Microsoft (Recommandé)**

Ce plugin offre plus de fonctionnalités que le OAuth 2 natif, notamment le mapping automatique des rôles.

Installation via l'interface :
1. Administration → Plugins → Installer des plugins
2. Rechercher "OpenID Connect"
3. Installer le plugin auth_oidc
4. Configurer le mapping de rôles dans les paramètres du plugin

**Option B : Script PHP personnalisé**

Si vous ne pouvez pas installer de plugin supplémentaire, vous pouvez créer un script qui écoute l'événement de connexion et assigne les rôles. Cette solution nécessite des compétences en développement PHP et Moodle.

Pour la plupart des universités, l'option A suffit largement.

---

## 6. Tests et Validation

Une fois la configuration terminée, il est temps de tout tester méthodiquement.

### 6.1 Test de Connexion Basique

**Étape 1 :** Ouvrez un navigateur en mode navigation privée  
(Important pour éviter les caches de session)

**Étape 2 :** Accédez à votre Moodle  
```
https://elearning.unstim.bj
```

**Étape 3 :** Vérifiez la présence du bouton de connexion  
Vous devriez voir un bouton "Se connecter avec RBER Connect" ou le texte personnalisé que vous avez configuré.

**Étape 4 :** Cliquez sur le bouton  
Vous devriez être automatiquement redirigé vers la page de connexion RBER Connect (connect.rber.bj).

**Étape 5 :** Authentifiez-vous  
Utilisez un compte de test universitaire. Si c'est la première fois que ce compte se connecte et que le mot de passe est temporaire, RBER Connect demandera de le changer.

**Étape 6 :** Retour automatique sur Moodle  
Après authentification réussie, vous devriez être automatiquement ramené sur Moodle et votre session doit être ouverte.

**Si tout fonctionne :** Félicitations, l'intégration de base est opérationnelle !

**Si vous rencontrez une erreur :** Consultez la section 7 "Résolution des problèmes".

### 6.2 Vérification des Données Utilisateur

Une fois connecté, vérifiez que les informations de l'utilisateur ont été correctement synchronisées.

**Navigation :** Administration du site → Utilisateurs → Parcourir la liste des utilisateurs

Recherchez l'utilisateur qui vient de se connecter et cliquez sur son nom.

**Vérifiez :**
- Nom et prénom corrects
- Email correct
- Méthode d'authentification = "OAuth 2 (RBER Connect)"
- Aucun mot de passe stocké localement

### 6.3 Test du Logout (Déconnexion)

La déconnexion doit fermer la session dans Moodle ET dans RBER Connect.

**Étape 1 :** Dans Moodle, cliquez sur "Déconnexion"

**Étape 2 :** Vous devriez être redirigé vers la page de déconnexion de RBER Connect avec un message de confirmation

**Étape 3 :** Retournez sur Moodle

**Étape 4 :** Vérifiez que la session est bien fermée (page de connexion affichée)

**Étape 5 :** Cliquez à nouveau sur "Se connecter avec RBER Connect"

Si la session RBER Connect est toujours active dans votre navigateur, vous serez reconnecté automatiquement sans devoir ressaisir vos identifiants. Sinon, la page de connexion RBER Connect apparaîtra.

### 6.4 Test avec Différents Profils

Pour une validation complète, testez avec plusieurs types de comptes :

* Un étudiant
* Un enseignant
* Un administrateur
* Un compte nouvellement créé dans LDAP
* Un compte dont les informations ont récemment changé dans LDAP

### 6.5 Checklist de Validation

Avant de passer en production, assurez-vous que tous ces points sont validés :

```yaml
Configuration:
  * Client Keycloak créé avec les bonnes URLs
  * Client Secret sauvegardé de manière sécurisée
  * Mappers configurés dans Keycloak
  * Service OAuth 2 créé dans Moodle
  * Mappage des champs utilisateur configuré
  * HTTPS actif sur Moodle avec certificat valide

Tests fonctionnels:
  * Connexion réussie avec un compte étudiant
  * Connexion réussie avec un compte enseignant
  * Données utilisateur correctement synchronisées
  * Déconnexion fonctionnelle (SSO logout)
  * Reconnexion automatique si session RBER active
  * Pas de possibilité de créer un compte local (si activé)

Sécurité:
  * Pas de mots de passe stockés dans Moodle
  * Tokens JWT validés correctement
  * Redirections uniquement vers URLs autorisées
  * Logs d'authentification activés

Documentation:
  * Guide utilisateur préparé
  * Support informé de la nouvelle méthode de connexion
  * Plan de rollback préparé en cas de problème
```

---

## 7. Résolution des Problèmes

Voici les problèmes les plus fréquents et leurs solutions.

### 7.1 Erreur : "Invalid redirect_uri"

**Symptômes :**
Après avoir cliqué sur "Se connecter avec RBER Connect", vous voyez un message d'erreur Keycloak : "Invalid parameter: redirect_uri"

**Causes :**
- L'URL de callback de Moodle n'est pas correctement enregistrée dans Keycloak
- Différence entre HTTP et HTTPS
- Slash de fin manquant ou en trop

**Solutions :**

1. Vérifiez la configuration Keycloak (côté RBER) :
   ```
   Valid redirect URIs doit contenir EXACTEMENT:
   https://elearning.unstim.bj/admin/oauth2callback.php
   https://elearning.unstim.bj/admin/oauth2callback.php/*
   ```

2. Assurez-vous que votre Moodle est accessible en HTTPS :
   ```bash
   curl -I https://elearning.unstim.bj
   # Doit retourner 200 OK, pas d'erreur SSL
   ```

3. Vérifiez le fichier config.php de Moodle :
   ```php
   $CFG->wwwroot = 'https://elearning.unstim.bj';
   // Pas de slash à la fin !
   ```

### 7.2 Utilisateurs Non Créés Automatiquement

**Symptômes :**
La connexion semble réussir sur RBER Connect, mais ensuite vous voyez une erreur "Votre compte n'existe pas" dans Moodle.

**Solutions :**

1. Vérifiez que la création automatique est activée :
   ```
   Administration → Plugins → Authentification → OAuth 2
   "Créer les utilisateurs si nécessaire" = OUI
   ```

2. Consultez les logs Moodle pour voir les détails de l'erreur :
   ```
   Administration → Serveur → Logs
   Filtrer par : auth_oauth2
   ```

3. Vérifiez les permissions PHP :
   ```bash
   sudo chown -R www-data:www-data /var/www/moodle
   ```

### 7.3 Champs Utilisateur Vides

**Symptômes :**
L'utilisateur est créé mais son prénom, nom ou email sont vides dans Moodle.

**Solutions :**

1. Vérifiez les mappers dans Keycloak :
   ```
   Client → Client scopes → moodle-xxx-dedicated → Mappers
   
   Vérifiez que ces mappers existent:
   - given_name → firstName
   - family_name → lastName
   - email → email
   
   Et que "Add to userinfo" est activé pour chacun
   ```

2. Testez le endpoint userinfo manuellement :
   ```bash
   # Dans le navigateur, après authentification, récupérez le token
   # Puis testez:
   curl -H "Authorization: Bearer [TOKEN]" \
     https://connect.rber.bj/realms/[realm]/protocol/openid-connect/userinfo
   
   # Vérifiez que le JSON contient given_name, family_name, email
   ```

3. Vérifiez le mappage dans Moodle :
   ```
   Administration → Serveur → OAuth 2 services
   Modifier "RBER Connect"
   Vérifier l'onglet "Mappage des données utilisateur"
   ```

### 7.4 Erreur SSL/HTTPS

**Symptômes :**
Message "OAuth 2 requires HTTPS" ou erreur de certificat.

**Solutions :**

1. Installez un certificat SSL valide :
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d elearning.unstim.bj
   ```

2. Vérifiez la configuration Nginx :
   ```nginx
   server {
       listen 443 ssl http2;
       server_name elearning.unstim.bj;
       
       ssl_certificate /etc/letsencrypt/live/elearning.unstim.bj/fullchain.pem;
       ssl_certificate_key /etc/letsencrypt/live/elearning.unstim.bj/privkey.pem;
   }
   ```

3. Forcez HTTPS dans Moodle :
   ```php
   // config.php
   $CFG->wwwroot = 'https://elearning.unstim.bj';
   $CFG->sslproxy = true; // Si derrière un reverse proxy
   ```

### 7.5 Session Expire Trop Vite

**Symptômes :**
Les utilisateurs sont déconnectés fréquemment, doivent se reconnecter souvent.

**Solutions :**

1. Augmentez la durée des tokens côté Keycloak (demandez à l'équipe RBER) :
   ```
   Realm Settings → Tokens
   SSO Session Idle: 2 heures
   SSO Session Max: 12 heures
   ```

2. Synchronisez la durée de session Moodle :
   ```
   Administration → Sécurité → Politiques du site
   Timeout de session: 7200 (2 heures en secondes)
   ```

### 7.6 Où Trouver les Logs ?

**Logs Moodle :**
- Interface web : Administration → Rapports → Journaux
- Fichier : `/var/www/moodle/error.log`

**Logs Keycloak (pour l'équipe RBER) :**
```bash
# Si Keycloak en Docker
docker logs keycloak -f --tail 100

# Si installation standalone
tail -f /opt/keycloak/data/log/keycloak.log
```

**Logs Nginx (serveur web) :**
```bash
tail -f /var/log/nginx/moodle.access.log
tail -f /var/log/nginx/moodle.error.log
```

### 7.7 Test Manuel du Flow OAuth 2

Si vous voulez comprendre exactement où le problème se situe, vous pouvez tester le flow OAuth 2 manuellement.

**Étape 1 : Authorization**
Ouvrez cette URL dans votre navigateur (remplacez les valeurs) :
```
https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth?client_id=moodle-unstim&redirect_uri=https://elearning.unstim.bj/admin/oauth2callback.php&response_type=code&scope=openid%20profile%20email
```

**Étape 2 : Après login**
Vous serez redirigé vers une URL contenant un `code` :
```
https://elearning.unstim.bj/admin/oauth2callback.php?code=ABC123...
```

**Étape 3 : Échanger le code contre un token**
```bash
curl -X POST \
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/token \
  -d "grant_type=authorization_code" \
  -d "code=ABC123..." \
  -d "redirect_uri=https://elearning.unstim.bj/admin/oauth2callback.php" \
  -d "client_id=moodle-unstim" \
  -d "client_secret=[SECRET]"
```

Vous devriez recevoir un JSON avec un `access_token`.

**Étape 4 : Tester le userinfo endpoint**
```bash
curl -H "Authorization: Bearer [ACCESS_TOKEN]" \
  https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo
```

Vous devriez recevoir les informations utilisateur en JSON.

Si l'une de ces étapes échoue, vous savez où chercher le problème.

---

## 8. Annexes

### 8.1 Checklist de Déploiement Production

Avant de mettre l'intégration en production pour tous les utilisateurs :

```yaml
Préparation:
  * Tests validés sur environnement de préproduction
  * Documentation utilisateur finalisée
  * Support technique formé
  * Plan de communication préparé
  * Fenêtre de maintenance réservée

Sécurité:
  * HTTPS actif avec certificat valide
  * Client Secret stocké de manière sécurisée
  * Firewall configuré
  * Logs activés et monitored
  * Backup récent de la base Moodle

Communication:
  * Email d'annonce envoyé aux utilisateurs (J-7)
  * Bannière d'information sur Moodle
  * Guide utilisateur publié
  * FAQ préparée
  * Vidéo de démonstration (optionnel)

Rollback:
  * Procédure de rollback documentée
  * Backup complet avant déploiement
  * Méthode de connexion alternative maintenue (temporaire)
```

### 8.2 Guide Utilisateur (Modèle)

Voici un modèle de communication simple à envoyer à vos utilisateurs :

---

**Objet : Nouvelle méthode de connexion Moodle - Plus simple et plus sécurisée**

Chers étudiants, chers enseignants,

À partir du [DATE], vous pourrez vous connecter à Moodle en utilisant votre compte universitaire unique via RBER Connect.

**Qu'est-ce qui change ?**
- Plus besoin de mot de passe séparé pour Moodle
- Connexion en un seul clic avec vos identifiants universitaires
- Même compte pour accéder à tous les services numériques de l'université

**Comment se connecter ?**
1. Allez sur https://elearning.unstim.bj
2. Cliquez sur "Se connecter avec RBER Connect"
3. Authentifiez-vous avec vos identifiants UNSTIM
4. C'est tout ! Vous êtes connecté automatiquement

**Besoin d'aide ?**
- Consultez notre guide : [LIEN]
- Contactez le support : support@unstim.bj

---

### 8.3 URLs de Référence Complètes

Pour votre documentation interne, voici toutes les URLs importantes :

```yaml
# RBER Connect
Admin Console: https://connect.rber.bj/admin
Realm UNSTIM: https://connect.rber.bj/realms/unstim
OpenID Discovery: https://connect.rber.bj/realms/unstim/.well-known/openid-configuration

# Endpoints OIDC
Authorization: https://connect.rber.bj/realms/unstim/protocol/openid-connect/auth
Token: https://connect.rber.bj/realms/unstim/protocol/openid-connect/token
UserInfo: https://connect.rber.bj/realms/unstim/protocol/openid-connect/userinfo
Logout: https://connect.rber.bj/realms/unstim/protocol/openid-connect/logout
JWKS (validation): https://connect.rber.bj/realms/unstim/protocol/openid-connect/certs

# Votre Moodle
Site: https://elearning.unstim.bj
Callback OAuth: https://elearning.unstim.bj/admin/oauth2callback.php

# Autres universités (exemples)
UAC: https://elearning.uac.bj
UP: https://elearning.univ-parakou.bj
UNA: https://elearning.una.bj
```

### 8.4 Contacts Support

**Support RBER Connect :**
- Email : support@rber.bj
- Documentation : https://docs.rber.bj
- Hotline : +229 XX XX XX XX (Lun-Ven 8h-17h)

**Support Moodle :**
- Documentation officielle : https://docs.moodle.org
- Forums communauté : https://moodle.org/forums

**Pour les urgences (24/7) :**
- Email : urgence@rber.bj

### 8.5 Exemple de Token JWT

Voici à quoi ressemble un token JWT typique émis par RBER Connect (décodé) :

```json
{
  "exp": 1729854323,
  "iat": 1729854023,
  "jti": "a1b2c3d4-e5f6-7890-ab12-cd3456ef7890",
  "iss": "https://connect.rber.bj/realms/unstim",
  "aud": "moodle-unstim",
  "sub": "12345678-90ab-cdef-1234-567890abcdef",
  "typ": "ID",
  "azp": "moodle-unstim",
  "email_verified": true,
  "name": "Jean Kouassi",
  "preferred_username": "jean.kouassi",
  "given_name": "Jean",
  "family_name": "Kouassi",
  "email": "jean.kouassi@unstim.bj"
}
```

**Explications des champs principaux :**
- `iss` : Émetteur du token (RBER Connect)
- `aud` : Audience (votre client Moodle)
- `sub` : Identifiant unique permanent de l'utilisateur
- `exp` : Date d'expiration du token
- `email`, `given_name`, `family_name` : Informations utilisateur

### 8.6 Glossaire

- **IdP (Identity Provider)** : Système qui authentifie les utilisateurs (RBER Connect)
- **SP (Service Provider)** : Application qui consomme les identités (Moodle)
- **SSO (Single Sign-On)** : Authentification unique pour plusieurs services
- **OIDC (OpenID Connect)** : Protocole d'authentification moderne
- **JWT (JSON Web Token)** : Format de token d'identité
- **Realm** : Espace d'isolation dans Keycloak pour une université
- **Client** : Application enregistrée dans Keycloak (votre Moodle)
- **Scope** : Permission demandée par l'application (openid, profile, email)
- **Claim** : Attribut utilisateur dans un token (nom, email, etc.)
- **Mapper** : Règle de transformation des attributs dans Keycloak

---

**Document préparé par RBER - Réseau Béninois pour l'Éducation et la Recherche**  
**Dernière mise à jour :** Octobre 2025  
**Version :** 1.0

**Pour toute question ou assistance :** support@rber.bj