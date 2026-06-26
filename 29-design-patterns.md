# Chapitre 29 — Les Design Patterns essentiels

[⬅️ Précédent](./28-jvm-memoire.md) | [Sommaire](./README.md) | [Suivant ➡️](./30-java-moderne.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est un design pattern.
- Connaître les patterns les plus utilisés (Singleton, Factory, Builder, Strategy, Observer…).
- Découvrir les principes **SOLID**.

---

## 1. Qu'est-ce qu'un design pattern ?

Un **design pattern** (patron de conception) est une **solution éprouvée** à un problème
de conception récurrent. Ce n'est pas du code à copier, mais un **modèle** à adapter.
Les connaître, c'est :

- réutiliser des solutions **testées** par des milliers de développeurs ;
- partager un **vocabulaire commun** (« utilise un Builder ici »).

On les classe en 3 familles : **création**, **structure**, **comportement**.

---

## 2. Singleton (création)

**Problème :** garantir qu'une classe n'a **qu'une seule instance** (config, logger,
pool de connexions).

```java
public class Configuration {
    private static Configuration instance;   // l'unique instance
    private String parametre;

    private Configuration() {                // constructeur PRIVÉ : personne d'autre ne crée
        parametre = "valeur par défaut";
    }

    public static Configuration getInstance() {
        if (instance == null) {
            instance = new Configuration();
        }
        return instance;
    }

    public String getParametre() { return parametre; }
}
```

```java
Configuration c1 = Configuration.getInstance();
Configuration c2 = Configuration.getInstance();
System.out.println(c1 == c2);   // true : même objet
```

> 💡 La version **thread-safe** la plus simple et recommandée en Java est l'**enum
> singleton** : `enum Configuration { INSTANCE; ... }`.

---

## 3. Factory (création)

**Problème :** créer des objets sans exposer la logique d'instanciation, en choisissant
le type à l'exécution.

```java
interface Animal { void crier(); }
class Chien implements Animal { public void crier() { System.out.println("Wouf"); } }
class Chat  implements Animal { public void crier() { System.out.println("Miaou"); } }

class AnimalFactory {
    public static Animal creer(String type) {
        return switch (type.toLowerCase()) {
            case "chien" -> new Chien();
            case "chat"  -> new Chat();
            default -> throw new IllegalArgumentException("Type inconnu : " + type);
        };
    }
}
```

```java
Animal a = AnimalFactory.creer("chien");
a.crier();   // Wouf
```

> 🧠 Le code appelant ne connaît que l'interface `Animal` : on peut ajouter de nouveaux
> animaux sans le modifier.

---

## 4. Builder (création)

**Problème :** construire des objets complexes avec beaucoup de paramètres (dont des
optionnels), lisiblement, sans constructeur à 10 arguments.

```java
public class Pizza {
    private final String taille;        // obligatoire
    private final boolean fromage;
    private final boolean champignons;

    private Pizza(Builder b) {
        this.taille = b.taille;
        this.fromage = b.fromage;
        this.champignons = b.champignons;
    }

    public static class Builder {
        private final String taille;
        private boolean fromage = false;
        private boolean champignons = false;

        public Builder(String taille) { this.taille = taille; }
        public Builder fromage()      { this.fromage = true; return this; }
        public Builder champignons()  { this.champignons = true; return this; }
        public Pizza build()          { return new Pizza(this); }
    }
}
```

```java
Pizza p = new Pizza.Builder("grande")
        .fromage()
        .champignons()
        .build();
```

> 💡 Chaque méthode renvoie `this` → on **chaîne** les appels (interface *fluent*). Tu
> as déjà vu ce style avec `StringBuilder` et `Stream`.

---

## 5. Strategy (comportement)

**Problème :** changer dynamiquement un **algorithme**. C'est l'usage naturel des
interfaces fonctionnelles et lambdas (chapitre 17).

```java
import java.util.*;

interface StrategieTri {
    void trier(List<Integer> liste);
}

class TrieurContexte {
    private StrategieTri strategie;
    public TrieurContexte(StrategieTri s) { this.strategie = s; }
    public void executer(List<Integer> liste) { strategie.trier(liste); }
}
```

```java
// On injecte le comportement (ici via lambda)
TrieurContexte croissant = new TrieurContexte(l -> Collections.sort(l));
TrieurContexte decroissant = new TrieurContexte(l -> l.sort(Comparator.reverseOrder()));
```

