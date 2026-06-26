# Chapitre 17 — Interfaces fonctionnelles & expressions lambda

[⬅️ Précédent](./16-classes-internes.md) | [Sommaire](./README.md) | [Suivant ➡️](./18-streams.md)

---

## 🎯 Objectifs

- Comprendre les **interfaces fonctionnelles**.
- Écrire des **expressions lambda**.
- Utiliser les interfaces fonctionnelles standard (`Function`, `Predicate`…).
- Connaître les **références de méthode** (`::`).

---

## 1. Une interface fonctionnelle, c'est quoi ?

Une **interface fonctionnelle** est une interface avec **exactement une** méthode
abstraite. C'est le support des lambdas.

```java
@FunctionalInterface
public interface Operation {
    int appliquer(int a, int b);
}
```

L'annotation `@FunctionalInterface` est optionnelle mais recommandée : le compilateur
vérifie qu'il n'y a bien qu'une seule méthode abstraite.

---

## 2. Le problème que résout la lambda

Avant Java 8, pour fournir cette opération, il fallait une classe anonyme verbeuse :

```java
Operation addition = new Operation() {
    @Override
    public int appliquer(int a, int b) {
        return a + b;
    }
};
```

Avec une **lambda**, ça devient :

```java
Operation addition = (a, b) -> a + b;
System.out.println(addition.appliquer(3, 5));   // 8
```

> 🧠 Une lambda = une **fonction écrite de façon concise**. La syntaxe `(paramètres) ->
> corps` remplace toute la cérémonie de la classe anonyme.

---

## 3. La syntaxe des lambdas

```java
// Sans paramètre
() -> System.out.println("Hello")

// Un paramètre (parenthèses optionnelles)
x -> x * 2
(x) -> x * 2

// Plusieurs paramètres
(a, b) -> a + b

// Corps sur plusieurs lignes (accolades + return)
(a, b) -> {
    int somme = a + b;
    return somme;
}
```

Règles :
- Le **type** des paramètres est souvent déduit (pas besoin de l'écrire).
- Si le corps est une seule expression, pas besoin de `{}` ni de `return`.
- Si le corps a plusieurs instructions, il faut `{}` et `return` (sauf retour `void`).

---

## 4. Les interfaces fonctionnelles standard (`java.util.function`)

Java fournit des interfaces toutes prêtes. **Apprends ces quatre**, elles couvrent 90%
des cas :

| Interface | Méthode | Rôle | Exemple lambda |
|-----------|---------|------|----------------|
| `Function<T,R>` | `R apply(T t)` | transforme T en R | `x -> x.length()` |
| `Predicate<T>` | `boolean test(T t)` | teste une condition | `x -> x > 0` |
| `Consumer<T>` | `void accept(T t)` | consomme (effet de bord) | `x -> System.out.println(x)` |
| `Supplier<T>` | `T get()` | fournit une valeur | `() -> new Random().nextInt()` |

```java
import java.util.function.*;

Function<String, Integer> longueur = s -> s.length();
System.out.println(longueur.apply("Bonjour"));   // 7

Predicate<Integer> estPositif = n -> n > 0;
System.out.println(estPositif.test(-3));          // false

Consumer<String> afficher = s -> System.out.println("→ " + s);
afficher.accept("test");                          // → test

Supplier<String> bonjour = () -> "Salut !";
System.out.println(bonjour.get());                // Salut !
```

Autres utiles : `BiFunction<T,U,R>` (deux paramètres), `UnaryOperator<T>`
(T → T), `BinaryOperator<T>` (T,T → T).

---

## 5. Les références de méthode (`::`)

Quand une lambda ne fait **qu'appeler une méthode existante**, on peut utiliser une
**référence de méthode**, plus concise :

```java
// Lambda
Function<String, Integer> f1 = s -> Integer.parseInt(s);
// Référence de méthode équivalente
Function<String, Integer> f2 = Integer::parseInt;

// Lambda
Consumer<String> c1 = s -> System.out.println(s);
// Référence
Consumer<String> c2 = System.out::println;
```

Les 4 formes :

| Forme | Syntaxe | Exemple |
|-------|---------|---------|
| Méthode statique | `Classe::methode` | `Integer::parseInt` |
| Méthode d'instance (objet précis) | `objet::methode` | `System.out::println` |
| Méthode d'instance (type) | `Classe::methode` | `String::toUpperCase` |
| Constructeur | `Classe::new` | `ArrayList::new` |

---

## 6. Passer une lambda à une méthode

L'intérêt des lambdas : **passer du comportement en paramètre**.

```java
import java.util.function.Predicate;
import java.util.ArrayList;
import java.util.List;

static List<Integer> filtrer(List<Integer> liste, Predicate<Integer> condition) {
    List<Integer> resultat = new ArrayList<>();
    for (int n : liste) {
        if (condition.test(n)) {
            resultat.add(n);
        }
    }
    return resultat;
}

// Utilisation : on choisit le critère à l'appel
List<Integer> nombres = List.of(-2, 5, -1, 8, 3);
System.out.println(filtrer(nombres, n -> n > 0));   // [5, 8, 3]
System.out.println(filtrer(nombres, n -> n < 0));   // [-2, -1]
```

> 🧠 C'est le cœur de la **programmation fonctionnelle** : les fonctions deviennent des
> **données** qu'on passe, stocke et combine. C'est ce qui rend les **streams**
> (chapitre suivant) si puissants.

---

## 📝 Exercices

1. Crée un `Predicate<String>` qui teste si une chaîne est vide, et teste-le.
2. Crée une `BiFunction<Integer, Integer, Integer>` pour le maximum de deux nombres.
3. Trie une `List<String>` par longueur avec `list.sort((a, b) -> a.length() - b.length())`.
4. Réécris `s -> s.toUpperCase()` en référence de méthode.

<details>
<summary>Corrigés</summary>

```java
// 1
Predicate<String> estVide = s -> s.isEmpty();
System.out.println(estVide.test(""));   // true

// 2
BiFunction<Integer, Integer, Integer> max = (a, b) -> a > b ? a : b;
System.out.println(max.apply(3, 7));    // 7

// 3
List<String> mots = new ArrayList<>(List.of("kiwi", "banane", "ananas", "fraise"));
mots.sort((a, b) -> a.length() - b.length());

// 4
Function<String, String> maj = String::toUpperCase;
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une **interface fonctionnelle** = une seule méthode abstraite (`@FunctionalInterface`).
- Une **lambda** `(params) -> corps` implémente cette méthode de façon concise.
- Interfaces standard clés : `Function`, `Predicate`, `Consumer`, `Supplier`.
- Les **références de méthode** (`::`) raccourcissent les lambdas triviales.
- Les lambdas permettent de **passer du comportement** en paramètre.

---

[⬅️ Précédent](./16-classes-internes.md) | [Sommaire](./README.md) | [Suivant : Les Streams ➡️](./18-streams.md)
