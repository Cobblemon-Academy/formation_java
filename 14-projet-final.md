# Chapitre 14 — Projet final : Gestionnaire de tâches

[⬅️ Précédent](./13-collections.md) | [Sommaire](./README.md) | [Suivant ➡️](./15-pour-aller-plus-loin.md)

---

## 🎯 Objectif

Construire une **application console complète** qui réunit **tout** ce que tu as appris :
classes, objets, collections, boucles, conditions, méthodes, exceptions, encapsulation…

Nous allons réaliser une **« To-Do List »** (gestionnaire de tâches) en ligne de commande :

```
=== GESTIONNAIRE DE TÂCHES ===
1. Ajouter une tâche
2. Afficher les tâches
3. Marquer une tâche comme terminée
4. Supprimer une tâche
5. Quitter
Votre choix :
```

> 💡 Avant de lire la solution, **essaie de le construire toi-même**, étape par étape.
> C'est le meilleur exercice de toute la formation.

---

## 1. La conception

On va découper le programme en **deux classes** :

| Classe | Rôle |
|--------|------|
| `Tache` | représente **une** tâche (description + état terminé) |
| `GestionnaireTaches` | contient le `main` et le menu, gère la **liste** de tâches |

C'est une bonne pratique : une classe « donnée » (`Tache`) et une classe « application ».

---

## 2. La classe `Tache`

Crée un fichier `Tache.java` :

```java
public class Tache {
    private String description;
    private boolean terminee;

    public Tache(String description) {
        this.description = description;
        this.terminee = false;   // une nouvelle tâche n'est pas terminée
    }

    public void marquerTerminee() {
        this.terminee = true;
    }

    public boolean estTerminee() {
        return terminee;
    }

    public String getDescription() {
        return description;
    }

    @Override
    public String toString() {
        String coche = terminee ? "[X]" : "[ ]";
        return coche + " " + description;
    }
}
```

On y retrouve : **encapsulation** (`private`), **constructeur**, **méthodes**, l'opérateur
**ternaire**, et `toString()`.

---

## 3. La classe principale `GestionnaireTaches`

Crée un fichier `GestionnaireTaches.java`. On construit le squelette : une liste de
tâches, un menu en boucle.

```java
import java.util.ArrayList;
import java.util.Scanner;

public class GestionnaireTaches {

    // La liste partagée par les méthodes (static car appelées depuis main)
    static ArrayList<Tache> taches = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        boolean continuer = true;

        while (continuer) {
            afficherMenu();
            int choix = lireChoix();

            switch (choix) {
                case 1 -> ajouterTache();
                case 2 -> afficherTaches();
                case 3 -> terminerTache();
                case 4 -> supprimerTache();
                case 5 -> continuer = false;
                default -> System.out.println("Choix invalide.");
            }
            System.out.println();
        }

        System.out.println("Au revoir ! 👋");
        sc.close();
    }
    // ... (les méthodes ci-dessous)
}
```

---

## 4. Les méthodes du menu

Ajoute ces méthodes **dans** la classe `GestionnaireTaches`, après `main`.

### Afficher le menu

```java
static void afficherMenu() {
    System.out.println("=== GESTIONNAIRE DE TÂCHES ===");
    System.out.println("1. Ajouter une tâche");
    System.out.println("2. Afficher les tâches");
    System.out.println("3. Marquer une tâche comme terminée");
    System.out.println("4. Supprimer une tâche");
    System.out.println("5. Quitter");
    System.out.print("Votre choix : ");
}
```

### Lire le choix de façon robuste

```java
static int lireChoix() {
    try {
        return Integer.parseInt(sc.nextLine());
    } catch (NumberFormatException e) {
        return -1;   // valeur invalide → "default" du switch
    }
}
```

> 🧠 On utilise `nextLine()` + `parseInt` (plutôt que `nextInt()`) pour **éviter le
> piège** du retour à la ligne (chapitre 04) et gérer les saisies non numériques.

### Ajouter une tâche

```java
static void ajouterTache() {
    System.out.print("Description de la tâche : ");
    String description = sc.nextLine();
    if (description.isBlank()) {
        System.out.println("La description ne peut pas être vide.");
        return;
    }
    taches.add(new Tache(description));
    System.out.println("✅ Tâche ajoutée.");
}
```

### Afficher les tâches

```java
static void afficherTaches() {
    if (taches.isEmpty()) {
        System.out.println("Aucune tâche pour le moment.");
        return;
    }
    System.out.println("--- Vos tâches ---");
    for (int i = 0; i < taches.size(); i++) {
        System.out.println((i + 1) + ". " + taches.get(i));
    }
}
```

> 💡 On affiche `i + 1` pour que l'utilisateur voie 1, 2, 3… (plus naturel que 0, 1, 2).

### Marquer une tâche terminée

```java
static void terminerTache() {
    afficherTaches();
    if (taches.isEmpty()) {
        return;
    }
    System.out.print("Numéro de la tâche à terminer : ");
    int numero = lireChoix();

    // On convertit le numéro affiché (1..n) en indice (0..n-1)
    if (numero >= 1 && numero <= taches.size()) {
        taches.get(numero - 1).marquerTerminee();
        System.out.println("✅ Tâche marquée comme terminée.");
    } else {
        System.out.println("Numéro invalide.");
    }
}
```

