# Chapitre 13 — Les collections

[⬅️ Précédent](./12-exceptions.md) | [Sommaire](./README.md) | [Suivant ➡️](./14-projet-final.md)

---

## 🎯 Objectifs

- Comprendre les limites des tableaux et la solution : les **collections**.
- Maîtriser `ArrayList` (liste dynamique).
- Maîtriser `HashMap` (dictionnaire clé → valeur).
- Comprendre les **generics** (`<...>`).
- Découvrir `Set` et parcourir les collections.

---

## 1. Le problème des tableaux

Les tableaux ont une **taille fixe** : une fois créé `new int[5]`, tu ne peux pas
ajouter une 6e valeur. Or, souvent, on ne sait pas à l'avance combien d'éléments on aura.

Les **collections** sont des structures de données **dynamiques** : elles grandissent et
rétrécissent toutes seules. Elles vivent dans le paquet `java.util`.

---

## 2. `ArrayList` : la liste dynamique

C'est la collection la plus utilisée. Comme un tableau, mais **redimensionnable**.

```java
import java.util.ArrayList;

ArrayList<String> fruits = new ArrayList<>();

fruits.add("pomme");        // ajouter
fruits.add("banane");
fruits.add("cerise");

System.out.println(fruits);          // [pomme, banane, cerise]
System.out.println(fruits.size());   // 3
System.out.println(fruits.get(0));   // pomme
```

### Le `<String>` : les generics

`ArrayList<String>` signifie « une liste **de String** ». Ce `<...>` s'appelle un
**generic** : il précise le **type** des éléments contenus.

```java
ArrayList<Integer> nombres = new ArrayList<>();   // liste d'entiers
ArrayList<Double> prix = new ArrayList<>();        // liste de décimaux
```

> ⚠️ Pour les nombres, on utilise les versions « objets » : `Integer` (pas `int`),
> `Double` (pas `double`). Les collections ne peuvent contenir que des objets.
> Heureusement, Java convertit automatiquement (`list.add(5)` fonctionne).

---

## 3. Les méthodes essentielles d'`ArrayList`

| Méthode | Effet |
|---------|-------|
| `add(x)` | ajoute `x` à la fin |
| `add(i, x)` | insère `x` à l'indice `i` |
| `get(i)` | renvoie l'élément à l'indice `i` |
| `set(i, x)` | remplace l'élément à l'indice `i` |
| `remove(i)` | supprime l'élément à l'indice `i` |
| `remove(objet)` | supprime la première occurrence de l'objet |
| `size()` | nombre d'éléments |
| `contains(x)` | `true` si `x` est présent |
| `indexOf(x)` | indice de `x` (ou -1) |
| `isEmpty()` | `true` si vide |
| `clear()` | vide la liste |

```java
ArrayList<String> liste = new ArrayList<>();
liste.add("a");
liste.add("b");
liste.add("c");

liste.set(1, "B");          // [a, B, c]
liste.remove(0);            // [B, c]
System.out.println(liste.contains("c"));   // true
System.out.println(liste.size());          // 2
```

---

## 4. Parcourir une `ArrayList`

### Avec for-each (le plus simple)

```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("pomme");
fruits.add("banane");

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

### Avec une boucle for classique (si tu as besoin de l'indice)

```java
for (int i = 0; i < fruits.size(); i++) {
    System.out.println(i + " : " + fruits.get(i));
}
```

> ⚠️ Pour une liste, c'est `size()` (méthode). Pour un tableau, `length` (champ). Et
> pour une String, `length()`. Trois orthographes — fais attention !

---

## 5. `HashMap` : associer des clés à des valeurs

Une `HashMap` stocke des paires **clé → valeur**, comme un dictionnaire :
chaque mot (clé) a une définition (valeur).

```java
import java.util.HashMap;

HashMap<String, Integer> ages = new HashMap<>();

ages.put("Alice", 30);      // clé "Alice" → valeur 30
ages.put("Bob", 25);
ages.put("Charlie", 35);

System.out.println(ages.get("Alice"));   // 30
```

- `HashMap<String, Integer>` : clés de type `String`, valeurs de type `Integer`.
- `put(cle, valeur)` : ajoute ou met à jour.
- `get(cle)` : récupère la valeur associée.

### Méthodes utiles de `HashMap`

| Méthode | Effet |
|---------|-------|
| `put(k, v)` | ajoute/modifie |
| `get(k)` | renvoie la valeur (ou `null` si absente) |
| `getOrDefault(k, defaut)` | valeur, ou une valeur par défaut si absente |
| `containsKey(k)` | la clé existe-t-elle ? |
| `remove(k)` | supprime la paire |
| `size()` | nombre de paires |
| `keySet()` | l'ensemble des clés |
| `values()` | l'ensemble des valeurs |

### Parcourir une HashMap

```java
for (String nom : ages.keySet()) {
    System.out.println(nom + " a " + ages.get(nom) + " ans");
}
```

> 💡 `HashMap` est idéale pour : compter des occurrences, associer un identifiant à un
> objet, faire un annuaire, un cache, etc. **L'ordre des éléments n'est pas garanti.**

---

## 6. Exemple : compter les occurrences

Un usage très courant de `HashMap` : compter combien de fois apparaît chaque élément.

```java
String[] mots = {"chat", "chien", "chat", "oiseau", "chat", "chien"};
HashMap<String, Integer> compteur = new HashMap<>();

