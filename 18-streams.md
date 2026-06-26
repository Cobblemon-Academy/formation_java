# Chapitre 18 — Les Streams en profondeur

[⬅️ Précédent](./17-interfaces-fonctionnelles-lambdas.md) | [Sommaire](./README.md) | [Suivant ➡️](./19-optional.md)

---

## 🎯 Objectifs

- Comprendre la philosophie des **streams** (traitement déclaratif).
- Maîtriser les opérations clés : `filter`, `map`, `reduce`, `collect`.
- Distinguer opérations **intermédiaires** et **terminales**.
- Utiliser les **collecteurs** et le **groupement**.

---

## 1. Qu'est-ce qu'un stream ?

Un **stream** (flux) est une **séquence d'éléments** qu'on traite par une **chaîne
d'opérations**. Au lieu de décrire *comment* boucler (impératif), on décrit *quoi* faire
(déclaratif).

```java
import java.util.List;

List<Integer> nombres = List.of(1, 2, 3, 4, 5, 6);

int sommePairs = nombres.stream()      // créer le flux
    .filter(n -> n % 2 == 0)           // garder les pairs
    .mapToInt(n -> n * n)              // élever au carré
    .sum();                            // additionner

System.out.println(sommePairs);        // 4 + 16 + 36 = 56
```

> 🧠 Compare avec une boucle classique : le stream est plus **lisible** et exprime
> directement l'**intention**. Un stream **ne modifie pas** la collection d'origine.

---

## 2. Le pipeline : 3 étapes

```
   SOURCE          OPÉRATIONS INTERMÉDIAIRES        OPÉRATION TERMINALE
 collection  ──▶  filter / map / sorted / ...  ──▶  collect / sum / forEach
  .stream()         (renvoient un stream)            (produit un résultat)
```

- **Source** : `.stream()` sur une collection, `Stream.of(...)`, `IntStream.range(...)`.
- **Intermédiaires** : transforment le flux, renvoient un stream → **chaînables**.
- **Terminale** : déclenche le traitement et produit un résultat (ou un effet).

> ⚠️ Un stream est **paresseux** (*lazy*) : rien ne s'exécute tant qu'il n'y a pas
> d'opération terminale. Et un stream ne s'utilise **qu'une fois**.

---

## 3. Les opérations intermédiaires essentielles

| Opération | Rôle | Exemple |
|-----------|------|---------|
| `filter(predicate)` | garde les éléments qui passent le test | `.filter(n -> n > 0)` |
| `map(function)` | transforme chaque élément | `.map(s -> s.toUpperCase())` |
| `sorted()` | trie | `.sorted()` |
| `sorted(comparator)` | trie selon un critère | `.sorted(Comparator.reverseOrder())` |
| `distinct()` | enlève les doublons | `.distinct()` |
| `limit(n)` | garde les n premiers | `.limit(3)` |
| `skip(n)` | saute les n premiers | `.skip(2)` |
| `peek(consumer)` | observe sans modifier (debug) | `.peek(System.out::println)` |

```java
List<String> mots = List.of("banane", "kiwi", "pomme", "kiwi", "ananas");

List<String> resultat = mots.stream()
    .distinct()                       // enlève le doublon "kiwi"
    .filter(s -> s.length() > 4)      // garde longueur > 4
    .map(String::toUpperCase)         // en majuscules
    .sorted()                         // trie
    .toList();                        // → liste

System.out.println(resultat);         // [ANANAS, BANANE, POMME]
```

---

## 4. Les opérations terminales

| Opération | Produit |
|-----------|---------|
| `forEach(consumer)` | effet (affichage…), ne renvoie rien |
| `count()` | nombre d'éléments |
| `toList()` | une `List` (Java 16+) |
| `collect(...)` | un résultat personnalisé (List, Set, Map, String…) |
| `reduce(...)` | réduit à une seule valeur |
| `sum()` / `average()` / `max()` | calculs (sur streams de nombres) |
| `anyMatch` / `allMatch` / `noneMatch` | tests booléens |
| `findFirst()` / `findAny()` | un élément (dans un `Optional`) |

```java
List<Integer> n = List.of(3, 1, 4, 1, 5, 9, 2, 6);

System.out.println(n.stream().count());                       // 8
System.out.println(n.stream().anyMatch(x -> x > 8));          // true
System.out.println(n.stream().allMatch(x -> x > 0));          // true
System.out.println(n.stream().max(Integer::compareTo).get()); // 9
```

---

## 5. `reduce` : réduire à une valeur

`reduce` combine tous les éléments en un seul résultat (somme, produit, concaténation…).

