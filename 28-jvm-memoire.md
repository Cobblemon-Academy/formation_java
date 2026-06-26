# Chapitre 28 — La JVM, la mémoire & le Garbage Collector

[⬅️ Précédent](./27-tests-junit.md) | [Sommaire](./README.md) | [Suivant ➡️](./29-design-patterns.md)

---

## 🎯 Objectifs

- Comprendre comment Java exécute ton code (JVM, bytecode, JIT).
- Distinguer la **pile** (*stack*) et le **tas** (*heap*).
- Comprendre le **Garbage Collector** (ramasse-miettes).
- Éviter les **fuites mémoire** et les `OutOfMemoryError`.

---

## 1. Le voyage du code : de `.java` à l'exécution

```
   Source .java
        │  javac (compilation)
        ▼
   Bytecode .class  ───────────────┐
        │  chargé par la JVM        │  (portable : marche sur toute JVM)
        ▼                           │
   Interpréteur + JIT ──────────────┘
        │  le JIT compile à la volée le code "chaud" en code machine natif
        ▼
   Exécution rapide sur le CPU
```

- **`javac`** transforme le source en **bytecode** (instructions pour la JVM, pas pour le CPU).
- La **JVM** charge le bytecode (*class loading*), le vérifie, puis l'exécute.
- Le **JIT** (*Just-In-Time compiler*) détecte le code souvent exécuté (« chaud ») et le
  compile en **code machine natif** : c'est pourquoi Java, après chauffe, est rapide.

> 🧠 C'est ce modèle qui donne le fameux **« write once, run anywhere »** : le même
> `.class` tourne sur Windows, Linux, Mac, car chacun a sa JVM.

---

## 2. Les deux grandes zones mémoire : Stack & Heap

La JVM organise la mémoire principalement en deux zones :

| | **Stack (pile)** | **Heap (tas)** |
|---|------------------|----------------|
| Contient | variables locales, appels de méthodes, **références** | les **objets** eux-mêmes (`new`) |
| Portée | par **thread** | **partagé** entre threads |
| Durée de vie | le temps de la méthode | jusqu'à ce que plus personne ne référence l'objet |
| Gestion | automatique (empile/dépile) | **Garbage Collector** |
| Vitesse | très rapide | plus lent |

### Exemple concret

```java
public void exemple() {
    int x = 5;                       // x (valeur 5) → sur la STACK
    Personne p = new Personne();     // la référence p → STACK
                                     // l'objet Personne → HEAP
}
```

```
   STACK (méthode exemple)        HEAP
   ┌─────────────┐                ┌──────────────────┐
   │ x = 5       │                │  Personne {      │
   │ p ──────────┼───────────────▶│    nom = ...     │
   └─────────────┘                │  }               │
                                  └──────────────────┘
```

> 🧠 Une variable objet (`p`) **n'est pas** l'objet : c'est une **référence** (une
> flèche) vers l'objet stocké dans le tas. Plusieurs références peuvent pointer le même objet.

### Conséquence : comparer avec `==` vs `equals`

```java
Personne a = new Personne("Alice");
Personne b = new Personne("Alice");
System.out.println(a == b);        // false : 2 objets différents dans le heap
System.out.println(a.equals(b));   // true SI equals compare le contenu
```

C'est la raison profonde du « comparer avec `.equals()` » vu au chapitre 09 !

---

## 3. La référence `null`

`null` = une référence qui ne pointe vers **aucun** objet.

```java
Personne p = null;       // référence vide
p.direBonjour();         // 💥 NullPointerException
```

Utiliser une référence `null` provoque le `NullPointerException`. D'où l'intérêt
d'`Optional` (chapitre 19) pour exprimer l'absence sans `null`.

---

## 4. Le Garbage Collector (ramasse-miettes)

En C/C++, on libère la mémoire à la main (`free`). En Java, le **Garbage Collector (GC)**
le fait **automatiquement** : il repère les objets que **plus aucune référence
n'atteint** et libère leur mémoire.

```java
Personne p = new Personne("Alice");   // objet créé dans le heap
p = new Personne("Bob");              // l'objet "Alice" n'est plus référencé...
                                      // ...le GC le supprimera (un jour)
```

