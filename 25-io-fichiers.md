# Chapitre 25 — Entrées/Sorties, fichiers & sérialisation

[⬅️ Précédent](./24-concurrence.md) | [Sommaire](./README.md) | [Suivant ➡️](./26-jdbc.md)

---

## 🎯 Objectifs

- Lire et écrire des fichiers (texte et binaire).
- Utiliser l'API moderne **NIO.2** (`Path`, `Files`).
- Parcourir des répertoires.
- Comprendre la **sérialisation** d'objets.

---

## 1. Deux mondes : ancien (`java.io`) et moderne (`java.nio`)

- **`java.io`** (historique) : `File`, `FileReader`, `BufferedReader`…
- **`java.nio.file`** (NIO.2, depuis Java 7) : `Path`, `Files` — **plus simple et
  recommandé** aujourd'hui.

On privilégie NIO.2 dans ce chapitre.

---

## 2. `Path` : représenter un chemin

```java
import java.nio.file.Path;

Path p = Path.of("dossier", "fichier.txt");   // dossier/fichier.txt
Path abs = Path.of("C:", "Users", "Marie", "notes.txt");

System.out.println(p.getFileName());   // fichier.txt
System.out.println(p.getParent());     // dossier
System.out.println(p.toAbsolutePath()); // chemin complet
```

`Path` ne représente qu'un **chemin** (le fichier n'existe pas forcément).

---

## 3. Lire un fichier texte

### Tout d'un coup (petits fichiers)

```java
import java.nio.file.*;
import java.util.List;

// Tout le contenu en une String
String contenu = Files.readString(Path.of("notes.txt"));

// Toutes les lignes dans une liste
List<String> lignes = Files.readAllLines(Path.of("notes.txt"));
for (String ligne : lignes) {
    System.out.println(ligne);
}
```

### Ligne par ligne en streaming (gros fichiers)

```java
import java.util.stream.Stream;

try (Stream<String> stream = Files.lines(Path.of("gros.txt"))) {
    long nbLignesAvecErreur = stream
        .filter(l -> l.contains("ERROR"))
        .count();
    System.out.println(nbLignesAvecErreur);
}
```

> 🧠 Le `try (...)` est un **try-with-resources** : il ferme automatiquement le flux,
> même en cas d'erreur. **Toujours** l'utiliser avec les ressources (fichiers, flux…).

---

## 4. Écrire un fichier texte

```java
import java.nio.file.*;
import java.util.List;

// Écrire une String (écrase le fichier)
Files.writeString(Path.of("sortie.txt"), "Bonjour\nDeuxième ligne\n");

// Écrire une liste de lignes
List<String> lignes = List.of("ligne 1", "ligne 2", "ligne 3");
Files.write(Path.of("sortie.txt"), lignes);

// Ajouter à la fin (append) au lieu d'écraser
Files.writeString(Path.of("log.txt"), "nouvel évènement\n",
                  StandardOpenOption.CREATE, StandardOpenOption.APPEND);
```

---

## 5. Opérations sur les fichiers et dossiers

```java
import java.nio.file.*;

Path p = Path.of("data.txt");

System.out.println(Files.exists(p));        // existe ?
System.out.println(Files.size(p));          // taille en octets
System.out.println(Files.isDirectory(p));   // est un dossier ?

Files.createDirectories(Path.of("a/b/c"));  // crée l'arborescence
Files.copy(p, Path.of("copie.txt"), StandardCopyOption.REPLACE_EXISTING);
Files.move(p, Path.of("archive/data.txt"));
Files.deleteIfExists(Path.of("temp.txt"));
```

### Parcourir un dossier

```java
import java.util.stream.Stream;

try (Stream<Path> fichiers = Files.list(Path.of("."))) {
    fichiers.filter(f -> f.toString().endsWith(".java"))
            .forEach(System.out::println);
}

// Parcours récursif (sous-dossiers compris)
try (Stream<Path> tous = Files.walk(Path.of("src"))) {
    tous.filter(Files::isRegularFile).forEach(System.out::println);
}
```

---

