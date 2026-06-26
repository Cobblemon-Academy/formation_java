# Chapitre 23 — La Réflexion (Reflection)

[⬅️ Précédent](./22-annotations.md) | [Sommaire](./README.md) | [Suivant ➡️](./24-concurrence.md)

---

## 🎯 Objectifs

- Comprendre ce qu'est la **réflexion** et pourquoi elle est si puissante.
- Inspecter une classe à l'exécution : champs, méthodes, constructeurs, annotations.
- **Créer des objets** et **appeler des méthodes** dynamiquement.
- Accéder à des membres `private`.
- Construire un **mini-framework** comme JUnit pour comprendre la « magie ».
- Connaître les **limites** et **dangers**.

---

## 1. Qu'est-ce que la réflexion ?

La **réflexion** (*reflection*) est la capacité d'un programme à **s'examiner et se
manipuler lui-même à l'exécution** : découvrir les classes, leurs méthodes, leurs champs,
créer des objets et invoquer des méthodes **sans connaître les noms à la compilation**.

Normalement, tu écris :

```java
Voiture v = new Voiture();   // tu connais "Voiture" en écrivant le code
v.demarrer();                // tu connais "demarrer"
```

Avec la réflexion, tu peux faire la **même chose** alors que le nom `"Voiture"` ou
`"demarrer"` n'est connu **qu'au moment de l'exécution** (lu dans un fichier, une config…).

> 🧠 C'est ce qui permet à un framework de manipuler **tes** classes qu'il ne connaissait
> pas quand il a été écrit. C'est la « magie » derrière Spring, JUnit, Hibernate,
> Jackson, les IDE, les débogueurs…

---

## 2. Le point d'entrée : l'objet `Class`

Tout part d'un objet `Class<?>`, qui **décrit** une classe. Trois façons de l'obtenir :

```java
// 1. À partir du type (à la compilation)
Class<?> c1 = Voiture.class;

// 2. À partir d'un objet existant
Voiture v = new Voiture();
Class<?> c2 = v.getClass();

// 3. À partir d'un NOM (chaîne) — le plus « dynamique »
Class<?> c3 = Class.forName("com.exemple.Voiture");
```

La 3e forme est la plus puissante : le nom de la classe peut venir d'un **fichier de
configuration**, d'une **saisie**, etc.

```java
Class<?> c = String.class;
System.out.println(c.getName());          // java.lang.String
System.out.println(c.getSimpleName());    // String
System.out.println(c.getSuperclass());    // class java.lang.Object
```

---

## 3. Inspecter une classe

Imaginons cette classe à analyser :

```java
public class Personne {
    public String nom;
    private int age;

    public Personne() { }
    public Personne(String nom, int age) { this.nom = nom; this.age = age; }

    public void direBonjour() { System.out.println("Bonjour, je suis " + nom); }
    private int getAge() { return age; }
}
```

### Lister les champs (attributs)

```java
import java.lang.reflect.Field;

Class<?> c = Personne.class;

for (Field f : c.getDeclaredFields()) {   // tous les champs, même private
    System.out.println(f.getType().getSimpleName() + " " + f.getName());
}
// String nom
// int age
```

- `getFields()` → champs **publics** (y compris hérités).
- `getDeclaredFields()` → **tous** les champs déclarés (même `private`), non hérités.

### Lister les méthodes

```java
import java.lang.reflect.Method;

for (Method m : c.getDeclaredMethods()) {
    System.out.println(m.getReturnType().getSimpleName() + " " + m.getName());
}
// void direBonjour
// int getAge
```

### Lister les constructeurs

```java
import java.lang.reflect.Constructor;

for (Constructor<?> ctor : c.getDeclaredConstructors()) {
    System.out.println("Paramètres : " + ctor.getParameterCount());
}
```

---

## 4. Créer un objet dynamiquement

Au lieu de `new Personne(...)`, on instancie via le constructeur récupéré par réflexion.

```java
Class<?> c = Personne.class;

// Constructeur sans argument
Object obj = c.getDeclaredConstructor().newInstance();

// Constructeur avec arguments : on précise les types des paramètres
Constructor<?> ctor = c.getDeclaredConstructor(String.class, int.class);
Object p = ctor.newInstance("Alice", 30);

System.out.println(p);   // un objet Personne
```

