# Chapitre 21 — Enums avancés & Records

[⬅️ Précédent](./20-generiques-avances.md) | [Sommaire](./README.md) | [Suivant ➡️](./22-annotations.md)

---

## 🎯 Objectifs

- Maîtriser les `enum` riches (attributs, méthodes, constructeurs).
- Comprendre les **records** et leur immutabilité.
- Savoir quand utiliser l'un ou l'autre.

---

## 1. Les enums, au-delà des constantes

Une `enum` représente un ensemble **fini et fixe** de valeurs. Mais une enum Java est
bien plus qu'une liste : c'est une vraie **classe** qui peut avoir des attributs, un
constructeur et des méthodes.

```java
public enum Planete {
    MERCURE(3.30e23, 2.44e6),
    TERRE(5.97e24, 6.37e6),
    JUPITER(1.90e27, 7.15e7);

    private final double masse;    // attributs
    private final double rayon;

    // Constructeur (toujours private)
    Planete(double masse, double rayon) {
        this.masse = masse;
        this.rayon = rayon;
    }

    // Méthode : gravité de surface
    public double gravite() {
        final double G = 6.67e-11;
        return G * masse / (rayon * rayon);
    }
}
```

```java
for (Planete p : Planete.values()) {
    System.out.printf("%s : g = %.2f m/s²%n", p, p.gravite());
}
```

> 🧠 Chaque constante (`TERRE`, `JUPITER`…) est un **objet unique** (singleton) de
> l'enum, créé avec les arguments du constructeur.

---

## 2. Méthodes intégrées des enums

| Méthode | Effet |
|---------|-------|
| `values()` | tableau de toutes les constantes |
| `valueOf("X")` | la constante nommée "X" (exception si absente) |
| `name()` | le nom de la constante (`"TERRE"`) |
| `ordinal()` | sa position (0, 1, 2…) |

```java
Planete p = Planete.valueOf("TERRE");
System.out.println(p.name());      // TERRE
System.out.println(p.ordinal());   // 1
```

---

## 3. Enums avec comportement par constante

Chaque constante peut **redéfinir** une méthode : très élégant pour remplacer de gros
`switch`.

```java
public enum Operation {
    PLUS("+")  { public int appliquer(int a, int b) { return a + b; } },
    MOINS("-") { public int appliquer(int a, int b) { return a - b; } },
    FOIS("*")  { public int appliquer(int a, int b) { return a * b; } };

    private final String symbole;
    Operation(String symbole) { this.symbole = symbole; }

    // Méthode abstraite : chaque constante DOIT la définir
    public abstract int appliquer(int a, int b);

    public String getSymbole() { return symbole; }
}
```

```java
for (Operation op : Operation.values()) {
    System.out.printf("6 %s 2 = %d%n", op.getSymbole(), op.appliquer(6, 2));
}
// 6 + 2 = 8 / 6 - 2 = 4 / 6 * 2 = 12
```

---

## 4. Enum dans un `switch`

```java
Operation op = Operation.PLUS;
String type = switch (op) {
    case PLUS, MOINS -> "additive";
    case FOIS -> "multiplicative";
};
```

> 💡 Dans un `switch` sur enum, on écrit les constantes **sans** préfixe (`PLUS`, pas
> `Operation.PLUS`).

---

## 5. Les Records (Java 16+)

Un **record** est une classe **immuable** dont le seul but est de **porter des données**.
Java génère automatiquement :

- un constructeur,
- des accesseurs (`x()`, `y()`…),
- `equals()`, `hashCode()`,
- `toString()`.

```java
public record Point(int x, int y) { }
```

Cette seule ligne remplace ~40 lignes de classe classique !

```java
Point p = new Point(3, 5);
System.out.println(p.x());      // 3  (accesseur, pas getX())
System.out.println(p);          // Point[x=3, y=5]

Point p2 = new Point(3, 5);
System.out.println(p.equals(p2));   // true (égalité par valeur)
```

### Caractéristiques

- Les champs sont **`final`** : un record est **immuable** (on ne peut pas le modifier
  après création).
- Pas de setters. Pour « modifier », on crée un nouvel objet.
- Idéal pour : DTO, valeurs de retour multiples, clés de Map, données de configuration.

---

## 6. Records : validation et méthodes

On peut ajouter de la **validation** via un *constructeur compact*, et des méthodes.

```java
public record Personne(String nom, int age) {

    // Constructeur compact : validation
    public Personne {
        if (age < 0) {
            throw new IllegalArgumentException("Âge négatif interdit");
        }
        nom = nom.trim();   // on peut normaliser
    }

    // Méthodes supplémentaires autorisées
    public boolean estMajeure() {
        return age >= 18;
    }

    // Méthode statique « fabrique »
    public static Personne anonyme() {
        return new Personne("Anonyme", 0);
    }
}
```

```java
Personne p = new Personne("  Alice  ", 30);
System.out.println(p.nom());          // "Alice" (trim appliqué)
System.out.println(p.estMajeure());   // true
```

---

## 7. Record vs classe vs enum : que choisir ?

| Besoin | Choix |
|--------|-------|
| Ensemble **fini** de valeurs nommées | `enum` |
| Porter des données **immuables** | `record` |
| État **modifiable**, logique riche, héritage | `class` |

> 🧠 Records et enums sont des classes **finales** (pas d'héritage). Ils favorisent
> l'**immutabilité**, une excellente pratique pour un code sûr et prévisible.

---

## 📝 Exercices

1. Crée une enum `JourSemaine` avec une méthode `estWeekend()`.
2. Crée une enum `Niveau` (FAIBLE, MOYEN, FORT) avec un attribut `int seuil` et un getter.
3. Crée un record `Coordonnees(double lat, double lon)` avec validation (lat ∈ [-90, 90]).
4. Crée un record `Article(String nom, double prix)` et une méthode `prixTTC()` (TVA 20 %).

<details>
<summary>Corrigés</summary>

```java
// 1
public enum JourSemaine {
    LUNDI, MARDI, MERCREDI, JEUDI, VENDREDI, SAMEDI, DIMANCHE;
    public boolean estWeekend() {
        return this == SAMEDI || this == DIMANCHE;
    }
}

// 2
public enum Niveau {
    FAIBLE(10), MOYEN(50), FORT(100);
    private final int seuil;
    Niveau(int seuil) { this.seuil = seuil; }
    public int getSeuil() { return seuil; }
}

// 3
public record Coordonnees(double lat, double lon) {
    public Coordonnees {
        if (lat < -90 || lat > 90) throw new IllegalArgumentException("lat invalide");
    }
}

// 4
public record Article(String nom, double prix) {
    public double prixTTC() { return prix * 1.20; }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une `enum` est une vraie classe : attributs, constructeur, méthodes, comportement par constante.
- `values()`, `valueOf()`, `name()`, `ordinal()` sont fournis d'office.
- Un **record** génère constructeur, accesseurs, `equals`, `hashCode`, `toString`.
- Les records sont **immuables** : parfaits pour transporter des données.
- Le constructeur compact permet **validation** et **normalisation**.

---

[⬅️ Précédent](./20-generiques-avances.md) | [Sommaire](./README.md) | [Suivant : Les Annotations ➡️](./22-annotations.md)