## 6. Lecture/écriture avec buffers (flux classiques)

Pour un contrôle fin ou de gros volumes, les flux bufferisés restent utiles :

```java
import java.io.*;

// Écriture
try (BufferedWriter bw = new BufferedWriter(new FileWriter("data.txt"))) {
    bw.write("Ligne 1");
    bw.newLine();
    bw.write("Ligne 2");
}

// Lecture
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    String ligne;
    while ((ligne = br.readLine()) != null) {
        System.out.println(ligne);
    }
}
```

---

## 7. Fichiers binaires

Pour des données non textuelles (images, etc.) :

```java
// Lire tous les octets
byte[] donnees = Files.readAllBytes(Path.of("image.png"));

// Écrire des octets
Files.write(Path.of("copie.png"), donnees);
```

---

## 8. La sérialisation d'objets

La **sérialisation** transforme un objet en suite d'octets (pour l'enregistrer ou
l'envoyer) ; la **désérialisation** fait l'inverse. L'objet doit implémenter `Serializable`.

```java
import java.io.*;

class Utilisateur implements Serializable {
    private static final long serialVersionUID = 1L;   // version recommandée
    String nom;
    transient String motDePasse;   // transient = NON sérialisé (ignoré)

    Utilisateur(String nom, String mdp) { this.nom = nom; this.motDePasse = mdp; }
}
```

```java
Utilisateur u = new Utilisateur("Alice", "secret");

// Sérialiser vers un fichier
try (ObjectOutputStream out = new ObjectOutputStream(
        new FileOutputStream("user.ser"))) {
    out.writeObject(u);
}

// Désérialiser depuis le fichier
try (ObjectInputStream in = new ObjectInputStream(
        new FileInputStream("user.ser"))) {
    Utilisateur charge = (Utilisateur) in.readObject();
    System.out.println(charge.nom);          // Alice
    System.out.println(charge.motDePasse);   // null (transient)
}
```

> ⚠️ La sérialisation Java native est aujourd'hui **déconseillée** pour l'échange de
> données (fragile, risques de sécurité). En pratique, on préfère des formats comme
> **JSON** (avec Jackson/Gson) ou un stockage en **base de données** (chapitre suivant).

---

## 📝 Exercices

1. Écris un programme qui crée un fichier `journal.txt` et y **ajoute** une ligne horodatée à chaque exécution.
2. Lis un fichier et compte le nombre de lignes, de mots et de caractères (un mini `wc`).
3. Liste tous les fichiers `.txt` du dossier courant et affiche leur taille.
4. Crée un record/objet, sérialise-le, puis recharge-le et affiche-le.

<details>
<summary>Corrigés (indications)</summary>

```java
// 1
String ligne = java.time.LocalDateTime.now() + " - exécution\n";
Files.writeString(Path.of("journal.txt"), ligne,
    StandardOpenOption.CREATE, StandardOpenOption.APPEND);

// 2
List<String> lignes = Files.readAllLines(Path.of("texte.txt"));
int nbLignes = lignes.size();
int nbMots = lignes.stream().mapToInt(l -> l.split("\\s+").length).sum();
int nbChars = lignes.stream().mapToInt(String::length).sum();

// 3
try (var s = Files.list(Path.of("."))) {
    s.filter(p -> p.toString().endsWith(".txt"))
     .forEach(p -> {
         try { System.out.println(p + " : " + Files.size(p) + " octets"); }
         catch (IOException e) { }
     });
}
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Privilégie **NIO.2** : `Path.of(...)` + `Files.xxx(...)`.
- Lecture : `readString`, `readAllLines`, `lines` (streaming) ; écriture : `writeString`, `write`.
- **Toujours** un **try-with-resources** pour les flux/fichiers ouverts.
- `Files.list` / `Files.walk` parcourent dossiers (et sous-dossiers).
- La **sérialisation** (`Serializable`, `transient`) existe, mais préfère JSON/BDD en pratique.

---

[⬅️ Précédent](./24-concurrence.md) | [Sommaire](./README.md) | [Suivant : JDBC & bases de données ➡️](./26-jdbc.md)
