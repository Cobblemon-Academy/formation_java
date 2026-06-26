# Chapitre 05 — Les conditions

[⬅️ Précédent](./04-entrees-sorties.md) | [Sommaire](./README.md) | [Suivant ➡️](./06-boucles.md)

---

## 🎯 Objectifs

- Faire réagir le programme selon des situations avec `if` / `else`.
- Enchaîner plusieurs cas avec `else if`.
- Combiner des conditions.
- Utiliser le `switch` pour les choix multiples.

---

## 1. Le `if` : exécuter selon une condition

Un `if` exécute un bloc de code **seulement si** une condition est vraie.

```java
int age = 20;

if (age >= 18) {
    System.out.println("Tu es majeur.");
}
```

Structure :
```java
if (condition) {
    // code exécuté si la condition est vraie
}
```

- La **condition** entre parenthèses doit être un **booléen** (`true`/`false`).
- Si elle est vraie, le bloc `{ }` s'exécute. Sinon, il est ignoré.

---

## 2. Le `else` : sinon…

```java
int age = 15;

if (age >= 18) {
    System.out.println("Tu es majeur.");
} else {
    System.out.println("Tu es mineur.");
}
```

- Si la condition est vraie → premier bloc.
- Sinon → bloc `else`.

Un seul des deux blocs s'exécute, jamais les deux.

---

## 3. Le `else if` : plusieurs cas

Pour tester plusieurs conditions à la suite :

```java
int note = 14;

if (note >= 16) {
    System.out.println("Très bien");
} else if (note >= 14) {
    System.out.println("Bien");
} else if (note >= 12) {
    System.out.println("Assez bien");
} else if (note >= 10) {
    System.out.println("Passable");
} else {
    System.out.println("Insuffisant");
}
```

> 🧠 Java teste les conditions **dans l'ordre** et s'arrête à la **première vraie**.
> C'est pourquoi on va du plus grand au plus petit ici.

---

## 4. Conditions combinées

On utilise les opérateurs logiques `&&`, `||`, `!` (chapitre 03) :

```java
int age = 25;
boolean aLePermis = true;

if (age >= 18 && aLePermis) {
    System.out.println("Tu peux conduire.");
}

if (age < 12 || age > 65) {
    System.out.println("Tarif réduit.");
}
```

### Imbriquer des `if`

On peut mettre un `if` dans un autre :

```java
if (age >= 18) {
    if (aLePermis) {
        System.out.println("Tu peux louer une voiture.");
    } else {
        System.out.println("Tu dois passer ton permis.");
    }
}
```

> 💡 Souvent, on peut remplacer des `if` imbriqués par un `&&` plus lisible.
> Préfère `if (age >= 18 && aLePermis)` quand c'est possible.

---

## 5. Les accolades : toujours les mettre

Techniquement, si le bloc tient sur une ligne, les accolades sont facultatives :

```java
if (age >= 18)
    System.out.println("Majeur");   // marche, mais...
```

> ⚠️ **Conseil fort :** mets **toujours** les accolades `{ }`, même pour une ligne.
> Ça évite des bugs sournois quand tu ajoutes une deuxième ligne plus tard.

```java
if (age >= 18) {
    System.out.println("Majeur");
}
```

---

## 6. Le piège de l'égalité avec `==`

```java
int x = 5;

if (x == 5) {        // ✅ comparaison
    System.out.println("x vaut 5");
}

// if (x = 5) { ... } ❌ ERREUR : = est une affectation, pas une comparaison
```

> 🧠 Heureusement, en Java, `if (x = 5)` provoque une **erreur de compilation**
> (sauf pour les booléens). Mais le réflexe `==` reste essentiel.

### ⚠️ Comparer des `String` : pas avec `==` !

Pour comparer du **texte**, on n'utilise **pas** `==` mais `.equals()` :

```java
String reponse = "oui";

if (reponse.equals("oui")) {       // ✅ correct
    System.out.println("D'accord !");
}

// if (reponse == "oui") ❌ peut donner un résultat faux !
```

