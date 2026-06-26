# Chapitre 10 — Programmation Orientée Objet : les bases

[⬅️ Précédent](./09-chaines-caracteres.md) | [Sommaire](./README.md) | [Suivant ➡️](./11-poo-heritage-polymorphisme.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est la **POO** et pourquoi elle existe.
- Créer une **classe** et des **objets**.
- Définir des **attributs**, des **méthodes** et un **constructeur**.
- Comprendre `this`, l'**encapsulation** et le mot-clé `static`.

C'est **le** chapitre qui fait passer de « savoir coder » à « penser comme un développeur Java ».
Prends ton temps. 🙂

---

## 1. C'est quoi la POO ?

La **Programmation Orientée Objet** consiste à modéliser le programme avec des **objets**,
qui représentent des « choses » du monde réel : un utilisateur, une voiture, un compte
bancaire, un produit…

Chaque objet a :
- des **caractéristiques** (= des **attributs**) : une voiture a une marque, une couleur, une vitesse ;
- des **actions** (= des **méthodes**) : une voiture peut accélérer, freiner.

> 🧠 **Classe** = le plan / le moule. **Objet** = ce qu'on fabrique avec ce moule.
> Exemple : la classe `Voiture` est le plan ; *ta* voiture rouge est un objet.

---

## 2. Créer une classe

Créons une classe `Voiture` dans un fichier `Voiture.java` :

```java
public class Voiture {
    // Les attributs (caractéristiques)
    String marque;
    String couleur;
    int vitesse;
}
```

Cette classe décrit ce qu'est une voiture : elle a une marque, une couleur, une vitesse.
Mais pour l'instant, c'est juste un **plan**. Fabriquons des objets !

---

## 3. Créer des objets (instancier)

Dans une autre classe (avec un `main`), on crée des objets avec `new` :

```java
public class Garage {
    public static void main(String[] args) {
        // Créer un objet Voiture
        Voiture v1 = new Voiture();
        v1.marque = "Renault";
        v1.couleur = "rouge";
        v1.vitesse = 0;

        // Créer un autre objet, indépendant
        Voiture v2 = new Voiture();
        v2.marque = "Peugeot";
        v2.couleur = "bleue";

        System.out.println(v1.marque);    // Renault
        System.out.println(v2.marque);    // Peugeot
    }
}
```

- `new Voiture()` fabrique un **nouvel objet**.
- `v1.marque` accède à l'attribut `marque` de l'objet `v1` (notation **point**).
- `v1` et `v2` sont **indépendants** : modifier l'un ne touche pas l'autre.

> 🧠 `Voiture v1` = une **variable** qui contient une **référence** vers l'objet créé
> par `new Voiture()`.

---

## 4. Ajouter des méthodes (les actions)

Les objets peuvent **agir**. On ajoute des méthodes dans la classe :

```java
public class Voiture {
    String marque;
    String couleur;
    int vitesse;

    // Méthode : accélérer
    void accelerer(int n) {
        vitesse = vitesse + n;
        System.out.println("Vitesse : " + vitesse + " km/h");
    }

    // Méthode : freiner
    void freiner() {
        vitesse = 0;
        System.out.println("Arrêt complet.");
    }

    // Méthode : afficher les infos
    void afficher() {
        System.out.println(marque + " " + couleur + " à " + vitesse + " km/h");
    }
}
```

Utilisation :

```java
Voiture v = new Voiture();
v.marque = "Tesla";
v.couleur = "noire";

v.accelerer(50);   // Vitesse : 50 km/h
v.accelerer(30);   // Vitesse : 80 km/h
v.freiner();       // Arrêt complet.
v.afficher();      // Tesla noire à 0 km/h
```

> 🧠 Remarque : à l'intérieur d'une méthode de la classe, on accède directement aux
> attributs (`vitesse`) sans `v.` : la méthode agit sur **l'objet courant**.

---

## 5. Le constructeur : créer un objet déjà prêt

Remplir les attributs un par un est fastidieux. Le **constructeur** permet d'initialiser
un objet **dès sa création**.

```java
public class Voiture {
    String marque;
    String couleur;
    int vitesse;

    // Constructeur : même nom que la classe, pas de type de retour
    Voiture(String laMarque, String laCouleur) {
        marque = laMarque;
        couleur = laCouleur;
        vitesse = 0;
    }

    void afficher() {
        System.out.println(marque + " " + couleur + " à " + vitesse + " km/h");
    }
}
```

Maintenant, on crée un objet **complet** en une ligne :

```java
Voiture v = new Voiture("Audi", "grise");
v.afficher();   // Audi grise à 0 km/h
```

Caractéristiques du constructeur :
- Il porte **le même nom** que la classe.
- Il **n'a pas** de type de retour (pas même `void`).
- Il est appelé automatiquement par `new`.

---

## 6. Le mot-clé `this`

Souvent, on veut donner aux paramètres du constructeur le **même nom** que les attributs.
Pour les distinguer, on utilise `this` (« cet objet-ci ») :

```java
public class Voiture {
    String marque;
    String couleur;
    int vitesse;

    Voiture(String marque, String couleur) {
        this.marque = marque;       // this.marque = l'attribut ; marque = le paramètre
        this.couleur = couleur;
        this.vitesse = 0;
    }
}
```

- `this.marque` → l'**attribut** de l'objet.
- `marque` (sans `this`) → le **paramètre** du constructeur.

> 💡 C'est la convention standard en Java. Tu verras `this.` partout.

---

## 7. L'encapsulation : protéger les données

Jusqu'ici, n'importe qui pouvait écrire `v.vitesse = -100;` (une vitesse négative,
absurde !). L'**encapsulation** protège les attributs en les rendant `private` et en
contrôlant l'accès via des méthodes.

```java
public class CompteBancaire {
    private double solde;   // private : inaccessible de l'extérieur directement

    public CompteBancaire(double soldeInitial) {
        this.solde = soldeInitial;
    }

    // Getter : lire le solde
    public double getSolde() {
        return solde;
    }

    // Méthode contrôlée pour déposer
    public void deposer(double montant) {
        if (montant > 0) {
            solde += montant;
        } else {
            System.out.println("Montant invalide.");
        }
    }

    // Méthode contrôlée pour retirer
    public void retirer(double montant) {
        if (montant > 0 && montant <= solde) {
            solde -= montant;
        } else {
            System.out.println("Retrait impossible.");
        }
    }
}
```

Utilisation :

```java
CompteBancaire compte = new CompteBancaire(100);
compte.deposer(50);
compte.retirer(30);
System.out.println(compte.getSolde());   // 120.0

// compte.solde = 1000000;  ❌ INTERDIT : solde est private
```

### Les modificateurs d'accès

| Mot-clé | Visibilité |
|---------|-----------|
| `public` | accessible de **partout** |
| `private` | accessible **uniquement dans la classe** |
| (rien) | accessible dans le même paquet (*package*) |
| `protected` | classe + sous-classes (voir chapitre 11) |

### Getters et setters

Convention classique : `private` les attributs, et fournir :
- un **getter** `getX()` pour lire,
- un **setter** `setX(valeur)` pour modifier (avec contrôle).

```java
public class Personne {
    private String nom;
    private int age;

    public String getNom() { return nom; }
    public void setNom(String nom) { this.nom = nom; }

    public int getAge() { return age; }
    public void setAge(int age) {
        if (age >= 0) {           // contrôle : pas d'âge négatif
            this.age = age;
        }
    }
}
```

> 🧠 **L'encapsulation** = cacher les détails internes et exposer une interface
> **contrôlée**. C'est un principe fondamental de la POO.

---

## 8. La méthode `toString()`

Quand tu affiches un objet directement, tu obtiens un truc illisible :

```java
Voiture v = new Voiture("Audi", "grise");
System.out.println(v);   // Voiture@1b6d3586  (l'adresse mémoire, illisible)
```

En définissant `toString()`, tu contrôles l'affichage :

```java
public class Voiture {
    String marque;
    String couleur;

    // ... constructeur ...

    @Override
    public String toString() {
        return "Voiture[" + marque + ", " + couleur + "]";
    }
}
```

```java
System.out.println(v);   // Voiture[Audi, grise]  ✅
```

> 💡 `@Override` indique qu'on **redéfinit** une méthode existante (on en reparle au
> chapitre 11). `println` appelle automatiquement `toString()`.

