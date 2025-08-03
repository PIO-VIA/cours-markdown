# Leçon 5: Tableaux et Blocs de Code

Dans cette leçon, nous allons apprendre à présenter des données structurées à l'aide de tableaux et à afficher des extraits de code de manière claire et lisible.

## 1. Créer des Tableaux

Les tableaux sont une fonctionnalité étendue de Markdown, mais ils sont pris en charge par la plupart des plateformes modernes comme GitHub.

La syntaxe d'un tableau est la suivante :

- Les colonnes sont séparées par des barres verticales (`|`).
- La ligne d'en-tête est séparée du contenu par une ligne de tirets (`---`).
- Vous pouvez aligner le texte dans les colonnes en utilisant des deux-points (`:`) dans la ligne de séparation.

```markdown
| Alignement à Gauche | Centré          | Alignement à Droite |
| :------------------ | :-------------: | ------------------: |
| Contenu             | Ce texte        | 100$                |
| Autre contenu       | Est centré      | 10$                 |
| Zèbre               | Sont cools      | 1$                  |
```

**Rendu :**

| Alignement à Gauche | Centré          | Alignement à Droite |
| :------------------ | :-------------: | ------------------: |
| Contenu             | Ce texte        | 100$                |
| Autre contenu       | Est centré      | 10$                 |
| Zèbre               | Sont cools      | 1$                  |

**Conseils pour les tableaux :**

- Le nombre de tirets dans la ligne de séparation n'a pas d'importance.
- Les barres verticales aux extrémités des lignes sont optionnelles.
- L'alignement du code source n'a pas d'impact sur le rendu final, mais un code bien aligné est plus facile à lire.

---

## 2. Les Blocs de Code

Afficher du code est l'une des fonctionnalités les plus utiles de Markdown, en particulier dans la documentation technique.

### Code en Ligne (Inline Code)

Pour insérer un petit morceau de code dans une phrase, entourez-le d'apostrophes inverses (backticks `` ` ``).

```markdown
Pour afficher la sortie, utilisez la fonction `print()`.
```

**Rendu :**

Pour afficher la sortie, utilisez la fonction `print()`.

### Blocs de Code Clôturés (Fenced Code Blocks)

Pour des extraits de code plus longs, utilisez des blocs de code clôturés. Créez une ligne avec trois apostrophes inverses (``````) ou trois tildes (`~~~`) avant et après votre code.

````markdown
```
function hello() {
  console.log("Hello, World!");
}
```
````

**Rendu :**

```
function hello() {
  console.log("Hello, World!");
}
```

### Coloration Syntaxique

L'un des avantages les plus puissants des blocs de code clôturés est la **coloration syntaxique**. Vous pouvez spécifier le langage de programmation juste après les trois premières apostrophes inverses.

````markdown
```javascript
function hello() {
  console.log("Hello, World!");
}
```

```python
def fibonacci(n):
    a, b = 0, 1
    while a < n:
        print(a, end=' ')
        a, b = b, a+b
```
````

**Rendu :**

```javascript
function hello() {
  console.log("Hello, World!");
}
```

```python
def fibonacci(n):
    a, b = 0, 1
    while a < n:
        print(a, end=' ')
        a, b = b, a+b
```

Cette fonctionnalité améliore considérablement la lisibilité du code.

---

Dans la dernière leçon, nous explorerons quelques **fonctionnalités avancées** de Markdown.
