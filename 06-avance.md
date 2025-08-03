# Leçon 6: Fonctionnalités Avancées et "Flavors" de Markdown

Dans cette dernière leçon, nous allons au-delà de la syntaxe de base pour explorer des fonctionnalités avancées, des extensions populaires et la notion de "saveurs" (Flavors) de Markdown.

## 1. Les "Flavors" de Markdown (Saveurs)

Markdown n'est pas un standard unique et rigide. Au fil du temps, différentes plateformes ont ajouté leurs propres fonctionnalités. C'est ce qu'on appelle les **"Flavors"** (saveurs) de Markdown.

- **Markdown Original :** La syntaxe de base créée par John Gruber. Très limitée.
- **CommonMark :** Une initiative pour standardiser la syntaxe de base et la rendre plus cohérente. C'est aujourd'hui la référence pour de nombreux outils.
- **GitHub Flavored Markdown (GFM) :** L'une des saveurs les plus populaires. Elle est utilisée par GitHub et ajoute de nombreuses fonctionnalités, dont :
    - Les tableaux
    - Le texte barré (`~~texte~~`)
    - Les listes de tâches (`- [x]`)
    - La coloration syntaxique
    - La conversion automatique des liens
- **Autres saveurs :** GitLab, MultiMarkdown, et d'autres ont également leurs propres extensions.

Il est important de savoir quelle saveur de Markdown votre outil utilise pour connaître les fonctionnalités disponibles. Ce cours est principalement basé sur **GitHub Flavored Markdown (GFM)**.

---

## 2. Échapper des Caractères

Que faire si vous voulez afficher un caractère spécial de Markdown sans qu'il soit interprété ? Par exemple, afficher littéralement `*texte*` au lieu de *texte*.

Utilisez l'antislash (`\`) pour échapper un caractère.

```markdown
Je veux afficher \*ceci\* sans qu'il soit en italique.

Et un \# pour ne pas créer de titre.
```

**Rendu :**

Je veux afficher \*ceci\* sans qu'il soit en italique.

Et un \# pour ne pas créer de titre.

---

## 3. Liens et URLs Automatiques

La plupart des parseurs modernes (comme celui de GitHub) convertissent automatiquement les URLs en liens cliquables.

```markdown
Visitez https://www.github.com pour en savoir plus.
```

**Rendu :**

Visitez https://www.github.com pour en savoir plus.

---

## 4. Les Notes de Bas de Page

Les notes de bas de page sont une extension qui permet d'ajouter des annotations sans encombrer le texte.

La syntaxe est la suivante :
1.  Dans le texte, ajoutez `[^identifiant]`.
2.  N'importe où ailleurs, définissez la note : `[^identifiant]: Texte de la note.`

```markdown
Ceci est un texte avec une note de bas de page.[^1]

[^1]: Voici la définition de la note.
```

**Rendu :**

Ceci est un texte avec une note de bas de page.[^1]

[^1]: Voici la définition de la note.

---

## 5. Les Listes de Définitions

Une autre extension utile pour créer des glossaires ou des listes de définitions.

```markdown
Terme 1
: Définition du terme 1.

Terme 2
: Définition du terme 2, qui peut être plus longue.
```

**Rendu :**

Terme 1
: Définition du terme 1.

Terme 2
: Définition du terme 2, qui peut être plus longue.

---

## 6. HTML Brut

Vous pouvez écrire du code HTML directement dans un fichier Markdown. C'est utile pour des fonctionnalités non prises en charge nativement.

```markdown
Voici du texte <span style="color:red">en rouge</span>.

<details>
  <summary>Cliquez pour en savoir plus</summary>
  Ce contenu est initialement masqué.
</details>
```

**Rendu :**

Voici du texte <span style="color:red">en rouge</span>.

<details>
  <summary>Cliquez pour en savoir plus</summary>
  Ce contenu est initialement masqué.
</details>

---

## 7. Les Diagrammes (Spécifique à certaines plateformes)

Des plateformes comme GitHub et GitLab permettent de créer des diagrammes avec **Mermaid**.

````markdown
```mermaid
graph TD;
    A[Début] --> B{Condition ?};
    B -->|Oui| C[Action 1];
    B -->|Non| D[Action 2];
    C --> E[Fin];
    D --> E[Fin];
```
````

---


Félicitations ! Vous avez terminé ce cours sur Markdown. La meilleure façon de maîtriser ces concepts est de **pratiquer**. N'hésitez pas à créer vos propres documents et à expérimenter avec toutes ces fonctionnalités.