On approfondit cela au chapitre 09 (les chaînes de caractères).

---

## 7. Le `switch` : choix multiples

Quand on compare **une même variable** à plusieurs valeurs précises, le `switch`
est plus lisible qu'une longue suite de `else if`.

```java
int jour = 3;

switch (jour) {
    case 1:
        System.out.println("Lundi");
        break;
    case 2:
        System.out.println("Mardi");
        break;
    case 3:
        System.out.println("Mercredi");
        break;
    default:
        System.out.println("Autre jour");
}
```

- `case 3:` → le bloc exécuté si `jour` vaut 3.
- `break;` → **indispensable** : sort du switch. Sans lui, l'exécution « coule »
  sur les cas suivants !
- `default:` → le cas « sinon » (optionnel).

### Le `switch` moderne (Java 14+) — plus simple

La syntaxe avec `->` est plus claire et **sans `break`** :

```java
int jour = 3;

switch (jour) {
    case 1 -> System.out.println("Lundi");
    case 2 -> System.out.println("Mardi");
    case 3 -> System.out.println("Mercredi");
    default -> System.out.println("Autre jour");
}
```

On peut même renvoyer une valeur :

```java
String nom = switch (jour) {
    case 1 -> "Lundi";
    case 2 -> "Mardi";
    case 3 -> "Mercredi";
    default -> "Inconnu";
};
System.out.println(nom);
```

> 💡 Le `switch` fonctionne avec les `int`, `char`, `String` et les énumérations.

---

## 📝 Exercices

### Exercice 1
Demande un nombre à l'utilisateur et affiche s'il est **positif**, **négatif** ou **nul**.

### Exercice 2
Demande l'âge de l'utilisateur et affiche :
- `"Enfant"` si moins de 12 ans,
- `"Adolescent"` entre 12 et 17 ans,
- `"Adulte"` entre 18 et 64 ans,
- `"Senior"` à partir de 65 ans.

### Exercice 3
Demande une note sur 20 et affiche `"Reçu"` si elle est ≥ 10, sinon `"Recalé"`.
Utilise l'opérateur ternaire vu au chapitre 03.

### Exercice 4
Avec un `switch`, demande un numéro de mois (1 à 12) et affiche le **nombre de jours**
de ce mois (on considère février = 28). Indice : plusieurs `case` peuvent partager le
même résultat (`case 1, 3, 5, 7, 8, 10, 12 -> 31`).

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
import java.util.Scanner;

public class Signe {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Un nombre : ");
        int n = sc.nextInt();

        if (n > 0) {
            System.out.println("Positif");
        } else if (n < 0) {
            System.out.println("Négatif");
        } else {
            System.out.println("Nul");
        }
        sc.close();
    }
}
```

**Exercice 2 :**
```java
if (age < 12) {
    System.out.println("Enfant");
} else if (age < 18) {
    System.out.println("Adolescent");
} else if (age < 65) {
    System.out.println("Adulte");
} else {
    System.out.println("Senior");
}
```

**Exercice 3 :**
```java
String resultat = (note >= 10) ? "Reçu" : "Recalé";
System.out.println(resultat);
```

**Exercice 4 :**
```java
int mois = sc.nextInt();
int jours = switch (mois) {
    case 1, 3, 5, 7, 8, 10, 12 -> 31;
    case 4, 6, 9, 11 -> 30;
    case 2 -> 28;
    default -> -1;   // mois invalide
};
System.out.println(jours + " jours");
```

</details>

---

## 🧠 Ce qu'il faut retenir

- `if (condition) { ... }` exécute un bloc si la condition est vraie.
- `else` = sinon ; `else if` = enchaîner plusieurs cas.
- Java s'arrête à la **première condition vraie**.
- Toujours mettre les **accolades** `{ }`.
- Comparer du **texte** avec `.equals()`, jamais `==`.
- Le `switch` simplifie les comparaisons d'une variable à plusieurs valeurs.

---

[⬅️ Précédent](./04-entrees-sorties.md) | [Sommaire](./README.md) | [Suivant : Les boucles ➡️](./06-boucles.md)
