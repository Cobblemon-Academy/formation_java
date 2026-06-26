# Chapitre 02 — Variables et types de données

[⬅️ Précédent](./01-structure-programme.md) | [Sommaire](./README.md) | [Suivant ➡️](./03-operateurs.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est une **variable**.
- Connaître les principaux **types** de données Java.
- Déclarer, initialiser et modifier des variables.
- Comprendre les **conversions** de types.
- Découvrir les **constantes**.

---

## 1. Qu'est-ce qu'une variable ?

Une **variable** est une « boîte » nommée dans la mémoire de l'ordinateur, qui contient
une valeur. Tu peux y ranger une donnée, la lire et la modifier.

```java
int age = 25;
```

Décortiquons :
- `int` → le **type** de la variable (ici, un nombre entier).
- `age` → le **nom** de la variable (choisi par toi).
- `=` → l'opérateur d'**affectation** (« reçoit la valeur »).
- `25` → la **valeur** stockée.
- `;` → fin de l'instruction.

> 🧠 En français on lit : *« age est un entier qui reçoit 25 »*.

---

## 2. Les types primitifs

Java possède 8 types **primitifs** (les briques de base). Voici les plus utilisés :

| Type | Sert à stocker | Exemple | Taille |
|------|----------------|---------|--------|
| `int` | un nombre entier | `42`, `-7` | 32 bits |
| `long` | un très grand entier | `9000000000L` | 64 bits |
| `double` | un nombre à virgule | `3.14`, `-0.5` | 64 bits |
| `float` | un nombre à virgule (moins précis) | `3.14f` | 32 bits |
| `boolean` | vrai ou faux | `true`, `false` | 1 bit |
| `char` | un seul caractère | `'A'`, `'?'` | 16 bits |
| `byte` | très petit entier (-128 à 127) | `100` | 8 bits |
| `short` | petit entier | `1000` | 16 bits |

> 💡 Pour débuter, tu utiliseras surtout : **`int`**, **`double`**, **`boolean`** et **`char`**.

### Exemples

```java
int age = 30;
double prix = 19.99;
boolean estMajeur = true;
char initiale = 'M';
long population = 8000000000L;   // noter le L pour un long
float temperature = 36.6f;       // noter le f pour un float
```

> ⚠️ Les `char` utilisent des **apostrophes simples** : `'A'`.
> Le texte (plusieurs caractères) utilise des **guillemets doubles** : `"Bonjour"`.

---

## 3. Le type `String` (texte)

Pour stocker du **texte**, on utilise `String` (avec une majuscule !) :

```java
String prenom = "Marie";
String message = "Bonjour tout le monde";
```

`String` n'est **pas** un type primitif (c'est un objet), mais on l'utilise constamment.
On lui consacre un chapitre entier plus loin.

> ⚠️ `String` commence par une **majuscule**. `string` (minuscule) n'existe pas en Java.

---

## 4. Déclarer et initialiser

Il y a deux étapes :

```java
int x;        // 1. Déclaration (on crée la boîte, vide)
x = 10;       // 2. Initialisation (on met une valeur)
```

On peut faire les deux d'un coup (le plus courant) :

```java
int x = 10;
```

On peut aussi déclarer plusieurs variables du même type :

```java
int a = 1, b = 2, c = 3;
```

> ⚠️ En Java, **on ne peut pas utiliser une variable locale non initialisée**.
> ```java
> int y;
> System.out.println(y);  // ❌ ERREUR : variable y might not have been initialized
> ```

---

## 5. Modifier une variable

Une variable… varie ! On peut changer sa valeur :

```java
int score = 0;
System.out.println(score);  // 0
score = 100;
System.out.println(score);  // 100
score = score + 50;
System.out.println(score);  // 150
```

La ligne `score = score + 50;` se lit : *« le nouveau score = l'ancien score + 50 »*.

---

## 6. Les règles de nommage

Bonnes pratiques pour nommer tes variables :

✅ **À faire :**
- Commencer par une **lettre minuscule** : `age`, `prixTotal`.
- Utiliser le **camelCase** pour plusieurs mots : `nombreDeJoueurs`.
- Choisir des noms **clairs** : `vitesse` plutôt que `v`.

❌ **À éviter / interdit :**
- Commencer par un chiffre : `2voiture` ❌
- Utiliser des espaces : `prix total` ❌
- Utiliser un **mot réservé** : `int`, `class`, `public`… ❌
- Utiliser des accents : possible mais déconseillé.

