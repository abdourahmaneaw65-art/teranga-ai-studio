# Style Forge v5 — Studio Réalisateur & Maison d'Art

Application HTML **100 % autonome** : un seul fichier, aucun serveur, aucune dépendance, aucune installation. Ouvrez-le dans Chrome, collez une clé API, chargez une photo de référence, et générez des dizaines de scènes avec le même visage dans des esthétiques de cinéma, de photographie, de couture, de beaux-arts et de street art. Chaque image peut ensuite être développée en arborescence de variantes.

---

## Table des matières

1. Ce que fait le code
2. Architecture technique
3. Comment obtenir une clé API Agnès (payante)
4. Toutes les options de l'application
5. Démarrage rapide
6. 10 prompts de réutilisation du code source

---

## Ce que fait le code

Style Forge est un studio de génération d'images par IA conçu pour un réalisateur. Le principe :

- **Une photo de référence** (visage, ou visage + tenue) est chargée en local.
- Le script pioche dans une **base de ~105 plans pré-rédigés** (prompts professionnels en anglais) répartis en 12 modes.
- Chaque plan est envoyé à une API de génération d'images (Agnès AI) avec la photo en référence. Le visage est préservé par une règle d'identité stricte.
- Chaque image générée devient une **branche** : on peut la reprendre comme nouvelle référence et générer des variantes enfants (pose, décor, duo, lumière, cadrage, texte...).
- Tout est **persisté localement** (IndexedDB) : images, séries, historique, réglages. Aucune donnée ne quitte la machine sauf les requêtes API.

Le moteur envoie toujours comme source l'URL de l'image parente (convertie en dataURL) — jamais la photo d'origine — ce qui garantit une cohérence visuelle sur des arbres profonds.

---

## Architecture technique
   Élément | Détail |
 |---|---|
 | Langage | HTML + CSS + JavaScript vanilla (ES5), aucun framework |
 | Stockage | IndexedDB (store `styleforge5`) + localStorage (`sf5_*`) |
 | Réseau | `fetch` vers `https://apihub.agnes-ai.com/v1` (compatible OpenAI) |
 | Modèle image | `agnes-image-2.1-flash` (configurable) |
 | Modèle texte | `agnes-2.5-flash` (configurable, pour les prompts générés dynamiquement) |
 | Endpoints appelés | `/images/generations`, `/chat/completions` |

### Modules principaux

