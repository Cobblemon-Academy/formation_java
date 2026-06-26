# Chapitre 06 — Les boucles

[⬅️ Précédent](./05-conditions.md) | [Sommaire](./README.md) | [Suivant ➡️](./07-tableaux.md)

---

## 🎯 Objectifs

- Répéter des actions automatiquement.
- Maîtriser `while`, `for` et `do-while`.
- Contrôler une boucle avec `break` et `continue`.
- Éviter les **boucles infinies**.

---

## 1. Pourquoi des boucles ?

Imagine que tu veuilles afficher les nombres de 1 à 5. Sans boucle :

```java
System.out.println(1);
System.out.println(2);
System.out.println(3);
System.out.println(4);
System.out.println(5);
```

Et de 1 à 1000 ?! 😱 Les **boucles** servent à **répéter** une action sans tout réécrire.

---

## 2. La boucle `while` (« tant que »)

Répète un bloc **tant que** la condition est vraie.

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;            // ⚠️ ESSENTIEL : faire avancer i
}
```

Affiche : `1 2 3 4 5`.

### Comment ça marche, étape par étape

1. Java vérifie la condition `i <= 5`.
2. Si **vraie**, il exécute le bloc.
3. Il revient à l'étape 1.
4. Si **fausse**, il sort de la boucle.

### ⚠️ La boucle infinie

Si tu oublies de faire évoluer la variable, la boucle ne s'arrête **jamais** :

```java
int i = 1;
while (i <= 5) {
    System.out.println(i);
    // OUPS, on a oublié i++ → boucle infinie !
}
```

> 🧠 **Si ton programme tourne sans fin**, fais `Ctrl + C` dans le terminal pour
> l'arrêter, puis vérifie que ta variable de boucle évolue bien.

---

## 3. La boucle `for` (la plus courante)

Le `for` regroupe **3 éléments en une seule ligne** : c'est le format idéal quand on
sait combien de fois répéter.

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

Décomposons l'en-tête `for (initialisation; condition; mise à jour)` :

| Partie | Code | Rôle | Quand ? |
|--------|------|------|---------|
| Initialisation | `int i = 1` | point de départ | **une fois** au début |
| Condition | `i <= 5` | continuer tant que vraie | avant **chaque** tour |
| Mise à jour | `i++` | faire avancer | après **chaque** tour |

### Exemples de variations

```java
// Compter de 0 à 9
for (int i = 0; i < 10; i++) { ... }

// Compter à rebours de 10 à 1
for (int i = 10; i >= 1; i--) { ... }

// Avancer de 2 en 2 : 0, 2, 4, 6, 8
for (int i = 0; i < 10; i += 2) { ... }
```

> 💡 En programmation, on commence **très souvent** à compter à partir de **0**.
> Tu comprendras pourquoi au chapitre sur les tableaux.

---

## 4. La boucle `do-while` (« au moins une fois »)

Comme `while`, mais la condition est testée **à la fin**. Le bloc s'exécute donc
**au moins une fois**, même si la condition est fausse dès le départ.

```java
int n;
Scanner sc = new Scanner(System.in);

do {
    System.out.print("Entre un nombre positif : ");
    n = sc.nextInt();
} while (n <= 0);   // recommence tant que ce n'est pas positif

