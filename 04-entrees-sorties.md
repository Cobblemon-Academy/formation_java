# Chapitre 04 — Entrées et sorties

[⬅️ Précédent](./03-operateurs.md) | [Sommaire](./README.md) | [Suivant ➡️](./05-conditions.md)

---

## 🎯 Objectifs

- Afficher proprement à l'écran (`print`, `println`, `printf`).
- **Lire** ce que l'utilisateur tape au clavier avec `Scanner`.
- Lire des nombres, du texte, des booléens.
- Éviter les pièges classiques du `Scanner`.

---

## 1. Afficher : rappel et compléments

```java
System.out.print("Sans retour à la ligne. ");
System.out.println("Avec retour à la ligne.");
```

### Les caractères spéciaux (séquences d'échappement)

| Séquence | Effet |
|----------|-------|
| `\n` | nouvelle ligne |
| `\t` | tabulation |
| `\"` | guillemet `"` |
| `\\` | antislash `\` |

```java
System.out.println("Nom :\tDupont");
System.out.println("Il a dit : \"Bonjour\"");
System.out.println("Chemin : C:\\Users\\Marie");
```

### `printf` — affichage formaté

`printf` permet de contrôler le format (utile pour les nombres) :

```java
double prix = 19.5;
System.out.printf("Le prix est %.2f €%n", prix);   // Le prix est 19,50 €
```

- `%.2f` = un nombre à virgule avec **2 décimales**.
- `%d` = un entier, `%s` = une chaîne, `%n` = nouvelle ligne.

```java
String nom = "Léa";
int age = 28;
System.out.printf("%s a %d ans.%n", nom, age);   // Léa a 28 ans.
```

> 💡 `printf` ne va **pas** à la ligne tout seul : utilise `%n` (ou `\n`) à la fin.

---

## 2. Lire au clavier : le `Scanner`

Pour qu'un programme soit **interactif**, il doit pouvoir lire ce que l'utilisateur tape.
En Java, on utilise la classe `Scanner`.

### Les 3 étapes

```java
import java.util.Scanner;   // 1. Importer Scanner (tout en haut du fichier)

public class Demo {
    public static void main(String[] args) {
        Scanner clavier = new Scanner(System.in);   // 2. Créer le scanner

        System.out.print("Quel est ton prénom ? ");
        String prenom = clavier.nextLine();          // 3. Lire une ligne

        System.out.println("Bonjour " + prenom + " !");

        clavier.close();   // (optionnel) fermer le scanner
    }
}
```

> ⚠️ La ligne `import java.util.Scanner;` doit être **tout en haut**, avant `public class`.

---

## 3. Lire différents types

Le `Scanner` a une méthode par type de donnée :

| Méthode | Lit… | Exemple |
|---------|------|---------|
| `nextLine()` | une **ligne** de texte entière | `"Marie Dupont"` |
| `next()` | un **mot** (jusqu'à l'espace) | `"Marie"` |
| `nextInt()` | un **entier** | `42` |
| `nextDouble()` | un **décimal** | `3.14` |
| `nextBoolean()` | un **booléen** | `true` |

### Exemple complet

```java
import java.util.Scanner;

public class Inscription {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ton prénom : ");
        String prenom = sc.nextLine();

        System.out.print("Ton âge : ");
        int age = sc.nextInt();

        System.out.print("Ta taille (m) : ");
        double taille = sc.nextDouble();

        System.out.println("---");
        System.out.println(prenom + ", " + age + " ans, " + taille + " m");

        sc.close();
    }
}
```

---

## 4. ⚠️ Le piège classique : `nextInt()` puis `nextLine()`

C'est **l'erreur la plus fréquente** des débutants. Observe :

```java
System.out.print("Ton âge : ");
int age = sc.nextInt();        // lit le nombre... mais laisse le "Entrée" en attente

System.out.print("Ton nom : ");
String nom = sc.nextLine();    // ❌ lit le "Entrée" restant → chaîne vide !
```

**Pourquoi ?** `nextInt()` lit le nombre mais **pas** le retour à la ligne (la touche
Entrée). Le `nextLine()` suivant récupère alors ce retour à la ligne vide.

### ✅ La solution

Ajoute un `sc.nextLine();` « poubelle » pour absorber le retour à la ligne :

```java
int age = sc.nextInt();
sc.nextLine();              // ✅ on vide le retour à la ligne
String nom = sc.nextLine(); // maintenant ça marche
```

> 🧠 **Règle simple :** après un `nextInt()` / `nextDouble()`, si tu enchaînes avec un
> `nextLine()`, ajoute un `nextLine()` intermédiaire.

---

## 5. Petit programme interactif complet

```java
import java.util.Scanner;

public class Calculatrice {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Premier nombre : ");
        double a = sc.nextDouble();

        System.out.print("Deuxième nombre : ");
        double b = sc.nextDouble();

        System.out.println("Somme       : " + (a + b));
        System.out.println("Différence  : " + (a - b));
        System.out.println("Produit     : " + (a * b));
        System.out.printf("Quotient    : %.2f%n", a / b);

        sc.close();
    }
}
```

> 💡 Pour tester un programme qui lit au clavier, lance-le et **tape les valeurs**
> quand il les demande, puis appuie sur Entrée.

---

## 📝 Exercices

### Exercice 1
Demande son **prénom** et son **âge** à l'utilisateur, puis affiche :
`Bonjour Marie, l'an prochain tu auras 29 ans !`
(Attention au piège `nextInt()` / `nextLine()`.)

### Exercice 2
Demande la **longueur** et la **largeur** d'un rectangle (décimaux), puis affiche son
**périmètre** et sa **surface**, avec 2 décimales (`printf`).

### Exercice 3
Demande deux entiers `a` et `b`, puis affiche le résultat de la **division entière**
et du **reste** (`a / b` et `a % b`).

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
import java.util.Scanner;

public class Salutation {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Ton prénom : ");
        String prenom = sc.nextLine();

        System.out.print("Ton âge : ");
        int age = sc.nextInt();

        System.out.println("Bonjour " + prenom + ", l'an prochain tu auras " + (age + 1) + " ans !");
        sc.close();
    }
}
```
> Ici on lit le prénom **avant** l'âge, donc pas de souci de retour à la ligne.

**Exercice 2 :**
```java
import java.util.Scanner;

public class Rectangle {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Longueur : ");
        double longueur = sc.nextDouble();

        System.out.print("Largeur : ");
        double largeur = sc.nextDouble();

        double perimetre = 2 * (longueur + largeur);
        double surface = longueur * largeur;

        System.out.printf("Périmètre : %.2f%n", perimetre);
        System.out.printf("Surface   : %.2f%n", surface);
        sc.close();
    }
}
```

**Exercice 3 :**
```java
import java.util.Scanner;

public class Division {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("a : ");
        int a = sc.nextInt();
        System.out.print("b : ");
        int b = sc.nextInt();

        System.out.println("Quotient : " + (a / b));
        System.out.println("Reste    : " + (a % b));
        sc.close();
    }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- `System.out.printf(...)` permet un affichage **formaté** (`%.2f`, `%d`, `%s`, `%n`).
- Pour **lire au clavier** : `import java.util.Scanner;` puis `new Scanner(System.in)`.
- `nextLine()` lit une ligne, `nextInt()` un entier, `nextDouble()` un décimal.
- **Piège :** après `nextInt()`/`nextDouble()`, ajoute un `nextLine()` avant de lire une ligne.
- On peut `close()` le scanner à la fin.

---

[⬅️ Précédent](./03-operateurs.md) | [Sommaire](./README.md) | [Suivant : Les conditions ➡️](./05-conditions.md)