---

## 9. Le mot-clé `static` enfin expliqué

- Un attribut/méthode **normal** appartient à **chaque objet** (chaque voiture a sa
  propre `vitesse`).
- Un membre **`static`** appartient à **la classe elle-même**, partagé par tous.

```java
public class Compteur {
    static int nombreObjets = 0;   // partagé par TOUS les objets

    Compteur() {
        nombreObjets++;            // à chaque création, on incrémente
    }
}
```

```java
new Compteur();
new Compteur();
new Compteur();
System.out.println(Compteur.nombreObjets);   // 3
```

- On accède à un membre static via **la classe** : `Compteur.nombreObjets`.
- `Math.PI`, `Integer.parseInt()` sont des membres `static`.

> 🧠 C'est aussi pourquoi `main` est `static` : il appartient à la classe et peut
> s'exécuter **sans** qu'on ait créé d'objet. Et pourquoi, au chapitre 08, nos
> méthodes appelées depuis `main` étaient `static`.

---

## 📝 Exercices

### Exercice 1
Crée une classe `Livre` avec les attributs `titre`, `auteur`, `nombrePages`. Ajoute un
constructeur et une méthode `afficher()`. Crée 2 livres dans un `main` et affiche-les.

### Exercice 2
Crée une classe `Rectangle` avec `longueur` et `largeur` (privés), un constructeur, et
les méthodes `aire()` et `perimetre()` qui renvoient les valeurs calculées.

