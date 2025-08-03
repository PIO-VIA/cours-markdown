# Leçon 3: Listes et Liens

Dans cette leçon, nous allons apprendre à créer des listes pour organiser le contenu et des liens pour naviguer vers d'autres pages ou sites web.

## 1. Les Listes non Ordonnées

Pour créer une liste à puces (non ordonnée), utilisez un astérisque (`*`), un tiret (`-`) ou un plus (`+`) au début de chaque élément de la liste.

```markdown
- Élément 1
- Élément 2
  - Sous-élément 2.1 (indentez avec deux espaces)
  - Sous-élément 2.2
- Élément 3
```

**Rendu :**

- Élément 1
- Élément 2
  - Sous-élément 2.1
  - Sous-élément 2.2
- Élément 3

---

## 2. Les Listes Ordonnées

Pour créer une liste numérotée (ordonnée), commencez chaque ligne par un nombre suivi d'un point (`1.`). Les nombres n'ont pas besoin d'être séquentiels, Markdown s'occupe de la numérotation automatiquement.

```markdown
1. Premier élément
2. Deuxième élément
1. Troisième élément (le numéro sera corrigé)
   1. Sous-élément (indentez avec trois espaces)
```

**Rendu :**

1. Premier élément
2. Deuxième élément
3. Troisième élément (le numéro sera corrigé)
   1. Sous-élément

---

## 3. Les Listes de Tâches (Task Lists)

Certaines versions étendues de Markdown (notamment celle de GitHub) permettent de créer des listes de tâches avec des cases à cocher.

```markdown
- [x] Tâche terminée
- [ ] Tâche à faire
- [ ] Autre tâche
```

**Rendu :**

- [x] Tâche terminée
- [ ] Tâche à faire
- [ ] Autre tâche

---

## 4. Les Liens (Hyperliens)

Pour créer un lien hypertexte, utilisez la syntaxe suivante : `[Texte du lien](URL)`.

```markdown
[Visitez Google](https://www.google.com)
```

**Rendu :**

[Visitez Google](https://www.google.com)

### Liens avec Titre (Tooltip)

Vous pouvez ajouter un titre qui apparaîtra au survol du lien en l'ajoutant entre guillemets après l'URL.

```markdown
[GitHub](https://github.com "Le hub du développement logiciel")
```

**Rendu :**

[GitHub](https://github.com "Le hub du développement logiciel")

### Liens Relatifs

Vous pouvez également créer des liens vers des fichiers locaux au sein de votre projet.

```markdown
[Retour à l'introduction](01-introduction.md)
```

**Rendu :**

[Retour à l'introduction](01-introduction.md)

### Liens de Référence

Pour des documents longs, vous pouvez utiliser des liens de référence pour garder le texte propre. La syntaxe se compose de deux parties :

1.  La première partie est `[texte du lien][id]`, où `id` est un identifiant unique.
2.  La seconde partie, n'importe où ailleurs dans le document, définit l'URL : `[id]: URL "Titre optionnel"`.

```markdown
Ceci est un lien vers [mon site][site-perso].

[site-perso]: https://www.example.com "Mon Site Personnel"
```

**Rendu :**

Ceci est un lien vers [mon site][site-perso].

[site-perso]: https://www.example.com "Mon Site Personnel"

---

Dans la prochaine leçon, nous verrons comment insérer des **images et autres médias** dans vos documents Markdown.
