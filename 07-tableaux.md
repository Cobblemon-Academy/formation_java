# Chapitre 07 — Les tableaux

[⬅️ Précédent](./06-boucles.md) | [Sommaire](./README.md) | [Suivant ➡️](./08-methodes.md)

---

## 🎯 Objectifs

- Stocker **plusieurs valeurs** dans une seule variable.
- Créer, remplir et parcourir un **tableau**.
- Comprendre les **indices** (numéros de cases).
- Découvrir la boucle `for-each` et les tableaux à 2 dimensions.

---

## 1. Le problème

Imagine que tu veuilles stocker les notes de 5 élèves. Avec ce que tu connais :

```java
int note1 = 12;
int note2 = 15;
int note3 = 9;
int note4 = 18;
int note5 = 11;
```

Et pour 100 élèves ?! Un **tableau** permet de stocker plusieurs valeurs **du même type**
sous un seul nom.

---

## 2. Créer un tableau

### Méthode 1 — directement avec les valeurs

```java
int[] notes = {12, 15, 9, 18, 11};
```

- `int[]` → un tableau d'entiers (le `[]` signifie « tableau »).
- `notes` → le nom.
- `{12, 15, 9, 18, 11}` → les 5 valeurs.

### Méthode 2 — créer un tableau vide d'une certaine taille

```java
int[] notes = new int[5];   // 5 cases, remplies de 0 par défaut
```

- `new int[5]` crée un tableau de **5 cases**.
- Par défaut : `0` pour les nombres, `false` pour les booléens, `null` pour les objets.

---

## 3. Les indices (numéros de cases)

Chaque case a un **numéro**, appelé **indice**. ⚠️ **On commence à compter à 0 !**

```
Tableau :   [ 12 ][ 15 ][ 9 ][ 18 ][ 11 ]
Indices :     0     1     2    3     4
```

```java
int[] notes = {12, 15, 9, 18, 11};

System.out.println(notes[0]);   // 12  (première case)
System.out.println(notes[1]);   // 15
System.out.println(notes[4]);   // 11  (dernière case)
```

> 🧠 Pour un tableau de **5** cases, les indices vont de **0 à 4**.
> La dernière case est à l'indice `taille - 1`.

### Modifier une case

```java
notes[2] = 20;   // la 3e case (indice 2) passe de 9 à 20
```

### La taille avec `.length`

```java
int[] notes = {12, 15, 9, 18, 11};
System.out.println(notes.length);   // 5
```

> 💡 `.length` (sans parenthèses) donne le nombre de cases. Très utile pour les boucles.

---

## 4. ⚠️ L'erreur la plus fréquente : dépasser le tableau

```java
int[] notes = {12, 15, 9};   // indices valides : 0, 1, 2

System.out.println(notes[3]);   // ❌ ArrayIndexOutOfBoundsException
```

Si tu accèdes à une case qui n'existe pas, Java **plante** avec l'erreur
`ArrayIndexOutOfBoundsException` (« indice hors limites »).

> 🧠 **Réflexe :** pour un tableau de taille `n`, les indices valides vont de `0` à `n-1`.

---

## 5. Parcourir un tableau avec une boucle `for`

C'est l'usage roi des tableaux :

```java
int[] notes = {12, 15, 9, 18, 11};

for (int i = 0; i < notes.length; i++) {
    System.out.println("Note " + i + " : " + notes[i]);
}
```