- `st` — état global (réglages, file, workers, séries).
- `idbOpen / idbPut / idbGet / idbGetAll / idbDel` — couche de persistance IndexedDB.
- `apiFetch / genImage / callText` — couche API avec réessais.
- `pickStyle / fresh / buildPrompt` — sélection de plans et construction des prompts à partir de gabarits éditables.
- `makeNodeHTML / bindNode / renderSeries / insertNode` — rendu de l'arbre de variantes (fil de branchement, compteur de descendants, repli/dépli).
- `spawnChild` + actions — variantes : `var` (variation), `duo` (duo avec artiste), `cast` (personnages originaux), `solo` (solo re-cadré), `decor` (décor seul), `cine` (recadrage cinéma), `hook` (visuel d'abonnement), prompt libre, suppression.
- `dlImage / uniqueName / downloadSelected` — téléchargement individuel et par lot (noms uniques horodatés, intervalle 450 ms entre fichiers).
- `parseJson` — parsing robuste des réponses du modèle texte.
- Pool de workers avec **rotation de clés** (la moins sollicitée d'abord), cooldown 65 s sur erreur 429, clé marquée morte après 3 échecs 401/403, réessais sur erreurs 5xx.

---

## Comment obtenir une clé API Agnès (payante)

Le code est compatible avec la passerelle Agnès AI, qui expose des modèles au format OpenAI.

1. **Créer un compte** sur [agnes-ai.com](https://www.agnes-ai.com/). Des crédits gratuits sont proposés à l'inscription pour tester.
2. **Accéder au dashboard développeur** (section API / API keys).
3. **Souscrire un plan payant** ou recharger des crédits selon la tarification affichée dans votre espace de facturation. Les limites de débit (RPM) et les quotas dépendent du plan et des permissions de la clé.
4. **Générer une clé API**. Elle s'utilise avec le préfixe attendu par l'app (clé de type `sk-...`).
5. Dans Style Forge : bouton **⚙️ Admin → API**, collez la ou les clés, vérifiez l'endpoint `https://apihub.agnes-ai.com/v1`, les modèles `agnes-image-2.1-flash` (image) et `agnes-2.5-flash` (texte), puis sauvegardez.

Sécurité : ne partagez jamais vos clés et ne les exposez pas dans un dépôt public ; elles sont stockées localement par l'app dans votre navigateur uniquement.

> L'application accepte n'importe quelle clé et n'importe quel endpoint au format OpenAI : elle fonctionne aussi avec Mistral AI (`https://api.mistral.ai/v1`) ou tout autre fournisseur compatible.

---

## Toutes les options de l'application

### Réglages de génération
 | Option | Valeurs | Rôle |
 |---|---|---|
 | Mode | 12 modes (voir ci-dessous) ou « Tout mélangé » | Sélectionne la famille esthétique |
 | Lot | nombre | Nombre d'images à générer d'un coup |
 | Format | Carré 1:1, Portrait 9:16 | Ratio de sortie |
 | Qualité | 1K, etc. | Résolution |
 | Clonage complet | case à cocher | Visage seul, ou visage + coiffe + vêtements conservés (seuls pose, lieu, lumière, cadrage changent) |
 | Duo | none / artiste / partenaire | Génère une seconde personne dans l'image |
 | Espace personnel | 0 – 1 | Probabilité de saut spatial (changement de décor) |
 | Mode texte | never / sometimes / always | Fréquence d'ajout de texte dans l'image |
 | Intervalle | 500 – 20000 ms | Pause entre requêtes |
 | Workers par clé | 1 – n | Requêtes parallèles par clé API |

### Les 12 modes (~105 plans)
 | Mode | Contenu |
 |---|---|
 | 🎥 Cinéma | Wes Anderson, Kubrick, Hitchcock, Tarantino, Villeneuve, Lynch, Wong Kar-wai, Kurosawa, Bong Joon-ho, Nolan, Refn, Film noir 40s, Néoréalisme italien, Tarkovski, Nouvelle vague, Malick |
 | 📸 Grands photographes | Leibovitz, McCurry, Avedon, Newton, Lindbergh, Leiter, Maier, Salgado, Cartier-Bresson, Araki, Parr, Sherman |
 | 🔍 Studio Harcourt | Classique, dramatique clair-obscur, glamour années 40, contemporain |
 | 👗 Haute couture | Chanel, Dior, Gaultier, Yamamoto, Margiela, Balenciaga, Armani, Comme des Garçons |
 | 🖼️ Beaux-arts & matériaux | Pochoir, claymation, marbre, bronze, fresque, huile, Caravage, Vermeer, sumi-e, aquarelle, gouache, fusain, mosaïque, vitrail, origami, papier découpé, gravure bois, eau-forte, raku, terre cuite, low poly, verre |
 | 🧱 Street art | Banksy, wildstyle, wheatpaste, sticker, mosaïque de rue, yarn bombing, pochoir multicolore, graffiti inversé, fresque monumentale, paste-up, projection lumineuse, lavis urbain |
 | 💣 Affiches | Punk, constructivisme, suisse, Bauhaus, Art déco, Mucha, Ukiyo-e, VHS 80s, Dada, psychédélique 60s |
 | 📚 Illustration / BD | Ligne claire, Golden Age, plume & encre, gravure victorienne, Mucha, flat moderne |
 | 🌸 Manga / Anime | Seinen, Ghibli, Shinkai, anime rétro 80s |
 | 🔬 Hyperréalisme | Portrait photoréaliste, macro peau, réalisme hollandais, éditorial magazine |
 | 🌀 Hyper-illustration | Kruger, Hockney, Basquiat, Kahlo, Magritte, Escher, Beardsley, Klimt |
 | 📱 Abonnement / Promo | Visuel TikTok, Follow/Like/Comment, promo sobre, éditorial people — overlay texte paramétrable, 9:16 forcé |

### Actions sur chaque image

Variation raffinée · Duo · Personnages originaux (cast) · Solo · Décor seul · Recadrage cinéma · Visuel d'abonnement · Prompt libre · Suppression · Téléchargement.

### Administration (⚙️)

- **API** : endpoint, clés multiples (rotation auto, cooldown 65 s sur 429, clé morte après 3× 401/403), modèles image et texte.
- **Prompts** : tous les gabarits sont éditables — règle visage, clonage complet, expression, variation, duo, personnages, saut spatial, texte vêtement, overlay abonnement, décor seul, qualité (règle anti-tapage intégrée : compositions sobres, intellectuelles, jamais criardes).
- **Textes** : contenu de l'overlay du mode Abonnement.
- **Sessions** : historique des séries, restauration, suppression.
- **Stats** : compteur de plans par mode.

### Divers

- Sélection multiple avec cases à cocher et téléchargement en lot.
- Noms de fichiers uniques : catégorie + style + horodatage + compteur.
- Persistance complète entre sessions (IndexedDB + localStorage).
- Interface sombre optimisée mobile (Chrome), viewport verrouillé.

---

## Démarrage rapide

1. Téléchargez le fichier HTML.
2. Ouvrez-le dans Chrome (double-clic, fichier local — aucune autre étape).
3. ⚙️ Admin → API : collez vos clés Agnès (préfixe `sk-`), sauvegardez.
4. Chargez votre photo de référence.
5. Choisissez un mode, un lot, cliquez sur Générer.
6. Cliquez sur une image pour la développer en branches.

> Note : les aperçus intégrés peuvent bloquer le réseau. Le fichier doit être ouvert directement dans un navigateur.

---

## 10 prompts de réutilisation du code source

Le code est conçu comme un squelette réutilisable (pool de workers, arbre de variantes, IndexedDB, gabarits de prompts éditables). Voici 10 prompts complets à donner à un LLM pour le réorienter vers d'autres usages artistiques, professionnels ou de monétisation. Dans chaque cas, fournissez le code source v5 comme base et exigez une réécriture complète du fichier sans dégradation.

### 1. Agence immobilière d'exception — valorisation de biens
> « Réécris intégralement ce code source en un outil "Immo Forge" pour agences immobilières haut de gamme : l'image de référence devient un bien immobilier (façade, intérieur) ; les 12 modes deviennent des styles de mise en valeur (golden hour, architecture white-on-white, intérieur scandinave, luxueux classique, render 3D photoréaliste, vue aérienne, homestaging virtuel, avant/après rénovation, hiver chaleureux, ambiance cozy, skyline nocturne, vitrine commerciale) ; l'arbre de variantes permet de décliner chaque pièce en déclinaisons saisonnières ; ajoute un export par lot nommé selon le bien (référence + pièce + style) pour alimenter un site d'annonce. »

### 2. Studio de mode — book et défilés
> « Réécris intégralement ce code en "Atelier Forge" pour stylistes et maisons de mode : la photo de référence est un croquis ou une photo de vêtement porté ; les modes deviennent des univers de shooting (lookbook studio fond papier, éditorial magazine, rue Tokyo nuit, désert minimaliste, backstage défilé, campagne parfum, grand angle silo, détail matière macro, fitting atelier, look film argentique) ; le clonage complet doit préserver le vêtement et faire varier le mannequin, la pose et le lieu ; ajoute un export en planche-contact PDF prête à envoyer à un client. »

### 3. Auteur de livres illustrés — bible visuelle
> « Réécris intégralement ce code en "Tome Forge" pour auteurs-illustrateurs : la photo de référence devient un personnage du livre ; chaque plan génère le même personnage dans des techniques (aquarelle, gouache, gravure, crayonné, flat design, noir et blanc expressionniste) et des registres narratifs (scène calme, tempête, nuit d'hiver, marché, bataille, rêve, souvenir, voyage) ; l'arbre sert à construire la cohérence du personnage sur 30 chapitres ; ajoute la génération de couverture avec typographie paramétrable et un export dossier par chapitre. »

### 4. Monétisation — générateur de calendriers personnalisés
> « Réécris intégralement ce code en "Calendar Forge", produit vendable : l'utilisateur charge une photo et génère 12 visuels (un par mois) via des modes calendaires (neige de janvier, fleurs d'avril, plage d'août, vendanges d'octobre, fêtes de décembre...) ; ajoute une grille 12 mois avec l'année courante, un module de texte de dédicace, un export haute résolution par mois, et une page de prévisualisation du calendrier final assemblé prêt à imprimer sur un service type Printful. »

### 5. Monétisation — usine à portraits d'affichage social
> « Réécris intégralement ce code en "Persona Forge" pour créateurs de contenu qui vendent des packs de portraits : conserve le pool de workers et la rotation de clés ; les modes deviennent des packs commercialisables (portraits corporate LinkedIn, photos de profil artistiques, avatars anime, portraits peints, ambiance podcast, caricature sobre, portrait studio, style magazine) ; ajoute un module d'export ZIP par pack avec licence d'usage paramétrable et un compteur de crédits API consommés pour fixer un prix de revient par pack. »

### 6. Formation professionnelle — générateur de visuels pédagogiques
> « Réécris intégralement ce code en "Lesson Forge" pour formateurs et infopreneurs : la référence devient le visage du formateur ; les modes deviennent des mises en scène pédagogiques (présentation face caméra, tableau blanc, interview podcast, plan bureau expert, schéma explicatif avec le formateur en surimpression, visuel de vente de webinaire, annonce de masterclass, rappel d'email, couverture de module, citation mise en scène) ; le mode Hook garde son overlay texte paramétrable pour les visuels de promotion payante ; ajoute un export aux formats 16:9 (slide), 1:1 (post), 9:16 (story) pour chaque visuel. »

### 7. Musique et artistes — visuels d'album et de scène
> « Réécris intégralement ce code en "Sound Forge" pour musiciens indépendants : la référence devient la photo de l'artiste ou de la pochette ; les modes deviennent des univers visuels d'album (portrait pochette analogique, ambiance concert live, clip néon, folklore, black metal n&b, électro minimaliste, jazz club, affiche de tournée avec dates paramétrables, visuel single, backstabs) ; l'arbre sert à décliner la pochette en visuels de diffusion sur plateformes de streaming ; ajoute l'export carré 3000x3000 avec le titre de l'album en typographie paramétrable. »

### 8. Gaming et monétisation de communauté
> « Réécris intégralement ce code en "Avatar Forge" pour streameurs et créateurs de skins : la référence devient l'avatar du joueur ; les modes deviennent des styles de marché (hero splash art, carte à collectionner avec cadre et rareté, emblème de guilde, bannière de chaîne, miniature YouTube énergique, emote carrée, téléphone de chargement de jeu, poster Classé, pixel art, statuette collector) ; ajoute la génération de variantes de rareté (commune à légendaire) avec bordures dorées, un module de texte pour le pseudo du joueur, et un export groupé par taille de plateforme. »

### 9. Architecture et design d'intérieur — moodboards clients
> « Réécris intégralement ce code en "Mood Forge" pour architectes d'intérieur : la référence devient une esquisse, un plan ou une photo d'état des lieux ; les modes deviennent des partis pris (japonisme, wabi-sabi, brutalisme chaleureux, haussmannien contemporain, scandinave, méditerranéen, loft industriel, rétro futuriste, atelier d'artiste, boutique hôtel) ; l'arbre sert à décliner chaque proposition d'aménagement en variantes de matériaux et de lumières ; ajoute la génération de vignettes légendées et un export en planche de moodboard présentable au client. »

### 10. Cuisine et industrie de la restauration
> « Réécris intégralement ce code en "Plate Forge" pour restaurants, traiteurs et créateurs de contenu culinaire : la référence devient une photo de plat ; les modes deviennent des esthétiques de présentation (brasserie française, bento, street food de nuit, nature morte flamande sur bois, food macro gourmande, sobre assiette blanche étoilée, terrasse ensoleillée, table de fête, plan de travail en action, visuel carte de menu) ; ajoute un module d'overlay pour le prix et le nom du plat, un export par lot nommé selon la carte du restaurant, et la génération automatique d'un visuel de couverture de menu. »

---

## Licence et usage

Projet personnel. Les clés API restent la propriété de leurs détenteurs. Vérifiez les conditions d'utilisation du fournisseur d'API quant aux images de personnes réelles avant toute utilisation commerciale.
