# Installer October CMS pour un nouveau projet

- Exécuter les étapes dans l'ordre ; si une commande échoue, s'arrêter et montrer l'erreur.
- Remplacer partout `monsite` et les valeurs en `MAJUSCULES`.
- Mots de passe et clé de licence : les utiliser uniquement dans les commandes prévues, ne jamais les réafficher ni les enregistrer.

## 1. Informations à demander

En une seule fois :

- le **nom du projet** (`monsite`), qui sera aussi le nom du thème ;
- le **sous-domaine complet** (`SOUS_DOMAINE`) et son dossier sur le serveur (`DOSSIER_DU_SITE`) ;
- l'**URI du backoffice** (`URI_BACKOFFICE`, avec le `/` initial) ;
- l'**identifiant du projet October** (`CLE_PROJET`, sa clé de licence) ;
- le **compte admin** : prénom, nom, email, identifiant et mot de passe.

Faire aussi confirmer que l'utilisateur a :

- créé le sous-domaine dans Plesk, avec `SOUS_DOMAINE/httpdocs` comme racine du document ;
- [créé le projet October](https://octobercms.com/account/project/create), avec les plugins [Redirect](https://octobercms.com/plugin/vdlp-redirect) et [Responsive Images](https://octobercms.com/plugin/offline-responsiveimages).

Base de données : **SQLite**, sauf indication contraire.

## 2. Installer October

Hors du serveur, demander l'accès SSH.

```bash
cd DOSSIER_DU_SITE
ls -A
```

Le dossier doit être vide. Sinon, montrer son contenu et demander avant de supprimer quoi que ce soit.

```bash
composer create-project october/october .
```

Ne pas lancer `october:install`, qui est interactif. Modifier ces clés du `.env` :

```dotenv
APP_URL=https://SOUS_DOMAINE
APP_LOCALE=fr
BACKEND_URI=URI_BACKOFFICE

DB_CONNECTION=sqlite
DB_DATABASE=storage/database.sqlite
```

Installer les modules, créer les tables et retirer le thème de démo :

```bash
touch storage/database.sqlite
php artisan project:set CLE_PROJET
php artisan october:build
php artisan october:migrate
php artisan october:fresh --force
```

Créer le compte admin (une apostrophe dans le mot de passe s'écrit `'\''`) :

```bash
ADMIN_PASSWORD='ADMIN_MOT_DE_PASSE' php artisan tinker --execute '
$password = getenv("ADMIN_PASSWORD");
if (Backend\Models\User::count() === 0) {
    Backend\Models\User::createDefaultAdmin([
        "first_name" => "ADMIN_PRENOM",
        "last_name" => "ADMIN_NOM",
        "email" => "ADMIN_EMAIL",
        "login" => "ADMIN_LOGIN",
        "password" => $password,
        "password_confirmation" => $password,
    ]);
}
echo Backend\Models\User::pluck("login");
'
```

## 3. Installer le thème

Installer le starter, le cloner sous le nom du projet, puis supprimer l'original :

```bash
php artisan theme:install publipresse.tailwind --from=https://github.com/publipresse/oc-tailwind-theme.git --want=dev-main --no-lock
php artisan theme:copy publipresse-tailwind monsite
php artisan theme:remove publipresse-tailwind
php artisan theme:use monsite
```

Mettre `ACTIVE_THEME=monsite` dans le `.env`, puis installer les dépendances et compiler le CSS, qui n'est pas versionné :

```bash
cd themes/monsite
npm install
npm run css:build
cd ../..
```

Dans `themes/monsite` :

- supprimer `.themelock` s'il existe ;
- si `.git` existe, il pointe vers le dépôt du starter : le signaler et ne rien pousser.

## 4. Installer les plugins

```bash
php -d memory_limit=-1 artisan project:sync
php artisan plugin:install Publipresse.TipTap --from=https://github.com/publipresse/oc-tiptap-plugin.git --want=dev-main
php artisan plugin:install Publipresse.TwigExtensions --from=https://github.com/publipresse/oc-twigextensions-plugin.git --want=dev-main
php artisan plugin:install Publipresse.Dashboard --from=https://github.com/publipresse/oc-dashboard-plugin.git --want=dev-main
php artisan tailor:migrate
```

## 5. Régler le site et Responsive Images

```bash
php artisan tinker --execute '
$site = System\Models\SiteDefinition::where("is_primary", true)->firstOrFail();
$site->name = "Français";
$site->code = "fr";
$site->locale = "fr";
$site->save();

OFFLINE\ResponsiveImages\Models\Settings::set([
    "dimensions" => "300,600,900,1200,1500,1800,2100",
    "allowed_extensions" => "jpg,jpeg,png",
    "webp_enabled" => false,
    "alternative_src" => "src",
    "alternative_src_set" => "srcset",
]);

dump($site->fresh()->only(["name", "code", "locale"]), OFFLINE\ResponsiveImages\Models\Settings::instance()->value);
'
```

## 6. Installer Laravel Boost

`boost.json` évite les questions de l'installateur. Boost écrit ses consignes dans `AGENTS.md`, que `CLAUDE.md` importe :

```bash
composer require october/boost --dev
echo '{"agents":["claude_code"],"cloud":false,"packages":["october/boost"]}' > boost.json
php artisan boost:install --guidelines --skills --mcp --no-interaction
[ -e CLAUDE.md ] || echo '@AGENTS.md' > CLAUDE.md
```

Le MCP n'est disponible qu'après redémarrage de la session Claude : le dire à l'utilisateur.

## 7. Contrôler

- [ ] L'accueil et le backoffice s'affichent sans erreur (sinon, lire `storage/logs/`)
- [ ] `monsite` est le thème actif et son CSS est chargé
- [ ] `php artisan plugin:list` affiche Redirect, Responsive Images, TipTap, TwigExtensions et Dashboard
- [ ] `AGENTS.md` contient la section `october/boost` et `.mcp.json` le serveur `laravel-boost`
- [ ] L'utilisateur arrive à se connecter au backoffice et a enregistré le compte dans LastPass

Terminer par un résumé de ce qui est fait et de ce qui reste à faire.
