
# Mise à jour du template travail de maturité

## Update de Spinx et des dépendances

Tu dois mettre à jour le dépôt pour utiliser la version la plus récente possible
de Sphinx et des dépendances utilisées telles que myst et sphinx-book-theme. Tu
trouves tout dans le fichier `requirements.txt`. Je veux que tu mettes en place
tout ça en utilisant le gestionnaire de paquets `uv` et non `pip`.

## Modifications à apporter au `Readme.md`

- Mettre à jour les instructions d'installation des dépendances dans WSL et
  MacOS à la place des instructions actuelles utilisant `pip``.

- Supprimer la section sur gitpod qui n'est plus utilisable et remplacer par des
  instructions pour que les élèves puissent travailler dans WSL et dans MacOS.
  Séparer clairement les instructions pour WSL et pour MacOS.

- Rajouter des instructions pour installer LaTeX sous MacOS et sous WSL pour
  compiler le travail en pdf.