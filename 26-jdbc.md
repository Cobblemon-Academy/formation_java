# Chapitre 26 — JDBC : Java et les bases de données

[⬅️ Précédent](./25-io-fichiers.md) | [Sommaire](./README.md) | [Suivant ➡️](./27-tests-junit.md)

---

## 🎯 Objectifs

- Comprendre comment Java communique avec une base de données.
- Établir une **connexion** JDBC.
- Exécuter des requêtes (SELECT, INSERT, UPDATE, DELETE).
- Utiliser les **PreparedStatement** (sécurité anti-injection SQL).
- Structurer l'accès aux données avec le pattern **DAO**.

---

## 1. Qu'est-ce que JDBC ?

**JDBC** (*Java DataBase Connectivity*) est l'API standard pour dialoguer avec une base
de données relationnelle (MySQL, PostgreSQL, SQLite, Oracle…) depuis Java.

```
Ton code Java  ──▶  JDBC (API standard)  ──▶  Pilote (driver)  ──▶  Base de données
```

Chaque base a un **pilote** (un `.jar`) à ajouter au projet. On illustre avec **SQLite**
(simple, fichier unique, pas de serveur à installer).

> 💡 Pour exécuter ces exemples, il faut le driver dans le classpath, ex. :
> `java -cp ".;sqlite-jdbc.jar" MonProgramme` (Windows) ou `:` au lieu de `;` sous Unix.

---

## 2. Se connecter à la base

`DriverManager.getConnection(url)` ouvre une connexion. L'URL identifie la base.

```java
import java.sql.*;

String url = "jdbc:sqlite:ma_base.db";   // fichier SQLite (créé s'il n'existe pas)

try (Connection conn = DriverManager.getConnection(url)) {
    System.out.println("Connexion réussie !");
} catch (SQLException e) {
    System.out.println("Erreur : " + e.getMessage());
}
```

Exemples d'URL :
- SQLite : `jdbc:sqlite:ma_base.db`
- MySQL : `jdbc:mysql://localhost:3306/ma_base`
- PostgreSQL : `jdbc:postgresql://localhost:5432/ma_base`

> 🧠 La `Connection` est une **ressource** : ouvre-la dans un try-with-resources pour
> qu'elle se ferme toute seule.

---

## 3. Créer une table et exécuter du SQL simple

`Statement.execute(...)` pour le DDL (CREATE, DROP…) :

```java
try (Connection conn = DriverManager.getConnection(url);
     Statement stmt = conn.createStatement()) {

    stmt.execute("""
        CREATE TABLE IF NOT EXISTS utilisateurs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nom TEXT NOT NULL,
            age INTEGER
        )
        """);
    System.out.println("Table prête.");
}
```

---

## 4. ⚠️ Insérer : pourquoi `PreparedStatement` ?

❌ **À NE JAMAIS FAIRE** — concaténer les valeurs dans le SQL :

```java
String nom = saisieUtilisateur;
stmt.execute("INSERT INTO utilisateurs(nom) VALUES('" + nom + "')");
// 💥 INJECTION SQL : si nom = "x'); DROP TABLE utilisateurs;--" → catastrophe
```

✅ **La bonne méthode** — `PreparedStatement` avec des `?` (paramètres) :

```java
String sql = "INSERT INTO utilisateurs(nom, age) VALUES(?, ?)";

try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, "Alice");   // remplace le 1er ?
    ps.setInt(2, 30);           // remplace le 2e ?
    ps.executeUpdate();         // pour INSERT/UPDATE/DELETE
}
```

> 🧠 Le `PreparedStatement` **échappe** automatiquement les valeurs : l'injection SQL
> devient impossible. **Utilise-le systématiquement** dès qu'il y a des données variables.
> Bonus : il est aussi plus **performant** (requête précompilée).

---

## 5. Lire des données (SELECT) avec `ResultSet`

`executeQuery(...)` renvoie un `ResultSet` qu'on parcourt ligne par ligne.

```java
String sql = "SELECT id, nom, age FROM utilisateurs WHERE age >= ?";

try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 18);

    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {                       // avance d'une ligne
            int id = rs.getInt("id");
            String nom = rs.getString("nom");
            int age = rs.getInt("age");
            System.out.printf("#%d %s (%d ans)%n", id, nom, age);
        }
    }
}
```

- `rs.next()` : passe à la ligne suivante, renvoie `false` à la fin.
- `rs.getInt("colonne")` / `getString(...)` / `getDouble(...)` : lire une valeur.

---

## 6. Mettre à jour et supprimer

