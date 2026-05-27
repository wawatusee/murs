# Taquin de Raymond — v2

Jeu de taquin en ligne jouant des images et GIFs animés issus des œuvres éphémères de Raymond, artiste en bois flotté. La v2 ajoute un moteur audio synchronisé et un convertisseur vidéo → GIF intégré à l'admin.

---

## Structure du projet

```
/
├── index.php                   # Page publique du jeu
├── config.php                  # Configuration globale
├── js/
│   ├── taquin.js               # Logique du jeu
│   └── image-taquin.json       # Image active, nombre de pièces, son actif
├── css/
│   └── taquin.css              # Styles du jeu
├── images/                     # Images et GIFs du taquin
│   └── min/                    # Miniatures
├── sons/                       # Fichiers audio (mp3, wav, ogg)
└── admin/
    ├── admin.php               # Interface d'administration
    ├── admin-gif.php           # Convertisseur vidéo → GIF
    ├── upload-gif.php          # Réception et sauvegarde des GIFs
    ├── delete.php              # Suppression d'images
    ├── imgClass.php            # Classe de redimensionnement d'images
    └── js/
        └── gifshot.min.js      # Librairie de conversion vidéo → GIF
```

---

## Nouveautés v2

### Moteur audio (`taquin.js`)

Un fichier son unique est chargé via l'API Web Audio au démarrage. Il est virtuellement découpé en autant de segments que de pièces. À chaque clic :

- La séquence audio démarre depuis la pièce cliquée jusqu'à la fin
- Chaque segment est joué dans l'ordre visuel des pièces
- La pièce invisible reste silencieuse
- Un nouveau clic ferme l'`AudioContext` en cours et purge le tableau `activeTimeouts` pour éviter tout chevauchement

### Effet visuel de lecture (`.piece.en-lecture`)

À chaque segment joué, la pièce concernée reçoit :

- Un voile sombre (`::before`, `rgba(0,0,0,0.35)`) pour créer du contraste
- Un balayage lumineux (`::after`) qui traverse la pièce de gauche à droite, synchronisé avec la durée du segment via la variable CSS `--seg-duration`

### Mélange garanti soluble (`getShuffleArray`)

La fonction ne mélange plus aléatoirement — elle simule 100 déplacements réels de la case vide à partir d'un état résolu. Le résultat est mathématiquement toujours soluble, sans calcul de parité.

### Son configurable depuis l'admin (`admin.php`)

- Upload de fichiers audio (mp3, wav, ogg) avec triple vérification : extension, type MIME, magic bytes
- Limite à 20 Mo
- Liste des sons disponibles dans `sons/` avec bouton "Activer"
- Le son actif est enregistré dans `image-taquin.json` sous la clé `son_actif`
- `index.php` lit cette valeur et l'injecte en JS via `const sonActif`
- `taquin.js` utilise `sonActif` au lieu d'un chemin hardcodé

---

## Format de `image-taquin.json`

```json
{
    "image_taquin": "mer2.gif",
    "nbrPiecesPerLine": 3,
    "son_actif": "ad1.mp3"
}
```

---

## Rappel v1

### Front (`index.php`, `taquin.js`, `taquin.css`)
- Taquin responsive avec `vmin`
- Positionnement des pièces en pourcentages
- `var` → `let`, bug `onload` corrigé
- Mode Auto : joue aléatoirement parmi les pièces cliquables
- Partage : Web Share API sur mobile, clipboard en fallback sur desktop
- URL de partage : `?nbrPieces=9&image=mer2.gif`

### Admin (`admin.php`, `delete.php`, `imgClass.php`)
- Interface redessinée, palette cohérente avec le front
- Sélection d'image en un clic, `traitementSelection.php` supprimé
- Gestion des erreurs d'upload avec messages explicites
- `delete.php` sécurisé (`basename()`, session vérifiée)
- Nouvelle méthode `Img::creerMinGif()` — miniature GIF sans perte d'animation

### Convertisseur vidéo → GIF (`admin-gif.php`, `upload-gif.php`)
- Conversion côté navigateur via `gifshot.min.js`, sans ffmpeg
- Réglages : point de départ, durée, largeur, qualité
- Hauteur calculée depuis le ratio réel de la vidéo
- GIF sauvegardé tel quel dans `images/`, miniature créée via `creerMinGif()`
