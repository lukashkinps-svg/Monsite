# Monsite

Site statique en HTML et CSS pour un projet SNT.

## Télécharger et ouvrir le site

**[Télécharger le site en ZIP](https://github.com/lukashkinps-svg/Monsite/archive/refs/heads/main.zip)**

1. Téléchargez le ZIP avec le lien ci-dessus.
2. Décompressez l’archive (clic droit → **Extraire tout** sur Windows, ou double-cliquez sur macOS).
3. Ouvrez le dossier `Monsite-main` dans VS Code : **Fichier → Ouvrir le dossier…**.
4. Ouvrez `index.html` et choisissez **Go Live** si l’extension Live Server est installée. Sinon, ouvrez `index.html` dans votre navigateur.

> Ouvrez le dossier extrait complet dans VS Code, pas seulement un fichier HTML : ainsi, les pages, le CSS et la photo restent ensemble et les liens fonctionnent.

## Ouvrir rapidement dans VS Code

Après extraction, vous pouvez ouvrir `Monsite.code-workspace` pour charger le projet dans VS Code. Installez l’extension recommandée Live Server pour voir le site et actualiser la page automatiquement pendant vos modifications.

## Visualiser sans extension

Dans le terminal intégré de VS Code, depuis le dossier du projet, lancez :

```bash
python3 -m http.server 8000
```

Sur Windows, utilisez `py -m http.server 8000` si `python3` n’est pas reconnu. Ensuite, ouvrez <http://localhost:8000> dans votre navigateur.
