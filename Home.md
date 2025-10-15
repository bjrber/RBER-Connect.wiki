<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guide Technique d'Intégration</h1>
<h2>RBER Connect : Plateforme IAM Fédérée pour l'Enseignement Supérieur au Bénin</h2>
<p><strong>Version :</strong> 1.0<br>
<strong>Date :</strong> Octobre 2025<br>
<strong>Public cible :</strong> Développeurs, Architectes, Administrateurs Système<br>
<strong>Niveau :</strong> Intermédiaire à Avancé</p>
<hr>
<h2>1. Introduction</h2>
<h3>1.1 Contexte et Mission de RBER</h3>
<p>Le Réseau Béninois pour l'Éducation et la Recherche (RBER) joue un rôle central dans l'interconnexion des établissements d'enseignement supérieur et de recherche du Bénin. Dans le cadre de sa mission de modernisation des infrastructures numériques, RBER déploie progressivement plusieurs services stratégiques destinés à faciliter le quotidien académique et administratif des universités béninoises.</p>
<p>Parmi ces services, la plateforme de gestion des identités et des accès (IAM - Identity and Access Management) occupe une place particulièrement importante. Baptisée RBER Connect et accessible à l'adresse connect.rber.bj, cette infrastructure devient le point central d'authentification pour l'écosystème académique béninois.</p>
<h3>1.2 Vision Stratégique de RBER Connect</h3>
<p>RBER Connect poursuit une double ambition qui reflète la réalité du paysage universitaire béninois.</p>
<p>D'une part, la plateforme agit comme Identity Provider (IdP) central pour les quatre universités publiques du Bénin : l'Université d'Abomey-Calavi (UAC), l'Université Nationale des Sciences, Technologies, Ingénierie et Mathématiques (UNSTIM), l'Université de Parakou (UP) et l'Université Nationale d'Agriculture (UNA). Ces établissements disposent déjà de leurs propres annuaires LDAP, que RBER Connect fédère sans les remplacer. Cette approche respecte l'autonomie de chaque université dans la gestion de ses comptes utilisateurs, tout en offrant une couche d'authentification unifiée.</p>
<p>D'autre part, RBER Connect s'ouvre également aux universités privées béninoises ainsi qu'aux établissements étrangers partenaires. Ces institutions peuvent choisir de déléguer leur authentification à RBER, qu'elles disposent ou non de leur propre infrastructure IAM.</p>
<p>Cette architecture de fédération d'identité multi-niveaux apporte plusieurs bénéfices concrets. Elle permet une authentification unique (Single Sign-On) à l'échelle nationale et internationale, simplifie les échanges académiques et la mobilité étudiante, tout en préservant le contrôle local de chaque établissement sur ses données sensibles. L'interopérabilité entre systèmes hétérogènes devient possible, qu'il s'agisse de LDAP, Azure AD, Google Workspace ou d'autres solutions IAM.</p>
<h3>1.3 Distinction Fondamentale : IdP vs SP</h3>
<p>Avant d'aller plus loin, clarifions deux concepts essentiels qui structurent toute architecture de fédération d'identité.</p>
<h4>Identity Provider (IdP) - Fournisseur d'Identité</h4>
<p>L'IdP est le système centralisé qui authentifie les utilisateurs et certifie leur identité. Dans notre architecture, RBER Connect joue ce rôle grâce à Keycloak. Concrètement, c'est lui qui stocke (ou synchronise depuis LDAP) les comptes utilisateurs, gère l'authentification avec ses différents mécanismes (mot de passe, authentification à deux facteurs, etc.), émet les tokens d'identité au format JWT ou SAML, et maintient les attributs utilisateur comme le nom, l'email, les rôles ou les affiliations.</p>
<p>Vous pouvez voir l'IdP comme un "passeport numérique national" qui certifie l'identité d'un utilisateur auprès de tous les services qui lui font confiance.</p>
<h4>Service Provider (SP) - Fournisseur de Service</h4>
<p>Le SP désigne toute application ou plateforme qui consomme ces identités et fait confiance à l'IdP. Dans notre contexte, on trouve des plateformes d'apprentissage comme Moodle, des systèmes de vidéothèque académique comme PeerTube, les portails web internes des universités, les systèmes de gestion bibliothécaire, ou encore tout autre service nécessitant une authentification.</p>
<p>Le SP peut être vu comme un "poste frontière" qui vérifie votre passeport (le token de l'IdP) et vous laisse entrer si tout est en ordre.</p>
<h4>Le flux d'authentification en pratique</h4>
<p>Voici comment les choses se passent concrètement quand un étudiant veut accéder à sa plateforme Moodle. L'utilisateur se rend sur Moodle et clique sur "Se connecter". Au lieu d'afficher un formulaire de connexion local, Moodle le redirige automatiquement vers RBER Connect. L'étudiant s'authentifie alors sur la page de connexion de RBER Connect avec ses identifiants universitaires (qui sont validés contre le LDAP de son université). Une fois l'authentification réussie, RBER Connect génère un token d'identité sécurisé contenant les informations de l'utilisateur. Ce token est renvoyé à Moodle via le navigateur de l'utilisateur. Moodle valide le token, vérifie sa signature et son expiration, puis crée ou met à jour la session utilisateur. L'étudiant accède enfin à sa plateforme sans avoir jamais saisi de mot de passe directement sur Moodle.</p>
<p>Cette séparation entre authentification (IdP) et autorisation (SP) apporte plusieurs avantages en termes de sécurité. Moodle ne stocke jamais les mots de passe des utilisateurs, ce qui réduit considérablement les risques en cas de compromission. Les changements de mot de passe se font uniquement dans le système central. Et l'authentification à deux facteurs peut être déployée une seule fois sur RBER Connect pour protéger l'accès à toutes les applications.</p>
<h3>1.4 Architecture LDAP-Backed de RBER Connect</h3>
<p>RBER Connect adopte une <strong>architecture fédérée s'appuyant sur les annuaires LDAP existants</strong> des universités publiques béninoises. Cette approche respecte l'autonomie de chaque établissement tout en offrant une authentification unifiée.</p>
<h4>Architecture Multi-Realm : Le Choix de RBER</h4>
<p>RBER Connect utilise une <strong>architecture Multi-Realm</strong> où chaque université dispose de son propre realm dédié. Ce choix architectural garantit l'isolation, la sécurité et la compatibilité maximale avec les applications.</p>
<h5><strong>Architecture Retenue : Multi-Realm</strong></h5>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                      Keycloak Master Instance                   │
│                      (connect.rber.bj)                          │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
┌───────▼──────┐        ┌───────▼──────┐      ┌───────▼──────┐
│  Realm: UAC  │        │Realm: UNSTIM │      │  Realm: UP   │
│              │        │              │      │              │
│ ├─ LDAP UAC  │        │ ├─ LDAP      │      │ ├─ LDAP UP   │
│ ├─ Users     │        │ ├─ Users     │      │ ├─ Users     │
│ ├─ Roles     │        │ ├─ Roles     │      │ ├─ Roles     │
│ └─ Clients   │        │ └─ Clients   │      │ └─ Clients   │
└──────────────┘        └──────────────┘      └──────────────┘
</code></pre>
<p><strong>✅ Avantages de l'architecture Multi-Realm :</strong></p>
<ul>
<li><strong>Isolation totale</strong> des données entre universités</li>
<li><strong>Aucun risque de collision</strong> de usernames (jean.dupont@UAC ≠ jean.dupont@UNSTIM)</li>
<li><strong>Gestion indépendante</strong> des clients, rôles, politiques par université</li>
<li><strong>Compatibilité maximale</strong> avec toutes les applications (standard OIDC/SAML)</li>
<li><strong>URL dédiées</strong> par université : <code>/realms/uac</code>, <code>/realms/unstim</code></li>
<li><strong>Sécurité renforcée</strong> : compromission d'un realm n'affecte pas les autres</li>
<li><strong>Scalabilité</strong> : Facile d'ajouter de nouvelles universités</li>
<li><strong>Personnalisation</strong> : Thème, logo, workflows différents par université</li>
<li><strong>Gouvernance autonome</strong> : Chaque université garde le contrôle total</li>
</ul>
<p><strong>📝 Note sur les Organizations Keycloak :</strong></p>
<p>Keycloak propose également une fonctionnalité "Organizations" (introduite en v24+) qui permet de gérer plusieurs organisations dans un seul realm. Cependant, pour le cas d'usage de RBER (4 universités distinctes avec LDAP séparés), cette approche n'est <strong>pas recommandée</strong> car :</p>
<ul>
<li>Applications legacy (Moodle, PeerTube) ne supportent pas les claims d'organization</li>
<li>Risque de collision d'identifiants entre universités</li>
<li>Complexité de gestion des rôles (préfixage requis)</li>
<li>Pas d'isolation réelle des données</li>
<li>Feature récente encore en évolution</li>
</ul>
<p><strong>Pour RBER, Multi-Realm est l'architecture standard et éprouvée.</strong></p>
<h5><strong>Option Alternative non retenue : Single Realm + Organizations</strong></h5>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                         Realm: RBER                             │
│                      (connect.rber.bj)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Organization: UAC                                              │
│  ├─ Users (avec org_id: uac)                                    │
│  ├─ LDAP Federation UAC                                         │
│  └─ Organization-specific roles                                 │
│                                                                 │
│  Organization: UNSTIM                                           │
│  ├─ Users (avec org_id: unstim)                                 │
│  ├─ LDAP Federation UNSTIM                                      │
│  └─ Organization-specific roles                                 │
│                                                                 │
│  ... (UP, UNA)                                                  │
└─────────────────────────────────────────────────────────────────┘
</code></pre>
<p>Cette approche présente plusieurs limitations techniques pour le contexte RBER et n'a donc pas été retenue. Voir l'Annexe I pour une comparaison détaillée.</p>
<hr>
<h4>Architecture Technique Complète (Multi-Realm)</h4>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                         RBER Connect                            │
│                      (connect.rber.bj)                          │
│                       Keycloak Master                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┬──────────────┐
        │                │                │              │
┌───────▼──────┐  ┌──────▼─────┐  ┌──────▼─────┐  ┌────▼──────┐
│ Realm: UAC   │  │Realm:UNSTIM│  │ Realm: UP  │  │Realm: UNA │
│              │  │            │  │            │  │           │
│ LDAP Fed ✓   │  │ LDAP Fed ✓ │  │ LDAP Fed ✓ │  │LDAP Fed ✓ │
└───────┬──────┘  └──────┬─────┘  └──────┬─────┘  └────┬──────┘
        │                │                │              │
        │ Sync           │ Sync           │ Sync         │ Sync
        ▼                ▼                ▼              ▼
┌───────────────┐ ┌──────────────┐ ┌─────────────┐ ┌────────────┐
│   LDAP UAC    │ │  LDAP UNSTIM │ │  LDAP UP    │ │  LDAP UNA  │
│               │ │              │ │             │ │            │
│ ou=people     │ │ ou=people    │ │ ou=people   │ │ ou=people  │
│ ou=groups     │ │ ou=groups    │ │ ou=groups   │ │ ou=groups  │
└───────────────┘ └──────────────┘ └─────────────┘ └────────────┘
     │                  │                 │               │
     │ Gestion locale   │                 │               │
     ▼                  ▼                 ▼               ▼
[Admin UAC]        [Admin UNSTIM]    [Admin UP]     [Admin UNA]


             Applications (Service Providers)
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   ┌────▼────┐      ┌─────▼────┐     ┌─────▼─────┐
   │ Moodle  │      │ Portail  │     │ PeerTube  │
   │  UAC    │      │ UNSTIM   │     │    UP     │
   └─────────┘      └──────────┘     └───────────┘
   
   URL: https://connect.rber.bj/realms/uac
   URL: https://connect.rber.bj/realms/unstim
   URL: https://connect.rber.bj/realms/up
</code></pre>
<p><strong>Légende des Universités :</strong></p>
<ul>
<li><strong>UAC</strong> : Université d'Abomey-Calavi</li>
<li><strong>UNSTIM</strong> : Université Nationale des Sciences, Technologies, Ingénierie et Mathématiques</li>
<li><strong>UP</strong> : Université de Parakou</li>
<li><strong>UNA</strong> : Université Nationale d'Agriculture</li>
</ul>
<h4>Migration depuis Organizations vers Multi-Realm</h4>
<p><strong>Si vous avez déjà implémenté une Organization unique, voici le plan de migration :</strong></p>
<h5><strong>Phase 1 : Audit (1 semaine)</strong></h5>
<pre><code>1. Documenter la configuration actuelle
   - Nombre d'utilisateurs par université dans l'organization
   - Clients configurés
   - Rôles et mappings
   - Applications intégrées

2. Identifier les dépendances
   - Applications utilisant actuellement l'organization
   - Scripts/automatisations à adapter
   - Intégrations tierces
</code></pre>
<h5><strong>Phase 2 : Création des nouveaux Realms (1 semaine)</strong></h5>
<pre><code>1. Créer 4 realms vides : uac, unstim, up, una
2. Configurer les LDAP Federations pour chaque realm
3. Tester la synchronisation LDAP
4. Créer les clients (ex: moodle-uac, portail-uac) dans chaque realm
5. Configurer les mappers et rôles
</code></pre>
<h5><strong>Phase 3 : Migration Utilisateur par Utilisateur (2 semaines)</strong></h5>
<pre><code>Option A : Synchronisation LDAP automatique (recommandé)
   - Les utilisateurs seront automatiquement recréés dans leur realm
   - Via la synchronisation LDAP
   - Pas de perte de données

Option B : Export/Import manuel
   - Export des utilisateurs depuis l'organization
   - Import dans les realms correspondants
   - Script de migration nécessaire
</code></pre>
<h5><strong>Phase 4 : Migration des Applications (2 semaines)</strong></h5>
<pre><code>Pour chaque application (ex: Moodle UAC):
1. Créer nouveau client dans realm uac
2. Reconfigurer l'application avec nouvelle URL:
   Ancien: https://connect.rber.bj/realms/rber
   Nouveau: https://connect.rber.bj/realms/uac
3. Tester l'authentification
4. Basculer progressivement (pilote puis production)
</code></pre>
<h5><strong>Phase 5 : Vérification et Nettoyage (1 semaine)</strong></h5>
<pre><code>1. Vérifier que toutes les applications fonctionnent
2. S'assurer qu'aucun utilisateur ne se connecte plus via l'ancienne organization
3. Désactiver (ne pas supprimer immédiatement) l'organization RBER
4. Monitoring pendant 2 semaines
5. Suppression définitive de l'organization si tout fonctionne
</code></pre>
<p><strong>Durée totale estimée : 6-8 semaines</strong></p>
<h5><strong>Script de Migration (Python)</strong></h5>
<pre><code class="language-python">#!/usr/bin/env python3
"""
Migration d'une Organization Keycloak vers Multi-Realm
"""

import requests
import json

KEYCLOAK_URL = "https://connect.rber.bj"
ADMIN_TOKEN = "..."  # Obtenir via admin-cli

ORG_TO_REALM_MAPPING = {
    "uac": "uac",
    "unstim": "unstim",
    "up": "up",
    "una": "una"
}

def migrate_users_from_org_to_realms():
    """
    Comme les utilisateurs sont dans LDAP, pas besoin de migration manuelle.
    Il suffit de configurer les LDAP Federations dans chaque realm
    et de déclencher une synchronisation.
    """
    pass

def migrate_client_config(old_realm, new_realm, client_id):
    """
    Copier la configuration d'un client depuis l'ancien vers le nouveau realm
    """
    headers = {"Authorization": f"Bearer {ADMIN_TOKEN}"}
    
    # Récupérer config du client source
    response = requests.get(
        f"{KEYCLOAK_URL}/admin/realms/{old_realm}/clients",
        headers=headers,
        params={"clientId": client_id}
    )
    
    if response.status_code == 200 and len(response.json()) &gt; 0:
        client_config = response.json()[0]
        
        # Nettoyer les IDs auto-générés
        client_config.pop('id', None)
        
        # Créer dans le nouveau realm
        create_response = requests.post(
            f"{KEYCLOAK_URL}/admin/realms/{new_realm}/clients",
            headers=headers,
            json=client_config
        )
        
        if create_response.status_code == 201:
            print(f"Client {client_id} migré vers realm {new_realm}")
        else:
            print(f"Erreur migration client: {create_response.text}")

# Utilisation
migrate_client_config("rber", "uac", "moodle-uac")
</code></pre>
<h4>Principes de Fonctionnement (Multi-Realm)</h4>
<p><strong>1. Synchronisation LDAP → Keycloak</strong></p>
<pre><code>┌──────────────────────────────────────────────────────────────┐
│                    Cycle de Synchronisation                  │
└──────────────────────────────────────────────────────────────┘

LDAP Université                          Keycloak Realm
      │                                         │
      │  1. Keycloak interroge LDAP            │
      │     (toutes les N minutes)             │
      │◄────────────────────────────────────────┤
      │                                         │
      │  2. Liste des utilisateurs + attributs │
      ├─────────────────────────────────────────►
      │                                         │
      │                                         │ 3. Synchronisation
      │                                         │    - Nouveaux users
      │                                         │    - Mises à jour
      │                                         │    - Désactivations
      │                                         │
      │  4. Cache local dans Keycloak          │
      │                                         ▼
      │                                   [User Storage]
</code></pre>
<p><strong>2. Flux d'Authentification avec LDAP (Multi-Realm)</strong></p>
<pre><code>Étudiant UAC                Keycloak Realm UAC         LDAP UAC
   │                            │                         │
   │ 1. Login sur Moodle UAC   │                         │
   ├────────────────────────────►                         │
   │   (realm=uac dans URL)    │                         │
   │                            │                         │
   │                            │ 2. Vérifier si user     │
   │                            │    existe en cache      │
   │                            │                         │
   │                            │ 3. Si pas en cache ou   │
   │                            │    credentials requis   │
   │                            ├─────────────────────────►
   │                            │ 4. LDAP Bind (username/pwd)
   │                            │                         │
   │                            │ 5. Réponse LDAP        │
   │                            │    + attributs user     │
   │                            │◄─────────────────────────┤
   │                            │                         │
   │ 6. Token JWT émis         │                         │
   │    (issuer=.../realms/uac)│                         │
   │◄────────────────────────────┤                         │
</code></pre>
<p><strong>Avantages de cette architecture (Multi-Realm + LDAP) :</strong></p>
<ul>
<li>✅ <strong>Source unique de vérité</strong> : Les LDAP universitaires restent maîtres des données</li>
<li>✅ <strong>Autonomie préservée</strong> : Chaque université gère ses propres comptes</li>
<li>✅ <strong>Isolation totale</strong> : Pas de collision possible entre universités</li>
<li>✅ <strong>Pas de duplication</strong> : Pas de double saisie des utilisateurs</li>
<li>✅ <strong>Synchronisation automatique</strong> : Changements LDAP reflétés dans Keycloak</li>
<li>✅ <strong>Performance</strong> : Cache local dans Keycloak pour accès rapide</li>
<li>✅ <strong>Sécurité</strong> : Mots de passe stockés uniquement dans les LDAP</li>
<li>✅ <strong>Évolutivité</strong> : Facile d'ajouter de nouveaux établissements</li>
<li>✅ <strong>Gouvernance locale</strong> : Chaque université garde le contrôle de ses utilisateurs</li>
<li>✅ <strong>Compatibilité applicative</strong> : Standard OIDC/SAML sans extensions propriétaires</li>
</ul>
<h3>1.5 Protocoles Standards Utilisés</h3>
<p>RBER Connect s'appuie sur des <strong>standards ouverts</strong> de l'industrie :</p>
<h4><strong>OpenID Connect (OIDC)</strong></h4>
<ul>
<li><strong>Nature :</strong> Couche d'identité au-dessus d'OAuth 2.0</li>
<li><strong>Format :</strong> JSON / REST</li>
<li><strong>Utilisation :</strong> Moderne, léger, recommandé pour nouvelles applications</li>
<li><strong>Token :</strong> JWT (JSON Web Token)</li>
<li><strong>Support :</strong> Applications web, mobiles, SPA (Single Page Applications)</li>
</ul>
<h4><strong>SAML 2.0</strong></h4>
<ul>
<li><strong>Nature :</strong> Standard XML pour fédération d'identité</li>
<li><strong>Format :</strong> XML / SOAP</li>
<li><strong>Utilisation :</strong> Applications d'entreprise legacy, systèmes académiques</li>
<li><strong>Token :</strong> SAML Assertion</li>
<li><strong>Support :</strong> Systèmes traditionnels, intégrations enterprise</li>
</ul>
<h4><strong>CAS (Central Authentication Service)</strong></h4>
<ul>
<li><strong>Nature :</strong> Protocole SSO académique</li>
<li><strong>Utilisation :</strong> Écosystème éducatif historique (optionnel)</li>
</ul>
<h3>1.6 Bénéfices pour les Établissements</h3>
<h4><strong>Pour les universités publiques béninoises</strong></h4>
<ul>
<li>✅ Authentification centralisée et sécurisée</li>
<li>✅ Réduction des coûts IT (pas de système IAM à maintenir)</li>
<li>✅ SSO entre toutes les applications académiques</li>
<li>✅ Support technique mutualisé par RBER</li>
<li>✅ Conformité RGPD et sécurité garantie</li>
</ul>
<h4><strong>Pour les universités privées et étrangères</strong></h4>
<ul>
<li>✅ Intégration rapide (quelques heures) sans développement complexe</li>
<li>✅ Pas d'infrastructure IAM à déployer</li>
<li>✅ Interopérabilité avec l'écosystème académique béninois</li>
<li>✅ Possibilité de garder leur propre IdP (identity brokering)</li>
<li>✅ Standards ouverts = liberté technologique</li>
</ul>
<h4><strong>Pour les utilisateurs finaux (étudiants, enseignants)</strong></h4>
<ul>
<li>✅ <strong>Un seul login</strong> pour toutes les applications</li>
<li>✅ Pas de multiples mots de passe à retenir</li>
<li>✅ Expérience utilisateur fluide</li>
<li>✅ Mobilité académique simplifiée (changement d'université)</li>
</ul>
<h3>1.7 Cas d'Usage Typiques</h3>
<h4><strong>Cas 1 : Université publique avec LDAP - intégration complète</strong></h4>
<pre><code>UAC (Université d'Abomey-Calavi)
│
├── LDAP UAC (source de vérité)
│   └── Gestion locale des utilisateurs (étudiants, enseignants, personnel)
│
└── RBER Connect (Realm UAC + LDAP Federation)
    │
    ├── Synchronisation LDAP → Keycloak
    │
    └── Applications connectées via SSO:
        ├── Moodle UAC
        ├── Portail étudiant
        ├── Bibliothèque numérique
        └── Système de gestion scolarité
</code></pre>
<p><strong>Mode opératoire :</strong></p>
<ol>
<li>Les administrateurs UAC créent les comptes dans leur LDAP</li>
<li>RBER Connect se synchronise automatiquement (toutes les heures)</li>
<li>Les utilisateurs se connectent avec leurs credentials LDAP via RBER Connect</li>
<li>SSO automatique vers toutes les applications</li>
</ol>
<p><strong>Avantages :</strong> Aucune double saisie, UAC garde le contrôle total de ses utilisateurs.</p>
<h4><strong>Cas 2 : Université privée SANS LDAP - gestion déléguée</strong></h4>
<pre><code>Université Privée XYZ (pas de LDAP existant)
│
└── RBER Connect (Realm XYZ sans LDAP Federation)
    │
    ├── Utilisateurs gérés directement dans Keycloak
    │   ├── Création manuelle par admin RBER/XYZ
    │   ├── OU auto-registration activée
    │   └── OU import CSV/API
    │
    └── Applications:
        └── Moodle XYZ
</code></pre>
<p><strong>Mode opératoire :</strong></p>
<ol>
<li>L'université privée n'a pas d'annuaire LDAP</li>
<li>RBER crée un realm dédié SANS fédération LDAP</li>
<li><strong>Deux options de gestion des comptes</strong> :
<ul>
<li><strong>Option A</strong> : Admin RBER ou admin délégué de l'université crée les comptes dans Keycloak</li>
<li><strong>Option B</strong> : Auto-registration activée (les étudiants créent leur propre compte)</li>
</ul>
</li>
<li>SSO vers les applications de l'université</li>
</ol>
<p><strong>Avantages :</strong> Pas besoin d'infrastructure LDAP coûteuse pour l'université privée.</p>
<h4><strong>Cas 3 : Université étrangère avec son propre IdP - fédération d'identité</strong></h4>
<pre><code>Université Partenaire (France, Sénégal...)
│
├── Leur propre IdP (Azure AD, Shibboleth, LDAP, etc.)
│   └── Gestion complètement autonome
│
└── Trust avec RBER Connect (Identity Brokering)
    │
    └── RBER Connect fait confiance à leur IdP
        │
        └── Accès aux ressources RBER:
            ├── Bibliothèque numérique partagée
            ├── Plateforme de recherche collaborative
            └── Ressources pédagogiques RBER
</code></pre>
<p><strong>Mode opératoire :</strong></p>
<ol>
<li>L'université partenaire garde son propre système d'authentification</li>
<li>RBER Connect établit une relation de confiance (SAML/OIDC federation)</li>
<li>Les étudiants étrangers se connectent avec leur login institutionnel</li>
<li>RBER Connect "brosse" l'authentification et donne accès aux ressources</li>
<li><strong>Aucune création de compte</strong> dans RBER Connect</li>
</ol>
<p><strong>Avantages :</strong> Fédération totale, mobilité académique facilitée, pas de gestion de comptes supplémentaires.</p>
<h4><strong>Comparaison des Modes</strong></h4>

Aspect | Univ. Publique (LDAP) | Univ. Privée (sans LDAP) | Univ. Étrangère (Federation)
-- | -- | -- | --
Annuaire | LDAP local | Keycloak natif | IdP distant
Gestion comptes | Admin local | Admin RBER/délégué | Admin distant
Synchronisation | LDAP → Keycloak | Directe Keycloak | Pas de synchro
Source de vérité | LDAP universitaire | RBER Connect | IdP partenaire
Autonomie | Totale | Partielle | Totale
Complexité | Moyenne | Faible | Élevée


<h4>Score Global</h4>
<pre><code>Multi-Realm:        15 ✅ / 2 ⚠️  = 88% 
Organizations:       2 ✅ / 15 ⚠️ = 12%

✅ RBER utilise Multi-Realm
</code></pre>
<h4>Cas d'Usage Appropriés</h4>
<p><strong>✅ Multi-Realm est adapté quand :</strong></p>
<ul>
<li>Vous avez plusieurs institutions <strong>complètement distinctes</strong> ✓</li>
<li>Chaque institution a son propre <strong>annuaire LDAP</strong> ✓</li>
<li>Vous voulez une <strong>isolation totale</strong> des données ✓</li>
<li>Vous voulez que chaque institution puisse <strong>gérer ses propres configurations</strong> ✓</li>
<li>Vous intégrez des <strong>applications legacy</strong> (Moodle, etc.) ✓</li>
<li>Vous voulez la <strong>meilleure sécurité</strong> possible ✓</li>
<li>👉 <strong>C'est exactement le cas de RBER avec UAC, UNSTIM, UP, UNA</strong></li>
</ul>
<p><strong>✅ Organizations serait adapté pour :</strong></p>
<ul>
<li>Des <strong>départements/divisions</strong> au sein d'une <strong>même organisation</strong></li>
<li>Un <strong>SSO unique</strong> pour toute l'organisation</li>
<li>Des <strong>applications modernes</strong> qui gèrent nativement les organizations</li>
<li>Un <strong>reporting global</strong> simplifié prioritaire</li>
<li>👉 <strong>Exemple : Différentes facultés d'UNE université, pas 4 universités distinctes</strong></li>
</ul>
<h4>Diagramme de Décision</h4>
<pre><code>                    ┌─────────────────────────────┐
                    │  Plusieurs institutions ?   │
                    └──────────┬──────────────────┘
                               │
                ┌──────────────┴───────────────┐
                │                              │
            OUI │                              │ NON
                │                              │
                ▼                              ▼
    ┌───────────────────────┐       ┌──────────────────┐
    │ Institutions           │       │ Départements     │
    │ complètement distinctes│       │ d'une même org   │
    │ (ex: 4 universités)    │       │ (ex: facultés)   │
    └───────────┬────────────┘       └────────┬─────────┘
                │                              │
                ▼                              ▼
    ┌───────────────────────┐       ┌──────────────────┐
    │ Annuaires LDAP         │       │ LDAP unique ou   │
    │ séparés ?              │       │ pas de LDAP ?    │
    └───────────┬────────────┘       └────────┬─────────┘
                │                              │
            OUI │                              │
                ▼                              ▼
    ┌───────────────────────┐       ┌──────────────────┐
    │ ✅ MULTI-REALM        │       │ ⚠️  ORGANIZATIONS │
    │                        │       │                   │
    │ Créer 1 realm par     │       │ 1 realm avec     │
    │ institution avec       │       │ organizations    │
    │ LDAP Federation       │       │                   │
    │                        │       │ (si apps le      │
    │ 👉 ARCHITECTURE RBER  │       │  supportent)     │
    └───────────────────────┘       └──────────────────┘
</code></pre>
<h4>Pourquoi RBER utilise Multi-Realm</h4>
<p><strong>Contexte RBER :</strong></p>
<ul>
<li>✅ 4 universités <strong>publiques distinctes</strong> : UAC, UNSTIM, UP, UNA</li>
<li>✅ Chacune a son propre <strong>annuaire LDAP</strong> administré localement</li>
<li>✅ Chacune veut garder <strong>l'autonomie</strong> sur ses utilisateurs</li>
<li>✅ Applications à intégrer : <strong>Moodle, PeerTube</strong> (standards OIDC/SAML)</li>
<li>✅ Besoin d'<strong>isolation forte</strong> pour la sécurité et la gouvernance</li>
</ul>
<p><strong>Avec Multi-Realm :</strong></p>
<pre><code>✅ UAC gère son LDAP → Realm UAC → Moodle UAC
   URL: https://elearning.uac.bj
   Auth: https://connect.rber.bj/realms/uac

✅ UNSTIM gère son LDAP → Realm UNSTIM → Moodle UNSTIM
   URL: https://elearning.unstim.bj
   Auth: https://connect.rber.bj/realms/unstim

✅ UP gère son LDAP → Realm UP → Moodle UP
   URL: https://elearning.univ-parakou.bj
   Auth: https://connect.rber.bj/realms/up

✅ UNA gère son LDAP → Realm UNA → Moodle UNA
   URL: https://elearning.una.bj
   Auth: https://connect.rber.bj/realms/una

→ Isolation totale, aucune collision, compatibilité maximale
</code></pre>
<h4>Ressources Complémentaires</h4>
<p><strong>Documentation Keycloak :</strong></p>
<ul>
<li>Realms: https://www.keycloak.org/docs/latest/server_admin/#_create-realm</li>
<li>Organizations: https://www.keycloak.org/docs/latest/server_admin/#organizations (feature preview)</li>
<li>Multi-tenancy patterns: https://www.keycloak.org/docs/latest/server_admin/#_multi-tenancy</li>
</ul>
<p><strong>Discussions Communautaires :</strong></p>
<ul>
<li>"Realms vs Organizations for Universities" - Keycloak Discourse</li>
<li>"Multi-tenant architecture best practices" - Keycloak GitHub Discussions</li>
</ul>
<p><strong>Articles de Référence :</strong></p>
<ul>
<li>"Keycloak Multi-Realm Architecture" - Red Hat Developer</li>
<li>"Identity Federation in Education" - InCommon/eduGAIN</li>
</ul>
<hr>
<h3>Annexe J : Checklist de Validation Architecturale</h3>
<p>Utilisez cette checklist pour valider le choix architectural :</p>
<pre><code class="language-yaml">Organisation: RBER Connect
Architecture: Multi-Realm
Date: [DATE]

CONTEXTE:
✅ Nombre d'institutions: 4 (UAC, UNSTIM, UP, UNA)
✅ Chaque institution a son propre LDAP
✅ Institutions juridiquement distinctes
✅ Besoin d'autonomie par institution
✅ Applications legacy à intégrer (Moodle, PeerTube)

CRITÈRES DE SÉCURITÉ:
✅ Isolation totale des données entre universités
✅ Gouvernance locale par institution
✅ Sécurité renforcée (compromission isolée)

CRITÈRES TECHNIQUES:
✅ Compatibilité OIDC/SAML standard
✅ Support complet des applications (Moodle, PeerTube)
✅ URLs dédiées par université
✅ Configuration LDAP indépendante par realm

CRITÈRES OPÉRATIONNELS:
✅ Architecture stable et éprouvée
✅ Documentation abondante
✅ Support communautaire fort
✅ Facilité de maintenance

ARCHITECTURE VALIDÉE: Multi-Realm
  └── Realm UAC    (ldap.uac.bj)
  └── Realm UNSTIM (ldap.unstim.bj)
  └── Realm UP     (ldap.univ-parakou.bj)
  └── Realm UNA    (ldap.una.bj)
</code></pre>
<hr>
<p><strong>Document préparé par RBER - Réseau Béninois pour l'Éducation et la Recherche</strong><br>
<strong>Dernière mise à jour:</strong> Octobre 2025<br>
<strong>Version:</strong> 1.0</p></body></html><!--EndFragment-->
</body>
</html>