# Thème publipresse-tailwind

Starter theme October CMS 4 (Laravel 12, PHP 8.3) de Publipresse, dont dérivent les thèmes clients.

Avant de coder, utiliser le MCP **Laravel Boost** : `get-theme-structure`, `get-blueprints`, `get-plugin-registration` (architecture), `search-october-docs` (doc Twig, Tailor, AJAX), `last-error`, `read-log-entries`, `browser-logs` (debug).

## Stack front

Tailwind 4, AlpineJS (collapse, mask, anchor), Lenis (scroll), GSAP + ScrollTrigger, Swiper, Fancybox (lightbox).

- Tout est chargé dans `partials/layout/assets.htm` : ne pas recharger une lib ailleurs.
- Navigation via **Turbo** : le JS s'initialise sur `page:loaded` (et `ajax:update-complete` si besoin), jamais sur `DOMContentLoaded`.

## CSS (`assets/css/`)

| Fichier | Contenu |
| --- | --- |
| `config.css` | Point d'entrée : imports, `@source`, `@theme` (design system) |
| `base.css` | Styles par défaut des éléments HTML |
| `components.css` | Composants du thème |
| `utilities.css` | Classes utilitaires custom |
| `overrides.css` | Surcharges (libs tierces, plugins) |
| `tailwind.css` | **Compilé, ne jamais l'éditer** |

- Compiler depuis le dossier du thème : `npm run css:build` (ou `css:watch`).
- Faire le design au maximum en classes Tailwind, **sans valeurs arbitraires** (`h-[705px]`) : prendre la classe la plus proche, quitte à arrondir de quelques pixels. Une valeur récurrente absente de Tailwind devient une variable du `@theme`.
- Les éléments très réutilisés (boutons, tags, titres de section…) deviennent des composants dans `components.css`, écrits avec `@apply`. **Une seule règle par composant**, états et responsive inclus (pas de `.btn:hover` séparé) ; une variante = une classe complémentaire :

```css
@layer components {
    .btn {
        @apply inline-flex items-center px-4 py-2 rounded-md transition-colors;
    }

    .btn-primary {
        @apply bg-primary text-white hover:bg-primary/80;
    }
}
```

## JS (`assets/js/`)

- `core.js` : initialisations communes du starter. `custom.js` : **JS du projet, à écrire ici**. Déjà chargé et branché sur `page:loaded` : ne pas créer d'autre fichier.
- Une fonctionnalité = **une fonction courte au nom explicite** (`initStickyHeader()`), appelée depuis `initCustom()` et rangée dans l'ordre des appels. Pas de code en vrac dans `initCustom()`.
- Exception : le JS propre à un partial reste dans ce partial.

## Partials (`partials/`)

**Toujours réutiliser les partials fournis** plutôt que réécrire le HTML ; lire les `props` en tête de fichier avant usage.

- `layout/` : `assets`, `core` (404, maintenance…), `header`, `footer`, `meta`, `popup`
- `ui/` : `alert`, `flash` (messages October), `input`, `textarea`, `select`, `checkbox`, `file`, `recaptcha`, `image` (resize intégré), `modal`

Pour les blocs du projet :

- Un bloc qui revient, même avec de petites variantes = **un partial** avec des `props`, jamais de HTML copié entre pages.
- Injecter du HTML (boutons, médias…) via des placeholders. `body` est obligatoire dans l'appel dès qu'il contient un `{% put %}` :

    ```twig
    {% partial 'blocks/hero' title="…" reverse=true body %}
        {% put actions %}<a href="…" class="btn">…</a>{% endput %}
    {% endpartial %}
    ```

    Côté partial : `{% placeholder actions %}`, conditionné par `hasPlaceholder('actions')`.
- Un partial est **autonome** : son JS spécifique (GSAP, Swiper…) va dans `{% put scripts %}`, ses styles impossibles en Tailwind dans `{% put styles %}`. Code commun à toutes les instances : `{% put scripts once %}`.