```java
List<Integer> nombres = List.of(1, 2, 3, 4, 5);

// Somme : valeur de départ 0, on accumule
int somme = nombres.stream().reduce(0, (a, b) -> a + b);   // 15

// Produit
int produit = nombres.stream().reduce(1, (a, b) -> a * b); // 120
```

---

## 6. `collect` et les Collectors

`collect` est l'opération terminale la plus puissante. Avec la classe utilitaire
`Collectors`, on produit des structures riches.

```java
import java.util.stream.Collectors;
import java.util.*;

List<String> mots = List.of("chat", "chien", "oiseau", "chat", "lapin");

// Vers une List
List<String> liste = mots.stream().filter(s -> s.length() > 4).collect(Collectors.toList());

// Vers un Set (uniques)
Set<String> uniques = mots.stream().collect(Collectors.toSet());

// Joindre en une chaîne
String phrase = mots.stream().collect(Collectors.joining(", "));
System.out.println(phrase);   // chat, chien, oiseau, chat, lapin
```

### Grouper avec `groupingBy`

Très utile : regrouper des éléments par un critère, sous forme de `Map`.

```java
List<String> animaux = List.of("chat", "chien", "vache", "rat", "loup", "ours");

// Grouper par longueur du mot
Map<Integer, List<String>> parLongueur = animaux.stream()
    .collect(Collectors.groupingBy(String::length));

System.out.println(parLongueur);
// {3=[rat], 4=[chat, loup, ours], 5=[chien, vache]}
```

### Compter par groupe avec `counting`

```java
List<String> votes = List.of("oui", "non", "oui", "oui", "non");

Map<String, Long> comptage = votes.stream()
    .collect(Collectors.groupingBy(v -> v, Collectors.counting()));

System.out.println(comptage);   // {non=2, oui=3}
```

---

## 7. Les streams de nombres (`IntStream`)

Pour les nombres, des streams spécialisés évitent l'« autoboxing » et offrent des
opérations mathématiques.

```java
import java.util.stream.IntStream;

// Somme de 1 à 100
int somme = IntStream.rangeClosed(1, 100).sum();   // 5050

// Carrés de 1 à 5
IntStream.rangeClosed(1, 5)
         .map(n -> n * n)
         .forEach(System.out::println);             // 1 4 9 16 25

// Statistiques d'un coup
IntStream.of(4, 8, 15, 16, 23, 42)
         .summaryStatistics();   // count, sum, min, max, average
```

---

## 8. Quand utiliser (ou pas) les streams

✅ **Pour :** transformations de données lisibles, traitements en chaîne, agrégations,
groupements.

❌ **Éviter quand :** logique très simple (une boucle suffit), besoin de modifier
plusieurs variables externes, performances critiques sur petites collections, ou
débogage pas-à-pas nécessaire.

> 🧠 Un stream n'est pas « toujours mieux » qu'une boucle. Choisis le plus **clair**.

---

## 📝 Exercices

1. À partir de `List.of(5, -3, 8, -1, 0, 7)`, garde les positifs, double-les et collecte dans une liste.
2. Compte combien de mots de plus de 3 lettres il y a dans une liste.
3. À partir d'une liste de prénoms, crée une `String` `"ALICE, BOB, CHARLIE"` (majuscules, séparés par ", ").
4. Groupe une liste de nombres en pairs / impairs avec `groupingBy`.

<details>
<summary>Corrigés</summary>

```java
// 1
List<Integer> r = List.of(5, -3, 8, -1, 0, 7).stream()
    .filter(n -> n > 0).map(n -> n * 2).toList();   // [10, 16, 14]

// 2
long c = List.of("a", "abcd", "xy", "hello").stream()
    .filter(s -> s.length() > 3).count();           // 2

// 3
String s = List.of("alice", "bob", "charlie").stream()
    .map(String::toUpperCase).collect(Collectors.joining(", "));

// 4
Map<Boolean, List<Integer>> g = List.of(1,2,3,4,5,6).stream()
    .collect(Collectors.groupingBy(n -> n % 2 == 0));
// {false=[1,3,5], true=[2,4,6]}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Un **stream** traite des données via un **pipeline** : source → intermédiaires → terminale.
- Les opérations intermédiaires (`filter`, `map`, `sorted`…) sont **paresseuses** et chaînables.
- Les opérations terminales (`collect`, `reduce`, `count`…) déclenchent le calcul.
- `Collectors.groupingBy` regroupe en `Map` ; `joining` concatène.
- Un stream **ne modifie pas** la source et ne s'utilise **qu'une fois**.

---

[⬅️ Précédent](./17-interfaces-fonctionnelles-lambdas.md) | [Sommaire](./README.md) | [Suivant : Optional ➡️](./19-optional.md)
