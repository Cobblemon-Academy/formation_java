# Chapitre 30 — Java moderne & écosystème

[⬅️ Précédent](./29-design-patterns.md) | [Sommaire](./README.md) | [Suivant ➡️](./31-glossaire.md)

---

## 🎯 Objectifs

- Découvrir les fonctionnalités récentes du langage (Java 17 → 21+).
- Comprendre `sealed`, le *pattern matching*, les *text blocks*.
- Avoir une vue d'ensemble de l'**écosystème** et des outils professionnels.

---

## 1. Le rythme de Java

Depuis Java 9, une nouvelle version sort **tous les 6 mois**. Les versions **LTS**
(*Long Term Support*) — **8, 11, 17, 21**, et bientôt 25 — sont celles qu'on utilise en
production. Connaître les nouveautés est important : le Java de 2026 est bien plus concis
que celui de 2010.

---

## 2. `var` : inférence de type local (Java 10)

```java
var liste = new ArrayList<String>();   // type déduit : ArrayList<String>
var total = 0;                          // int
for (var fruit : liste) { }             // String
```

À utiliser quand le type est **évident** à droite. Évite-le si ça nuit à la lisibilité.

---

## 3. Text blocks (Java 15)

Les chaînes multi-lignes, sans `\n` ni concaténation :

```java
String json = """
        {
            "nom": "Alice",
            "age": 30
        }
        """;
```

L'indentation est gérée intelligemment (alignée sur la ligne de fermeture `"""`).

---

## 4. Switch expressions (Java 14)

Le `switch` peut **renvoyer une valeur**, avec la flèche `->` (pas de `break`) :

```java
int jours = switch (mois) {
    case 1, 3, 5, 7, 8, 10, 12 -> 31;
    case 4, 6, 9, 11 -> 30;
    case 2 -> 28;
    default -> throw new IllegalArgumentException("Mois invalide");
};
```

Avec `yield` pour un bloc :

```java
String taille = switch (n) {
    case 1, 2, 3 -> "petit";
    default -> {
        String calcul = analyser(n);
        yield calcul;          // yield = "renvoyer" depuis un bloc
    }
};
```

---

## 5. Records (Java 16) — rappel

Vu au chapitre 21 : classes de données immuables en une ligne.

```java
public record Point(int x, int y) { }
```

---

## 6. Sealed classes (Java 17)

Une classe/interface **scellée** restreint **qui** peut en hériter. Utile pour modéliser
un ensemble **fermé** de types et permettre au compilateur de tout vérifier.

```java
public sealed interface Forme permits Cercle, Carre, Triangle { }

public record Cercle(double rayon) implements Forme { }
public record Carre(double cote) implements Forme { }
public record Triangle(double base, double hauteur) implements Forme { }
// Aucune autre classe ne peut implémenter Forme
```

Avantage : combiné au *pattern matching*, le compilateur sait que les cas sont
**exhaustifs** (pas besoin de `default`).

---

## 7. Pattern matching

### Pour `instanceof` (Java 16)

Avant :

```java
if (obj instanceof String) {
    String s = (String) obj;     // cast manuel
    System.out.println(s.length());
}
```

Maintenant — la variable est extraite automatiquement :

```java
if (obj instanceof String s) {   // s est directement disponible
    System.out.println(s.length());
}
```

### Pour `switch` (Java 21)

On peut *switcher* sur le **type**, de façon exhaustive avec une interface scellée :

```java
double aire = switch (forme) {
    case Cercle c   -> Math.PI * c.rayon() * c.rayon();
    case Carre ca   -> ca.cote() * ca.cote();
    case Triangle t -> t.base() * t.hauteur() / 2;
    // pas de default nécessaire : Forme est sealed → cas exhaustifs
};
```

### Record patterns (Java 21) — déstructuration

```java
record Point(int x, int y) { }

Object obj = new Point(3, 4);
if (obj instanceof Point(int x, int y)) {   // extrait x et y directement
    System.out.println(x + ", " + y);       // 3, 4
}
```

> 🧠 `sealed` + `record` + *pattern matching* forment une approche puissante, proche de
> la programmation fonctionnelle (types algébriques), pour modéliser des données.

---

## 8. Threads virtuels (Java 21) — rappel

Vu au chapitre 24 : concurrence massive et légère.

```java
Thread.startVirtualThread(() -> System.out.println("léger"));
```

---

## 9. L'écosystème professionnel

Maîtriser le langage ne suffit pas ; voici les outils du quotidien d'un développeur Java :

### Build & dépendances
- **Maven** / **Gradle** : compiler, tester, gérer les bibliothèques, packager.

### Frameworks
- **Spring Boot** : le standard pour les applications web et microservices (API REST).
- **Jakarta EE** : standards entreprise.
- **Quarkus** / **Micronaut** : alternatives modernes, démarrage ultra-rapide (cloud).

### Persistance
- **Hibernate / JPA** : ORM (mapping objets ↔ base).
- **Spring Data** : accès aux données simplifié.

### Tests & qualité
- **JUnit 5**, **Mockito** : tests (chapitre 27).
- **SonarQube**, **SpotBugs** : analyse de qualité.

### Outils
- **Git** : versionnement.
- **Docker** : conteneurisation.
- **IntelliJ IDEA** : l'IDE de référence.
- **CI/CD** (GitHub Actions, Jenkins) : automatisation build/test/déploiement.

---

## 10. 🗺️ Par où continuer ?

Maintenant que tu maîtrises le langage **en profondeur**, voici une progression vers le
niveau professionnel :

1. **Maven/Gradle** : structure un vrai projet multi-modules.
2. **Spring Boot** : construis une API REST (le débouché n°1 de Java).
3. **Base de données + JPA** : persiste tes données proprement.
4. **Tests + CI** : qualité et automatisation.
5. **Docker & cloud** : déploie tes applications.
6. **Architecture** : microservices, DDD, event-driven…

> 🧠 **Conseil final :** construis un **projet complet de bout en bout** (par ex. une API
> de gestion de tâches avec Spring Boot + base de données + tests + Docker). Rien ne fait
> progresser autant qu'un vrai projet mené jusqu'au déploiement.

---

## 🧠 Ce qu'il faut retenir

- Java évolue tous les **6 mois** ; les versions **LTS** (17, 21…) sont les références prod.
- Nouveautés clés : `var`, **text blocks**, **switch expressions**, **records**.
- **`sealed`** + **pattern matching** (instanceof, switch, record patterns) = modélisation moderne et sûre.
- L'**écosystème** (Maven, Spring Boot, JPA, Docker, CI/CD) fait le développeur Java professionnel.
- La suite, c'est la **pratique** sur de vrais projets.

---

[⬅️ Précédent](./29-design-patterns.md) | [Sommaire](./README.md) | [Suivant : Glossaire ➡️](./31-glossaire.md)
