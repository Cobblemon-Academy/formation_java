# Chapitre 19 — Optional & la gestion du `null`

[⬅️ Précédent](./18-streams.md) | [Sommaire](./README.md) | [Suivant ➡️](./20-generiques-avances.md)

---

## 🎯 Objectifs

- Comprendre le danger du `null` et le `NullPointerException`.
- Utiliser `Optional` pour exprimer « valeur peut-être absente ».
- Manipuler un `Optional` proprement (`map`, `filter`, `orElse`…).

---

## 1. Le problème du `null`

`null` signifie « pas d'objet ». Utiliser une variable `null` provoque le redouté
`NullPointerException` (NPE), l'erreur la plus fréquente en Java.

```java
String nom = trouverNom();      // renvoie peut-être null
System.out.println(nom.length());   // 💥 NPE si nom est null
```

Le créateur du `null`, Tony Hoare, l'a lui-même appelé son « erreur à un milliard de
dollars ». `Optional` (Java 8) est la réponse moderne.

---

## 2. `Optional` : une boîte qui contient... ou pas

Un `Optional<T>` est un conteneur qui contient **soit une valeur**, **soit rien**. Il
**force** le code appelant à gérer le cas « absent ».

```java
import java.util.Optional;

Optional<String> present = Optional.of("Bonjour");
Optional<String> absent  = Optional.empty();
Optional<String> peutEtre = Optional.ofNullable(trouverNom());  // null → empty
```

| Méthode de création | Effet |
|---------------------|-------|
| `Optional.of(x)` | contient `x` (⚠️ NPE si `x` est null) |
| `Optional.ofNullable(x)` | contient `x`, ou vide si `x` est null |
| `Optional.empty()` | vide |

---

## 3. Lire la valeur en toute sécurité

❌ **À éviter** : `get()` direct (plante si vide, comme un null) et `isPresent()` + `get()`
(verbeux). Préfère :

```java
Optional<String> opt = trouverNom();

// Valeur par défaut si absent
String nom = opt.orElse("Inconnu");

// Valeur calculée à la demande si absent
String nom2 = opt.orElseGet(() -> genererNomParDefaut());

// Lancer une exception si absent
String nom3 = opt.orElseThrow(() -> new IllegalStateException("Nom requis"));

// Agir seulement si présent
opt.ifPresent(n -> System.out.println("Trouvé : " + n));

// Agir dans les deux cas (Java 9+)
opt.ifPresentOrElse(
    n -> System.out.println("Trouvé : " + n),
    () -> System.out.println("Aucun nom")
);
```

---

## 4. Transformer un Optional avec `map` et `filter`

`Optional` se manipule comme un mini-stream : les transformations ne s'appliquent que
si une valeur est présente.

```java
Optional<String> nom = Optional.of("Alice");

// map : transforme la valeur si présente
Optional<Integer> longueur = nom.map(String::length);   // Optional[5]

// chaîner
String resultat = Optional.of("  bonjour  ")
    .map(String::trim)
    .map(String::toUpperCase)
    .filter(s -> s.length() > 3)
    .orElse("TROP COURT");
System.out.println(resultat);   // BONJOUR
```

Si à n'importe quel maillon la valeur devient absente (ou échoue au `filter`), la chaîne
court-circuite et on obtient le `orElse`.

---

## 5. Bon usage : renvoyer un Optional

Le bon endroit pour `Optional`, c'est le **type de retour** d'une méthode qui peut ne
rien trouver.

```java
import java.util.*;

public Optional<Utilisateur> trouverParEmail(String email) {
    for (Utilisateur u : utilisateurs) {
        if (u.getEmail().equals(email)) {
            return Optional.of(u);
        }
    }
    return Optional.empty();   // explicitement : pas trouvé
}

// Appel : le compilateur RAPPELLE de gérer l'absence
trouverParEmail("a@b.com")
    .map(Utilisateur::getNom)
    .ifPresentOrElse(
        System.out::println,
        () -> System.out.println("Utilisateur introuvable")
    );
```

> 🧠 La signature `Optional<Utilisateur>` **documente** que le résultat peut être absent.
> Plus de NPE surprise.

---

## 6. Les bonnes pratiques

✅ **À faire :**
- Utiliser `Optional` comme **type de retour** de méthodes.
- Préférer `orElse`, `map`, `ifPresent` à `get()`.

❌ **À éviter :**
- `Optional` comme **attribut** de classe ou **paramètre** de méthode (mauvais usage).
- `optional.get()` sans vérifier (revient au problème du null).
- `Optional<Collection>` : préfère renvoyer une liste **vide**.

---

## 📝 Exercices

1. Écris une méthode `Optional<Integer> diviser(int a, int b)` qui renvoie vide si `b == 0`.
2. À partir d'un `Optional<String>`, affiche sa longueur ou `-1` si absent.
3. Chaîne `map`/`filter` pour transformer `Optional.of("42")` en `Optional<Integer>` valant 42 seulement s'il est positif.

<details>
<summary>Corrigés</summary>

```java
// 1
static Optional<Integer> diviser(int a, int b) {
    return b == 0 ? Optional.empty() : Optional.of(a / b);
}

// 2
int len = opt.map(String::length).orElse(-1);

// 3
Optional<Integer> r = Optional.of("42")
    .map(Integer::parseInt)
    .filter(n -> n > 0);   // Optional[42]
```

</details>

---

## 🧠 Ce qu'il faut retenir

- `Optional<T>` exprime explicitement « valeur peut-être absente », évitant les NPE.
- Création : `of`, `ofNullable`, `empty`.
- Lecture sûre : `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`.
- Transformation : `map`, `filter` (comme un stream).
- À utiliser surtout comme **type de retour**, pas comme attribut/paramètre.

---

[⬅️ Précédent](./18-streams.md) | [Sommaire](./README.md) | [Suivant : Génériques avancés ➡️](./20-generiques-avances.md)
