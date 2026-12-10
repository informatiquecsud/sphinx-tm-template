# sphinx-tm-template

Ce dépôt est un template pour écrire votre travail de maturité dans le séminaire
d'informatique du Collège du Sud.

## Installation

Commencez par créer un fork du dépôt
https://github.com/informatiquecsud/sphinx-tm-template dans votre compte GitHub.
Utilisez ensuite l'adresse de votre fork pour le cloner.

### Windows avec WSL (Ubuntu)

Installez [WSL et Ubuntu](https://learn.microsoft.com/fr-fr/windows/wsl/install),
puis ouvrez un terminal Ubuntu. Installez les outils nécessaires :

```bash
sudo apt update
sudo apt install git make curl ca-certificates
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Fermez et rouvrez le terminal pour que `uv` soit disponible, puis clonez votre fork :

```bash
git clone https://github.com/VOTRE-UTILISATEUR/sphinx-tm-template.git
cd sphinx-tm-template
```

Pour compiler le PDF, installez LaTeX dans Ubuntu :

```bash
sudo apt install latexmk texlive-latex-extra texlive-lang-french texlive-fonts-recommended texlive-fonts-extra
```

Le paquet `texlive-fonts-extra` est volumineux ; il fournit notamment les
icônes utilisées dans le PDF.

### macOS

Installez les [outils en ligne de commande Xcode](https://developer.apple.com/xcode/resources/)
et [Homebrew](https://brew.sh/). Dans le terminal, installez Git, uv et MacTeX :

```bash
xcode-select --install
brew install git uv
brew install --cask mactex
```

Rouvrez le terminal après l'installation de MacTeX, puis clonez votre fork :

```bash
git clone https://github.com/VOTRE-UTILISATEUR/sphinx-tm-template.git
cd sphinx-tm-template
```

### Environnement Python (WSL et macOS)

Depuis la racine du dépôt, utilisez uv pour installer Python 3.12 et les
dépendances verrouillées dans `requirements.txt` :

```bash
uv python install 3.12
uv venv --python 3.12
source .venv/bin/activate
uv pip sync requirements.txt
```

Dans chaque nouveau terminal, retournez à la racine du dépôt et activez
l'environnement avec `source .venv/bin/activate` avant d'utiliser `make`.

Pour mettre à jour les dépendances, modifiez au besoin `requirements.in`, puis
exécutez `uv pip compile --upgrade requirements.in -o requirements.txt` et
`uv pip sync requirements.txt`.

## Configuration de Sphinx

Renseignez votre nom, le titre et les autres informations dans
`source/tmconfig.py`.

## Génération des documents

Depuis la racine du dépôt, avec l'environnement virtuel activé :

### HTML et prévisualisation

```bash
make livehtml
```

Ouvrez http://localhost:8000/ dans votre navigateur. La page se reconstruit lors
des modifications. Arrêtez le serveur avec `Ctrl+C`.

### PDF

```bash
make tmpdf
```

Le résultat se trouve dans `build/latex/tm-ecrit.pdf`.

### Visualisation du PDF dans VSCode

Vous pouvez installer une extension de VSCode telle que
https://marketplace.visualstudio.com/items?itemName=tomoki1207.pdf pour
visualiser le PDF directement dans VSCode, ce qui permet de mettre à jour la
visualisation à chaque fois que le PDF est compilé.

