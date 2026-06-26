# Chapitre 09 — Les chaînes de caractères (String)

[⬅️ Précédent](./08-methodes.md) | [Sommaire](./README.md) | [Suivant ➡️](./10-poo-bases.md)

---

## 🎯 Objectifs

- Manipuler le **texte** avec la classe `String`.
- Connaître les méthodes essentielles (`length`, `substring`, `toUpperCase`…).
- **Comparer** des chaînes correctement.
- Comprendre pourquoi les `String` sont **immuables**.

---

## 1. Rappel : créer une String

```java
String message = "Bonjour le monde";
```

Une `String` est une suite de caractères. Contrairement aux types primitifs (`int`,
`double`…), `String` est un **objet**, ce qui lui donne plein de **méthodes** utiles.

> 🧠 On appelle une méthode sur une String avec un **point** : `message.length()`.

---

## 2. La longueur : `length()`

```java
String mot = "Java";
System.out.println(mot.length());   // 4
```

> ⚠️ Attention : pour une `String`, c'est `length()` **avec parenthèses** (c'est une
> méthode). Pour un **tableau**, c'est `length` **sans** parenthèses. Piège classique !

---

## 3. Accéder à un caractère : `charAt()`

Comme pour les tableaux, les indices commencent à **0** :

```java
String mot = "Java";
//            J(0) a(1) v(2) a(3)

System.out.println(mot.charAt(0));   // J
System.out.println(mot.charAt(3));   // a
```

Parcourir une chaîne caractère par caractère :

```java
String mot = "Java";
for (int i = 0; i < mot.length(); i++) {
    System.out.println(mot.charAt(i));
}
```

---

## 4. Les méthodes essentielles

| Méthode | Effet | Exemple (`s = "Bonjour"`) | Résultat |
|---------|-------|---------------------------|----------|
| `length()` | longueur | `s.length()` | `7` |
| `charAt(i)` | caractère à l'indice i | `s.charAt(0)` | `'B'` |
| `toUpperCase()` | tout en majuscules | `s.toUpperCase()` | `"BONJOUR"` |
| `toLowerCase()` | tout en minuscules | `s.toLowerCase()` | `"bonjour"` |
| `substring(i)` | de l'indice i à la fin | `s.substring(3)` | `"jour"` |
| `substring(i, j)` | de i (inclus) à j (exclu) | `s.substring(0, 3)` | `"Bon"` |
| `indexOf("x")` | position de "x" (-1 si absent) | `s.indexOf("j")` | `3` |
| `contains("x")` | contient "x" ? | `s.contains("jour")` | `true` |
| `replace(a, b)` | remplace a par b | `s.replace("o", "0")` | `"B0nj0ur"` |
| `trim()` | enlève les espaces aux bords | `" hi ".trim()` | `"hi"` |
| `startsWith("x")` | commence par "x" ? | `s.startsWith("Bon")` | `true` |
| `endsWith("x")` | finit par "x" ? | `s.endsWith("our")` | `true` |
| `isEmpty()` | est vide ? | `"".isEmpty()` | `true` |

```java
String s = "  Bonjour  ";
System.out.println(s.trim());            // "Bonjour"
System.out.println(s.trim().toUpperCase()); // "BONJOUR" (on enchaîne !)
```

> 💡 On peut **enchaîner** les méthodes : `s.trim().toUpperCase()`.

---

## 5. Comparer des chaînes : ⚠️ pas avec `==` !

C'est un point **crucial** et source de nombreux bugs.

```java
String a = "oui";
String b = "oui";

System.out.println(a == b);          // peut être true... ou pas (NE PAS UTILISER)
System.out.println(a.equals(b));     // ✅ true (LA bonne méthode)
```

**Pourquoi ?** `==` compare si ce sont **les mêmes objets en mémoire**, pas leur
**contenu**. Pour comparer le **contenu** (ce qui nous intéresse 99% du temps), on
utilise `.equals()`.

```java
Scanner sc = new Scanner(System.in);
String reponse = sc.nextLine();

if (reponse.equals("oui")) {              // ✅ correct
    System.out.println("D'accord !");
}
```

### Ignorer la casse : `equalsIgnoreCase()`

```java
String r = "OUI";
System.out.println(r.equalsIgnoreCase("oui"));   // true
```

> 🧠 **Règle d'or :** pour comparer du texte, utilise **toujours** `.equals()` (ou
> `.equalsIgnoreCase()`), **jamais** `==`.

---

## 6. Les chaînes sont **immuables**

Une `String` ne peut **pas** être modifiée après sa création. Les méthodes comme
`toUpperCase()` ne changent pas la chaîne d'origine : elles en **renvoient une nouvelle**.

