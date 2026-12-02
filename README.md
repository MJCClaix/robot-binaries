# robot-binaries

Dépôt de l'organisation MJCClaix pour partager les gros fichiers nécessaires à certains projets du club,
sans les mettre dans le code source : binaires compilés maison, bases de données, datasets, etc.

## Contenu

Les fichiers sont publiés dans les **releases** du dépôt. Chaque release indique son contenu, sa version et sa licence.

- **softcam-windows 0.2.0** : wheel `softcam_windows-0.2.0-cp314-cp314-win_amd64.whl`, binding Python et DLL DirectShow
  [softcam](https://github.com/tshino/softcam) (licence MIT, voir `LICENSE-softcam`). Compilé pour CPython 3.14, x64, Windows.
  Ajoute la commande `softcam --install-cam`.
- **softcam-windows 0.1.0** : version précédente, à ne plus utiliser (enregistrement par script PowerShell défectueux).

## Installation (softcam-windows)

1. Installer le wheel dans l'environnement du projet :
   `uv pip install softcam_windows-0.2.0-cp314-cp314-win_amd64.whl`
2. Une fois par PC, installer la caméra :
   `softcam --install-cam`
   Windows affiche alors la fenêtre de demande d'élévation (UAC) : il faut la valider.
   La commande copie la DLL dans `Program Files\softcam` et l'enregistre comme filtre DirectShow.

Ces paquets ne sont pas déclarés dans le `pyproject.toml` des projets : lancer le code avec `uv run` (inexact par défaut),
ou utiliser `uv sync --inexact`, pour qu'uv ne retire pas le paquet installé à la main.
