# Chapitre 03 — Les opérateurs

[⬅️ Précédent](./02-variables-types.md) | [Sommaire](./README.md) | [Suivant ➡️](./04-entrees-sorties.md)

---

## 🎯 Objectifs

- Effectuer des **calculs** (arithmétique).
- **Comparer** des valeurs.
- Combiner des conditions avec la **logique**.
- Utiliser les **raccourcis** (`+=`, `++`…).
- Concaténer du texte avec `+`.

---

## 1. Les opérateurs arithmétiques

| Opérateur | Nom | Exemple | Résultat |
|-----------|-----|---------|----------|
| `+` | addition | `5 + 3` | `8` |
| `-` | soustraction | `5 - 3` | `2` |
| `*` | multiplication | `5 * 3` | `15` |
| `/` | division | `6 / 3` | `2` |
| `%` | modulo (reste) | `7 % 3` | `1` |

```java
int a = 10;
int b = 3;

System.out.println(a + b);  // 13
System.out.println(a - b);  // 7
System.out.println(a * b);  // 30
System.out.println(a / b);  // 3  (division entière !)
System.out.println(a % b);  // 1  (reste de 10 / 3)
```

### Le modulo `%` — très utile !

Le `%` donne le **reste** d'une division. Exemples d'usage :
- Savoir si un nombre est **pair** : `n % 2 == 0`.
- Savoir si un nombre est **divisible** par un autre : `n % 5 == 0`.

```java
System.out.println(8 % 2);   // 0 → 8 est pair
System.out.println(7 % 2);   // 1 → 7 est impair
System.out.println(15 % 5);  // 0 → 15 est divisible par 5
```

---

## 2. La priorité des opérations

Comme en maths : `*`, `/`, `%` sont prioritaires sur `+` et `-`.
Utilise des **parenthèses** pour forcer l'ordre.

```java
System.out.println(2 + 3 * 4);     // 14  (3*4 d'abord)
System.out.println((2 + 3) * 4);   // 20  (parenthèses d'abord)
```

> 💡 En cas de doute, **mets des parenthèses** : ça rend le code clair.

---

## 3. Les opérateurs d'affectation raccourcis

Pour modifier une variable à partir d'elle-même, il existe des raccourcis :

| Raccourci | Équivaut à | Exemple |
|-----------|-----------|---------|
| `x += 5` | `x = x + 5` | ajoute 5 |
| `x -= 5` | `x = x - 5` | retire 5 |
| `x *= 2` | `x = x * 2` | double |
| `x /= 2` | `x = x / 2` | divise par 2 |
| `x %= 3` | `x = x % 3` | reste |

```java
int score = 10;
score += 5;   // score vaut maintenant 15
score *= 2;   // score vaut maintenant 30
```

---

## 4. Incrémentation et décrémentation

Ajouter ou retirer **1** est si fréquent qu'il existe un raccourci dédié :

```java
int compteur = 0;
compteur++;   // ajoute 1 → 1
compteur++;   // ajoute 1 → 2
compteur--;   // retire 1 → 1
```

- `compteur++` est identique à `compteur = compteur + 1`.
- `compteur--` est identique à `compteur = compteur - 1`.

> 🧠 Tu verras énormément `i++` dans les **boucles** (chapitre 06).

---

## 5. Les opérateurs de comparaison

Ils comparent deux valeurs et renvoient un **booléen** (`true` ou `false`).

| Opérateur | Signification | Exemple | Résultat |
|-----------|---------------|---------|----------|
| `==` | égal à | `5 == 5` | `true` |
| `!=` | différent de | `5 != 3` | `true` |
| `>` | supérieur à | `5 > 3` | `true` |
| `<` | inférieur à | `5 < 3` | `false` |
| `>=` | supérieur ou égal | `5 >= 5` | `true` |
| `<=` | inférieur ou égal | `3 <= 5` | `true` |

```java
int age = 20;
boolean majeur = age >= 18;
System.out.println(majeur);   // true
```

> ⚠️ **Piège majeur :** `=` (affectation) ≠ `==` (comparaison).
> - `x = 5` met 5 dans x.
> - `x == 5` **teste** si x vaut 5.

---

## 6. Les opérateurs logiques

Ils combinent plusieurs conditions booléennes.

