# Chapitre 12 — Les exceptions

[⬅️ Précédent](./11-poo-heritage-polymorphisme.md) | [Sommaire](./README.md) | [Suivant ➡️](./13-collections.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est une **exception** (une erreur à l'exécution).
- Gérer les erreurs avec `try` / `catch` / `finally`.
- Distinguer les types d'exceptions courants.
- **Lancer** ses propres exceptions avec `throw`.

---

## 1. C'est quoi une exception ?

Une **exception** est une **erreur qui survient pendant l'exécution** du programme.
Quand elle se produit et qu'on ne la gère pas, le programme **plante** (s'arrête
brutalement) avec un message d'erreur.

Exemple : diviser par zéro.

```java
int a = 10;
int b = 0;
System.out.println(a / b);   // 💥 ArithmeticException: / by zero
```

Le programme s'arrête et affiche :
```
Exception in thread "main" java.lang.ArithmeticException: / by zero
    at Demo.main(Demo.java:5)
```

> 🧠 Cette trace s'appelle la **stack trace** : elle indique le type d'erreur et la
> ligne où elle s'est produite. **Apprends à la lire**, c'est ton meilleur outil de débogage.

---

## 2. Quelques exceptions courantes

| Exception | Cause typique |
|-----------|---------------|
| `ArithmeticException` | division entière par zéro |
| `ArrayIndexOutOfBoundsException` | accès à un indice de tableau invalide |
| `NullPointerException` | utiliser un objet qui vaut `null` |
| `NumberFormatException` | `Integer.parseInt("abc")` |
| `InputMismatchException` | `nextInt()` mais l'utilisateur tape du texte |
| `StringIndexOutOfBoundsException` | `charAt()` hors limites |

---

## 3. Gérer une exception avec `try` / `catch`

L'idée : **essayer** (`try`) un code risqué, et **attraper** (`catch`) l'erreur si elle
survient, pour réagir proprement au lieu de planter.

```java
try {
    int a = 10;
    int b = 0;
    System.out.println(a / b);   // provoque l'exception
} catch (ArithmeticException e) {
    System.out.println("Erreur : division par zéro impossible.");
}

System.out.println("Le programme continue normalement.");
```

Affiche :
```
Erreur : division par zéro impossible.
Le programme continue normalement.
```

- Le code dans `try` s'exécute.
- Si une exception du type indiqué survient, on saute dans le `catch`.
- Le programme **ne plante pas** et continue après.
- `e` contient des infos sur l'erreur (`e.getMessage()`).

---

## 4. Exemple concret : saisie utilisateur robuste

Un grand classique : l'utilisateur tape du texte alors qu'on attend un nombre.

```java
import java.util.Scanner;

public class SaisieRobuste {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        try {
            System.out.print("Entre ton âge : ");
            int age = Integer.parseInt(sc.nextLine());
            System.out.println("L'an prochain, tu auras " + (age + 1) + " ans.");
        } catch (NumberFormatException e) {
            System.out.println("Ce n'est pas un nombre valide !");
        }

        sc.close();
    }
}
```

Si l'utilisateur tape `"vingt"`, au lieu de planter, le programme affiche
« Ce n'est pas un nombre valide ! ».

---

## 5. Attraper plusieurs types d'exceptions

```java
try {
    int[] tab = {1, 2, 3};
    System.out.println(tab[10]);          // ArrayIndexOutOfBounds
    int x = Integer.parseInt("abc");      // NumberFormatException
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Indice de tableau invalide.");
} catch (NumberFormatException e) {
    System.out.println("Nombre invalide.");
}
```

On peut aussi attraper plusieurs types en un seul `catch` avec `|` :

```java
catch (ArrayIndexOutOfBoundsException | NumberFormatException e) {
    System.out.println("Une erreur de données est survenue.");
}
```

> 💡 On peut attraper `Exception` (le type parent) pour **tout** capter, mais c'est à
> éviter sauf cas précis : mieux vaut gérer les erreurs **spécifiques** que tu attends.

---

## 6. Le bloc `finally`

Le bloc `finally` s'exécute **toujours**, qu'il y ait eu une exception ou non. Il sert
à « nettoyer » (fermer un fichier, une connexion…).

```java
try {
    System.out.println("Tentative...");
    int x = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Erreur attrapée.");
} finally {
    System.out.println("Ce message s'affiche dans tous les cas.");
}
```

Affiche :
```
Tentative...
Erreur attrapée.
Ce message s'affiche dans tous les cas.
```

---

## 7. Lancer ses propres exceptions avec `throw`

Tu peux **déclencher** une exception volontairement quand une règle de ton programme
est violée :

```java
public class CompteBancaire {
    private double solde;

    public void retirer(double montant) {
        if (montant <= 0) {
            throw new IllegalArgumentException("Le montant doit être positif.");
        }
        if (montant > solde) {
            throw new IllegalStateException("Solde insuffisant.");
        }
        solde -= montant;
    }
}
```

Utilisation :

```java
CompteBancaire compte = new CompteBancaire();
try {
    compte.retirer(-50);
} catch (IllegalArgumentException e) {
    System.out.println("Refusé : " + e.getMessage());
}
// Refusé : Le montant doit être positif.
```

> 🧠 `throw` **lance** une exception ; `try/catch` la **rattrape**. Lancer une exception
> est une façon propre de signaler « cette situation est invalide ».

---

## 8. Exceptions vérifiées vs non vérifiées (notion)

Java distingue deux familles :

- **Non vérifiées** (*unchecked*) : erreurs de programmation (`NullPointerException`,
  `ArithmeticException`…). Pas besoin de les déclarer.
- **Vérifiées** (*checked*) : erreurs « prévisibles » liées à l'extérieur (fichiers,
  réseau…), comme `IOException`. Le compilateur **oblige** à les gérer (avec `try/catch`
  ou à les déclarer avec `throws`).