> 🧠 `getDeclaredConstructor(String.class, int.class)` cherche le constructeur dont la
> **signature** correspond. `newInstance(...)` l'appelle avec les arguments.

---

## 5. Appeler une méthode dynamiquement

```java
Class<?> c = Personne.class;
Object p = c.getDeclaredConstructor(String.class, int.class).newInstance("Bob", 25);

// Récupérer la méthode par son nom (et types de paramètres)
Method m = c.getMethod("direBonjour");

// L'invoquer sur l'objet p (pas d'arguments ici → invoke(p))
m.invoke(p);   // Bonjour, je suis Bob
```

Avec des arguments :

```java
// Supposons une méthode : public void setNom(String nom)
Method setNom = c.getMethod("setNom", String.class);
setNom.invoke(p, "Charlie");
```

> 🧠 `method.invoke(objet, args...)` = « appelle cette méthode sur cet objet ». C'est
> l'équivalent dynamique de `objet.methode(args)`.

---

## 6. Lire et modifier des champs (même `private`)

```java
Field champAge = c.getDeclaredField("age");
champAge.setAccessible(true);       // ⚠️ contourne le "private" !

champAge.set(p, 99);                // modifier
int valeur = (int) champAge.get(p); // lire
System.out.println(valeur);         // 99
```

`setAccessible(true)` **désactive le contrôle d'accès** : on peut lire/écrire un champ
`private`. C'est très puissant... et dangereux (ça brise l'encapsulation).

> ⚠️ Sur les versions récentes de Java (modules), accéder à du `private` de la JDK peut
> être bloqué et nécessiter des options (`--add-opens`). Pour **tes** classes, ça marche.

---

## 7. Lire les annotations par réflexion

C'est ici que les chapitres 22 et 23 se rejoignent. On peut **détecter** les annotations
à l'exécution — à condition qu'elles soient `@Retention(RUNTIME)`.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Test {
    String description() default "";
}

class Calculs {
    @Test(description = "addition simple")
    public void testAdd() { System.out.println("test add OK"); }

    public void utilitaire() { }   // pas annotée
}
```

```java
for (Method m : Calculs.class.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Test.class)) {
        Test t = m.getAnnotation(Test.class);
        System.out.println("Méthode de test : " + m.getName() + " → " + t.description());
    }
}
// Méthode de test : testAdd → addition simple
```

---

## 8. 🏗️ Projet : un mini-framework de test (comme JUnit)

Mettons tout ensemble. On va écrire un **lanceur de tests** qui, donné n'importe quelle
classe, exécute **automatiquement** toutes les méthodes annotées `@Test`. C'est
exactement le principe de JUnit !

```java
import java.lang.annotation.*;
import java.lang.reflect.*;

// 1. L'annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Test { }

// 2. Une classe à tester (l'utilisateur l'écrit, sans rien savoir du moteur)
class MesTests {
    @Test
    public void additionMarche() {
        if (2 + 2 != 4) throw new AssertionError("2+2 devrait faire 4");
        System.out.println("  additionMarche : OK");
    }

    @Test
    public void testQuiEchoue() {
        if (1 > 0) throw new AssertionError("échec volontaire");
    }

    public void pasUnTest() {
        System.out.println("  (ignorée, pas de @Test)");
    }
}

// 3. Le moteur générique : il ne connaît PAS MesTests à l'avance
public class MiniJUnit {
    public static void lancer(Class<?> classeDeTest) throws Exception {
        Object instance = classeDeTest.getDeclaredConstructor().newInstance();
        int reussis = 0, echoues = 0;

        for (Method m : classeDeTest.getDeclaredMethods()) {
            if (m.isAnnotationPresent(Test.class)) {
                try {
                    m.invoke(instance);
                    reussis++;
                } catch (InvocationTargetException e) {
                    // L'exception réelle est "emballée" : on récupère la cause
                    System.out.println("  " + m.getName() + " : ÉCHEC → "
                                       + e.getCause().getMessage());
                    echoues++;
                }
            }
        }
        System.out.printf("%nRésultat : %d réussis, %d échoués%n", reussis, echoues);
    }

