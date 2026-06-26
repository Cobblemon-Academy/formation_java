# Chapitre 00 — Introduction & Installation

[⬅️ Sommaire](./README.md) | [Chapitre suivant ➡️](./01-structure-programme.md)

---

## 🎯 Objectifs du chapitre

- Comprendre ce qu'est Java et à quoi il sert.
- Installer le **JDK** (le kit de développement Java).
- Vérifier que tout fonctionne.
- Écrire et exécuter ton **tout premier programme**.

---

## 1. Qu'est-ce que Java ?

**Java** est un **langage de programmation** créé en 1995. C'est aujourd'hui l'un des
langages les plus utilisés au monde. On l'utilise pour :

- des **applications d'entreprise** (banques, assurances…),
- des **applications Android**,
- des **sites web** côté serveur,
- des **logiciels** de toutes sortes.

### Pourquoi Java est populaire ?

- **« Écris une fois, exécute partout »** : un programme Java fonctionne sur Windows, Mac et Linux sans le réécrire.
- Il est **robuste** et **structuré** : idéal pour apprendre les bonnes pratiques.
- Il dispose d'une **énorme communauté** et de beaucoup de ressources.

### Comment Java fonctionne ? (en une image)

```
Ton code (.java)  ──compilation──▶  Bytecode (.class)  ──exécution──▶  La JVM le lit
   « Hello.java »      (javac)          « Hello.class »      (java)       et lance le programme
```

- Tu écris du **code source** dans un fichier `.java`.
- Le **compilateur** (`javac`) le transforme en **bytecode** (`.class`).
- La **JVM** (Java Virtual Machine) exécute ce bytecode sur n'importe quel système.

> 🧠 **À retenir :** c'est cette JVM qui permet à Java de fonctionner « partout ».

---

## 2. Les mots à connaître

| Terme | Signification |
|-------|---------------|
| **JDK** | *Java Development Kit* — l'outil pour **développer** (contient le compilateur). C'est ce qu'on installe. |
| **JRE** | *Java Runtime Environment* — juste pour **exécuter** des programmes Java. |
| **JVM** | *Java Virtual Machine* — le moteur qui exécute le bytecode. |
| **javac** | La commande pour **compiler** ton code. |
| **java** | La commande pour **exécuter** ton code. |

> 👉 Pour cette formation, tu as seulement besoin d'installer le **JDK**.

---

## 3. Installer le JDK

Nous allons installer une version **LTS** (*Long Term Support*, supportée longtemps),
par exemple **Java 21**.

### Option A — Télécharger depuis un fournisseur (recommandé pour débuter)

