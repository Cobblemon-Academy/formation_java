# Chapitre 11 — Héritage & Polymorphisme

[⬅️ Précédent](./10-poo-bases.md) | [Sommaire](./README.md) | [Suivant ➡️](./12-exceptions.md)

---

## 🎯 Objectifs

- Réutiliser du code grâce à l'**héritage** (`extends`).
- Comprendre la **redéfinition** de méthodes (`@Override`).
- Découvrir le **polymorphisme**.
- Utiliser les classes **abstraites** et les **interfaces**.

---

## 1. L'héritage : pourquoi ?

Imagine que tu modélises des animaux : un `Chien`, un `Chat`, un `Oiseau`. Tous ont un
`nom`, un `age`, et savent `manger()`. Réécrire tout ça pour chaque animal serait
répétitif.

L'**héritage** permet de créer une classe **parente** (générale) et des classes
**enfants** (spécialisées) qui **héritent** de ses attributs et méthodes.

```
            Animal (parent / super-classe)
           /   |    \
       Chien  Chat  Oiseau   (enfants / sous-classes)
```

---

## 2. Créer une hiérarchie avec `extends`

La classe parente :

```java
public class Animal {
    protected String nom;
    protected int age;

    public Animal(String nom, int age) {
        this.nom = nom;
        this.age = age;
    }

    public void manger() {
        System.out.println(nom + " mange.");
    }

    public void dormir() {
        System.out.println(nom + " dort.");
    }
}
```

> 💡 On met les attributs en `protected` (et non `private`) pour qu'ils soient
> accessibles dans les classes enfants.

La classe enfant `Chien` **hérite** d'`Animal` :

```java
public class Chien extends Animal {

    public Chien(String nom, int age) {
        super(nom, age);   // appelle le constructeur du parent
    }

    // Une méthode propre au Chien
    public void aboyer() {
        System.out.println(nom + " fait : Wouf !");
    }
}
```

Utilisation :

```java
Chien rex = new Chien("Rex", 3);
rex.manger();   // Rex mange.    ← hérité d'Animal
rex.dormir();   // Rex dort.     ← hérité d'Animal
rex.aboyer();   // Rex fait : Wouf !  ← propre au Chien
```

> 🧠 `Chien` obtient **gratuitement** `manger()`, `dormir()`, `nom` et `age`. Il
> ajoute juste ce qui lui est spécifique.

---

## 3. `super` : appeler le parent

- `super(...)` dans le constructeur → appelle le **constructeur du parent**. Il doit
  être la **première** instruction du constructeur enfant.
