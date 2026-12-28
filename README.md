# Template Rzine

**Modèle de mise en page [Quarto](https://quarto.org) pour la revue Rzine** : **https://rzine-reviews.github.io/rzine-article-template/**

![](figures/screenshot.png)

## Prérequis

- [Quarto](https://quarto.org/docs/get-started/) 1.5 ou plus récent
- R, avec les packages `knitr` et `rmarkdown`
- Pour le PDF : une distribution LaTeX (par exemple `quarto install tinytex`).

## I. Utiliser le template

### a. Créer un nouveau document

Vous pouvez cloner (ou télécharger) le dépôt pour récupérer le modèle de mise en page.

Ou vous pouvez tout simplement utiliser la ligne de commande suivante :


```bash
quarto use template rzine-reviews/rzine-article-template/
```

Répondez positivement aux différentes questions et indiquez le nom du répertoire à créer sur votre machine.

![](figures/template.png)

Cela crée un répertoire contenant un fichier `index.qmd` (code source de l'article) et les fichiers (et répertoires) associés.



### b. Appliquer le modèle à un Quarto existant

Depuis le répertoire contenant le fichier .qmd ciblé :

```bash
quarto add rzine-reviews/rzine-article-template/
```

Puis déclarez les formats dans l'en-tête (YAML) du fichier `.qmd` :

```yaml
format:
  rzine-html: default
  rzine-pdf: default
```

## II. Compiler le document

```bash
quarto render index.qmd --to rzine-html
quarto render index.qmd --to rzine-pdf