1. Va sur **[https://adoptium.net](https://adoptium.net)** (distribution gratuite et fiable « Temurin »).
2. Choisis la version **21 (LTS)** et ton système d'exploitation.
3. Télécharge l'installeur et lance-le.
4. **Important (Windows) :** pendant l'installation, coche l'option
   **« Add to PATH »** (ajouter au PATH) et **« Set JAVA_HOME »** si proposé.

### Option B — Via un gestionnaire de paquets

- **Windows (avec winget) :**
  ```powershell
  winget install EclipseAdoptium.Temurin.21.JDK
  ```
- **macOS (avec Homebrew) :**
  ```bash
  brew install openjdk@21
  ```
- **Linux (Debian/Ubuntu) :**
  ```bash
  sudo apt update
  sudo apt install openjdk-21-jdk
  ```

---

## 4. Vérifier l'installation

Ouvre un **terminal** :

- **Windows :** menu Démarrer → tape `PowerShell` → Entrée.
- **macOS :** ouvre l'application **Terminal**.
- **Linux :** ouvre ton terminal habituel.

Tape ces deux commandes, l'une après l'autre :

```bash
java -version
javac -version
```

Tu devrais voir quelque chose comme :

```
openjdk version "21.0.2" 2024-01-16
javac 21.0.2
```

✅ Si les **deux** commandes affichent un numéro de version, **l'installation est réussie !**

❌ Si tu vois une erreur du type *« commande introuvable »* :
- Ferme et rouvre le terminal (les changements de PATH ne s'appliquent qu'aux nouvelles fenêtres).
- Réinstalle en cochant bien **« Add to PATH »**.
- Sur Windows, redémarre l'ordinateur si besoin.

---

## 5. Choisir un éditeur de code

Pour écrire ton code, tu as besoin d'un éditeur. Deux choix recommandés :

### Pour débuter en douceur : **Visual Studio Code (VS Code)**
1. Télécharge-le sur [https://code.visualstudio.com](https://code.visualstudio.com).
2. Installe l'extension **« Extension Pack for Java »** (de Microsoft).
3. Léger, simple, parfait pour apprendre.

### Pour aller plus loin plus tard : **IntelliJ IDEA Community**
- Gratuit, très puissant, conçu spécifiquement pour Java.
- Télécharge la version **Community** sur [https://www.jetbrains.com/idea](https://www.jetbrains.com/idea).

> 💡 Pour les premiers chapitres, **un simple éditeur de texte + le terminal suffisent**.
> Tu n'as même pas besoin d'un éditeur sophistiqué pour démarrer.

---

## 6. 🎉 Ton premier programme

On va afficher le grand classique : **« Hello World »** (« Bonjour le monde »).

### Étape 1 — Créer le fichier

Crée un dossier pour ta formation, par exemple `mon-java`, et dedans un fichier nommé
**exactement** `Hello.java` (la majuscule et l'orthographe sont importantes !).

Mets ce contenu dedans :

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World !");
    }
}
```

### Étape 2 — Compiler

Dans le terminal, place-toi dans le dossier puis tape :

```bash
javac Hello.java
```

Si tout va bien, **rien ne s'affiche** (pas d'erreur = bon signe) et un fichier
`Hello.class` apparaît à côté.

### Étape 3 — Exécuter

```bash
java Hello
```

> ⚠️ Note : on écrit `java Hello` **sans** le `.class` et **sans** le `.java`.

Résultat :

```
Hello World !
```

🎊 **Bravo, tu viens d'exécuter ton premier programme Java !**

---

## 7. ⚡ Astuce : exécuter sans compiler (Java moderne)

Depuis Java 11, tu peux lancer un fichier directement, sans l'étape `javac` :

```bash
java Hello.java
```

C'est pratique pour tester rapidement. Mais comprendre les **deux étapes**
(compiler puis exécuter) reste important : on les détaille au chapitre suivant.

---

## 📝 Exercices

### Exercice 1
Modifie le programme pour qu'il affiche ton prénom, par exemple :
`Bonjour, je m'appelle Marie !`

### Exercice 2
Ajoute une **deuxième ligne** d'affichage qui dit :
`J'apprends Java !`
(Indice : tu peux utiliser une deuxième fois `System.out.println(...)`.)

### Exercice 3
Que se passe-t-il si tu nommes ton fichier `hello.java` (avec un petit `h`) mais
que la classe s'appelle `Hello` ? Essaie, observe le message d'erreur, puis corrige.

---

## ✅ Corrigés

<details>
<summary>Voir les corrigés</summary>

**Exercice 1 :**
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Bonjour, je m'appelle Marie !");
    }
}
```

**Exercice 2 :**
```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Bonjour, je m'appelle Marie !");
        System.out.println("J'apprends Java !");
    }
}
```

**Exercice 3 :**
Le fichier `.java` et la classe `public` doivent porter **le même nom**, avec la même
casse (majuscules/minuscules). Si la classe est `Hello`, le fichier **doit** s'appeler
`Hello.java`. Sinon, le compilateur affiche une erreur du type :
`class Hello is public, should be declared in a file named Hello.java`.

</details>

---

## 🧠 Ce qu'il faut retenir

- Java = un langage qui fonctionne **partout** grâce à la **JVM**.
- On installe le **JDK** pour développer.
- On **compile** avec `javac`, on **exécute** avec `java`.
- Le fichier doit porter le **même nom** que la classe `public`.
- Tout programme commence dans la méthode `main`.

---

[⬅️ Sommaire](./README.md) | [Chapitre suivant : Structure d'un programme ➡️](./01-structure-programme.md)