### Supprimer une tâche

```java
static void supprimerTache() {
    afficherTaches();
    if (taches.isEmpty()) {
        return;
    }
    System.out.print("Numéro de la tâche à supprimer : ");
    int numero = lireChoix();

    if (numero >= 1 && numero <= taches.size()) {
        Tache supprimee = taches.remove(numero - 1);
        System.out.println("🗑️ Supprimée : " + supprimee.getDescription());
    } else {
        System.out.println("Numéro invalide.");
    }
}
```

---

## 5. Compiler et exécuter

Place les deux fichiers (`Tache.java` et `GestionnaireTaches.java`) dans le même dossier.

```bash
javac Tache.java GestionnaireTaches.java
java GestionnaireTaches
```

🎉 Tu as une vraie application interactive !

---

## 6. Le code complet

<details>
<summary>Voir GestionnaireTaches.java en entier</summary>

```java
import java.util.ArrayList;
import java.util.Scanner;

public class GestionnaireTaches {

    static ArrayList<Tache> taches = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        boolean continuer = true;
        while (continuer) {
            afficherMenu();
            int choix = lireChoix();
            switch (choix) {
                case 1 -> ajouterTache();
                case 2 -> afficherTaches();
                case 3 -> terminerTache();
                case 4 -> supprimerTache();
                case 5 -> continuer = false;
                default -> System.out.println("Choix invalide.");
            }
            System.out.println();
        }
        System.out.println("Au revoir ! 👋");
        sc.close();
    }

    static void afficherMenu() {
        System.out.println("=== GESTIONNAIRE DE TÂCHES ===");
        System.out.println("1. Ajouter une tâche");
        System.out.println("2. Afficher les tâches");
        System.out.println("3. Marquer une tâche comme terminée");
        System.out.println("4. Supprimer une tâche");
        System.out.println("5. Quitter");
        System.out.print("Votre choix : ");
    }

    static int lireChoix() {
        try {
            return Integer.parseInt(sc.nextLine());
        } catch (NumberFormatException e) {
            return -1;
        }
    }

    static void ajouterTache() {
        System.out.print("Description de la tâche : ");
        String description = sc.nextLine();
        if (description.isBlank()) {
            System.out.println("La description ne peut pas être vide.");
            return;
        }
        taches.add(new Tache(description));
        System.out.println("✅ Tâche ajoutée.");
    }

    static void afficherTaches() {
        if (taches.isEmpty()) {
            System.out.println("Aucune tâche pour le moment.");
            return;
        }
        System.out.println("--- Vos tâches ---");
        for (int i = 0; i < taches.size(); i++) {
            System.out.println((i + 1) + ". " + taches.get(i));
        }
    }

    static void terminerTache() {
        afficherTaches();
        if (taches.isEmpty()) return;
        System.out.print("Numéro de la tâche à terminer : ");
        int numero = lireChoix();
        if (numero >= 1 && numero <= taches.size()) {
            taches.get(numero - 1).marquerTerminee();
            System.out.println("✅ Tâche marquée comme terminée.");
        } else {
            System.out.println("Numéro invalide.");
        }
    }

    static void supprimerTache() {
        afficherTaches();
        if (taches.isEmpty()) return;
        System.out.print("Numéro de la tâche à supprimer : ");
        int numero = lireChoix();
        if (numero >= 1 && numero <= taches.size()) {
            Tache supprimee = taches.remove(numero - 1);
            System.out.println("🗑️ Supprimée : " + supprimee.getDescription());
        } else {
            System.out.println("Numéro invalide.");
        }
    }
}
```

</details>

---

## 7. 🚀 Améliorations à essayer (pour aller plus loin)

Maintenant que la base fonctionne, **améliore-la** ! Chaque idée mobilise une notion :

1. **Priorité** : ajoute un attribut `priorite` (1 à 3) à `Tache` et trie l'affichage.
2. **Date** : ajoute une date d'échéance (regarde `LocalDate` au chapitre 15).
3. **Statistiques** : ajoute une option qui affiche le nombre de tâches terminées / en cours.
4. **Filtrage** : une option pour n'afficher que les tâches non terminées.
5. **Sauvegarde** : enregistre les tâches dans un **fichier** pour les retrouver au prochain
   lancement (chapitre 15, lecture/écriture de fichiers).
6. **Catégories** : utilise une `HashMap<String, ArrayList<Tache>>` pour regrouper les
   tâches par catégorie (travail, perso…).

---

## 🧠 Ce que ce projet t'a fait pratiquer

- ✅ **Classes et objets** (`Tache`)
- ✅ **Encapsulation** (`private`, getters)
- ✅ **Collections** (`ArrayList<Tache>`)
- ✅ **Boucles** et **conditions** (menu, `switch`)
- ✅ **Méthodes** (découpage du programme)
- ✅ **Exceptions** (saisie robuste)
- ✅ **Entrées/sorties** (`Scanner`)
- ✅ **`toString()`** et l'opérateur **ternaire**

Bravo, tu sais maintenant écrire une **vraie application** Java ! 🎓

---

[⬅️ Précédent](./13-collections.md) | [Sommaire](./README.md) | [Suivant : Pour aller plus loin ➡️](./15-pour-aller-plus-loin.md)