> 🧠 Strategy = « le comportement devient un paramètre ». Très puissant pour éviter les
> gros `if/else` qui choisissent un algorithme.

---

## 6. Observer (comportement)

**Problème :** prévenir automatiquement plusieurs objets quand un autre change d'état
(événements, notifications, UI).

```java
import java.util.*;

interface Observateur { void notifier(String message); }

class Sujet {
    private final List<Observateur> observateurs = new ArrayList<>();
    public void abonner(Observateur o) { observateurs.add(o); }
    public void evenement(String message) {
        for (Observateur o : observateurs) {
            o.notifier(message);   // on prévient tout le monde
        }
    }
}
```

```java
Sujet chaine = new Sujet();
chaine.abonner(msg -> System.out.println("Abonné A reçoit : " + msg));
chaine.abonner(msg -> System.out.println("Abonné B reçoit : " + msg));
chaine.evenement("Nouvelle vidéo !");
// Abonné A reçoit : Nouvelle vidéo !
// Abonné B reçoit : Nouvelle vidéo !
```

---

## 7. Decorator (structure)

**Problème :** ajouter des fonctionnalités à un objet **sans modifier sa classe**, en
l'enveloppant.

```java
interface Cafe { double prix(); String description(); }

class CafeSimple implements Cafe {
    public double prix() { return 2.0; }
    public String description() { return "Café"; }
}

// Décorateur : enveloppe un Cafe et ajoute quelque chose
class AvecLait implements Cafe {
    private final Cafe cafe;
    public AvecLait(Cafe c) { this.cafe = c; }
    public double prix() { return cafe.prix() + 0.5; }
    public String description() { return cafe.description() + " + lait"; }
}
```

```java
Cafe c = new AvecLait(new CafeSimple());
System.out.println(c.description() + " : " + c.prix());   // Café + lait : 2.5
```

> 💡 Les flux Java (`new BufferedReader(new FileReader(...))`) **sont** des décorateurs !

---

## 8. Les principes SOLID

Au-delà des patterns, **SOLID** réunit 5 principes pour un code maintenable :

| Lettre | Principe | Idée |
|--------|----------|------|
| **S** | *Single Responsibility* | une classe = **une seule** responsabilité |
| **O** | *Open/Closed* | ouverte à l'**extension**, fermée à la **modification** |
| **L** | *Liskov Substitution* | un sous-type doit pouvoir remplacer son parent sans surprise |
| **I** | *Interface Segregation* | plusieurs petites interfaces > une grosse fourre-tout |
| **D** | *Dependency Inversion* | dépendre d'**abstractions** (interfaces), pas d'implémentations |

> 🧠 Les design patterns sont souvent des **applications concrètes** de SOLID. Par
> exemple, Strategy et Factory illustrent O (Open/Closed) et D (Dependency Inversion).

---

## 9. ⚠️ Ne pas en abuser

Les patterns sont des **outils**, pas des objectifs. Les plaquer partout complique
inutilement le code (*over-engineering*). **Règle :** utilise un pattern quand il
**résout un vrai problème** que tu as, pas « parce que ça fait pro ».

---

## 📝 Exercices

1. Implémente un Singleton `Logger` avec une méthode `log(String)` qui préfixe l'heure.
2. Crée une `FormeFactory` qui renvoie `Cercle`, `Carre` ou `Triangle` selon une chaîne.
3. Crée un `Notificateur` (Observer) où des abonnés réagissent à un message ; ajoute/retire des abonnés.
4. Écris un Builder pour une classe `Utilisateur(nom, email, age, premium)` avec champs optionnels.

---

## 🧠 Ce qu'il faut retenir

- Un **design pattern** est une solution réutilisable à un problème de conception courant.
- **Singleton** (instance unique), **Factory** (création découplée), **Builder** (objets complexes).
- **Strategy** (algorithme paramétrable, ❤️ lambdas), **Observer** (notifications), **Decorator** (enveloppe).
- **SOLID** guide un code maintenable ; les patterns en sont des applications.
- N'abuse pas des patterns : seulement quand ils résolvent un **vrai** besoin.

---

[⬅️ Précédent](./28-jvm-memoire.md) | [Sommaire](./README.md) | [Suivant : Java moderne ➡️](./30-java-moderne.md)