    public static void main(String[] args) throws Exception {
        lancer(MesTests.class);
    }
}
```

Sortie :
```
  additionMarche : OK
  testQuiEchoue : ÉCHEC → échec volontaire

Résultat : 1 réussis, 1 échoués
```

> 🎓 **Tu viens de reconstruire le principe de JUnit en 30 lignes.** C'est *ça*, la
> puissance de la réflexion + des annotations : du code **générique** qui agit sur des
> classes inconnues à l'avance.

> 💡 Note `e.getCause()` : quand `invoke` propage une exception lancée par la méthode
> appelée, elle est enveloppée dans une `InvocationTargetException`. La vraie cause est
> dans `getCause()`.

---

## 9. Où la réflexion est-elle utilisée en vrai ?

- **Frameworks d'injection** (Spring) : instancier et câbler tes beans.
- **Tests** (JUnit, Mockito) : découvrir et lancer les `@Test`, créer des mocks.
- **ORM** (Hibernate/JPA) : mapper objets ↔ tables via `@Entity`, `@Column`.
- **Sérialisation** (Jackson, Gson) : lire/écrire les champs pour produire du JSON.
- **IDE & outils** : autocomplétion, débogueurs, analyseurs.

---

## 10. ⚠️ Limites, coûts et dangers

La réflexion est puissante mais à utiliser avec **parcimonie** :

| Inconvénient | Détail |
|--------------|--------|
| **Performance** | plus lent qu'un appel direct (à éviter dans les boucles serrées) |
| **Sécurité de type perdue** | les erreurs apparaissent à l'**exécution**, pas à la compilation |
| **Casse l'encapsulation** | `setAccessible(true)` viole les contrats `private` |
| **Fragilité** | renommer une méthode casse le code basé sur des chaînes |
| **Restrictions modules** | la JDK moderne limite l'accès réflexif (encapsulation forte) |

> 🧠 **Règle d'or :** n'utilise la réflexion que lorsque tu en as **vraiment** besoin
> (frameworks, outils génériques). Pour du code applicatif ordinaire, l'appel direct est
> toujours préférable : plus rapide, plus sûr, plus clair.

---

## 📝 Exercices

1. Affiche le nom, la super-classe et le nombre de méthodes déclarées de la classe `ArrayList`.
2. Crée dynamiquement une `StringBuilder`, invoque `append("Hello")` par réflexion, puis affiche le résultat.
3. Pour une classe `Compte` avec un champ `private double solde`, modifie ce solde via réflexion.
4. Étends le mini-framework : ajoute une annotation `@AvantChaqueTest` exécutée avant chaque `@Test`.

<details>
<summary>Corrigés</summary>

```java
// 1
Class<?> c = ArrayList.class;
System.out.println(c.getName());
System.out.println(c.getSuperclass());
System.out.println(c.getDeclaredMethods().length);

// 2
Class<?> sb = StringBuilder.class;
Object builder = sb.getDeclaredConstructor().newInstance();
Method append = sb.getMethod("append", String.class);
append.invoke(builder, "Hello");
System.out.println(builder.toString());   // Hello

// 3
class Compte { private double solde = 100; }
Compte cpt = new Compte();
Field f = Compte.class.getDeclaredField("solde");
f.setAccessible(true);
f.set(cpt, 5000.0);
System.out.println(f.get(cpt));   // 5000.0

// 4 : dans le moteur, avant la boucle des @Test, exécuter d'abord
//     les méthodes annotées @AvantChaqueTest avant chaque invoke(m).
```

</details>

---

## 🧠 Ce qu'il faut retenir

- La **réflexion** permet d'inspecter et manipuler le code **à l'exécution**.
- Tout part de l'objet **`Class`** (`.class`, `getClass()`, `Class.forName(...)`).
- `Field`, `Method`, `Constructor` donnent accès aux membres ; `newInstance` / `invoke` agissent dynamiquement.
- `setAccessible(true)` contourne `private` (puissant mais dangereux).
- Annotations `@Retention(RUNTIME)` + réflexion = **moteur des frameworks** (JUnit, Spring…).
- À utiliser avec parcimonie : coût en **performance**, **sécurité de type** et **lisibilité**.

---

[⬅️ Précédent](./22-annotations.md) | [Sommaire](./README.md) | [Suivant : La Concurrence ➡️](./24-concurrence.md)
