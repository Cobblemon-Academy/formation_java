# Chapitre 22 — Les annotations

[⬅️ Précédent](./21-enums-records.md) | [Sommaire](./README.md) | [Suivant ➡️](./23-reflexion.md)

---

## 🎯 Objectifs

- Comprendre à quoi servent les annotations.
- Connaître les annotations intégrées (`@Override`, `@Deprecated`…).
- **Créer ses propres annotations**.
- Comprendre `@Retention` et `@Target` (préparation à la réflexion).

---

## 1. Qu'est-ce qu'une annotation ?

Une **annotation** est une **métadonnée** : une information « collée » sur du code
(classe, méthode, champ…) qui ne change pas directement son comportement, mais peut être
**lue** par le compilateur, des outils, ou ton programme (via la réflexion).

```java
@Override
public String toString() { ... }
```

Tu en utilises déjà : `@Override`, `@FunctionalInterface`. Ce chapitre prépare le
chapitre suivant (la **réflexion**), car les deux vont souvent de pair (c'est le cœur de
frameworks comme Spring, JUnit, Hibernate).

---

## 2. Les annotations intégrées de Java

| Annotation | Rôle |
|------------|------|
| `@Override` | indique qu'une méthode redéfinit celle du parent (sécurité) |
| `@Deprecated` | marque un élément comme **obsolète** (avertissement à l'usage) |
| `@SuppressWarnings("...")` | demande au compilateur de taire un avertissement |
| `@FunctionalInterface` | vérifie qu'une interface n'a qu'une méthode abstraite |
| `@SafeVarargs` | supprime les avertissements liés aux varargs génériques |

```java
public class Ancienne {
    @Deprecated
    public void vieilleMethode() { }   // l'IDE la barrera à l'usage

    @SuppressWarnings("unchecked")
    public void code() {
        List liste = new ArrayList();   // l'avertissement est masqué
    }
}
```

---

## 3. Annotations avec éléments (paramètres)

Une annotation peut porter des **valeurs**.

```java
// Plusieurs valeurs
@SuppressWarnings({"unchecked", "deprecation"})

// Une seule valeur nommée "value" → syntaxe raccourcie
@SuppressWarnings("unchecked")    // équivaut à value = "unchecked"
```

---

## 4. Créer sa propre annotation

On déclare une annotation avec `@interface` :

```java
public @interface Auteur {
    String nom();
    String date() default "inconnue";   // valeur par défaut
}
```

Utilisation :

```java
@Auteur(nom = "Marie", date = "2026-06-26")
public class MonService { }

@Auteur(nom = "Paul")    // date prend la valeur par défaut
public class AutreService { }
```

Si l'unique élément s'appelle `value`, on peut omettre `value =` :

```java
public @interface Version {
    String value();
}

@Version("1.0")    // au lieu de @Version(value = "1.0")
public class App { }
```

---

## 5. Les méta-annotations : `@Retention` et `@Target`

Pour qu'une annotation soit **lisible à l'exécution** (par la réflexion), il faut
préciser sa **rétention** et sa **cible**.

### `@Retention` — jusqu'où l'annotation survit

| Politique | Visible… |
|-----------|----------|
| `SOURCE` | seulement dans le code (jetée à la compilation) — ex. `@Override` |
| `CLASS` | dans le `.class` mais pas à l'exécution (défaut) |
| `RUNTIME` | **à l'exécution** → lisible par réflexion ✅ |

### `@Target` — sur quoi on peut la poser

`TYPE` (classe/interface), `METHOD`, `FIELD`, `PARAMETER`, `CONSTRUCTOR`…

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)   // ← indispensable pour la réflexion
@Target(ElementType.METHOD)            // ← seulement sur des méthodes
public @interface Test {
    String description() default "";
}
```

```java
public class MaClasse {
    @Test(description = "vérifie l'addition")
    public void testAddition() { }
}
```

> 🧠 Sans `@Retention(RUNTIME)`, ton programme ne pourra **pas** lire l'annotation à
> l'exécution. C'est l'erreur classique quand on débute avec les annotations « maison ».

---

## 6. À quoi ça sert concrètement ?

Les annotations + la réflexion sont le **moteur des frameworks** :

| Framework | Annotation | Effet |
|-----------|------------|-------|
| JUnit | `@Test` | marque une méthode de test à exécuter |
| Spring | `@Component`, `@Autowired` | injection de dépendances |
| Spring Web | `@GetMapping("/users")` | route HTTP |
| Hibernate / JPA | `@Entity`, `@Id` | mapping objet ↔ base de données |
| Jackson | `@JsonProperty` | (dé)sérialisation JSON |

Le framework **scanne** tes classes, **lit** ces annotations par réflexion, et agit en
conséquence. C'est exactement ce qu'on va construire au chapitre suivant !

---

## 📝 Exercices

1. Crée une annotation `@Important` sans élément, ciblant les méthodes, en rétention RUNTIME.
2. Crée une annotation `@Config` avec un élément `value()` (String) et un `actif()` (boolean, défaut `true`).
3. Annote une classe avec tes annotations et vérifie qu'elle compile.

<details>
<summary>Corrigés</summary>

```java
// 1
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Important { }

// 2
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Config {
    String value();
    boolean actif() default true;
}

// 3
@Config("module-paiement")
public class Paiement {
    @Important
    public void traiter() { }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une **annotation** est une métadonnée attachée au code.
- Intégrées utiles : `@Override`, `@Deprecated`, `@SuppressWarnings`.
- On crée une annotation avec `@interface`, avec des éléments éventuels.
- `@Retention(RUNTIME)` rend l'annotation **lisible par réflexion** ; `@Target` limite où la poser.
- Annotations + réflexion = base des **frameworks** (Spring, JUnit, Hibernate).

---

[⬅️ Précédent](./21-enums-records.md) | [Sommaire](./README.md) | [Suivant : La Réflexion ➡️](./23-reflexion.md)