```java
int nombreDeJoueurs = 4;   // ✅ bon
int x = 4;                 // ⚠️ peu clair
int 4joueurs = 4;          // ❌ interdit
```

---

## 7. Les conversions de types (*casting*)

### Conversion automatique (du petit vers le grand)

Un `int` rentre sans problème dans un `double` :

```java
int entier = 5;
double nombre = entier;   // OK automatiquement → 5.0
```

### Conversion manuelle (du grand vers le petit)

Pour passer d'un `double` à un `int`, il faut **forcer** avec un *cast* `(int)`.
Attention : la partie décimale est **perdue** (tronquée, pas arrondie) :

```java
double prix = 19.99;
int prixEntier = (int) prix;   // 19  (et non 20 !)
```

### Attention aux divisions !

```java
int a = 7;
int b = 2;
System.out.println(a / b);          // 3   ← division entière !
System.out.println((double) a / b); // 3.5 ← on convertit avant
```

> 🧠 **Piège classique :** `7 / 2` entre deux `int` donne `3`, pas `3.5`.
> Pour avoir des décimales, au moins un des deux nombres doit être un `double`.

---

## 8. Les constantes (`final`)

Parfois, une valeur ne doit **jamais** changer. On la déclare alors `final` :

```java
final double PI = 3.14159;
final int VITESSE_MAX = 130;
```

Si tu essaies de la modifier, Java refuse :

```java
PI = 4.0;  // ❌ ERREUR : cannot assign a value to final variable PI
```

> 💡 Convention : les constantes s'écrivent en **MAJUSCULES** avec des underscores
> (`VITESSE_MAX`, `TAUX_TVA`).

---

## 9. `var` : laisser Java deviner le type (Java 10+)

Depuis Java 10, tu peux utiliser `var` : Java déduit le type tout seul.

```java
var age = 30;          // Java comprend que c'est un int
var nom = "Alice";     // Java comprend que c'est une String
var prix = 9.99;       // Java comprend que c'est un double
```

> ⚠️ `var` ne marche que **localement** (dans une méthode) **et** quand on initialise
> tout de suite. Pour apprendre, écris les types explicitement au début : c'est plus clair.

---

## 📝 Exercices

### Exercice 1
Déclare des variables pour décrire une personne :
- son prénom (texte),
- son âge (entier),
- sa taille en mètres (décimal),
- si elle a le permis (booléen).

Puis affiche-les sous la forme :
```
Léa, 28 ans, 1.68 m, permis : true
```

### Exercice 2
Un produit coûte `49.95 €`. Déclare ce prix, puis affiche le prix **arrondi à l'entier
inférieur** en utilisant un cast.

### Exercice 3
Devine le résultat **avant** d'exécuter, puis vérifie :
```java
int a = 9;
int b = 4;
System.out.println(a / b);
System.out.println(a % b);
System.out.println((double) a / b);
```
(Indice : `%` est le **reste** de la division — vu au prochain chapitre.)

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
public class Personne {
    public static void main(String[] args) {
        String prenom = "Léa";
        int age = 28;
        double taille = 1.68;
        boolean permis = true;

        System.out.println(prenom + ", " + age + " ans, " + taille + " m, permis : " + permis);
    }
}
```
(Le `+` colle les morceaux ensemble — on appelle ça la **concaténation**, vue au chapitre suivant.)

**Exercice 2 :**
```java
double prix = 49.95;
int prixArrondi = (int) prix;   // 49
System.out.println(prixArrondi);
```

**Exercice 3 :**
```
2     ← 9 / 4 en division entière
1     ← reste de 9 / 4
2.25  ← division réelle
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Une **variable** = une boîte nommée avec un **type** et une **valeur**.
- Types essentiels : `int`, `double`, `boolean`, `char`, et `String` (texte).
- On **déclare** puis **initialise** ; une variable locale doit être initialisée avant usage.
- `7 / 2` donne `3` (division entière) → utilise un `double` pour les décimales.
- `final` crée une **constante** (valeur non modifiable).
- Nomme tes variables clairement, en **camelCase**.

---

[⬅️ Précédent](./01-structure-programme.md) | [Sommaire](./README.md) | [Suivant : Opérateurs ➡️](./03-operateurs.md)
