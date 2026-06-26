# Chapitre 01 — Structure d'un programme Java

[⬅️ Précédent](./00-introduction-installation.md) | [Sommaire](./README.md) | [Suivant ➡️](./02-variables-types.md)

---

## 🎯 Objectifs

- Décortiquer ligne par ligne un programme Java.
- Comprendre les notions de **classe**, **méthode** et **`main`**.
- Savoir écrire des **commentaires**.
- Comprendre la différence entre **compiler** et **exécuter**.

---

## 1. Anatomie d'un programme

Reprenons notre « Hello World » et examinons-le morceau par morceau :

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World !");
    }
}
```

Regardons chaque élément :

### 🔹 `public class Hello`

- `class` veut dire « **classe** ». En Java, **tout** le code vit à l'intérieur d'une classe.
- `Hello` est le **nom** de la classe (choisi par toi). Convention : il commence par une **majuscule**.
- `public` signifie que la classe est **accessible** depuis l'extérieur.

### 🔹 Les accolades `{ }`

- Elles délimitent un **bloc** de code (un début et une fin).
- Chaque `{` ouvrante doit avoir sa `}` fermante.
- On **indente** (décale vers la droite) le code à l'intérieur pour le rendre lisible.

### 🔹 `public static void main(String[] args)`

C'est **LA** ligne magique : le **point d'entrée** du programme.
Quand tu lances `java Hello`, Java cherche cette méthode `main` et exécute ce qu'il y a dedans.

Décomposons :

| Morceau | Signification (pour l'instant) |
|---------|-------------------------------|
| `public` | accessible de l'extérieur |
| `static` | appartient à la classe (on l'expliquera plus tard) |
| `void` | ne renvoie aucune valeur |
| `main` | le nom obligatoire du point d'entrée |
| `String[] args` | des informations passées au programme au démarrage |

> 🧠 **Pour l'instant, retiens simplement :** tout ce que tu veux exécuter va
> **à l'intérieur des accolades de `main`**.

### 🔹 `System.out.println("Hello World !");`

- `System.out.println(...)` = **« afficher une ligne à l'écran »**.
- Le texte entre **guillemets** `"..."` est ce qui sera affiché.
- Le **point-virgule** `;` à la fin marque la fin de l'**instruction**. Obligatoire !

---

## 2. Les règles de base de la syntaxe

1. **Chaque instruction se termine par `;`**
   ```java
   System.out.println("Ligne 1");
   System.out.println("Ligne 2");
   ```

2. **Java fait la différence entre majuscules et minuscules** (*case-sensitive*).
   `System` ≠ `system`. `Main` ≠ `main`.

3. **Les accolades vont par paires** `{ }`.

4. **L'indentation** (les décalages) n'est pas obligatoire pour la machine, mais
   **essentielle** pour la lisibilité. Utilise 4 espaces par niveau.

> ❗ Les deux erreurs les plus fréquentes du débutant :
> - oublier le **point-virgule** `;`
> - oublier une **accolade** `}`

---

## 3. `println` vs `print`

```java
System.out.println("Bonjour");   // affiche puis passe à la ligne
System.out.print("A");           // affiche sans passer à la ligne
System.out.print("B");
```

Résultat :
```
Bonjour
AB
```

- `println` = *print line* → affiche **et** va à la ligne.
- `print` = affiche **sans** aller à la ligne.

Tu peux aussi forcer un retour à la ligne avec `\n` :

```java
System.out.print("Ligne 1\nLigne 2\n");
```

---

## 4. Les commentaires

Les commentaires sont du texte **ignoré** par Java. Ils servent à expliquer ton code
(à toi-même ou aux autres).

```java
// Ceci est un commentaire sur une seule ligne

/*
   Ceci est un commentaire
   sur plusieurs lignes
*/

/**
 * Ceci est un commentaire de documentation (Javadoc).
 * On l'utilise pour décrire une classe ou une méthode.
 */
```

> 💡 Un bon commentaire explique **pourquoi** on fait quelque chose, pas seulement **quoi**.

---

## 5. Compiler vs Exécuter (rappel important)

```
   Hello.java   ──▶  javac Hello.java  ──▶   Hello.class   ──▶  java Hello  ──▶  Résultat
 (code source)        (compilation)         (bytecode)          (exécution)
```

- **Compiler** (`javac`) : vérifie ton code et le traduit en bytecode.
  Si tu as une faute de syntaxe, l'erreur apparaît **ici**.
- **Exécuter** (`java`) : lance réellement le programme.

> 🧠 Une **erreur de compilation** empêche le programme de tourner. Tant que `javac`
> n'est pas content, inutile d'essayer `java`.

---

## 6. Lire un message d'erreur

N'aie pas peur des erreurs : elles t'aident ! Exemple, si tu oublies un `;` :

```
Hello.java:3: error: ';' expected
        System.out.println("Hello World !")
                                           ^
1 error
```

Comment le lire :
- `Hello.java:3` → l'erreur est dans le fichier `Hello.java`, **ligne 3**.
- `';' expected` → il manque un point-virgule.
- Le `^` pointe l'endroit du problème.

> 👉 **Réflexe :** lis toujours le **numéro de ligne** et le **message**. La plupart
> des erreurs de débutant sont très explicites.

---

## 📝 Exercices

### Exercice 1
Écris un programme `Carte.java` qui affiche, chacun sur sa propre ligne :
```
Nom : Dupont
Prénom : Léa
Ville : Paris
```

### Exercice 2
Réécris l'exercice 1 en utilisant **un seul** `System.out.println` (indice : `\n`).

### Exercice 3
Voici un code avec **3 erreurs**. Trouve-les et corrige-les :
```java
public class Bug {
    public static void main(String[] args) {
        System.out.println("Première ligne")
        System.out.Println("Deuxième ligne");
    }

```

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
public class Carte {
    public static void main(String[] args) {
        System.out.println("Nom : Dupont");
        System.out.println("Prénom : Léa");
        System.out.println("Ville : Paris");
    }
}
```

**Exercice 2 :**
```java
public class Carte {
    public static void main(String[] args) {
        System.out.println("Nom : Dupont\nPrénom : Léa\nVille : Paris");
    }
}
```

**Exercice 3 :** les 3 erreurs étaient :
1. Ligne `Première ligne` : il **manque le `;`**.
2. `System.out.Println` : `Println` avec une majuscule n'existe pas → c'est `println`.
3. Il **manque une accolade fermante `}`** à la fin (celle de la classe).

Version corrigée :
```java
public class Bug {
    public static void main(String[] args) {
        System.out.println("Première ligne");
        System.out.println("Deuxième ligne");
    }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Tout code Java vit dans une **classe**.
- Le programme démarre dans la méthode **`main`**.
- Chaque instruction finit par `;`, les blocs sont entre `{ }`.
- Java distingue **majuscules et minuscules**.
- `println` va à la ligne, `print` non.
- Les **commentaires** (`//`, `/* */`) sont ignorés par Java.
- Les erreurs de **compilation** indiquent la ligne et le problème : apprends à les lire.

---

[⬅️ Précédent](./00-introduction-installation.md) | [Sommaire](./README.md) | [Suivant : Variables et types ➡️](./02-variables-types.md)