for (String mot : mots) {
    compteur.put(mot, compteur.getOrDefault(mot, 0) + 1);
}

System.out.println(compteur);   // {chat=3, chien=2, oiseau=1}
```

Ligne clé : `getOrDefault(mot, 0)` renvoie le compte actuel (ou 0 si premier vu), et on
ajoute 1.

---

## 7. `Set` : une collection sans doublons

Un `HashSet` est comme une liste, mais **sans doublons** et **sans ordre garanti**.

```java
import java.util.HashSet;

HashSet<String> couleurs = new HashSet<>();
couleurs.add("rouge");
couleurs.add("vert");
couleurs.add("rouge");      // ignoré : déjà présent

System.out.println(couleurs.size());   // 2
System.out.println(couleurs.contains("vert"));   // true
```

> 💡 Utilise un `Set` quand tu veux des éléments **uniques** (par ex. enlever les
> doublons d'une liste).

---

## 8. Tableau récapitulatif : quelle collection choisir ?

| Besoin | Collection |
|--------|-----------|
| Une liste ordonnée, taille variable | `ArrayList` |
| Associer des clés à des valeurs | `HashMap` |
| Des éléments uniques, sans doublons | `HashSet` |
| Une taille **fixe**, performance brute | tableau `[]` |

---

## 9. `List`, `Map`, `Set` : la bonne pratique

En pratique, on déclare souvent avec l'**interface** (`List`, `Map`, `Set`) plutôt
qu'avec la classe concrète. C'est plus souple :

```java
import java.util.List;
import java.util.ArrayList;
import java.util.Map;
import java.util.HashMap;

List<String> liste = new ArrayList<>();
Map<String, Integer> map = new HashMap<>();
```

> 💡 Pour débuter, `ArrayList`/`HashMap` directement fonctionne très bien. Mais tu
> verras beaucoup `List<...> x = new ArrayList<>();` dans le code professionnel.

---

## 📝 Exercices

### Exercice 1
Crée une `ArrayList<String>` de courses. Ajoute 4 articles, supprime le 2e, affiche la
liste et son nombre d'éléments.

### Exercice 2
Demande à l'utilisateur de saisir des nombres un par un (jusqu'à ce qu'il tape `0`),
stocke-les dans une `ArrayList<Integer>`, puis affiche leur somme et leur moyenne.

### Exercice 3
Crée une `HashMap<String, Double>` représentant un menu (plat → prix). Ajoute 3 plats,
puis affiche le menu complet ligne par ligne.

### Exercice 4
À partir d'une phrase saisie par l'utilisateur, compte combien de fois chaque **mot**
apparaît (indice : `phrase.split(" ")` découpe en mots, et une `HashMap`).

### Exercice 5
À partir d'une `ArrayList` contenant des doublons, crée un `HashSet` pour obtenir la
liste des valeurs **uniques**.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
ArrayList<String> courses = new ArrayList<>();
courses.add("pain");
courses.add("lait");
courses.add("œufs");
courses.add("beurre");

courses.remove(1);   // enlève "lait"
System.out.println(courses);          // [pain, œufs, beurre]
System.out.println(courses.size());   // 3
```

**Exercice 2 :**
```java
Scanner sc = new Scanner(System.in);
ArrayList<Integer> nombres = new ArrayList<>();
int n;
do {
    System.out.print("Un nombre (0 pour finir) : ");
    n = sc.nextInt();
    if (n != 0) {
        nombres.add(n);
    }
} while (n != 0);

int somme = 0;
for (int v : nombres) {
    somme += v;
}
System.out.println("Somme : " + somme);
if (!nombres.isEmpty()) {
    System.out.println("Moyenne : " + (double) somme / nombres.size());
}
```

**Exercice 3 :**
```java
HashMap<String, Double> menu = new HashMap<>();
menu.put("Pizza", 12.50);
menu.put("Salade", 8.00);
menu.put("Dessert", 5.50);

for (String plat : menu.keySet()) {
    System.out.println(plat + " : " + menu.get(plat) + " €");
}
```

**Exercice 4 :**
```java
Scanner sc = new Scanner(System.in);
System.out.print("Une phrase : ");
String phrase = sc.nextLine();
String[] mots = phrase.split(" ");

HashMap<String, Integer> compteur = new HashMap<>();
for (String mot : mots) {
    compteur.put(mot, compteur.getOrDefault(mot, 0) + 1);
}
System.out.println(compteur);
```

**Exercice 5 :**
```java
ArrayList<String> avecDoublons = new ArrayList<>();
avecDoublons.add("a");
avecDoublons.add("b");
avecDoublons.add("a");
avecDoublons.add("c");
avecDoublons.add("b");

HashSet<String> uniques = new HashSet<>(avecDoublons);
System.out.println(uniques);   // [a, b, c] (ordre non garanti)
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Les **collections** sont des structures **dynamiques** (taille variable), dans `java.util`.
- `ArrayList<T>` : liste ordonnée et redimensionnable (`add`, `get`, `size`…).
- `HashMap<K, V>` : associe des **clés** à des **valeurs** (`put`, `get`, `getOrDefault`).
- `HashSet<T>` : éléments **uniques**, sans doublons.
- Les **generics** `<...>` précisent le type des éléments ; utilise `Integer`/`Double` (pas `int`/`double`).

---

[⬅️ Précédent](./12-exceptions.md) | [Sommaire](./README.md) | [Suivant : Projet final ➡️](./14-projet-final.md)