System.out.println("Merci, tu as entré : " + n);
```

> 💡 `do-while` est parfait pour **valider une saisie** : on demande, et on
> redemande tant que la réponse n'est pas correcte.

---

## 5. `break` : sortir d'une boucle

`break` **arrête** immédiatement la boucle.

```java
for (int i = 1; i <= 100; i++) {
    if (i == 7) {
        break;        // on sort dès qu'on atteint 7
    }
    System.out.println(i);
}
// Affiche 1 2 3 4 5 6
```

---

## 6. `continue` : passer au tour suivant

`continue` **saute** le reste du tour actuel et passe directement à l'itération suivante.

```java
for (int i = 1; i <= 10; i++) {
    if (i % 2 != 0) {
        continue;     // si impair, on saute l'affichage
    }
    System.out.println(i);
}
// Affiche 2 4 6 8 10 (les nombres pairs)
```

---

## 7. Boucles imbriquées

On peut mettre une boucle dans une autre. Exemple, une table de multiplication :

```java
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        System.out.print(i * j + "\t");
    }
    System.out.println();   // retour à la ligne après chaque rangée
}
```

Affiche :
```
1   2   3
2   4   6
3   6   9
```

> 🧠 La boucle **intérieure** fait un tour complet pour **chaque** tour de la boucle
> extérieure. Ici : 3 × 3 = 9 affichages.

---

## 8. Quelle boucle choisir ?

| Situation | Boucle conseillée |
|-----------|-------------------|
| Je sais combien de fois répéter | `for` |
| Je répète tant qu'une condition est vraie | `while` |
| Je veux exécuter **au moins une fois** | `do-while` |

> 💡 N'importe quelle boucle peut s'écrire avec n'importe quelle autre. Choisis la
> plus **lisible** pour ton cas.

---

## 📝 Exercices

### Exercice 1
Affiche tous les nombres **pairs** de 0 à 20 avec une boucle `for`.

### Exercice 2
Demande un nombre `n` et affiche la **somme** de tous les entiers de 1 à `n`.
(Exemple : pour `n = 5`, la somme est `1+2+3+4+5 = 15`.)

### Exercice 3
Affiche la **table de multiplication** d'un nombre saisi par l'utilisateur (de 1 à 10).
Exemple pour 7 :
```
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

### Exercice 4
Demande à l'utilisateur un mot de passe en boucle **jusqu'à** ce qu'il tape `"java"`.
Utilise un `do-while` (et `.equals()` pour comparer le texte).

### Exercice 5 (un peu plus dur)
Affiche les nombres de 1 à 30, mais :
- pour les multiples de 3, affiche `"Fizz"` à la place,
- pour les multiples de 5, affiche `"Buzz"`,
- pour les multiples de 3 **et** 5, affiche `"FizzBuzz"`.
(C'est le célèbre exercice **FizzBuzz** !)

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
for (int i = 0; i <= 20; i += 2) {
    System.out.println(i);
}
```

**Exercice 2 :**
```java
int n = sc.nextInt();
int somme = 0;
for (int i = 1; i <= n; i++) {
    somme += i;
}
System.out.println("Somme = " + somme);
```

**Exercice 3 :**
```java
int nb = sc.nextInt();
for (int i = 1; i <= 10; i++) {
    System.out.println(nb + " x " + i + " = " + (nb * i));
}
```

**Exercice 4 :**
```java
Scanner sc = new Scanner(System.in);
String motDePasse;
do {
    System.out.print("Mot de passe : ");
    motDePasse = sc.nextLine();
} while (!motDePasse.equals("java"));
System.out.println("Accès autorisé !");
```

**Exercice 5 (FizzBuzz) :**
```java
for (int i = 1; i <= 30; i++) {
    if (i % 3 == 0 && i % 5 == 0) {
        System.out.println("FizzBuzz");
    } else if (i % 3 == 0) {
        System.out.println("Fizz");
    } else if (i % 5 == 0) {
        System.out.println("Buzz");
    } else {
        System.out.println(i);
    }
}
```
> ⚠️ On teste le cas « 3 ET 5 » **en premier**, sinon il ne serait jamais atteint.

</details>

---

## 🧠 Ce qu'il faut retenir

- Les boucles **répètent** du code automatiquement.
- `while` : tant que la condition est vraie (testée **avant**).
- `for` : idéal quand on connaît le nombre de répétitions (`init; condition; maj`).
- `do-while` : s'exécute **au moins une fois** (condition testée **après**).
- `break` sort de la boucle, `continue` passe au tour suivant.
- **Fais toujours évoluer ta variable** pour éviter une boucle infinie.

---

[⬅️ Précédent](./05-conditions.md) | [Sommaire](./README.md) | [Suivant : Les tableaux ➡️](./07-tableaux.md)
