# Chapitre 27 — Tests unitaires avec JUnit

[⬅️ Précédent](./26-jdbc.md) | [Sommaire](./README.md) | [Suivant ➡️](./28-jvm-memoire.md)

---

## 🎯 Objectifs

- Comprendre pourquoi et comment tester son code.
- Écrire des tests avec **JUnit 5**.
- Utiliser les **assertions** et le cycle de vie des tests.
- Découvrir les tests paramétrés et le **mocking**.

---

## 1. Pourquoi écrire des tests ?

Un **test unitaire** est un petit programme qui vérifie qu'un morceau de code (souvent
une méthode) fait bien ce qu'il doit. Avantages :

- **Détecter les bugs tôt**, automatiquement.
- **Refactoriser sans peur** : si les tests passent toujours, rien n'est cassé.
- **Documenter** le comportement attendu.
- Indispensable en **entreprise** (intégration continue).

> 🧠 Tester manuellement à chaque modification est lent et faillible. Les tests
> automatisés s'exécutent en quelques secondes, autant de fois qu'on veut.

---

## 2. Installer JUnit 5

JUnit est une **bibliothèque** ; on l'ajoute via un outil de build. Avec **Maven**
(`pom.xml`) :

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.0</version>
    <scope>test</scope>
</dependency>
```

Avec **Gradle** (`build.gradle`) :

```groovy
testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'
test { useJUnitPlatform() }
```

> 💡 Les IDE (IntelliJ, VS Code) savent lancer les tests JUnit d'un clic.

---

## 3. Premier test

Supposons une classe à tester :

```java
public class Calculatrice {
    public int additionner(int a, int b) { return a + b; }
    public int diviser(int a, int b) {
        if (b == 0) throw new IllegalArgumentException("Division par zéro");
        return a / b;
    }
}
```

Le test (par convention dans `src/test/java`, classe `CalculatriceTest`) :

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatriceTest {

    @Test
    void additionDeuxNombres() {
        Calculatrice calc = new Calculatrice();
        int resultat = calc.additionner(2, 3);
        assertEquals(5, resultat);   // attendu, obtenu
    }
}
```

> 🧠 Reconnais-tu le `@Test` ? C'est exactement l'annotation qu'on a **reconstruite par
> réflexion** au chapitre 23. JUnit scanne tes classes et lance ces méthodes !

---

## 4. Les assertions

Une **assertion** vérifie une condition ; si elle est fausse, le test **échoue**.

| Assertion | Vérifie que… |
|-----------|--------------|
| `assertEquals(attendu, obtenu)` | les deux sont égaux |
| `assertNotEquals(a, b)` | ils diffèrent |
| `assertTrue(condition)` | la condition est vraie |
| `assertFalse(condition)` | la condition est fausse |
| `assertNull(x)` / `assertNotNull(x)` | x est null / non null |
| `assertThrows(Type.class, () -> ...)` | le code lance cette exception |
| `assertArrayEquals(a, b)` | deux tableaux identiques |

```java
@Test
void divisionParZeroLanceException() {
    Calculatrice calc = new Calculatrice();
    assertThrows(IllegalArgumentException.class, () -> calc.diviser(10, 0));
}

@Test
void plusieursVerifications() {
    Calculatrice calc = new Calculatrice();
    assertAll(
        () -> assertEquals(4, calc.additionner(2, 2)),
        () -> assertEquals(0, calc.additionner(-1, 1)),
        () -> assertTrue(calc.additionner(1, 1) > 0)
    );
}
```

> 💡 `assertEquals` prend l'**attendu en premier**, l'**obtenu en second**. Un 3e
> argument optionnel donne un message en cas d'échec.

---

## 5. Le cycle de vie : `@BeforeEach`, `@AfterEach`…

Pour éviter de répéter la préparation, JUnit fournit des hooks :

```java
import org.junit.jupiter.api.*;

class CompteTest {
    private Compte compte;

    @BeforeAll
    static void avantTout() { System.out.println("Une fois avant TOUS les tests"); }

    @BeforeEach
    void avantChaque() {
        compte = new Compte(100);   // état frais avant CHAQUE test
    }

    @Test
    void depotAugmenteSolde() {
        compte.deposer(50);
        assertEquals(150, compte.getSolde());
    }

    @Test
    void retraitDiminueSolde() {
        compte.retirer(30);
        assertEquals(70, compte.getSolde());   // 100, pas affecté par l'autre test
    }

    @AfterEach
    void apresChaque() { /* nettoyage éventuel */ }
}
```