## Contenus

- **Dynamiques** (actualités, équipe…) : **Tailor**. Créer les blueprints sur le modèle de ceux fournis dans `blueprints/` : `config/` (`infos` légales, `recaptcha`, `socials`), `forms/contact`, `seo/` (`config`, `matomo`, `sitemap`), `popup`.
- **Statiques modifiables par le client** : plugin **Publipresse.Tiptap** (modes et propriétés : `plugins/publipresse/tiptap/README.md`).

    ```twig
    {% component 'editor' file="home/hero/title" mode="simple" tag="h1" class="text-5xl" %}
    {% component 'editor' file="home/hero/image" mode="image" width=1600 height=900 class="w-full" %}
    ```

    - `file` = `page/section/element`, enregistré dans `content/{site}/{file}.htm`. Contenu commun à plusieurs pages : `global/` (ex. `global/footer/…`).
    - Les classes de mise en forme restent dans l'appel, pas dans le contenu.
- **Images** : dans `storage/app/media`, un sous-dossier par page.
- **Metas** : title et description sur **toutes** les pages. Le préfixe et le suffixe de `Seo\Config` s'ajoutent automatiquement au title : ne pas les répéter. Pages fixes : settings de la page (`meta_title`, `meta_description`…). Contenus Tailor : placeholders :

    ```twig
    {% put meta_title = post.title %}
    {% put meta_description = post.excerpt %}
    {% put og_image = post.image.path %}
    ```

## Intégration Figma

L'utilisateur fournit **un seul lien, celui de la maquette globale** : parcourir le fichier via le MCP, ne pas demander un lien par page ou section.

1. **Vérifier l'accès** (`whoami`, `get_metadata`). En cas d'échec, **s'arrêter et prévenir l'utilisateur**.
2. **Analyser toute la maquette** : lister les pages, repérer les blocs identiques ou similaires.
3. **Définir le design system** dans le `@theme` : couleurs, typos, tailles, espacements, radius, ombres, container, breakpoints. Partir des variables Figma (`get_variable_defs`) si elles existent.
4. **Créer les partials** des blocs récurrents, puis les composants CSS.
5. **Intégrer section par section**, jamais une page entière d'un coup : récupérer le nœud (`get_design_context` + `get_screenshot`), intégrer, comparer au screenshot.
6. Créer les blueprints Tailor et brancher les contenus éditables.

## Mise en ligne

Adapter `Mon site`, `www.monsite.fr` et `montheme` au projet.

### 1. `.env`

Modifier uniquement ces clés :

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

### 2. `robots.txt`

À créer à la racine du projet (à côté de `index.php`) :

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
Disallow: /backend
Disallow: /tests/
Disallow: /vendor/

# Lien vers le plan du site
Sitemap: https://www.monsite.fr/sitemap.xml
```

### 3. `.htaccess`

- Décommenter la redirection de `/index.php/path` : `RewriteRule ^index\.php/(.*)$ /$1 [L,R=301]`
- Dans « Allowed folders », ajouter avant la `RewriteRule` : `RewriteCond %{REQUEST_FILENAME} !/robots.txt`

### 4. SEO

- [ ] **Sitemap** : remplir Tailor `Seo\Sitemap` (pages publiques et contenus dynamiques), puis contrôler `/sitemap.xml`
- [ ] **Favicon et image OG** (1200 × 630 px) : renseignés dans Tailor `Seo\Config`, sinon les récupérer dans le Figma
- [ ] **Metas title et description** : rédigées et vérifiées sur toutes les pages, fixes et dynamiques (voir « Contenus »)
- [ ] **Audit SE Ranking**, note **> 90** : structure des titres, metas, `alt` des images, etc.

### 5. Tests

- [ ] Captcha et formulaires de contact fonctionnels
- [ ] Lighthouse **> 90 sur PC**, **> 80 sur mobile**
