# Chapitre 31 — Glossaire & aide-mémoire

[⬅️ Précédent](./30-java-moderne.md) | [🏠 Sommaire](./README.md)

Un récapitulatif des termes et des syntaxes clés de toute la formation, à garder sous la
main.

---

## 📖 Glossaire des termes

| Terme | Définition courte |
|-------|-------------------|
| **JDK** | Kit de développement Java (compilateur + outils). |
| **JRE** | Environnement d'exécution (juste pour lancer). |
| **JVM** | Machine virtuelle qui exécute le bytecode. |
| **Bytecode** | Code intermédiaire (`.class`) produit par `javac`. |
| **JIT** | Compilateur à la volée : optimise le code « chaud » en natif. |
| **Classe** | Plan/modèle décrivant des objets. |
| **Objet** | Instance d'une classe (créée avec `new`). |
| **Attribut** | Variable appartenant à un objet/une classe. |
| **Méthode** | Bloc de code nommé, réutilisable. |
| **Constructeur** | Méthode spéciale d'initialisation d'un objet. |
| **Encapsulation** | Cacher les données (`private`) derrière une interface contrôlée. |
| **Héritage** | Une classe enfant réutilise une classe parente (`extends`). |
| **Polymorphisme** | Un objet enfant manipulé comme un parent exécute sa propre version. |
| **Interface** | Contrat de méthodes qu'une classe implémente. |
| **Classe abstraite** | Classe non instanciable servant de modèle. |
| **Generic** | Type paramétré `<T>` pour du code réutilisable et typé. |
| **Lambda** | Fonction anonyme concise `(x) -> ...`. |
| **Stream** | Pipeline de traitement de données déclaratif. |
| **Optional** | Conteneur « valeur peut-être absente ». |
| **Annotation** | Métadonnée attachée au code (`@Test`…). |
| **Réflexion** | Inspecter/manipuler le code à l'exécution. |
| **Thread** | Fil d'exécution ; plusieurs = parallélisme. |
| **Exception** | Erreur à l'exécution, gérée par `try/catch`. |
| **Stack / Heap** | Pile (variables locales) / Tas (objets). |
| **Garbage Collector** | Libère automatiquement les objets inatteignables. |
| **Immuable** | Objet non modifiable après création (ex. `String`, record). |
| **DAO** | Objet d'accès aux données (isole le SQL). |
| **JDBC** | API Java pour les bases de données. |
| **POJO** | *Plain Old Java Object* : objet Java simple. |
| **API** | Ensemble de classes/méthodes exposées pour être utilisées. |

---

## ⚡ Aide-mémoire syntaxe

### Structure de base
```java
public class NomClasse {
    public static void main(String[] args) {
        // point d'entrée
    }
}
```

### Types & variables
```java
int n = 10;          double d = 3.14;     boolean b = true;
char c = 'A';        String s = "texte";  final int CONST = 100;
var x = 5;           // type déduit
```

### Conditions
```java
if (cond) { } else if (cond2) { } else { }

String r = switch (jour) {
    case 1 -> "Lundi";
    default -> "?";
};
```

### Boucles
```java
for (int i = 0; i < n; i++) { }
for (Type e : collection) { }
while (cond) { }
do { } while (cond);
```

### Tableaux & collections
```java
int[] t = {1, 2, 3};                 // t.length
List<String> l = new ArrayList<>();  // l.add(x), l.get(i), l.size()
Map<String,Integer> m = new HashMap<>(); // m.put(k,v), m.get(k)
Set<String> set = new HashSet<>();   // sans doublons
```

### Méthodes
```java
static int additionner(int a, int b) { return a + b; }
```

### Classe complète (POO)
```java
public class Personne {
    private String nom;
    public Personne(String nom) { this.nom = nom; }
    public String getNom() { return nom; }
    @Override public String toString() { return "Personne(" + nom + ")"; }
}
```

### Héritage & interface
```java
class Chien extends Animal implements Affichable {
    @Override public void crier() { }
}
```

### Exceptions
```java
try { risque(); }
catch (TypeException e) { gerer(e); }
finally { nettoyer(); }

throw new IllegalArgumentException("message");
```

### Lambdas & streams
```java
Predicate<Integer> positif = x -> x > 0;
liste.stream().filter(x -> x > 0).map(x -> x * 2).toList();
```

### Optional
```java
Optional<String> o = Optional.ofNullable(x);
String v = o.orElse("défaut");
```

### Record & enum
```java
public record Point(int x, int y) { }
public enum Couleur { ROUGE, VERT, BLEU }
```

---

## 🧭 Commandes essentielles

```bash
javac Fichier.java          # compiler
java Fichier                # exécuter (sans .class)
java Fichier.java           # compiler+exécuter (Java 11+)
java -version               # version installée
java -Xmx2g Programme       # heap max 2 Go
```

---

## ✅ Les 15 pièges à toujours garder en tête

1. `=` (affecter) ≠ `==` (comparer).
2. Comparer du texte avec `.equals()`, **jamais** `==`.
3. `7 / 2` = `3` (division entière) → utilise un `double`.
4. Indices de tableau/String : de `0` à `length - 1`.
5. `String.length()` (méthode) vs `tableau.length` (champ).
6. Les `String` sont **immuables** : `s = s.toUpperCase();`.
7. Piège `Scanner` : `nextLine()` après `nextInt()`.
8. Toujours mettre les accolades `{ }`.
9. Oubli du `;` ou d'une `}` = erreur de compilation.
10. `start()` et non `run()` pour lancer un thread.
11. Synchroniser les accès partagés entre threads.
12. `@Retention(RUNTIME)` pour qu'une annotation soit lisible par réflexion.
13. **`PreparedStatement`** contre l'injection SQL.
14. **try-with-resources** pour tout flux/fichier/connexion.
15. `Optional` pour éviter les `NullPointerException`.

---

## 🎓 Mot de la fin

Tu as parcouru une formation qui va de l'installation de Java jusqu'à la réflexion, la
concurrence, les patterns et l'écosystème professionnel. C'est un socle **très solide**.

La maîtrise vient maintenant avec la **pratique régulière**. Choisis un projet qui te
motive, construis-le, bute sur des problèmes, résous-les. C'est ainsi qu'on devient un
bon développeur. 🚀

**Bon code !**

---

[⬅️ Précédent](./30-java-moderne.md) | [🏠 Retour au sommaire](./README.md)