| Opérateur | Nom | Vrai si… |
|-----------|-----|----------|
| `&&` | ET | **les deux** conditions sont vraies |
| `\|\|` | OU | **au moins une** condition est vraie |
| `!` | NON | inverse la condition |

```java
int age = 25;
boolean aLePermis = true;

// ET : il faut les deux
System.out.println(age >= 18 && aLePermis);   // true

// OU : il suffit d'une
System.out.println(age < 18 || aLePermis);     // true

// NON : inverse
System.out.println(!aLePermis);                 // false
```

### Table de vérité (à connaître)

| A | B | `A && B` | `A \|\| B` |
|---|---|----------|-----------|
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

---

## 7. La concaténation de texte avec `+`

Quand `+` est utilisé avec une `String`, il **colle** les morceaux ensemble :

```java
String prenom = "Marie";
int age = 30;

System.out.println("Bonjour " + prenom + " !");          // Bonjour Marie !
System.out.println(prenom + " a " + age + " ans.");      // Marie a 30 ans.
```

> ⚠️ **Attention au mélange nombres / texte :**
> ```java
> System.out.println("Résultat : " + 2 + 3);   // Résultat : 23  (!!)
> System.out.println("Résultat : " + (2 + 3));  // Résultat : 5
> ```
> Sans parenthèses, Java lit de gauche à droite : `"Résultat : " + 2` donne déjà du
> texte, donc `+ 3` colle « 3 » au lieu d'additionner.

---

## 8. Bonus : l'opérateur ternaire

Un raccourci pour choisir entre deux valeurs selon une condition :

```java
int age = 20;
String statut = (age >= 18) ? "majeur" : "mineur";
System.out.println(statut);   // majeur
```

Lecture : *« si age >= 18, alors "majeur", sinon "mineur" »*.
On le reverra avec les conditions (chapitre 05).

---

## 📝 Exercices

### Exercice 1
Calcule et affiche la **moyenne** de trois notes : `12`, `15` et `9`.
Attention à obtenir un résultat **décimal** (et non tronqué).

### Exercice 2
Écris un programme qui dit si le nombre `n = 17` est **pair ou impair**, en affichant
un booléen (`true` = pair).

### Exercice 3
Un cinéma offre un tarif réduit si la personne a **moins de 12 ans** *ou* **plus de
65 ans**. Pour `age = 70`, affiche si elle a droit au tarif réduit (`true`/`false`).

### Exercice 4
Devine le résultat de chaque ligne **avant** d'exécuter :
```java
System.out.println(10 % 3);
System.out.println("Total = " + 5 + 5);
System.out.println("Total = " + (5 + 5));
System.out.println(2 + 3 * 4 - 1);
```

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
int n1 = 12, n2 = 15, n3 = 9;
double moyenne = (n1 + n2 + n3) / 3.0;   // 3.0 (double) pour avoir les décimales
System.out.println("Moyenne : " + moyenne);   // 12.0
```
> Note : on divise par `3.0` (et non `3`) pour forcer une division décimale.

**Exercice 2 :**
```java
int n = 17;
boolean estPair = (n % 2 == 0);
System.out.println("Pair ? " + estPair);   // false
```

**Exercice 3 :**
```java
int age = 70;
boolean tarifReduit = (age < 12) || (age > 65);
System.out.println(tarifReduit);   // true
```

**Exercice 4 :**
```
1            ← reste de 10/3
Total = 55   ← texte + 5 + 5 collés
Total = 10   ← parenthèses : addition d'abord
13           ← 3*4=12, +2=14, -1=13
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Arithmétique : `+ - * / %` ; le modulo `%` donne le **reste**.
- `*`, `/`, `%` sont prioritaires sur `+`, `-` ; utilise des **parenthèses**.
- Comparaisons (`== != > < >= <=`) renvoient un **booléen**.
- Ne confonds **jamais** `=` (affecter) et `==` (comparer).
- Logique : `&&` (ET), `||` (OU), `!` (NON).
- `+` avec une `String` **concatène** ; attention au mélange nombres/texte.

---

[⬅️ Précédent](./02-variables-types.md) | [Sommaire](./README.md) | [Suivant : Entrées et sorties ➡️](./04-entrees-sorties.md)
