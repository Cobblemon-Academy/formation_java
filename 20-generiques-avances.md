# Chapitre 20 — Les génériques avancés

[⬅️ Précédent](./19-optional.md) | [Sommaire](./README.md) | [Suivant ➡️](./21-enums-records.md)

---

## 🎯 Objectifs

- Créer ses **propres classes et méthodes génériques**.
- Comprendre les **bornes** (`extends`) et les **wildcards** (`?`).
- Saisir le principe **PECS** (Producer Extends, Consumer Super).
- Connaître l'**effacement de type** (*type erasure*).

---

## 1. Rappel : pourquoi les génériques ?

Tu les as déjà utilisés : `ArrayList<String>`, `HashMap<String, Integer>`. Le `<...>`
permet d'écrire du code **réutilisable** tout en gardant la **sécurité de type**.

Sans génériques, on perdrait l'information de type :

```java
List liste = new ArrayList();   // ancien style, sans type
liste.add("texte");
String s = (String) liste.get(0);   // cast obligatoire, risqué
```

Avec génériques : pas de cast, erreurs détectées à la **compilation**.

---

## 2. Créer une classe générique

Le `<T>` est un **paramètre de type** (un type « variable »). Convention : `T` (Type),
`E` (Element), `K`/`V` (Key/Value), `R` (Result).

```java
public class Boite<T> {
    private T contenu;

    public void ranger(T objet) {
        this.contenu = objet;
    }

    public T recuperer() {
        return contenu;
    }
}
```

Utilisation : on choisit le type à l'instanciation.

```java
Boite<String> b1 = new Boite<>();
b1.ranger("Bonjour");
String s = b1.recuperer();        // pas de cast !

Boite<Integer> b2 = new Boite<>();
b2.ranger(42);
int n = b2.recuperer();
```

Une classe peut avoir plusieurs paramètres :

```java
public class Paire<K, V> {
    private K cle;
    private V valeur;
    public Paire(K cle, V valeur) { this.cle = cle; this.valeur = valeur; }
    public K getCle() { return cle; }
    public V getValeur() { return valeur; }
}
```

---

## 3. Les méthodes génériques

Une **méthode** peut être générique indépendamment de sa classe. On déclare le type
**avant** le type de retour.

```java
public class Utils {
    // <T> déclare le type, puis on l'utilise
    public static <T> T premier(List<T> liste) {
        return liste.get(0);
    }

    public static <T> void afficherTous(T[] tableau) {
        for (T element : tableau) {
            System.out.println(element);
        }
    }
}

// Le type est déduit automatiquement à l'appel
String s = Utils.premier(List.of("a", "b", "c"));   // "a"
Integer n = Utils.premier(List.of(1, 2, 3));        // 1
```

---

## 4. Les bornes (`extends`)

On peut **restreindre** un type générique : `<T extends Number>` signifie « T doit être
un `Number` (ou un sous-type : `Integer`, `Double`…) ». Cela donne accès aux méthodes de
la borne.

```java
// T est forcément un Number → on peut appeler doubleValue()
public static <T extends Number> double somme(List<T> liste) {
    double total = 0;
    for (T n : liste) {
        total += n.doubleValue();   // disponible car T est un Number
    }
    return total;
}

somme(List.of(1, 2, 3));        // 6.0
somme(List.of(1.5, 2.5));       // 4.0
// somme(List.of("a", "b"));    ❌ String n'est pas un Number
```

On peut combiner plusieurs bornes avec `&` : `<T extends Number & Comparable<T>>`.

---

## 5. Les wildcards (`?`)

Le **joker** `?` représente « un type inconnu ». Utile pour des paramètres flexibles.

### `?` simple — type inconnu

```java
// Accepte une liste de n'importe quel type (en lecture)
public static void afficher(List<?> liste) {
    for (Object o : liste) {
        System.out.println(o);
    }
}
afficher(List.of(1, 2, 3));
afficher(List.of("a", "b"));
```

### `? extends T` — borne supérieure (lecture / *producer*)

« Une liste de T ou de sous-types de T. » Pratique pour **lire** des T.

```java
// Accepte List<Integer>, List<Double>... (tout sous-type de Number)
public static double sommer(List<? extends Number> liste) {
    double total = 0;
    for (Number n : liste) {     // on lit des Number
        total += n.doubleValue();
    }
    return total;
}
```

### `? super T` — borne inférieure (écriture / *consumer*)

« Une liste de T ou de super-types de T. » Pratique pour **ajouter** des T.

```java
// On peut ajouter des Integer dans une List<Integer>, List<Number>, List<Object>
public static void ajouterNombres(List<? super Integer> liste) {
    liste.add(1);
    liste.add(2);
}
```

---

## 6. Le principe PECS

Pour savoir quel wildcard utiliser, retiens **PECS** :

> **Producer Extends, Consumer Super**

- Si le paramètre **produit** des données (tu **lis** dedans) → `? extends T`.
- Si le paramètre **consomme** des données (tu **écris** dedans) → `? super T`.

```java
// La méthode copy de la JDK illustre PECS :
public static <T> void copy(List<? super T> dest,    // consumer → super
                            List<? extends T> src) { // producer → extends
    for (T item : src) {
        dest.add(item);
    }
}
```

---

## 7. L'effacement de type (*type erasure*)

⚠️ Point important : les génériques existent **seulement à la compilation**. À
l'exécution, l'information de type est **effacée** (remplacée par `Object` ou la borne).

Conséquences concrètes :

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true ! (même classe à l'exécution)

// On ne peut PAS faire :
// if (liste instanceof List<String>)   ❌ interdit
// T objet = new T();                    ❌ impossible
// T[] tableau = new T[10];              ❌ impossible
```

> 🧠 L'effacement assure la compatibilité avec l'ancien code Java, mais explique
> certaines limitations des génériques. C'est aussi pourquoi la **réflexion** (chapitre
> 23) ne « voit » pas toujours les types génériques.

---

## 📝 Exercices

1. Crée une classe générique `Pile<T>` (empiler/dépiler) basée sur une `ArrayList`.
2. Écris une méthode générique `<T> T dernier(List<T> liste)` qui renvoie le dernier élément.
3. Écris `double moyenne(List<? extends Number> liste)` en appliquant PECS.

<details>
<summary>Corrigés</summary>

```java
// 1
public class Pile<T> {
    private List<T> elements = new ArrayList<>();
    public void empiler(T e) { elements.add(e); }
    public T depiler() { return elements.remove(elements.size() - 1); }
    public boolean estVide() { return elements.isEmpty(); }
}

// 2
public static <T> T dernier(List<T> liste) {
    return liste.get(liste.size() - 1);
}

// 3
public static double moyenne(List<? extends Number> liste) {
    double total = 0;
    for (Number n : liste) total += n.doubleValue();
    return liste.isEmpty() ? 0 : total / liste.size();
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- `<T>` rend une classe/méthode **réutilisable** tout en gardant la sécurité de type.
- `<T extends X>` **borne** le type et donne accès aux méthodes de `X`.
- Wildcards : `?` (inconnu), `? extends T` (lecture), `? super T` (écriture).
- **PECS** : Producer Extends, Consumer Super.
- L'**effacement de type** supprime les génériques à l'exécution → certaines limitations.

---

[⬅️ Précédent](./19-optional.md) | [Sommaire](./README.md) | [Suivant : Enums & Records ➡️](./21-enums-records.md)
