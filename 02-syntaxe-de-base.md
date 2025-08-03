# Leçon 2: Syntaxe de Base

Dans cette leçon, nous allons explorer les éléments fondamentaux de la syntaxe Markdown pour structurer et formater vos documents.

## 1. Les Titres

Pour créer un titre, utilisez le symbole dièse (`#`) au début d'une ligne. Le nombre de dièses correspond au niveau du titre. HTML a 6 niveaux de titres, et Markdown aussi.

```markdown
# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6
```

**Rendu :**

# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3

---

## 2. Les Paragraphes

Pour créer un paragraphe, il suffit d'écrire du texte. Pour commencer un nouveau paragraphe, laissez une ligne vide entre les deux blocs de texte.

```markdown
Ceci est le premier paragraphe.

Ceci est le deuxième paragraphe. Si vous ne laissez pas de ligne vide,
le texte continuera sur la même ligne que le paragraphe précédent.
```

**Rendu :**

Ceci est le premier paragraphe.

Ceci est le deuxième paragraphe. Si vous ne laissez pas de ligne vide, le texte continuera sur la même ligne que le paragraphe précédent.

---

## 3. Les Sauts de Ligne

Pour forcer un saut de ligne sans créer un nouveau paragraphe, terminez une ligne par **deux espaces ou plus**, puis appuyez sur "Entrée".

```markdown
Première partie de la phrase.  
Seconde partie sur une nouvelle ligne.
```

**Rendu :**

Première partie de la phrase.  
Seconde partie sur une nouvelle ligne.

---

## 4. Le Formatage du Texte

Markdown permet de mettre en forme le texte de plusieurs manières simples.

- **Gras :** Entourez le texte de deux astérisques (`**`) ou de deux tirets bas (`__`).
  ```markdown
  **Texte en gras**
  __Texte en gras__
  ```
- **Italique :** Entourez le texte d'un seul astérisque (`*`) ou d'un seul tiret bas (`_`).
  ```markdown
  *Texte en italique*
  _Texte en italique_
  ```
- **Barré :** Entourez le texte de deux tildes (`~~`).
  ```markdown
  ~~Texte barré~~
  ```
- **Combiner les styles :** Vous pouvez combiner les formatages.
  ```markdown
  **_Texte en gras et italique_**
  ```

**Rendu :**

- **Texte en gras**
- *Texte en italique*
- ~~Texte barré~~
- **_Texte en gras et italique_**

---

## 5. Les Citations

Pour créer une citation, utilisez le symbole `>` au début d'une ligne.

```markdown
> "La connaissance s'acquiert par l'expérience, tout le reste n'est que de l'information."
> - Albert Einstein
```

**Rendu :**

> "La connaissance s'acquiert par l'expérience, tout le reste n'est que de l'information."
> - Albert Einstein

Vous pouvez également imbriquer des citations :

```markdown
> Première citation.
>> Citation imbriquée.
```

---

## 6. Les Lignes Horizontales

Pour créer une ligne de séparation horizontale, utilisez trois astérisques (`***`), trois tirets (`---`) ou trois tirets bas (`___`) sur une ligne seule.

```markdown
---
***
___
```

**Rendu :**

---

---

Cette leçon couvre les bases de la syntaxe Markdown. Dans la prochaine leçon, nous aborderons **les listes et les liens**.
