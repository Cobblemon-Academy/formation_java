# Chapitre 08 — Les méthodes

[⬅️ Précédent](./07-tableaux.md) | [Sommaire](./README.md) | [Suivant ➡️](./09-chaines-caracteres.md)

---

## 🎯 Objectifs

- Découper son code en **méthodes** (fonctions) réutilisables.
- Comprendre les **paramètres** et la **valeur de retour**.
- Saisir la **portée** des variables.
- Découvrir la **surcharge** de méthodes.

---

## 1. Pourquoi des méthodes ?

Une **méthode** est un bloc de code **nommé** que l'on peut **réutiliser** autant de
fois qu'on veut. Avantages :

- **Éviter les répétitions** (principe DRY : *Don't Repeat Yourself*).
- **Organiser** le code en petits morceaux compréhensibles.
- **Réutiliser** une logique sans la réécrire.

Tu en utilises déjà : `System.out.println(...)` **est** une méthode ! `main` aussi.

---

## 2. Créer sa première méthode

```java
public class Demo {

    // Une méthode qui dit bonjour
    static void direBonjour() {
        System.out.println("Bonjour !");
    }

    public static void main(String[] args) {
        direBonjour();   // on l'appelle
        direBonjour();   // on peut la rappeler autant qu'on veut
    }
}
```

Affiche `Bonjour !` deux fois.

### Anatomie

```java
static void direBonjour() {
   │     │       │       │
   │     │       │       └─ pas de paramètres
   │     │       └───────── le nom de la méthode
   │     └───────────────── type de retour (void = ne renvoie rien)
   └─────────────────────── static (on l'explique au chapitre POO)
```

> 💡 Pour l'instant, on met `static` devant nos méthodes pour pouvoir les appeler
> depuis `main`. On comprendra vraiment ce mot au chapitre 10.

---

## 3. Les paramètres : donner des informations à la méthode

Une méthode peut recevoir des **données d'entrée**, appelées **paramètres** :

```java
static void saluer(String prenom) {
    System.out.println("Bonjour " + prenom + " !");
}

public static void main(String[] args) {
    saluer("Marie");    // Bonjour Marie !
    saluer("Paul");     // Bonjour Paul !
}
```

- `String prenom` → le **paramètre** (déclaré dans la méthode).
- `"Marie"` → l'**argument** (la valeur fournie lors de l'appel).

### Plusieurs paramètres

```java
static void afficherSomme(int a, int b) {
    System.out.println(a + " + " + b + " = " + (a + b));
}

afficherSomme(3, 5);   // 3 + 5 = 8
```

> ⚠️ L'ordre et le type des arguments doivent **correspondre** aux paramètres.

---

## 4. La valeur de retour : récupérer un résultat

Jusqu'ici nos méthodes affichaient (`void` = ne renvoie rien). Mais souvent, on veut
qu'une méthode **calcule** et **renvoie** un résultat avec `return`.

```java
static int addition(int a, int b) {
    return a + b;        // renvoie le résultat
}

public static void main(String[] args) {
    int resultat = addition(3, 5);   // on récupère 8
    System.out.println(resultat);

    // On peut l'utiliser directement
    System.out.println(addition(10, 20));   // 30
}
```

- `int` avant le nom → le **type** de ce qui est renvoyé.
- `return a + b;` → renvoie la valeur **et** termine la méthode.

> 🧠 `void` = ne renvoie rien (juste une action).
> Un type (`int`, `double`, `String`, `boolean`…) = renvoie une valeur de ce type.

### Exemple : une méthode qui renvoie un booléen

```java
static boolean estPair(int n) {
    return n % 2 == 0;
}

if (estPair(10)) {
    System.out.println("10 est pair");
}
```

---

## 5. `return` arrête la méthode

Dès que `return` est exécuté, la méthode se **termine** immédiatement :

```java
static String mention(int note) {
    if (note >= 16) {
        return "Très bien";
    }
    if (note >= 10) {
        return "Reçu";
    }
    return "Recalé";
}
```

Dès qu'un `return` est atteint, le reste est ignoré.

---

## 6. La portée des variables (*scope*)

Une variable déclarée **dans** une méthode (ou un bloc) n'existe **que** là. C'est
sa **portée**.

```java
static void test() {
    int x = 10;      // x n'existe que dans test()
    System.out.println(x);
}

public static void main(String[] args) {
    test();
    // System.out.println(x); ❌ ERREUR : x n'existe pas ici
}
```

> 🧠 Chaque méthode a ses **propres** variables. Deux méthodes peuvent avoir une
> variable nommée `x` sans aucun conflit : ce sont des variables différentes.

