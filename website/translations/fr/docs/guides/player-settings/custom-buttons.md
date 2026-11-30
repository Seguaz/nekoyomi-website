---
title: Boutons personnalisés
titleTemplate: Paramètres du player
description: Modifier et créer des boutons personnalisés.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Boutons personnalisés {#custom-buttons}

Cette section présente les boutons personnalisés et leur fonctionnement.

::: warning
Cette page aborde certaines fonctionnalités avancées.
:::

## Que sont les boutons personnalisés ? {#what-are-custom-buttons}

Les boutons personnalisés permettent d'exécuter du code lua en appuyant sur un bouton dans le player. Nekoyomi fournit aussi une interface pour interagir avec certaines parties du player. Par défaut, Nekoyomi inclut un bouton qui avance de 85 secondes, destiné à passer les génériques d'ouverture. Cette durée peut être modifiée par un appui long sur le bouton.

## Ajouter un bouton personnalisé {#adding-a-custom-button}

Pour ajouter un bouton personnalisé, appuyez sur le bouton **Ajouter** en bas à droite. Un bouton doit avoir un titre unique, ainsi qu'un peu de code lua qui sera exécuté lors de l'appui. Le bouton personnalisé peut aussi inclure du code qui sera exécuté lors d'un appui long, et du code qui sera exécuté une seule fois au démarrage du player.

## Modifier un bouton personnalisé {#editing-a-custom-button}

Les flèches haut et bas déterminent l'ordre des boutons personnalisés. Appuyez sur le bouton <TitleIcon name="custom_button_star"/>pour définir un bouton comme bouton principal, sur <TitleIcon name="custom_button_edit"/>pour modifier un bouton personnalisé et sur <TitleIcon name="custom_button_delete"/>pour supprimer un bouton personnalisé.

::: warning Pour information
Un seul bouton peut être défini comme principal : c'est lui qui apparaît dans le player. Les autres apparaissent dans la feuille [Plus](/docs/guides/video-player/sheets#more-sheet).
:::

## Exemples {#examples}

::: details +85 s
Celui-ci est ajouté par défaut. Un appui sur le bouton personnalisé avance de la durée de saut d'intro, et un appui long modifie la durée de l'intro pour l'animé.

**Code lua** :
```lua
local intro_length = mp.get_property_number("user-data/current-anime/intro-length")
aniyomi.seek_by(intro_length)
```

**Code Lua (après appui long)** :
```lua
aniyomi.int_picker("Change intro length", "%ds", 0, 255, 1, "user-data/current-anime/intro-length")
```

**Au démarrage** :
```lua
function update_button(_, length)
  if length ~= nil then
    if length == 0 then
      aniyomi.hide_button()
      return
    else
      aniyomi.show_button()
    end
    aniyomi.set_button_title("+" .. length .. " s")
  end
end

if $isPrimary then
  mp.observe_property("user-data/current-anime/intro-length", "number", update_button)
end
```
  :::

::: details Activer/désactiver le debanding
Ce bouton active ou désactive le debanding lors de l'appui, et ouvre un sélecteur pour choisir le seuil de debanding lors d'un appui long.

**Code lua** :
```lua
local deband = mp.get_property_bool("deband")
mp.set_property_bool("deband", not deband)
aniyomi.show_text("Debanding: " .. (deband and "off" or "on"))
```

**Code Lua (après appui long)** :
```lua
aniyomi.int_picker("Change deband threshold", "%d", 0, 4096, 4, "deband-threshold")
```
  :::

## Avancé {#advanced}

En interne, les boutons sont déclenchés via `mp.register_script_message()` avec les noms `call_button_<id>` et `call_button_<id>_long`, où `<id>` est l'identifiant du bouton (il s'affiche en haut à droite lors de la modification d'un bouton). Cela signifie qu'ils peuvent par exemple être appelés au moyen d'un raccourci clavier. Si `Double tap (center)` est réglé sur `custom` dans <nav to="gestures">, alors `0x10002 script-message call_button_1_long` déclenchera l'appui long du bouton personnalisé dont l'identifiant est 1.

De plus, `$id` peut être utilisé dans un bouton personnalisé comme espace réservé pour son propre identifiant, et `$isPrimary` donne un booléen indiquant si le bouton actuel est le bouton principal. Cela peut être utile si vous voulez exécuter du code au démarrage uniquement pour le bouton principal ; voir +85s pour un exemple.

## Interface Lua {#lua-interface}

Nekoyomi fournit une interface lua utilisable à la fois dans les boutons personnalisés et dans les scripts lua.

::: info
Pour rester compatible avec les scripts et boutons personnalisés existants, l'interface conserve son nom d'origine `aniyomi` (par ex. `aniyomi.show_text`).
:::

### `aniyomi.show_text(text)` {#aniyomi-show-text-text}

Affiche du [texte](/docs/guides/video-player/#auto-play-is-off) dans le player.

* `text` (string) - Le texte à afficher.

### `aniyomi.hide_ui()` {#aniyomi-hide-ui}

Masque l'interface.

### `aniyomi.show_ui()` {#aniyomi-show-ui}

Affiche l'interface.

### `aniyomi.toggle_ui()` {#aniyomi-toggle-ui}

Affiche ou masque l'interface.

### `aniyomi.show_subtitle_settings()` {#aniyomi-show-subtitle-settings}

Affiche le panneau [Paramètres des sous-titres](/docs/guides/video-player/panels#subtitle-settings).

### `aniyomi.show_subtitle_delay()` {#aniyomi-show-subtitle-delay}

Affiche le panneau [Délai des sous-titres](/docs/guides/video-player/panels#subtitle-delay).

### `aniyomi.show_audio_delay()` {#aniyomi-show-audio-delay}

Affiche le panneau [Délai audio](/docs/guides/video-player/panels#audio-delay).

### `aniyomi.show_video_filters()` {#aniyomi-show-video-filters}

Affiche le panneau [Filtres vidéo](/docs/guides/video-player/panels#video-filters).

### `aniyomi.show_software_keyboard()` {#aniyomi-show-software-keyboard}

Affiche un clavier à l'écran.

### `aniyomi.hide_software_keyboard()` {#aniyomi-hide-software-keyboard}

Masque le clavier à l'écran.

### `aniyomi.toggle_software_keyboard()` {#aniyomi-toggle-software-keyboard}

Affiche ou masque le clavier à l'écran.

### `aniyomi.set_button_title(text)` {#aniyomi-set-button-title-text}

Définit le titre du bouton personnalisé.

* `text` (string) - Le texte à donner au bouton.

### `aniyomi.reset_button_title()` {#aniyomi-reset-button-title}

Réinitialise le titre du bouton personnalisé.

### `aniyomi.hide_button()` {#aniyomi-hide-button}

Masque le bouton principal du player.

### `aniyomi.show_button()` {#aniyomi-show-button}

Affiche le bouton principal.

### `aniyomi.toggle_button()` {#aniyomi-toggle-button}

Affiche ou masque le bouton principal.

### `aniyomi.previous_episode()` {#aniyomi-previous-episode}

Passe à l'épisode précédent.

### `aniyomi.next_episode()` {#aniyomi-next-episode}

Passe à l'épisode suivant.

### `aniyomi.pause()` {#aniyomi-pause}

Met le player en pause.

### `aniyomi.unpause()` {#aniyomi-unpause}

Reprend la lecture.

### `aniyomi.pauseunpause()` {#aniyomi-pauseunpause}

Met en pause ou reprend la lecture.

### `aniyomi.seek_by(value)` {#aniyomi-seek-by-value}

Avance ou recule d'une valeur relative. Saisissez un nombre négatif pour reculer.

* `value` (integer) - Nombre de secondes du déplacement.

### `aniyomi.seek_to(value)` {#aniyomi-seek-to-value}

Se déplace à une position.

* `value` (integer) - Position à atteindre (en secondes).

### `aniyomi.seek_by_with_text(value, text)` {#aniyomi-seek-by-with-text-value-text}

Comme [seek_by](#aniyomi-seek-by-value), mais affiche du texte dans l'animation d'onde du déplacement.

* `value` (integer) - Nombre de secondes du déplacement.
* `text` (string) - Texte à afficher.

### `aniyomi.seek_to_with_text(value, text)` {#aniyomi-seek-to-with-text-value-text}

Comme [seek_to](#aniyomi-seek-to-value), mais affiche du texte dans l'animation d'onde du déplacement.

* `value` (integer) - Position à atteindre (en secondes).
* `text` (string) - Texte à afficher.

### `aniyomi.int_picker(title, name_format, start, stop, step, property)` {#aniyomi-int-picker-title-name-format-start-stop-step-property}

Ouvre un sélecteur à molette pour attribuer une valeur entière à une propriété.

* `title` (string) - Titre de la boîte de dialogue.
* `name_format` (string) - Format de chaque entrée. Utilisez `%d` pour n'afficher que le nombre.
* `start` (integer) - Valeur de départ de la plage d'entiers.
* `stop` (integer) - Valeur de fin de la plage d'entiers.
* `step` (integer) - Pas de la plage d'entiers.
* `property` (string) - Propriété mpv à laquelle attribuer la valeur.