- On part de `i = 0`.
- On continue tant que `i < notes.length` (donc jusqu'à `length - 1`).
- À chaque tour, `notes[i]` accède à la case courante.

> 🧠 C'est **exactement** pour ça qu'on commence à 0 et qu'on utilise `< length` :
> ça colle parfaitement aux indices du tableau.

---

## 6. La boucle `for-each` (plus simple pour lire)

Quand tu veux juste **lire** chaque élément (sans avoir besoin de l'indice), le
`for-each` est plus court :

```java
int[] notes = {12, 15, 9, 18, 11};

for (int note : notes) {
    System.out.println(note);
}
```

Lecture : *« pour chaque `note` dans `notes` »*.

| Boucle | Quand l'utiliser |
|--------|------------------|
| `for` classique | tu as besoin de l'**indice** (ou de modifier le tableau) |
| `for-each` | tu veux juste **lire** chaque valeur |

> ⚠️ Le `for-each` ne permet **pas** de modifier les cases du tableau, seulement de les lire.

---

## 7. Exemples classiques

### Calculer la somme et la moyenne

```java
int[] notes = {12, 15, 9, 18, 11};
int somme = 0;

for (int note : notes) {
    somme += note;
}

double moyenne = (double) somme / notes.length;
System.out.println("Somme : " + somme);        // 65
System.out.println("Moyenne : " + moyenne);    // 13.0
```

### Trouver le maximum

```java
int[] notes = {12, 15, 9, 18, 11};
int max = notes[0];   // on suppose que la 1re est la plus grande

for (int i = 1; i < notes.length; i++) {
    if (notes[i] > max) {
        max = notes[i];
    }
}
System.out.println("Max : " + max);   // 18
```

---

## 8. Les tableaux de `String` (et autres types)

Un tableau peut contenir n'importe quel type :

```java
String[] jours = {"Lundi", "Mardi", "Mercredi", "Jeudi", "Vendredi"};

for (String jour : jours) {
    System.out.println(jour);
}
```

---

## 9. Les tableaux à 2 dimensions (notion)

Un tableau peut avoir des **lignes** et des **colonnes** (comme une grille / un tableur) :

```java
int[][] grille = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

System.out.println(grille[0][0]);   // 1  (ligne 0, colonne 0)
System.out.println(grille[1][2]);   // 6  (ligne 1, colonne 2)
```

Pour le parcourir, on imbrique deux boucles :

```java
for (int ligne = 0; ligne < grille.length; ligne++) {
    for (int col = 0; col < grille[ligne].length; col++) {
        System.out.print(grille[ligne][col] + " ");
    }
    System.out.println();
}
```

> 💡 Les tableaux 2D servent pour les grilles, plateaux de jeu (morpion, échecs), images…
> Ne t'inquiète pas si c'est encore flou : on commence par bien maîtriser les tableaux 1D.

---

## 📝 Exercices

### Exercice 1
Crée un tableau contenant `{4, 8, 15, 16, 23, 42}` et affiche chaque élément avec son
indice, sous la forme `Case 0 : 4`.

### Exercice 2
Calcule et affiche la **somme** et la **moyenne** des éléments du tableau de l'exercice 1.

### Exercice 3
Trouve et affiche la valeur **minimale** d'un tableau `{7, 3, 9, 1, 5}`.

### Exercice 4
Demande à l'utilisateur de saisir **5 nombres** (avec un `Scanner` dans une boucle),
stocke-les dans un tableau, puis affiche-les **dans l'ordre inverse**.

### Exercice 5
Compte combien de nombres **pairs** se trouvent dans le tableau
`{2, 7, 10, 5, 8, 3, 4}`.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
int[] t = {4, 8, 15, 16, 23, 42};
for (int i = 0; i < t.length; i++) {
    System.out.println("Case " + i + " : " + t[i]);
}
```

**Exercice 2 :**
```java
int[] t = {4, 8, 15, 16, 23, 42};
int somme = 0;
for (int v : t) {
    somme += v;
}
double moyenne = (double) somme / t.length;
System.out.println("Somme : " + somme);
System.out.println("Moyenne : " + moyenne);
```

**Exercice 3 :**
```java
int[] t = {7, 3, 9, 1, 5};
int min = t[0];
for (int i = 1; i < t.length; i++) {
    if (t[i] < min) {
        min = t[i];
    }
}
System.out.println("Min : " + min);   // 1
```

**Exercice 4 :**
```java
Scanner sc = new Scanner(System.in);
int[] nombres = new int[5];

for (int i = 0; i < nombres.length; i++) {
    System.out.print("Nombre " + (i + 1) + " : ");
    nombres[i] = sc.nextInt();
}

System.out.println("Dans l'ordre inverse :");
for (int i = nombres.length - 1; i >= 0; i--) {
    System.out.println(nombres[i]);
}
```

**Exercice 5 :**
```java
int[] t = {2, 7, 10, 5, 8, 3, 4};
int compteurPairs = 0;
for (int v : t) {
    if (v % 2 == 0) {
        compteurPairs++;
    }
}
System.out.println("Nombre de pairs : " + compteurPairs);   // 4
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Un **tableau** stocke plusieurs valeurs du **même type** sous un seul nom.
- Les **indices commencent à 0** ; la dernière case est à `length - 1`.
- `.length` donne le nombre de cases.
- Dépasser les limites → `ArrayIndexOutOfBoundsException`.
- `for` classique = avec l'indice ; `for-each` = lecture simple.
- Les tableaux 2D représentent des grilles (lignes × colonnes).

---

[⬅️ Précédent](./06-boucles.md) | [Sommaire](./README.md) | [Suivant : Les méthodes ➡️](./08-methodes.md)
