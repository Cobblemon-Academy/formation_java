# Chapitre 15 — Pour aller plus loin

[⬅️ Précédent](./14-projet-final.md) | [Sommaire](./README.md)

---

## 🎯 Objectif

Tu maîtrises maintenant les **fondamentaux** de Java. Ce chapitre te donne un **aperçu**
des sujets suivants et une **feuille de route** pour continuer à progresser. Le but n'est
pas de tout maîtriser ici, mais de savoir **ce qui existe** et **où aller**.

---

## 1. Lire et écrire des fichiers

Tes programmes peuvent lire et écrire des fichiers sur le disque.

### Écrire dans un fichier

```java
import java.io.FileWriter;
import java.io.IOException;

public class EcritureFichier {
    public static void main(String[] args) {
        try (FileWriter writer = new FileWriter("notes.txt")) {
            writer.write("Première ligne\n");
            writer.write("Deuxième ligne\n");
        } catch (IOException e) {
            System.out.println("Erreur d'écriture : " + e.getMessage());
        }
    }
}
```

> 💡 Le `try (...)` est un *try-with-resources* : il **ferme** automatiquement le fichier.

### Lire un fichier

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public class LectureFichier {
    public static void main(String[] args) throws IOException {
        List<String> lignes = Files.readAllLines(Path.of("notes.txt"));
        for (String ligne : lignes) {
            System.out.println(ligne);
        }
    }
}
```

C'est la pièce manquante pour **sauvegarder** les données de ton projet final !

---

## 2. Les dates avec `java.time`

```java
import java.time.LocalDate;
import java.time.LocalDateTime;

LocalDate aujourdhui = LocalDate.now();
System.out.println(aujourdhui);              // 2026-06-26

LocalDate noel = LocalDate.of(2026, 12, 25);
System.out.println(noel.getDayOfWeek());     // FRIDAY

LocalDate demain = aujourdhui.plusDays(1);
```

L'API `java.time` (depuis Java 8) est la façon **moderne** de gérer dates et heures.

---

## 3. Les Streams (Java 8+)

Les **streams** permettent de traiter des collections de façon élégante et déclarative :

```java
import java.util.List;

List<Integer> nombres = List.of(1, 2, 3, 4, 5, 6);

// Somme des nombres pairs
int somme = nombres.stream()
                   .filter(n -> n % 2 == 0)   // garder les pairs
                   .mapToInt(n -> n)
                   .sum();
System.out.println(somme);   // 12
```

Le `n -> n % 2 == 0` est une **expression lambda** : une mini-fonction anonyme. Les
streams + lambdas sont très utilisés en Java moderne ; ils méritent un apprentissage
dédié une fois les bases solides.

---

## 4. Les enums (énumérations)

Quand une variable ne peut prendre qu'un **ensemble fini** de valeurs, on utilise une
`enum` :

```java
public enum Jour {
    LUNDI, MARDI, MERCREDI, JEUDI, VENDREDI, SAMEDI, DIMANCHE
}

Jour aujourdhui = Jour.MERCREDI;

switch (aujourdhui) {
    case SAMEDI, DIMANCHE -> System.out.println("Week-end !");
    default -> System.out.println("Au travail.");
}
```

Plus sûr et plus lisible que des « nombres magiques » ou des chaînes.

---

## 5. Les records (Java 16+)

Pour une classe qui ne fait que **stocker des données**, un `record` génère
automatiquement le constructeur, les getters, `toString()` et `equals()` :

```java
public record Point(int x, int y) { }

Point p = new Point(3, 5);
System.out.println(p.x());      // 3
System.out.println(p);          // Point[x=3, y=5]
```

En une ligne, tu obtiens ce qui demandait 30 lignes avec une classe classique !

---

## 6. Les outils de l'écosystème Java

À mesure que tes projets grandissent, tu rencontreras :

| Outil | Rôle |
|-------|------|
| **Maven / Gradle** | gérer les dépendances et compiler des projets |
| **JUnit** | écrire des **tests automatisés** |
| **Git** | gérer les versions de ton code |
| **IntelliJ IDEA** | un IDE professionnel pour Java |
| **Spring Boot** | le framework n°1 pour créer des applications web/API |
| **JavaFX** | créer des interfaces graphiques (fenêtres, boutons) |

---

## 7. 🗺️ Feuille de route suggérée

Voici un ordre de progression conseillé après cette formation :

1. **Consolide les bases** : refais les projets, invente les tiens (calculatrice, quiz,
   jeu du pendu, gestion de contacts…).
2. **Approfondis la POO** : composition, principes SOLID, design patterns simples.
3. **Streams & lambdas** : pour un code moderne et concis.
4. **Tests unitaires (JUnit)** : indispensable en milieu professionnel.
5. **Un outil de build (Maven)** : pour structurer de vrais projets.
6. **Git & GitHub** : pour versionner et partager ton code.
7. **Un framework** : **Spring Boot** (web/back-end) ou **JavaFX** (desktop), selon tes goûts.

---

## 8. 📚 Ressources pour continuer

- **Documentation officielle Oracle** : les tutoriels Java officiels.
- **Documentation de l'API** : la *Javadoc* (référence de toutes les classes).
- **Pratique** : sites d'exercices (katas), petits projets personnels.
- **Communauté** : forums, Stack Overflow, communautés de développeurs.

> 🧠 **Le secret pour progresser : coder régulièrement.** Lire ne suffit pas. Fixe-toi
> de petits projets et termine-les. Chaque bug résolu te fait progresser.

---

## 9. 🎓 Récapitulatif de toute la formation

Tu as appris à :

- ✅ Installer Java, compiler et exécuter un programme.
- ✅ Manipuler **variables**, **types**, **opérateurs**.
- ✅ Contrôler le flux avec **conditions** et **boucles**.
- ✅ Stocker des données dans des **tableaux** et des **collections**.
- ✅ Structurer ton code avec des **méthodes**.
- ✅ Manipuler du **texte** (`String`).
- ✅ Penser **objet** : classes, encapsulation, héritage, polymorphisme.
- ✅ Gérer les erreurs avec les **exceptions**.
- ✅ Construire une **application complète**.

**Félicitations !** 🎉 Tu disposes désormais de bases solides en Java. La suite, c'est la
**pratique**. Lance-toi, construis des choses, et amuse-toi en codant !

---

[⬅️ Précédent](./14-projet-final.md) | [🏠 Retour au sommaire](./README.md)
