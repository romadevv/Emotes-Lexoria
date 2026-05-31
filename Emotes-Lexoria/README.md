# Système d'Emotes — Lexoria

Système complet d'emojis/emotes personnalisés pour un serveur Minecraft RP/survie, combinant deux plugins : **ItemsAdder** pour créer les emotes, et **DeluxeMenus** pour les afficher et les gérer en jeu depuis une interface graphique.

---

## Contexte technique

### ItemsAdder
Plugin Minecraft qui permet d'injecter du contenu custom dans le jeu via un **resource pack** : nouvelles textures, nouveaux sons, nouveaux modèles 3D, et surtout des **font images** — des caractères Unicode remplacés par des images pixel art. C'est ce mécanisme qui permet d'afficher des emojis dans le chat Minecraft.

Quand un joueur tape `:bronze:` dans le chat, le plugin remplace automatiquement ce texte par l'image correspondante, visible par tous les joueurs qui ont le resource pack installé.

### DeluxeMenus
Plugin de création d'inventaires interactifs (GUI). Utilisé ici pour créer une **galerie d'emotes** que les joueurs peuvent parcourir, voir leur statut (verrouillé / déverrouillé), et apprendre la commande à taper pour utiliser chaque emote.

---

## Structure des fichiers

```
Emotes-Lexoria/
│
├── ItemsAdder/                          → Définition des emotes (textures + permissions)
│   └── Contents/emotes/
│       ├──  emoticone/configs/
│       │   ├── config.yml               → Emotes génériques (visages, coeurs, réactions)
│       │   └── categories.yml           → Groupe "Emoticone" dans le menu ItemsAdder natif
│       ├── environnement/configs/
│       │   ├── config.yml               → Emotes thème nature (plantes, zones, paysages)
│       │   └── categories.yml           → Groupe "Environnement"
│       ├── familier/configs/
│       │   ├── config.yml               → Emotes thème animaux (poulet, cochon, renard...)
│       │   └── categories.yml           → Groupe "Familier"
│       └── lexoria/configs/
│           ├── config.yml               → Emotes thème steampunk propres au serveur
│           └── categories.yml           → Groupe "Lexoria"
│
└── DeluxeMenus/
    ├── config.yml                       → Enregistrement de tous les menus
    └── gui_menus/emotes/
        ├── emote.yml                    → Menu principal : choix de la collection
        ├── environnement/
        │   ├── emoteenvironnement.yml   → Collection Environnement (page 1)
        │   └── emoteenvironnement2.yml  → Collection Environnement (page 2)
        ├── familier/
        │   ├── emotefamilier.yml        → Collection Familier (page 1)
        │   └── emotefamilier2.yml       → Collection Familier (page 2)
        └── lexoria/
            ├── emotelexoria.yml         → Collection Lexoria (page 1)
            └── emotelexoria2.yml        → Collection Lexoria (page 2)
```

---

## Comment ça fonctionne

### 1. Création des emotes (ItemsAdder)

Chaque emote est défini dans un `config.yml` avec :
- un **namespace** (`emotes`) : préfixe qui identifie le pack
- un **identifiant** unique (ex: `bronze`, `train`, `poulet`)
- une **permission** requise pour l'utiliser
- un **chemin de texture** (fichier `.png` dans le resource pack)
- un **modèle 3D** (fichier `.json`) qui pointe vers la texture

ItemsAdder assigne automatiquement un **caractère Unicode** à chaque emote. Quand un joueur tape `:identifiant:` dans le chat, le plugin remplace ce texte par le caractère correspondant, qui s'affiche comme une image grâce au resource pack.

### 2. Affichage dans le menu (DeluxeMenus)

Le menu galerie permet aux joueurs de :
- **Parcourir** toutes les emotes disponibles, organisées par collection
- **Voir le statut** de chaque emote :
  - ❌ **Verrouillé** : le joueur n'a pas la permission, l'item s'affiche normalement
  - ✔ **Déverrouillé** : le joueur a la permission, l'item s'affiche avec un **enchantement brillant** (effet visuel)
- **Apprendre la commande** à taper pour utiliser l'emote (affiché dans le lore de l'item)

### 3. Système verrouillé / déverrouillé

C'est la fonctionnalité la plus technique du projet. Chaque emote est représentée par **deux items** dans le même slot :

```yaml
# Version verrouillée (priorité 2 = affichée par défaut)
'bronze':
  priority: 2
  lore: "Statut : Verrouillé ❌"

# Version déverrouillée (priorité 1 = affichée si la condition est remplie)
'bronze-obtenu':
  priority: 1
  enchantments: PROTECTION_ENVIRONMENTAL;3   # Donne l'effet brillant
  hide_enchantments: true                    # Cache le texte de l'enchantement
  lore: "Statut : Déverrouillé ✔"
  view_requirement:
    type: has permission
    permission: 'ia.user.image.use.emote.lexoria.bronze'
```

DeluxeMenus affiche toujours l'item de **priorité la plus basse** dont les conditions sont remplies. Si le joueur a la permission → l'item "obtenu" (priorité 1) s'affiche. Sinon → l'item verrouillé (priorité 2) s'affiche.

---

## Collections d'emotes

| Collection | Thème | Nb d'emotes | Pages |
|------------|-------|-------------|-------|
| **Emoticone** | Visages, réactions, coeurs | ~40 | 1 |
| **Environnement** | Nature, plantes, paysages du serveur | ~20 | 2 |
| **Familier** | Animaux (poule, cochon, renard, tigre...) | ~20 | 2 |
| **Lexoria** | Steampunk, outils, machines, emblèmes du serveur | ~19 | 2 |

---

## Détails notables

### Affichage dans le `display_name`
Le `display_name` de chaque item dans le menu contient un **caractère Unicode** (ex: `&f付`). Ce caractère, interprété avec le resource pack actif, affiche directement l'image de l'emote dans le titre de l'item — ce qui permet au joueur de voir un aperçu visuel dans le menu.

### Navigation entre pages
Les menus de plus de 9 emotes sont découpés en pages. Des boutons "Page suivante" et "Page précédente" utilisent des têtes de joueurs custom (`hdb-XXXXX`) via le plugin **HeadDatabase**.

### Permissions
Deux systèmes de permissions coexistent :
- `emote.collection.nom` → permission ItemsAdder, permet d'utiliser l'emote dans le chat
- `ia.user.image.use.emote.collection.nom` → permission vérifiée par DeluxeMenus pour l'affichage déverrouillé

### Plugins requis
- [ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/) — création des emotes et injection dans le chat
- [DeluxeMenus](https://www.spigotmc.org/resources/deluxemenus.11734/) — interface graphique de la galerie
- [HeadDatabase](https://www.spigotmc.org/resources/headdatabase.14280/) — têtes de joueurs pour les boutons de navigation
- Plugin de permissions (ex: LuckPerms) — attribution des permissions par rang
- Resource pack custom — textures et modèles des emotes