> 🧠 **Chaque test doit être indépendant.** `@BeforeEach` recrée un état propre pour que
> l'ordre d'exécution n'ait aucune importance.

---

## 6. Tests paramétrés

Pour tester la même logique avec plusieurs jeux de données, sans dupliquer :

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.*;

class MathTest {

    @ParameterizedTest
    @ValueSource(ints = {2, 4, 6, 100})
    void cesNombresSontPairs(int n) {
        assertEquals(0, n % 2);
    }

    @ParameterizedTest
    @CsvSource({ "2, 3, 5", "0, 0, 0", "-1, 1, 0" })
    void additionnerPlusieursCas(int a, int b, int attendu) {
        assertEquals(attendu, new Calculatrice().additionner(a, b));
    }
}
```

---

## 7. Autres annotations utiles

```java
@DisplayName("L'addition gère les négatifs")   // nom lisible dans le rapport
@Test
void test() { }

@Disabled("bug #123, à corriger")              // test ignoré temporairement
@Test
void enAttente() { }

@Timeout(2)                                    // échoue si > 2 secondes
@Test
void doitEtreRapide() { }
```

---

## 8. Le *mocking* (notion)

Pour tester une classe **isolément** de ses dépendances (base de données, API…), on les
remplace par des **mocks** (objets simulés). La bibliothèque **Mockito** est la référence.

```java
import static org.mockito.Mockito.*;

@Test
void testAvecMock() {
    // On simule un DAO sans vraie base de données
    UtilisateurDAO daoMock = mock(UtilisateurDAO.class);
    when(daoMock.compter()).thenReturn(42);   // on programme sa réponse

    ServiceUtilisateur service = new ServiceUtilisateur(daoMock);
    assertEquals(42, service.nombreUtilisateurs());

    verify(daoMock).compter();   // vérifie que la méthode a bien été appelée
}
```

> 🧠 Le mocking permet des tests **rapides**, **isolés** et **déterministes**, sans
> dépendre d'infrastructures externes.

---

## 9. Le principe AAA et les bonnes pratiques

Structure un test en 3 temps — **Arrange, Act, Assert** :

```java
@Test
void exempleAAA() {
    // Arrange : préparer
    Calculatrice calc = new Calculatrice();
    // Act : exécuter l'action testée
    int resultat = calc.additionner(7, 8);
    // Assert : vérifier
    assertEquals(15, resultat);
}
```

✅ **Bonnes pratiques :**
- Un test = **un** comportement vérifié.
- Noms **explicites** (`retraitSuperieurAuSoldeEchoue`).
- Tests **indépendants** et **reproductibles**.
- Tester aussi les **cas limites** et les **erreurs**, pas seulement le cas nominal.

---

## 📝 Exercices

1. Écris une classe `Temperature` (Celsius ↔ Fahrenheit) et teste les conversions.
2. Teste qu'une méthode `racine(double)` lance bien une exception pour un négatif (`assertThrows`).
3. Avec `@BeforeEach`, prépare une liste partagée et écris deux tests indépendants.
4. Écris un test paramétré (`@CsvSource`) vérifiant qu'un nombre est premier sur plusieurs cas.

---

## 🧠 Ce qu'il faut retenir

- Un **test unitaire** vérifie automatiquement un comportement ; JUnit 5 est le standard.
- `@Test` marque une méthode de test ; les **assertions** (`assertEquals`, `assertThrows`…) valident.
- `@BeforeEach` recrée un **état propre** : les tests doivent être **indépendants**.
- Les tests **paramétrés** évitent la duplication ; le **mocking** (Mockito) isole des dépendances.
- Structure **Arrange-Act-Assert** ; teste les cas limites et les erreurs.

---

[⬅️ Précédent](./26-jdbc.md) | [Sommaire](./README.md) | [Suivant : JVM & mémoire ➡️](./28-jvm-memoire.md)
