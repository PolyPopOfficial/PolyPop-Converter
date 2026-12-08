[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

Un convertisseur léger de projets 3D pour PolyPop!. Exportez des projets `.polypop` vers FBX avec maillages, UV, matériaux et textures.

- **Version:** 0.0.1
- **Système d’exploitation:** Windows 10 / 11 (64 bits)
- **Entrée / sortie:** `.polypop` (format 1, schéma 1) vers `.fbx` (binaire 7400)

### [**Télécharger pour Windows**](../../releases/latest)

![Capture d’écran](docs/screenshot.png)

## 1. À propos de PolyPop! Converter

PolyPop! Converter est un programme Windows autonome qui transforme un projet PolyPop! (`.polypop`) en un véritable fichier FBX que vous pouvez ouvrir dans Blender et d’autres outils 3D. Il fonctionne entièrement hors ligne sur votre ordinateur. Il ne modifie ni n’envoie votre projet.

## 2. Fonctionnalités

- Écrit directement un vrai FBX binaire (version 7400). Ni Blender, ni FBX SDK, ni autre outil ne sont nécessaires pour convertir.
- Lit `.polypop` format 1 / schéma 1 (Zstandard ou non compressé) et vérifie les deux sommes SHA-256. Les autres versions sont refusées avec un message clair.
- Exporte les sommets des maillages, les triangles, les normales enregistrées, les UV par coin, les noms d’objets, la position, la rotation, la taille, les pivots, les groupes et la hiérarchie, les couleurs d’objet, les couleurs par face, les matériaux et les textures RGBA.
- Les textures sont écrites en PNG à leur résolution d’origine avec alpha non prémultiplié et référencées dans le FBX par un chemin relatif.
- Aperçu 3D réel avec orbite, déplacement, zoom, cadrage automatique, fil de fer et réinitialisation de la caméra. Les informations du modèle viennent du fichier.
- Conversion en arrière-plan avec neuf étapes de progression, annulation, durée écoulée et messages d’erreur. La sortie est vérifiée après écriture. Une conversion échouée ou annulée ne laisse aucune sortie.
- Demande confirmation avant de remplacer un export précédent. Ne modifie jamais le projet source.
- Six langues : 한국어, 简体中文, 日本語, English, Español, Français.

## 3. Téléchargement

Téléchargez le dernier `PolyPop-Converter-vX.Y.Z-Windows-x64.zip` depuis la [page Releases](../../releases/latest). La publication contient aussi `SHA256SUMS.txt` pour vérifier le téléchargement.

## 4. Configuration requise

- Windows 10 ou Windows 11, 64 bits
- Environ 400 Mo d’espace disque libre pour le programme
- Aucune connexion Internet ni autre logiciel n’est nécessaire pour convertir
- Blender n’est pas obligatoire. Utilisez-le (ou tout importateur FBX) uniquement pour ouvrir le résultat

## 5. Installation

1. Téléchargez le ZIP et, si vous le souhaitez, comparez son SHA-256 avec `SHA256SUMS.txt` (`Get-FileHash .\fichier.zip`).
2. Extrayez le ZIP dans un dossier de votre choix.
3. Lancez `PolyPopConverter.exe`. Il n’y a pas d’installateur.
4. Le programme n’est pas signé. Windows SmartScreen peut afficher « Windows a protégé votre ordinateur ». Si vous l’avez téléchargé depuis la page Releases officielle, choisissez « Informations complémentaires » puis « Exécuter quand même ».

## 6. Démarrage rapide

1. Lancez `PolyPopConverter.exe`.
2. Glissez un fichier `.polypop` dans la fenêtre ou choisissez Parcourir.
3. Vérifiez l’aperçu et les informations du modèle.
4. Choisissez le dossier de sortie et le nom du fichier, puis ajustez les paramètres si nécessaire.
5. Appuyez sur Convertir en FBX. Quand « Terminé » s’affiche, choisissez Ouvrir le dossier de sortie.
6. Dans Blender, utilisez Fichier > Importer > FBX et choisissez `NomDuProjet/NomDuProjet.fbx`. Gardez le dossier `Textures` à côté du FBX.

## 7. Paramètres d’export

| Paramètre | Par défaut | Description |
| --- | --- | --- |
| Format de sortie | FBX | Fixe. FBX binaire 7400. |
| Dossier de sortie | Documents\PolyPop Converter | Un dossier portant le nom du fichier y est créé. |
| Nom du fichier | Nom du projet | Nom du `.fbx` et de son dossier. Les caractères interdits par Windows sont remplacés. |
| Échelle | 1 | Multiplie les positions. 1 conserve 1 stud = 1 unité FBX. |
| Axe haut / Axe avant | Y / -Z | Fixés selon la convention Roblox. Affichés désactivés. |
| Conserver la hiérarchie | Activé | Les groupes deviennent des nœuds parents. |
| Conserver le pivot | Activé | Le pivot de chaque objet est enregistré comme pivot de rotation FBX. La géométrie ne bouge pas. |
| Exporter les normales | Activé | Écrit les normales de coin enregistrées. |
| Exporter les UV | Activé | Écrit les coordonnées UV par coin (V inversé une seule fois pour FBX). |
| Exporter les matériaux | Activé | Un matériau par objet avec couleur et transparence, plus les couleurs de sommet par face. |
| Exporter les textures | Activé | Écrit des PNG dans `Textures/` et les relie aux matériaux. |
| Trianguler | Activé | Toujours activé. Affiché désactivé. |
| Intégrer les textures | Désactivé | Non disponible dans la v0.0.1. Affiché désactivé. |
| Format / résolution de texture | PNG / Original | Fixes. |

Structure de sortie : `NomDuProjet/NomDuProjet.fbx`, `NomDuProjet/Textures/Material_001.png` …, `NomDuProjet/conversion_report.json`.

## 8. Langues prises en charge

Coréen, chinois simplifié, japonais, anglais, espagnol et français. Au premier lancement, la langue d’affichage de Windows est utilisée si elle est prise en charge, sinon l’anglais. Modifiez-la dans Paramètres : elle s’applique immédiatement et est enregistrée sur votre ordinateur.

## 9. Limitations connues

- Seul `.polypop` format 1 avec schéma 1 est pris en charge. Les autres versions sont refusées.
- Les axes (Y vers le haut, -Z vers l’avant), les textures PNG et la résolution d’origine sont fixes. Trianguler est toujours activé et Intégrer les textures n’est pas disponible.
- Les textures de base de gomme (erase-baseline) restent dans le projet et ne sont pas exportées comme images.
- Blender convertit les couleurs de sommet du FBX de sRGB en linéaire à l’import, elles peuvent donc paraître plus sombres. Le FBX conserve les valeurs d’origine.
- Le programme n’est pas signé (voir Installation).
- L’aperçu 3D affiche les couleurs d’objet et les textures, mais pas les couleurs par face.

## 10. Dépannage

- **« Version de format de fichier non prise en charge »**: Le fichier a été créé avec une autre version du format PolyPop!. Seule la version 1 est prise en charge.
- **« Le fichier est endommagé » ou erreurs de somme de contrôle**: Le fichier a été modifié ou tronqué. Exportez de nouveau le projet depuis PolyPop!.
- **Textures manquantes dans Blender**: Gardez le dossier `Textures` à côté du FBX et ne renommez pas les fichiers PNG.
- **L’aperçu 3D est vide ou noir**: Mettez à jour votre pilote graphique. L’aperçu nécessite WebGL.
- **Avertissement Windows SmartScreen**: Le programme n’est pas signé. Voir Installation.

## 11. Signaler un bug

Ouvrez un [ticket](../../issues) en indiquant la version du programme, ce que vous avez fait, le message affiché et, si possible, `conversion_report.json`. Ne joignez pas de projets privés sauf si vous acceptez de les partager.

## 12. Licence et mentions tierces

Copyright (c) PolyPop!. Tous droits réservés. Le code source du convertisseur n’est pas publié. Les composants tiers sont listés dans `THIRD_PARTY_NOTICES.txt`.