### Comment le GC sait-il qu'un objet est « mort » ?

Il part des **racines** (variables de la pile, champs statiques…) et suit toutes les
références atteignables. Tout objet **non atteignable** est considéré comme déchet et
peut être collecté.

```
Racines ──▶ A ──▶ B ──▶ C        (A, B, C vivants : atteignables)
                  D   ──▶ E       (D, E inatteignables → collectés)
```

### Le découpage générationnel (notion)

Le heap est divisé pour optimiser : la **Young Generation** (jeunes objets, collectés
souvent et vite) et l'**Old Generation** (objets qui survivent, collectés moins souvent).
La plupart des objets meurent jeunes — d'où l'efficacité de ce découpage.

> 💡 Tu **n'as pas** à déclencher le GC. `System.gc()` existe mais n'est qu'une
> *suggestion* — à ne pas utiliser en pratique. Fais confiance à la JVM.

---

## 5. Les fuites mémoire en Java

Le GC ne supprime que l'**inatteignable**. Une **fuite mémoire** survient quand on garde
par erreur des références vers des objets devenus inutiles : ils restent « vivants » et
s'accumulent.

Causes fréquentes :
- une `static List`/`Map` qui ne fait que **grossir** sans jamais purger ;
- des **écouteurs/callbacks** enregistrés mais jamais retirés ;
- des ressources non fermées (d'où le **try-with-resources**).

```java
// ❌ Fuite : ce cache statique grandit indéfiniment
static List<byte[]> cache = new ArrayList<>();
void traiter() {
    cache.add(new byte[1_000_000]);   // jamais vidé → OutOfMemoryError à terme
}
```

Symptôme ultime : `java.lang.OutOfMemoryError: Java heap space`.

---

## 6. Régler la mémoire de la JVM

On peut configurer la taille du heap au lancement :

```bash
java -Xms256m -Xmx2g MonProgramme
```

- `-Xms` : taille **initiale** du heap (ici 256 Mo).
- `-Xmx` : taille **maximale** (ici 2 Go).
- `-XX:+UseG1GC` : choisir un algorithme de GC (G1 est le défaut moderne).

> 💡 Pour observer la mémoire : outils comme **VisualVM**, **JConsole**, ou les options
> `-verbose:gc`. Utile pour diagnostiquer fuites et performances.

---

## 7. Objets, immutabilité et bonnes pratiques mémoire

- Préfère l'**immutabilité** (records, `final`) : objets sûrs, partageables sans copie.
- Attention aux `String` dans des boucles : `s += ...` crée plein d'objets temporaires.
  Utilise **`StringBuilder`** :

```java
// ❌ Crée N chaînes intermédiaires
String r = "";
for (int i = 0; i < 1000; i++) r += i;

// ✅ Un seul tampon réutilisé
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.append(i);
String r2 = sb.toString();
```

- Ferme tes ressources (try-with-resources).
- Ne garde pas de références inutiles dans des structures à longue durée de vie.

---

## 📝 Exercices (réflexion / observation)

1. Explique avec un schéma stack/heap ce qui se passe pour `int[] t = new int[3];`.
2. Pourquoi `a == b` peut être `false` même si `a.equals(b)` est `true` ? (Relie au heap.)
3. Mesure la différence de temps entre concaténation `+=` et `StringBuilder` sur 100 000 itérations.
4. Identifie pourquoi le `cache` statique de la section 5 fuit, et propose une correction (taille max / purge).

---

## 🧠 Ce qu'il faut retenir

- `javac` produit du **bytecode** ; la **JVM** l'exécute, le **JIT** l'optimise en natif.
- **Stack** : variables locales et **références** ; **Heap** : les **objets** (`new`).
- Une variable objet est une **référence** vers le heap → d'où `==` vs `.equals()`.
- Le **Garbage Collector** libère automatiquement les objets **inatteignables**.
- Les **fuites mémoire** viennent de références gardées par erreur → `OutOfMemoryError`.
- `StringBuilder`, immutabilité et fermeture des ressources = bonne hygiène mémoire.

---

[⬅️ Précédent](./27-tests-junit.md) | [Sommaire](./README.md) | [Suivant : Design Patterns ➡️](./29-design-patterns.md)