### Exercice 3
Reprends la classe `CompteBancaire`. Ajoute une vérification : interdire un solde
initial négatif (le mettre à 0 dans ce cas). Teste les dépôts et retraits.

### Exercice 4
Crée une classe `Etudiant` avec un nom et un tableau de notes. Ajoute une méthode
`moyenne()` qui renvoie la moyenne des notes, et `toString()` pour l'affichage.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
public class Livre {
    String titre;
    String auteur;
    int nombrePages;

    Livre(String titre, String auteur, int nombrePages) {
        this.titre = titre;
        this.auteur = auteur;
        this.nombrePages = nombrePages;
    }

    void afficher() {
        System.out.println(titre + " par " + auteur + " (" + nombrePages + " pages)");
    }

    public static void main(String[] args) {
        Livre l1 = new Livre("1984", "Orwell", 328);
        Livre l2 = new Livre("Le Petit Prince", "Saint-Exupéry", 96);
        l1.afficher();
        l2.afficher();
    }
}
```

**Exercice 2 :**
```java
public class Rectangle {
    private double longueur;
    private double largeur;

    Rectangle(double longueur, double largeur) {
        this.longueur = longueur;
        this.largeur = largeur;
    }

    double aire() {
        return longueur * largeur;
    }

    double perimetre() {
        return 2 * (longueur + largeur);
    }
}
```

**Exercice 3 :**
```java
public CompteBancaire(double soldeInitial) {
    if (soldeInitial < 0) {
        this.solde = 0;
    } else {
        this.solde = soldeInitial;
    }
}
```

**Exercice 4 :**
```java
public class Etudiant {
    private String nom;
    private int[] notes;

    Etudiant(String nom, int[] notes) {
        this.nom = nom;
        this.notes = notes;
    }

    double moyenne() {
        if (notes.length == 0) return 0;
        int somme = 0;
        for (int n : notes) {
            somme += n;
        }
        return (double) somme / notes.length;
    }

    @Override
    public String toString() {
        return nom + " - moyenne : " + moyenne();
    }
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- **Classe** = le plan ; **objet** = une instance créée avec `new`.
- Les **attributs** = les données ; les **méthodes** = les actions.
- Le **constructeur** initialise l'objet à sa création (même nom que la classe).
- `this` désigne l'objet courant ; utile quand paramètre et attribut ont le même nom.
- L'**encapsulation** (`private` + getters/setters) protège les données.
- `toString()` contrôle l'affichage d'un objet.
- `static` = membre partagé par toute la classe, pas par chaque objet.

---

[⬅️ Précédent](./09-chaines-caracteres.md) | [Sommaire](./README.md) | [Suivant : Héritage & Polymorphisme ➡️](./11-poo-heritage-polymorphisme.md)