```java
String s = "bonjour";
s.toUpperCase();              // crée "BONJOUR" mais ne la garde pas
System.out.println(s);        // bonjour  (inchangé !)

s = s.toUpperCase();          // ✅ il faut RÉAFFECTER
System.out.println(s);        // BONJOUR
```

> 🧠 **Piège fréquent :** `s.toUpperCase();` toute seule ne sert à rien. Il faut
> récupérer le résultat : `s = s.toUpperCase();`.

---

## 7. Concaténer et formater

### Avec `+` (vu au chapitre 03)

```java
String prenom = "Marie";
int age = 30;
String phrase = prenom + " a " + age + " ans.";
```

### Avec `String.format()` (comme printf, mais renvoie une String)

```java
double prix = 19.5;
String texte = String.format("Prix : %.2f €", prix);
System.out.println(texte);   // Prix : 19,50 €
```

### Les *text blocks* (Java 15+) — texte sur plusieurs lignes

```java
String html = """
        <html>
            <body>Bonjour</body>
        </html>
        """;
```

Très pratique pour du texte multi-lignes, sans avoir à coller des `\n`.

---

## 8. Convertir entre String et nombres

### De String vers nombre

```java
String texte = "42";
int n = Integer.parseInt(texte);        // 42 (en int)
double d = Double.parseDouble("3.14");  // 3.14 (en double)
```

> ⚠️ Si la chaîne n'est pas un nombre valide (`"abc"`), Java plante avec
> `NumberFormatException`. On verra comment gérer ça au chapitre 12 (exceptions).

### De nombre vers String

```java
int n = 42;
String s = String.valueOf(n);   // "42"
String s2 = "" + n;             // "42" (astuce : concaténer avec "")
```

---

## 📝 Exercices

### Exercice 1
Demande un mot à l'utilisateur et affiche :
- sa longueur,
- le mot en majuscules,
- sa première et sa dernière lettre.

### Exercice 2
Écris une méthode `compterVoyelles(String mot)` qui renvoie le nombre de voyelles
(a, e, i, o, u) d'un mot. (Indice : parcours les caractères et compare-les.)

### Exercice 3
Demande un mot et vérifie si c'est un **palindrome** (il se lit pareil à l'envers,
comme « radar » ou « kayak »).

### Exercice 4
Demande à l'utilisateur de répondre `"oui"` ou `"non"` à une question, et accepte la
réponse quelle que soit la casse (`"Oui"`, `"OUI"`, `"oui"`…).

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
Scanner sc = new Scanner(System.in);
System.out.print("Un mot : ");
String mot = sc.nextLine();

System.out.println("Longueur : " + mot.length());
System.out.println("Majuscules : " + mot.toUpperCase());
System.out.println("Première lettre : " + mot.charAt(0));
System.out.println("Dernière lettre : " + mot.charAt(mot.length() - 1));
```

**Exercice 2 :**
```java
static int compterVoyelles(String mot) {
    int compte = 0;
    String voyelles = "aeiouAEIOU";
    for (int i = 0; i < mot.length(); i++) {
        char c = mot.charAt(i);
        if (voyelles.indexOf(c) != -1) {   // si c est une voyelle
            compte++;
        }
    }
    return compte;
}
```

**Exercice 3 :**
```java
Scanner sc = new Scanner(System.in);
System.out.print("Un mot : ");
String mot = sc.nextLine();

String inverse = "";
for (int i = mot.length() - 1; i >= 0; i--) {
    inverse += mot.charAt(i);
}

if (mot.equalsIgnoreCase(inverse)) {
    System.out.println("C'est un palindrome !");
} else {
    System.out.println("Ce n'est pas un palindrome.");
}
```

**Exercice 4 :**
```java
Scanner sc = new Scanner(System.in);
System.out.print("Veux-tu continuer ? (oui/non) ");
String rep = sc.nextLine();

if (rep.equalsIgnoreCase("oui")) {
    System.out.println("On continue !");
} else if (rep.equalsIgnoreCase("non")) {
    System.out.println("On arrête.");
} else {
    System.out.println("Réponse non comprise.");
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- `String` est un **objet** avec de nombreuses **méthodes** (`length()`, `substring()`…).
- Les indices commencent à **0** ; `charAt(i)` accède à un caractère.
- **Compare avec `.equals()`**, jamais `==`.
- Les `String` sont **immuables** : les méthodes renvoient une **nouvelle** chaîne.
- `Integer.parseInt()` / `Double.parseDouble()` convertissent du texte en nombre.

---

[⬅️ Précédent](./08-methodes.md) | [Sommaire](./README.md) | [Suivant : POO — les bases ➡️](./10-poo-bases.md)
