# Mettre en ligne un site October CMS

- Exécuter les étapes dans l'ordre ; si l'une échoue, s'arrêter et montrer l'erreur.
- Remplacer partout `Mon site`, `www.monsite.fr`, `montheme` et les valeurs en `MAJUSCULES`.

## 1. Informations à demander

En une seule fois, avant toute modification :

- le **nom de domaine final** ;
- l'**email de contact**, et le **téléphone** s'il doit figurer sur le site ;
- l'**IP du serveur de production** ;
- s'il s'agit d'une **refonte**, l'URL de l'ancien site ;
- les **clés reCAPTCHA**, seulement si elles manquent dans Réglages > reCAPTCHA (Tailor `Config\Recaptcha`) ;
- le **dossier de production** : tout ce qui suit s'y applique, jamais à un site de dev qui doit continuer à tourner.

Chercher soi-même les autres informations sur l'entreprise (étape 5).

## 2. `.env` et CSS

Modifier ces clés, ou les ajouter si elles manquent, sans toucher aux autres :

```dotenv
APP_NAME="Mon site"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://www.monsite.fr
ACTIVE_THEME=montheme

CMS_ROUTE_CACHE=true
CMS_ASSET_CACHE=true
CMS_ASSET_MINIFY=false
CMS_TWIG_CACHE=true
CMS_SAFE_MODE=true
CMS_SECURITY_POLICY_V1=true
```

`CMS_ASSET_MINIFY` reste à `false`, car les bibliothèques sont déjà minifiées. Minifier donc le CSS du thème à la compilation, puis vider le cache :

```bash
cd themes/montheme
npm install
npm run css:build -- --minify
cd ../..
php artisan cache:clear
```

## 3. `robots.txt`

À créer à la racine du projet, avec le `BACKEND_URI` du `.env` à la place de `URI_BACKOFFICE` :

```txt
# Bloquer les scrapers très agressifs et outils SEO inutiles
User-agent: Bytespider
Disallow: /

User-agent: PetalBot
Disallow: /

User-agent: BLEXBot
Disallow: /

User-agent: *
# Autoriser toutes les ressources publiques
Allow: /
# Bloquer les pages utilitaires
Disallow: /app/
Disallow: /bootstrap/
Disallow: /config/
Disallow: URI_BACKOFFICE
Disallow: /tests/
Disallow: /vendor/

# Lien vers le plan du site
Sitemap: https://www.monsite.fr/sitemap.xml
```

## 4. `.htaccess`

- Décommenter `RewriteRule ^index\.php/(.*)$ /$1 [L,R=301]`
- Dans « Allowed folders », ajouter avant la `RewriteRule` : `RewriteCond %{REQUEST_FILENAME} !/robots.txt`

## 5. Entreprise et formulaires

Les informations de l'entreprise se saisissent dans Tailor `Config\Infos` et alimentent `/mentions-legales`.

1. Chercher sur [Pappers](https://www.pappers.fr) ou [Société.com](https://www.societe.com) : raison sociale, statut, adresse du siège, SIREN, numéro de TVA, capital, dirigeant (responsable de publication par défaut).
2. **Faire valider le résultat par l'utilisateur**, SIREN en premier (risque d'homonyme). Ne rien inventer : signaler ce qui est introuvable.
3. Remplir `Config\Infos`, avec aussi le domaine, l'email, le téléphone, le logo et le DPO. Vérifier l'hébergeur prérempli.
4. Sans téléphone ou sans DPO, retirer les passages correspondants de `content/{site}/mentions-legales/` : le texte affirme qu'un DPO est désigné auprès de la CNIL.
5. Contrôler `/mentions-legales` **déconnecté du backoffice** : connecté, les informations n'y sont pas injectées. Aucune variable `{company_…}` ne doit rester visible (champ vide dans `Config\Infos`).
6. Mettre la bonne adresse de réception des formulaires dans `notifyEmail` (`blueprints/forms/contact.yaml`).
7. Vérifier que Tailor `Config\Recaptcha` est rempli : clé de site, ID du projet Google Cloud et clé API.

## 6. Interface admin

Dans Réglages > Personnaliser l'interface d'administration (`Backend\Models\BrandSetting`) : nom du site, logo, logo du menu et favicon.

## 7. SEO

- [ ] **Sitemap** : remplir le modèle Tailor existant `Seo\Sitemap` (pages publiques et contenus dynamiques, sans les pages en `noindex`), puis contrôler `/sitemap.xml`. Ne pas créer de fichier `sitemap.xml`
- [ ] **Favicon et image OG** (partage sur les réseaux sociaux, 1200 × 630 px) : renseignés dans Tailor `Seo\Config`, sinon les récupérer dans le Figma
- [ ] **Metas title et description** : rédigées et vérifiées sur toutes les pages, fixes et dynamiques (voir « Contenus » dans [CLAUDE.md](CLAUDE.md))
- [ ] **URLs** : courtes, lisibles et cohérentes entre elles. En cas de refonte, lister les URLs de l'ancien site avant sa coupure et rediriger en 301 celles qui changent, avec le plugin Redirect
- [ ] **Audit SE Ranking**, objectif **> 90** : vérifier la structure des titres, les metas, les `alt` des images, etc.

## 8. Serveur et domaine

Étapes de l'utilisateur : lui donner les valeurs, puis attendre sa confirmation.

- **Plesk** : optimiser les réglages PHP du domaine (version, OPcache, `memory_limit`)
- **DNS, champ A** : l'IP de production
- **DNS, champ TXT** : `v=spf1 a mx include:spf.publipresse.ovh ~all`. Si un SPF existe déjà, le compléter : il ne doit y en avoir qu'un.
- **reCAPTCHA** : autoriser le domaine final dans Google Cloud

## 9. Tests

Une fois le domaine actif :

- [ ] HTTPS fonctionne ; `http://` et la variante avec ou sans `www` redirigent vers l'URL finale
- [ ] Le captcha fonctionne, et chaque formulaire arrive bien à la bonne adresse
- [ ] Aucune erreur dans la console du navigateur, sur chaque type de page
- [ ] Lighthouse, page d'accueil au minimum : **> 90 sur PC**, **> 80 sur mobile**

## 10. Nettoyage

Une fois les tests validés. **Demander l'accord de l'utilisateur avant chaque suppression.**

- [ ] Supprimer les archives et sauvegardes du dossier de production (`.zip`, `.sql`, `.bak`…)
- [ ] Faire désactiver par l'utilisateur l'ancien serveur et le site de dev

Terminer par un résumé : ce qui est fait, ce qui reste à faire, les scores obtenus.