### Les paramètres sont des copies (pour les types primitifs)

```java
static void doubler(int n) {
    n = n * 2;   // modifie la copie locale, pas l'original
}

public static void main(String[] args) {
    int x = 5;
    doubler(x);
    System.out.println(x);   // 5 (inchangé !)
}
```

Pour un type primitif, la méthode reçoit une **copie** de la valeur. Modifier le
paramètre ne change pas la variable d'origine. (Les tableaux et objets se comportent
différemment — on le verra plus tard.)

---

## 7. Décomposer un programme : exemple complet

```java
public class Geometrie {

    static double aireRectangle(double longueur, double largeur) {
        return longueur * largeur;
    }

    static double perimetreRectangle(double longueur, double largeur) {
        return 2 * (longueur + largeur);
    }

    static void afficherInfos(double longueur, double largeur) {
        System.out.println("Aire      : " + aireRectangle(longueur, largeur));
        System.out.println("Périmètre : " + perimetreRectangle(longueur, largeur));
    }

    public static void main(String[] args) {
        afficherInfos(5, 3);
        afficherInfos(10, 2);
    }
}
```

> 💡 Remarque comme `main` reste **court et lisible** : il **délègue** le travail aux
> méthodes. C'est tout l'intérêt !

---

## 8. La surcharge (*overloading*)

On peut créer **plusieurs méthodes du même nom** si elles ont des **paramètres
différents**. Java choisit la bonne selon les arguments :

```java
static int addition(int a, int b) {
    return a + b;
}

static double addition(double a, double b) {
    return a + b;
}

static int addition(int a, int b, int c) {
    return a + b + c;
}

// Appels
addition(2, 3);          // utilise la 1re (int, int)
addition(2.5, 1.5);      // utilise la 2e (double, double)
addition(1, 2, 3);       // utilise la 3e (int, int, int)
```

> 🧠 La **surcharge** = même nom, **signatures** différentes (nombre ou type de
> paramètres). Pratique pour proposer plusieurs variantes d'une opération.

---

## 📝 Exercices

### Exercice 1
Écris une méthode `carre(int n)` qui renvoie le carré de `n`. Teste-la dans `main`.

### Exercice 2
Écris une méthode `estMajeur(int age)` qui renvoie un `boolean`. Utilise-la dans un
`if` pour afficher un message.

### Exercice 3
Écris une méthode `max(int a, int b)` qui renvoie le plus grand des deux nombres.
Puis une méthode `max(int a, int b, int c)` (surcharge) pour trois nombres.

### Exercice 4
Écris une méthode `sommeTableau(int[] tab)` qui renvoie la somme des éléments d'un
tableau. Teste-la avec `{1, 2, 3, 4, 5}`.

### Exercice 5
Écris une méthode `estPremier(int n)` qui renvoie `true` si `n` est un nombre premier.
(Un nombre premier n'est divisible que par 1 et lui-même ; on teste les diviseurs de
2 à n-1.)

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
static int carre(int n) {
    return n * n;
}
// dans main : System.out.println(carre(5));  → 25
```

**Exercice 2 :**
```java
static boolean estMajeur(int age) {
    return age >= 18;
}
// dans main :
if (estMajeur(20)) {
    System.out.println("Majeur");
}
```

**Exercice 3 :**
```java
static int max(int a, int b) {
    return (a > b) ? a : b;
}

static int max(int a, int b, int c) {
    return max(max(a, b), c);   // on réutilise la version à 2 paramètres
}
```

**Exercice 4 :**
```java
static int sommeTableau(int[] tab) {
    int somme = 0;
    for (int v : tab) {
        somme += v;
    }
    return somme;
}
// dans main : System.out.println(sommeTableau(new int[]{1,2,3,4,5}));  → 15
```

**Exercice 5 :**
```java
static boolean estPremier(int n) {
    if (n < 2) {
        return false;
    }
    for (int i = 2; i < n; i++) {
        if (n % i == 0) {
            return false;   // divisible → pas premier
        }
    }
    return true;
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une **méthode** = un bloc de code nommé, réutilisable.
- Les **paramètres** sont les entrées ; l'**argument** est la valeur passée à l'appel.
- `return` renvoie un résultat **et** termine la méthode ; `void` = ne renvoie rien.
- Les variables d'une méthode sont **locales** (portée limitée).
- Les types primitifs sont passés par **copie**.
- La **surcharge** = même nom, paramètres différents.

---

[⬅️ Précédent](./07-tableaux.md) | [Sommaire](./README.md) | [Suivant : Les chaînes de caractères ➡️](./09-chaines-caracteres.md)
