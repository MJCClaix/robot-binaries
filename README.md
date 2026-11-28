# robot-binaries

Dépôt privé de l'organisation MJCClaix pour partager les gros fichiers nécessaires à certains projets du club,
sans les mettre dans le code source : binaires compilés maison, bases de données, datasets, etc.

## Contenu

Les fichiers sont publiés dans les **releases** du dépôt. Chaque release indique son contenu, sa version et sa licence.

- **softcam-windows 0.1.0** : wheel `softcam_windows-0.1.0-cp314-cp314-win_amd64.whl`, binding Python et DLL DirectShow
  [softcam](https://github.com/tshino/softcam) (licence MIT, voir `LICENSE-softcam`). Compilé pour CPython 3.14, x64, Windows.

## Installation (softcam-windows)

1. Télécharger le wheel depuis la release (dépôt privé : il faut un compte autorisé et un token, voir ci-dessous).
2. Installer dans l'environnement du projet :
   `uv pip install softcam_windows-0.1.0-cp314-cp314-win_amd64.whl`
3. Une fois par PC, en administrateur, lancer le script inclus dans le wheel :
   `powershell -ExecutionPolicy Bypass -File register_softcam.ps1 -DllSource <chemin de softcam.dll>`
   Le script copie la DLL dans `Program Files\softcam` et l'enregistre comme filtre DirectShow.

Ces paquets ne sont pas déclarés dans le `pyproject.toml` des projets. Lancer le code avec `uv run` (inexact par défaut),
ou utiliser `uv sync --inexact`, pour qu'uv ne retire pas le paquet installé à la main.

## Authentification (dépôt privé)

Pour que `uv sync` télécharge les releases, enregistrer un token GitHub une seule fois :

    uv auth login github.com --token

uv demande alors le token. Il est stocké en clair dans le dossier de données de uv
(`%APPDATA%\uv\data\credentials` sous Windows), jamais dans `pyproject.toml` ni `uv.lock`.
Le token doit avoir au minimum la permission de lecture du contenu du dépôt `MJCClaix/robot-binaries`.
