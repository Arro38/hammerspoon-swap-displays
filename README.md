# Hammerspoon — Swap Displays

Un petit script [Hammerspoon](https://www.hammerspoon.org/) pour macOS qui **échange toutes les fenêtres entre deux écrans** d'un seul raccourci clavier, en conservant leurs positions et tailles relatives.

## À quoi ça sert

Tu bosses avec deux écrans et tu veux inverser ce qui est affiché sur chacun — par exemple passer ton IDE de l'écran de gauche à celui de droite, et ton navigateur dans l'autre sens — sans déplacer chaque fenêtre à la main.

Avec ce script : **`Cmd + Alt + S`** → toutes les fenêtres permutent d'écran instantanément.

## Prérequis

- **macOS** (testé sur Apple Silicon, devrait fonctionner sur Intel)
- [**Hammerspoon**](https://www.hammerspoon.org/) installé
  ```bash
  brew install --cask hammerspoon
  ```
  Ou téléchargement direct : https://github.com/Hammerspoon/hammerspoon/releases
- **Accessibilité** : au premier lancement, macOS demandera d'autoriser Hammerspoon dans *Réglages Système → Confidentialité et sécurité → Accessibilité*.

## Installation

### Option 1 — Script unique (le plus simple)

1. Copie le contenu de [`swap-displays.lua`](./swap-displays.lua) dans ton `~/.hammerspoon/init.lua` :
   ```bash
   mkdir -p ~/.hammerspoon
   cp swap-displays.lua ~/.hammerspoon/init.lua
   ```

2. Recharge la config Hammerspoon : clique sur l'icône Hammerspoon dans la barre de menu → **Reload Config**.

3. Tu dois voir l'alerte `Hammerspoon chargé`.

### Option 2 — Ajouter à un `init.lua` existant

Si tu as déjà une config Hammerspoon, ajoute simplement le contenu de `swap-displays.lua` à la fin de ton `~/.hammerspoon/init.lua` existant (en retirant la ligne `hs.alert.show("Hammerspoon chargé")` si tu en as déjà une).

## Utilisation

Appuie sur **`Cmd + Alt + S`** (⌘ + ⌥ + S).

- Toutes les fenêtres de l'écran A se retrouvent sur l'écran B
- Toutes les fenêtres de l'écran B se retrouvent sur l'écran A
- Leur position et taille **relatives** sont conservées (une fenêtre qui occupait la moitié droite de son écran occupera la moitié droite du nouvel écran)
- Une alerte te confirme le nombre de fenêtres déplacées

## Personnalisation

### Changer le raccourci

À la fin du script, modifie la ligne :

```lua
hs.hotkey.bind({"cmd", "alt"}, "S", swapDisplays)
```

Exemples :
- `Cmd + Shift + W` → `hs.hotkey.bind({"cmd", "shift"}, "W", swapDisplays)`
- `Ctrl + Option + Space` → `hs.hotkey.bind({"ctrl", "alt"}, "space", swapDisplays)`

Modificateurs disponibles : `cmd`, `alt` (option), `ctrl`, `shift`.

### Supporter plus de 2 écrans

Ce script gère **2 écrans**. Pour 3+ écrans, il faudrait adapter la logique (rotation circulaire, choix de l'écran cible, etc.) — les PR sont bienvenues.

## Dépannage

**Le raccourci ne fait rien**
- Vérifie que Hammerspoon est lancé (icône dans la barre de menu)
- Vérifie que l'accessibilité est activée pour Hammerspoon
- Ouvre la console Hammerspoon (icône → *Console*) pour voir les erreurs

**"Il faut 2 écrans pour swap"**
- Tu n'as qu'un écran branché. Branche un second écran et réessaie.

**Certaines fenêtres ne bougent pas**
- Le script ignore les fenêtres non-standard (Finder en plein écran, Spaces dédiés, etc.) et les fenêtres minimisées. C'est voulu.

## Licence

MIT — fais-en ce que tu veux.
