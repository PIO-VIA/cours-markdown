# Leçon 4: Images et Médias

Insérer des images et d'autres médias en Markdown est aussi simple que de créer des liens. Cette leçon vous montrera comment enrichir vos documents avec des éléments visuels.

## 1. Insérer une Image

La syntaxe pour insérer une image est très similaire à celle des liens, mais elle est précédée d'un point d'exclamation (`!`).

La syntaxe est : `![Texte alternatif](URL de l'image)`

- Le **texte alternatif** (alt text) est important pour l'accessibilité. Il est affiché si l'image ne peut pas être chargée et est lu par les lecteurs d'écran.
- L'**URL de l'image** peut être un lien vers une image en ligne ou un chemin vers un fichier local.

### Image depuis une URL

```markdown
![Logo de Markdown](https://markdown-here.com/img/icon256.png)
```

**Rendu :**

![Logo de Markdown](https://markdown-here.com/img/icon256.png)

### Image depuis un Fichier Local

Si vous avez une image dans votre projet, vous pouvez utiliser un chemin relatif.

```markdown
![Mon chat](./images/mon-chat.jpg)
```
*(Cet exemple suppose que vous avez un dossier `images` avec un fichier `mon-chat.jpg` à l'intérieur.)*

---

## 2. Images Cliquables (Images avec Liens)

Pour rendre une image cliquable, il suffit d'envelopper la syntaxe de l'image dans la syntaxe d'un lien.

La syntaxe est : `[![Texte alternatif](URL de l'image)](URL du lien)`

```markdown
[![Le logo de Google](https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png)](https://www.google.com)
```

**Rendu :**

[![Le logo de Google](https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png)](https://www.google.com)

---

## 3. Contrôler la Taille de l'Image (Limitations)

Markdown standard ne fournit pas de syntaxe pour contrôler la taille des images. Cependant, il existe des solutions de contournement :

- **Utiliser HTML :** Comme Markdown est souvent converti en HTML, vous pouvez utiliser directement une balise `<img>` pour spécifier la largeur et la hauteur.

  ```html
  <img src="https://markdown-here.com/img/icon256.png" width="50" height="50">
  ```

  **Rendu :**

  <img src="https://markdown-here.com/img/icon256.png" width="50" height="50">

- **Extensions Markdown :** Certaines plateformes (comme GitLab) ont des extensions qui permettent de spécifier la taille, mais ce n'est pas standard.

---

## 4. Insérer d'Autres Médias (Vidéos, etc.)

Markdown ne prend pas en charge l'intégration de vidéos ou d'autres médias complexes de manière native.

La solution la plus courante est d'utiliser du HTML. Par exemple, pour intégrer une vidéo YouTube, vous pouvez utiliser le code d'intégration fourni par YouTube (généralement une balise `<iframe>`).

```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allowfullscreen></iframe>
```

**Rendu (peut ne pas fonctionner sur toutes les plateformes Markdown) :**

<iframe width="560" height="315" src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allowfullscreen></iframe>

Une autre approche simple consiste à insérer une image de la miniature de la vidéo qui est un lien vers la vidéo elle-même.

```markdown
[![Miniature de la vidéo](https://img.youtube.com/vi/dQw4w9WgXcQ/0.jpg)](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
```

---

Dans la prochaine leçon, nous aborderons la création de **tableaux** et l'insertion de **blocs de code**.