- `super.methode()` → appelle une méthode du parent (utile lors d'une redéfinition).

```java
public Chien(String nom, int age) {
    super(nom, age);   // initialise nom et age via Animal
}
```

---

## 4. Redéfinir une méthode (`@Override`)

Une classe enfant peut **redéfinir** une méthode du parent pour l'adapter :

```java
public class Chat extends Animal {

    public Chat(String nom, int age) {
        super(nom, age);
    }

    @Override
    public void manger() {                  // on redéfinit manger()
        System.out.println(nom + " grignote des croquettes délicatement.");
    }
}
```

```java
Chat felix = new Chat("Félix", 2);
felix.manger();   // Félix grignote des croquettes délicatement.
```

- `@Override` n'est pas obligatoire mais **fortement recommandé** : il indique
  clairement l'intention et permet à Java de détecter les erreurs (mauvais nom, etc.).

> 💡 On peut combiner : appeler le comportement du parent **et** ajouter le sien :
> ```java
> @Override
> public void manger() {
>     super.manger();   // "X mange."
>     System.out.println("...puis ronronne.");
> }
> ```

---

## 5. Le polymorphisme

**Polymorphisme** = « plusieurs formes ». Un objet enfant peut être manipulé comme s'il
était de type parent. Java appelle alors automatiquement la **bonne** version de la
méthode (celle de l'objet réel).

```java
Animal a1 = new Chien("Rex", 3);    // un Chien rangé dans une variable Animal
Animal a2 = new Chat("Félix", 2);   // un Chat rangé dans une variable Animal

a1.manger();   // comportement du Chien
a2.manger();   // comportement du Chat (la version redéfinie)
```

L'intérêt éclate avec un **tableau** d'objets variés :

```java
Animal[] animaux = {
    new Chien("Rex", 3),
    new Chat("Félix", 2),
    new Chien("Médor", 5)
};

for (Animal a : animaux) {
    a.manger();   // chacun mange à sa façon !
}
```

> 🧠 **C'est puissant :** on écrit du code générique (qui manipule des `Animal`) et
> chaque objet réagit selon son **type réel**. On peut ajouter de nouveaux animaux
> sans changer la boucle.

---

## 6. Les classes abstraites

Parfois, un `Animal` « générique » n'a pas de sens : on ne crée jamais « un animal »,
seulement un chien, un chat… On peut alors rendre la classe **abstraite** : elle sert
de modèle mais ne peut pas être instanciée directement.

```java
public abstract class Animal {
    protected String nom;

    public Animal(String nom) {
        this.nom = nom;
    }

    // Méthode abstraite : pas de corps, les enfants DOIVENT la définir
    public abstract void crier();

    // Méthode normale : héritée telle quelle
    public void dormir() {
        System.out.println(nom + " dort.");
    }
}
```

```java
public class Chien extends Animal {
    public Chien(String nom) {
        super(nom);
    }

    @Override
    public void crier() {           // obligatoire de la définir
        System.out.println("Wouf !");
    }
}
```

```java
// Animal a = new Animal("X");  ❌ INTERDIT : classe abstraite
Animal a = new Chien("Rex");     // ✅ OK
a.crier();    // Wouf !
a.dormir();   // Rex dort.
```

> 🧠 Une **méthode abstraite** déclare une obligation : « toute sous-classe doit fournir
> sa propre version ». Une classe avec au moins une méthode abstraite doit être `abstract`.

---

## 7. Les interfaces

Une **interface** est un **contrat** : une liste de méthodes qu'une classe s'engage à
fournir. Contrairement à l'héritage (une seule classe parente), une classe peut
implémenter **plusieurs** interfaces.

```java
public interface Volant {
    void voler();   // pas de corps : juste le contrat
}

public interface Nageur {
    void nager();
}
```

Une classe les implémente avec `implements` :

```java
public class Canard extends Animal implements Volant, Nageur {

    public Canard(String nom) {
        super(nom);
    }

    @Override
    public void crier() {
        System.out.println("Coin coin !");
    }

    @Override
    public void voler() {
        System.out.println(nom + " vole.");
    }

    @Override
    public void nager() {
        System.out.println(nom + " nage.");
    }
}
```

> 🧠 **Différence clé :**
> - `extends` : « **est un** » (un Chien **est un** Animal). Une seule super-classe.
> - `implements` : « **est capable de** » (un Canard **est capable de** voler). Plusieurs possibles.

### Pourquoi des interfaces ?

Elles permettent d'écrire du code générique basé sur des **capacités** :

```java
Volant[] choses = { new Canard("Donald"), new Avion() };
for (Volant v : choses) {
    v.voler();   // peu importe que ce soit un canard ou un avion
}
```

---

## 8. La classe `Object` : l'ancêtre de tous

En Java, **toutes** les classes héritent automatiquement d'une classe `Object`. C'est
pourquoi tous les objets ont des méthodes comme `toString()` et `equals()` — qu'on peut
redéfinir (comme vu au chapitre 10).

---

## 📝 Exercices

### Exercice 1
Crée une classe `Forme` avec une méthode `aire()` qui renvoie `0`. Crée deux classes
enfants `Cercle` (avec un rayon) et `Carre` (avec un côté) qui redéfinissent `aire()`.

### Exercice 2
Mets les trois formes de l'exercice 1 dans un tableau `Forme[]` et affiche l'aire de
chacune dans une boucle (polymorphisme).

### Exercice 3
Transforme `Forme` en classe **abstraite** avec une méthode abstraite `aire()`. Vérifie
que `Cercle` et `Carre` sont obligés de la définir.

### Exercice 4
Crée une interface `Affichable` avec une méthode `afficher()`. Fais en sorte que
`Cercle` et `Carre` l'implémentent pour décrire la forme.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercices 1, 2, 3 combinés :**
```java
abstract class Forme {
    abstract double aire();
}

class Cercle extends Forme {
    private double rayon;
    Cercle(double rayon) { this.rayon = rayon; }

    @Override
    double aire() {
        return Math.PI * rayon * rayon;
    }
}

class Carre extends Forme {
    private double cote;
    Carre(double cote) { this.cote = cote; }

    @Override
    double aire() {
        return cote * cote;
    }
}

public class Test {
    public static void main(String[] args) {
        Forme[] formes = {
            new Cercle(5),
            new Carre(4),
            new Cercle(2)
        };
        for (Forme f : formes) {
            System.out.printf("Aire : %.2f%n", f.aire());
        }
    }
}
```

**Exercice 4 :**
```java
interface Affichable {
    void afficher();
}

class Cercle extends Forme implements Affichable {
    private double rayon;
    Cercle(double rayon) { this.rayon = rayon; }

    @Override
    double aire() { return Math.PI * rayon * rayon; }

    @Override
    public void afficher() {
        System.out.println("Cercle de rayon " + rayon);
    }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- L'**héritage** (`extends`) permet à une classe enfant de réutiliser une classe parente.
- `super(...)` appelle le constructeur du parent ; `super.m()` une méthode du parent.
- `@Override` **redéfinit** une méthode héritée.
- Le **polymorphisme** : un objet enfant manipulé comme un parent exécute **sa propre** version.
- Une classe **abstraite** ne s'instancie pas ; une **méthode abstraite** doit être définie par les enfants.
- Une **interface** est un contrat de capacités ; une classe peut en implémenter plusieurs.

---

[⬅️ Précédent](./10-poo-bases.md) | [Sommaire](./README.md) | [Suivant : Les exceptions ➡️](./12-exceptions.md)