```java
// Exemple : déclarer qu'une méthode peut lancer une exception vérifiée
public void lireFichier() throws IOException {
    // ...
}
```

> 💡 Tu rencontreras `throws IOException` au chapitre 15 (lecture de fichiers). Pour
> l'instant, retiens juste la distinction.

---

## 9. Bonnes pratiques

✅ **À faire :**
- Attraper des exceptions **spécifiques**, pas tout en bloc.
- Mettre dans le `try` **uniquement** le code risqué.
- Donner des **messages d'erreur clairs**.
- Utiliser `throw` pour signaler les états invalides de tes objets.

❌ **À éviter :**
- Un `catch` **vide** qui ignore l'erreur silencieusement :
  ```java
  catch (Exception e) { }   // ❌ on masque le problème !
  ```
- Utiliser les exceptions pour du contrôle de flux normal (ce n'est pas un `if`).

---

## 📝 Exercices

### Exercice 1
Écris un programme qui demande deux entiers et affiche leur division. Gère le cas de la
**division par zéro** avec un `try/catch`.

### Exercice 2
Demande à l'utilisateur de taper un nombre. Tant qu'il ne tape pas un nombre valide,
redemande-lui (boucle + `try/catch` sur `NumberFormatException`).

### Exercice 3
Écris une méthode `racineCarree(double n)` qui renvoie `Math.sqrt(n)`, mais **lance**
une `IllegalArgumentException` si `n` est négatif. Teste-la avec un `try/catch`.

### Exercice 4
Crée un tableau de 3 éléments et essaie d'accéder à l'indice 5. Attrape
l'`ArrayIndexOutOfBoundsException` et affiche un message clair.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
Scanner sc = new Scanner(System.in);
System.out.print("a : ");
int a = sc.nextInt();
System.out.print("b : ");
int b = sc.nextInt();

try {
    System.out.println("Résultat : " + (a / b));
} catch (ArithmeticException e) {
    System.out.println("Division par zéro impossible !");
}
```

**Exercice 2 :**
```java
Scanner sc = new Scanner(System.in);
int nombre = 0;
boolean valide = false;

while (!valide) {
    System.out.print("Entre un nombre : ");
    try {
        nombre = Integer.parseInt(sc.nextLine());
        valide = true;
    } catch (NumberFormatException e) {
        System.out.println("Ce n'est pas un nombre, réessaie.");
    }
}
System.out.println("Merci ! Tu as entré : " + nombre);
```

**Exercice 3 :**
```java
static double racineCarree(double n) {
    if (n < 0) {
        throw new IllegalArgumentException("Pas de racine pour un nombre négatif.");
    }
    return Math.sqrt(n);
}

// dans main :
try {
    System.out.println(racineCarree(-4));
} catch (IllegalArgumentException e) {
    System.out.println("Erreur : " + e.getMessage());
}
```

**Exercice 4 :**
```java
int[] tab = {10, 20, 30};
try {
    System.out.println(tab[5]);
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Indice invalide : ce tableau n'a que " + tab.length + " éléments.");
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une **exception** = une erreur à l'exécution ; non gérée, elle fait planter le programme.
- `try` entoure le code risqué ; `catch` réagit à l'erreur ; `finally` s'exécute toujours.
- Attrape des exceptions **spécifiques** et donne des messages clairs.
- `throw new ...Exception(...)` permet de **signaler** une situation invalide.
- Sais **lire une stack trace** : type d'erreur + ligne = clé du débogage.

---

[⬅️ Précédent](./11-poo-heritage-polymorphisme.md) | [Sommaire](./README.md) | [Suivant : Les collections ➡️](./13-collections.md)
