# Corrigés des Exercices Pratiques

Voici les solutions pour les exercices proposés. Utilisez ce fichier pour comparer vos résultats et comprendre les points qui ont pu vous poser problème.

---

## Exercice 1 : Le Document de Présentation

```markdown
# Mon Premier Document Markdown

## Une introduction par PIO

> "L'apprentissage est un trésor qui suivra son propriétaire partout."

### Ma liste de courses

- Lait
- Pain
  - Pain complet
  - Baguette
- Oeufs

### Liste de tâches de la journée

- [x] Terminer le cours sur Markdown
- [x] Faire les exercices
- [ ] Préparer le dîner
- [ ] Lire un chapitre d'un livre
```

---

## Exercice 2 : La Fiche Technique

```markdown
# Fiche Technique de l'iPhone 14 Pro

![Image de l'iPhone 14 Pro](https://www.apple.com/v/iphone-14-pro/c/images/overview/hero/hero_iphone_14_pro__e0act2165xqq_large.jpg)

Voici les spécifications techniques de l'appareil :

| Caractéristique | Valeur |
| :--- | :--- |
| Processeur | Puce A16 Bionic |
| Mémoire (RAM) | 6 Go |
| Stockage | 128 Go / 256 Go / 512 Go / 1 To |
| Écran | Super Retina XDR 6,1 pouces |

Pour plus d'informations, visitez le [site officiel d'Apple]("https://www.apple.com/fr/iphone-14-pro/" "Site officiel Apple").
```

---

## Exercice 3 : Le Snippet de Code

```markdown
# Mon Snippet de Code Préféré

J'aime beaucoup ce snippet en Python car il montre la puissance et la concision du langage. Il permet de vérifier si tous les éléments d'une liste sont uniques en une seule ligne.

```python
def all_unique(elements):
    return len(elements) == len(set(elements))

# Exemple d'utilisation
liste1 = [1, 2, 3, 4, 5]
liste2 = [1, 2, 3, 2, 4]

print(f"La liste 1 a des éléments uniques : {all_unique(liste1)}") # True
print(f"La liste 2 a des éléments uniques : {all_unique(liste2)}") # False
```
```

---

## Exercice 4 : Le Document Avancé

```markdown
# Document Avancé

Ce document utilise des fonctionnalités de **GitHub Flavored Markdown (GFM)**.[^gfm]

L'exploration spatiale est un domaine passionnant ! :rocket:

J'espère que ce cours vous a été utile. Voici une dernière astuce : utilisez du HTML pour des mises en forme spécifiques, comme ce texte en <span style="color:blue">bleu</span>.

[^gfm]: **GitHub Flavored Markdown** est une "saveur" de Markdown créée par GitHub qui ajoute des fonctionnalités comme les tableaux et les listes de tâches.
```

---

Continuez à pratiquer pour devenir un expert en Markdown !
