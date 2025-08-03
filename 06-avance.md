# Leçon 6: Fonctionnalités Avancées

Dans cette dernière leçon, nous allons explorer des fonctionnalités moins courantes mais très utiles de Markdown, ainsi que des extensions populaires qui enrichissent ses capacités.

## 1. Échapper des Caractères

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

## 2. Les Émojis

Sur de nombreuses plateformes (comme GitHub, GitLab, ou Slack), vous pouvez insérer des émojis en utilisant leur code court entre deux-points (`:`).

```markdown
Markdown, c'est :rocket: ! J'adore :heart:.

Quelques autres exemples : :smile:, :tada:, :warning:.
```

**Rendu :**

Markdown, c'est :rocket: ! J'adore :heart:.

Quelques autres exemples : :smile:, :tada:, :warning:.

Pour trouver la liste des codes d'émojis, vous pouvez consulter des sites comme la [Emoji Cheat Sheet](https://www.webfx.com/tools/emoji-cheat-sheet/).

---

## 3. Les Notes de Bas de Page

Les notes de bas de page sont une extension de Markdown qui permet d'ajouter des annotations ou des références sans encombrer le texte principal.

La syntaxe est similaire à celle des liens de référence :

1.  Dans le texte, ajoutez `[^identifiant]`.
2.  N'importe où ailleurs dans le document, définissez la note : `[^identifiant]: Texte de la note.`

```markdown
Ceci est un texte avec une note de bas de page.[^1]

Et en voici une autre.[^note-importante]

[^1]: Voici la première note.
[^note-importante]: Les notes sont numérotées automatiquement, quel que soit l'identifiant.
```

**Rendu :**

Ceci est un texte avec une note de bas de page.[^1]

Et en voici une autre.[^note-importante]

[^1]: Voici la première note.
[^note-importante]: Les notes sont numérotées automatiquement, quel que soit l'identifiant.

---

## 4. HTML Brut

L'un des plus grands atouts de Markdown est qu'il est un sur-ensemble de HTML. Cela signifie que vous pouvez écrire du code HTML directement dans un fichier Markdown, et il sera généralement interprété correctement.

C'est utile pour des fonctionnalités non prises en charge nativement, comme :

- Changer la couleur du texte.
- Redimensionner des images.
- Intégrer des contenus complexes (vidéos, cartes).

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

## 5. Les Diagrammes (Spécifique à certaines plateformes)

Des plateformes comme GitHub et GitLab ont étendu Markdown pour permettre la création de diagrammes directement dans le code, en utilisant des outils comme **Mermaid**.

Pour créer un diagramme, utilisez un bloc de code avec le langage `mermaid`.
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

**Rendu (sur une plateforme compatible) :**

```mermaid
graph TD;
    A[Début] --> B{Condition ?};
    B -->|Oui| C[Action 1];
    B -->|Non| D[Action 2];
    C --> E[Fin];
    D --> E[Fin];
```

---

Félicitations ! Vous avez terminé les leçons de ce cours sur Markdown. La meilleure façon de maîtriser ces concepts est de pratiquer. N'hésitez pas à créer vos propres documents et à expérimenter avec toutes ces fonctionnalités.
