[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

Un convertisseur de projets 3D léger pour PolyPop!. Exporte les projets `.polypop` vers FBX avec maillages, UV, matériaux et textures.

- **Version :** 0.0.2
- **Entrée / sortie :** `.polypop` (format 1, schéma 1) vers `.fbx` (binaire 7400)

![Capture d'écran](docs/screenshot.png)

## 1. À propos de PolyPop! Converter

PolyPop! Converter transforme un projet PolyPop! (`.polypop`) en un vrai fichier FBX que vous pouvez ouvrir dans Blender et d'autres outils 3D. Il fonctionne entièrement hors ligne sur votre ordinateur. Il ne modifie ni n'envoie votre projet.

## 2. Plateformes et téléchargements

| Plateforme | Fichier | Statut |
| --- | --- | --- |
| Windows 10 / 11, 64 bits (x64) | `PolyPop-Converter-v0.0.2-Windows-x64.zip` | **Pris en charge** |
| Linux, 64 bits (x64) | `PolyPop-Converter-v0.0.2-Linux-x64.AppImage` | **Pris en charge** |
| macOS, Apple silicon (arm64) | `PolyPop-Converter-v0.0.2-macOS-arm64.dmg` | **Pris en charge** (non notarisé) |
| macOS, Intel (x64) | `PolyPop-Converter-v0.0.2-macOS-x64.dmg` | Experimental (compilé, pas encore testé sur un appareil réel) |
| Linux, ARM64 (arm64) | `PolyPop-Converter-v0.0.2-Linux-arm64.AppImage` | Experimental (compilé, pas encore testé sur un appareil réel) |

**Pris en charge** signifie que le paquet a été compilé, lancé, et a converti un `.polypop` au nom non ASCII en FBX sur un exécuteur de compilation réel. **Experimental** signifie qu'il a été compilé sans être exécuté. Les paquets Experimental peuvent ne pas fonctionner : sauvegardez vos projets `.polypop` avant de convertir.

Téléchargez les fichiers depuis la [page des Releases](../../releases/latest). `SHA256SUMS.txt` contient la somme SHA-256 de chaque fichier.

## 3. Fonctionnalités

- Écrit directement un vrai FBX binaire (version 7400). Aucun Blender, SDK FBX ni autre outil n'est nécessaire pour convertir.
- Lit `.polypop` format 1 / schéma 1 (Zstandard ou non compressé) et vérifie les deux sommes SHA-256. Les autres versions sont refusées avec un message clair.
- Exporte les sommets, triangles, normales enregistrées, UV par coin, noms d'objets, position, rotation, taille, pivots, groupes et hiérarchie, couleurs d'objet, couleurs par face, matériaux et textures RGBA.
- Les textures sont écrites en PNG à leur résolution d'origine, avec alpha non prémultiplié, et référencées dans le FBX par chemin relatif.
- Aperçu 3D en temps réel avec orbite, panoramique, zoom, cadrage automatique, Wireframe et Reset Camera. Les informations du modèle viennent du fichier.
- Conversion en arrière-plan avec neuf étapes de progression, annulation, temps écoulé et messages d'erreur. La sortie est vérifiée après écriture. Une conversion échouée ou annulée ne laisse aucun fichier.
- Demande confirmation avant de remplacer un export précédent. Ne modifie jamais le projet source.
- Six langues : 한국어, 简体中文, 日本語, English, Español, Français.

## 4. Configuration requise

- **Windows :** Windows 10 ou Windows 11, 64 bits
- **macOS :** testé sur macOS 15 (Apple silicon pour le fichier arm64, Intel pour le x64). Les versions antérieures n'ont pas été testées.
- **Linux :** une distribution 64 bits avec environnement de bureau, et FUSE 2 pour exécuter les AppImage (voir ci-dessous)
- Environ 400 Mo d'espace libre pour le programme
- Aucune connexion Internet ni autre logiciel n'est nécessaire pour convertir
- Blender n'est pas requis. Utilisez Blender (ou tout autre importeur FBX) uniquement pour ouvrir le résultat

## 5. Installation

### Windows

1. Téléchargez `PolyPop-Converter-v0.0.2-Windows-x64.zip` et, si vous le souhaitez, comparez son SHA-256 avec `SHA256SUMS.txt` (`Get-FileHash .\file.zip`).
2. Extrayez le ZIP dans le dossier de votre choix.
3. Lancez `PolyPop Converter.exe`. Il n'y a pas d'installateur.
4. Le programme n'est pas signé numériquement. Windows SmartScreen peut afficher « Windows a protégé votre PC ». Choisissez « Informations complémentaires », puis « Exécuter quand même ».

### macOS

1. Ouvrez le `.dmg` correspondant à votre Mac (arm64 pour Apple silicon, x64 pour Intel). Vous pouvez voir votre puce dans le menu Pomme > À propos de ce Mac.
2. Faites glisser **PolyPop Converter** dans le dossier Applications.
3. L'application n'est pas notarisée par Apple. La première fois, faites un Control-clic sur l'app, choisissez **Ouvrir**, puis **Ouvrir** à nouveau. Si macOS indique toujours que l'app est endommagée, exécutez la commande suivante dans le Terminal puis réessayez :
   `xattr -dr com.apple.quarantine "/Applications/PolyPop Converter.app"`

### Linux

1. Téléchargez le `.AppImage` adapté à votre ordinateur (x64 pour la plupart des PC, arm64 pour les ordinateurs ARM).
2. Rendez-le exécutable puis lancez-le :
   `chmod +x PolyPop-Converter-v0.0.2-Linux-x64.AppImage` puis `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage`
3. Si FUSE est signalé comme manquant, installez FUSE 2 (`sudo apt install libfuse2` sur Ubuntu 22.04, `sudo apt install libfuse2t64` sur Ubuntu 24.04), ou lancez sans FUSE : `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage --appimage-extract-and-run`

## 6. Démarrage rapide

1. Lancez le programme.
2. Faites glisser un fichier `.polypop` dans la fenêtre ou choisissez Parcourir les fichiers.
3. Vérifiez l'aperçu et les informations du modèle.
4. Choisissez le dossier de sortie et le nom du fichier, et ajustez les réglages si besoin.
5. Appuyez sur Convertir en FBX. Quand il indique Terminé, choisissez Ouvrir le dossier de sortie.
6. Dans Blender, utilisez Fichier > Importer > FBX et sélectionnez `ProjectName/ProjectName.fbx`. Gardez le dossier `Textures` à côté du FBX.

## 7. Réglages d'export

| Réglage | Par défaut | Description |
| --- | --- | --- |
| Format de sortie | FBX | Fixe. FBX binaire 7400. |
| Dossier de sortie | Documents\PolyPop Converter | Un dossier portant le nom du fichier y est créé. |
| Nom de fichier | Nom du projet | Nom du `.fbx` et de son dossier. Les caractères non valides sont remplacés. |
| Échelle | 1 | Multiplie les positions. 1 conserve 1 stud = 1 unité FBX. |
| Axe haut / Axe avant | Y / -Z | Fixé selon la convention Roblox. Affiché désactivé. |
| Conserver la hiérarchie | Activé | Les groupes deviennent des nœuds parents. |
| Conserver le pivot | Activé | Le pivot de chaque objet est enregistré comme pivot de rotation FBX. La géométrie ne bouge pas. |
| Exporter les normales | Activé | Écrit les normales de coin enregistrées. |
| Exporter les UV | Activé | Écrit les coordonnées UV par coin (V inversé une fois pour FBX). |
| Exporter les matériaux | Activé | Un matériau par objet avec couleur et transparence, plus des couleurs de sommet par face. |
| Exporter les textures | Activé | Écrit les PNG dans `Textures/` et les lie aux matériaux. |
| Trianguler | Activé | Toujours activé. Affiché désactivé. |
| Intégrer les textures | Désactivé | Non disponible dans cette version. Affiché désactivé. |
| Format / résolution de texture | PNG / Original | Fixe. |

Structure de sortie : `ProjectName/ProjectName.fbx`, `ProjectName/Textures/Material_001.png` ..., `ProjectName/conversion_report.json`.

## 8. Langues prises en charge

Coréen, chinois simplifié, japonais, anglais, espagnol et français. Le programme utilise la langue du système si elle est prise en charge, sinon l'anglais. Vous pouvez la changer dans Paramètres ; le changement est immédiat et enregistré sur votre ordinateur.

## 9. Limites connues

- Seul `.polypop` format 1 avec schéma 1 est pris en charge. Les autres versions sont refusées.
- Les axes (Y vers le haut, -Z vers l'avant), les textures PNG et la résolution d'origine sont fixes. Trianguler est toujours activé. Intégrer les textures n'est pas disponible.
- Les textures de base d'effacement restent dans le projet et ne sont pas exportées en images.
- Blender convertit les couleurs de sommet FBX de sRGB vers linéaire à l'import, elles peuvent donc paraître plus sombres. Le FBX contient les valeurs d'origine.
- Le programme n'est ni signé numériquement ni notarisé (voir Installation).
- L'aperçu 3D affiche les couleurs d'objet et les textures, mais pas les couleurs par face.
- Le texte « À propos » des Paramètres de cette version affiche encore la version 0.0.1. Le programme est en version 0.0.2.

## 10. Dépannage

- **« Version de format de fichier non prise en charge »** : le fichier a été créé avec une autre version de format de PolyPop!. Seule la version 1 est prise en charge.
- **« Le fichier est endommagé » ou erreurs de somme de contrôle** : le fichier a été modifié ou tronqué. Réexportez le projet depuis PolyPop!.
- **Textures absentes dans Blender** : gardez le dossier `Textures` à côté du FBX et ne renommez pas les PNG.
- **L'aperçu 3D est vide ou noir** : mettez à jour votre pilote graphique. L'aperçu nécessite WebGL.
- **Avertissement SmartScreen de Windows** : le programme n'est pas signé. Voir Installation.
- **macOS indique que l'app est endommagée** : voir les étapes macOS dans Installation.
- **L'AppImage Linux ne démarre pas** : installez FUSE 2 ou utilisez `--appimage-extract-and-run`. Voir Installation.

## 11. Signalement de bogues

Ouvrez un [issue](../../issues) et indiquez la version du programme, votre système d'exploitation, ce que vous avez fait, le message affiché et, si possible, `conversion_report.json`. N'ajoutez pas de projets privés sauf si vous acceptez de les partager.

## 12. Licence et mentions tierces

Copyright (c) PolyPop!. All rights reserved. Le code source du convertisseur n'est pas publié. Les composants tiers sont listés dans `THIRD_PARTY_NOTICES.txt`.