```java
// UPDATE
try (PreparedStatement ps = conn.prepareStatement(
        "UPDATE utilisateurs SET age = ? WHERE nom = ?")) {
    ps.setInt(1, 31);
    ps.setString(2, "Alice");
    int lignes = ps.executeUpdate();
    System.out.println(lignes + " ligne(s) modifiée(s)");
}

// DELETE
try (PreparedStatement ps = conn.prepareStatement(
        "DELETE FROM utilisateurs WHERE id = ?")) {
    ps.setInt(1, 5);
    ps.executeUpdate();
}
```

---

## 7. Les transactions

Une **transaction** regroupe plusieurs opérations en un **tout indivisible** : soit tout
réussit (`commit`), soit tout est annulé (`rollback`). Essentiel pour la cohérence (ex.
virement bancaire).

```java
try {
    conn.setAutoCommit(false);   // début de la transaction manuelle

    // Débit
    try (PreparedStatement ps1 = conn.prepareStatement(
            "UPDATE comptes SET solde = solde - ? WHERE id = ?")) {
        ps1.setDouble(1, 100); ps1.setInt(2, 1);
        ps1.executeUpdate();
    }
    // Crédit
    try (PreparedStatement ps2 = conn.prepareStatement(
            "UPDATE comptes SET solde = solde + ? WHERE id = ?")) {
        ps2.setDouble(1, 100); ps2.setInt(2, 2);
        ps2.executeUpdate();
    }

    conn.commit();    // ✅ tout valider
} catch (SQLException e) {
    conn.rollback();  // ❌ tout annuler en cas d'erreur
}
```

---

## 8. Structurer : le pattern DAO

Mélanger SQL et logique métier devient vite ingérable. Le pattern **DAO** (*Data Access
Object*) **isole** l'accès aux données dans des classes dédiées.

```java
public record Utilisateur(int id, String nom, int age) { }

public class UtilisateurDAO {
    private final String url = "jdbc:sqlite:ma_base.db";

    public void ajouter(Utilisateur u) throws SQLException {
        String sql = "INSERT INTO utilisateurs(nom, age) VALUES(?, ?)";
        try (Connection c = DriverManager.getConnection(url);
             PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, u.nom());
            ps.setInt(2, u.age());
            ps.executeUpdate();
        }
    }

    public List<Utilisateur> listerTous() throws SQLException {
        List<Utilisateur> resultat = new ArrayList<>();
        String sql = "SELECT id, nom, age FROM utilisateurs";
        try (Connection c = DriverManager.getConnection(url);
             Statement st = c.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            while (rs.next()) {
                resultat.add(new Utilisateur(
                    rs.getInt("id"), rs.getString("nom"), rs.getInt("age")));
            }
        }
        return resultat;
    }
}
```

Le reste de l'application ne voit **que** des objets `Utilisateur`, jamais de SQL :

```java
UtilisateurDAO dao = new UtilisateurDAO();
dao.ajouter(new Utilisateur(0, "Bob", 25));
dao.listerTous().forEach(System.out::println);
```

---

## 9. Et au-delà : les ORM

En entreprise, on utilise souvent un **ORM** (*Object-Relational Mapping*) comme
**Hibernate / JPA** ou **Spring Data JPA**, qui génèrent le SQL automatiquement à partir
d'objets annotés (`@Entity`, `@Id`…). JDBC reste la **fondation** : le comprendre aide à
comprendre ce que font ces outils par-dessus.

---

## 📝 Exercices

1. Crée une base SQLite avec une table `produits(id, nom, prix)` et insère 3 produits via `PreparedStatement`.
2. Affiche tous les produits dont le prix dépasse une valeur saisie.
3. Écris un `ProduitDAO` avec `ajouter`, `listerTous`, `supprimer(id)`.
4. Implémente une transaction qui insère 2 produits et fait un `rollback` si l'un échoue.

---

## 🧠 Ce qu'il faut retenir

- **JDBC** = l'API standard Java pour les bases de données (via un **driver**).
- `Connection` → `PreparedStatement` → `executeUpdate()` / `executeQuery()` → `ResultSet`.
- **Toujours** `PreparedStatement` avec `?` : sécurité **anti-injection SQL**.
- `rs.next()` parcourt les résultats ; `setAutoCommit(false)` + `commit`/`rollback` = transactions.
- Le pattern **DAO** isole le SQL ; les **ORM** (Hibernate/JPA) l'automatisent.

---

[⬅️ Précédent](./25-io-fichiers.md) | [Sommaire](./README.md) | [Suivant : Tests unitaires (JUnit) ➡️](./27-tests-junit.md)
