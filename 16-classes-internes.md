# Chapitre 16 — Classes internes, imbriquées et anonymes

[⬅️ Précédent](./15-pour-aller-plus-loin.md) | [Sommaire](./README.md) | [Suivant ➡️](./17-interfaces-fonctionnelles-lambdas.md)

> 🎓 **Section avancée.** À partir d'ici, on suppose que tu maîtrises bien les chapitres
> 00 à 15 (POO, collections, exceptions). On monte en niveau.

---

## 🎯 Objectifs

- Comprendre les 4 types de classes « non top-level ».
- Savoir quand utiliser une classe imbriquée, interne, locale ou anonyme.
- Comprendre la capture de variables et `final`.

---

## 1. Pourquoi des classes dans des classes ?

Jusqu'ici, chaque classe vivait dans son propre fichier. Mais Java permet de **déclarer
une classe à l'intérieur d'une autre**. On le fait quand une classe n'a de sens que dans
le contexte d'une autre (encapsulation forte, regroupement logique).

Il existe **4 variantes** :

| Type | Déclarée… | `static` ? | Accès à l'objet englobant |
|------|-----------|-----------|---------------------------|
| Classe imbriquée statique | dans une classe | oui | non |
| Classe interne (inner) | dans une classe | non | **oui** |
| Classe locale | dans une méthode | non | oui (variables `final`) |
| Classe anonyme | à la volée | non | oui (variables `final`) |

---

## 2. Classe imbriquée statique (*static nested class*)

C'est une classe « rangée » à l'intérieur d'une autre, sans lien avec une instance.

```java
public class Reseau {
    static class Adresse {       // imbriquée statique
        String ip;
        Adresse(String ip) { this.ip = ip; }
    }

    public static void main(String[] args) {
        Reseau.Adresse a = new Reseau.Adresse("192.168.0.1");
        System.out.println(a.ip);
    }
}
```

> 💡 Usage typique : un `Node` à l'intérieur d'une `LinkedList`, un `Builder` à
> l'intérieur de sa classe. On l'utilise pour **organiser** et **cacher** des détails.

---

## 3. Classe interne (*inner class*)

Une classe interne (non `static`) est **liée à une instance** de la classe englobante.
Elle peut accéder à **tous** ses attributs, même `private`.

```java
public class Voiture {
    private String marque = "Renault";

    class Moteur {                       // inner class (non static)
        void demarrer() {
            // accès direct à l'attribut privé de Voiture !
            System.out.println("Moteur de la " + marque + " démarre.");
        }
    }

    public static void main(String[] args) {
        Voiture v = new Voiture();
        Voiture.Moteur m = v.new Moteur();   // syntaxe spéciale : v.new
        m.demarrer();                         // Moteur de la Renault démarre.
    }
}
```

> 🧠 Une instance de `Moteur` ne peut exister **que** rattachée à une `Voiture`. D'où la
> syntaxe `v.new Moteur()`.

---

## 4. Classe locale

Déclarée **dans une méthode**, elle n'existe que là. Rare, mais utile pour un type
jetable propre à un traitement.

```java
public class Calcul {
    public void traiter() {
        class Resultat {                 // classe locale
            int valeur;
            Resultat(int v) { valeur = v; }
        }
        Resultat r = new Resultat(42);
        System.out.println(r.valeur);
    }
}
```

---

## 5. Classe anonyme (*anonymous class*)

C'est la plus utilisée des quatre. Elle permet de créer **une classe et un objet en
même temps**, sans lui donner de nom. Idéal pour implémenter une interface « sur place ».

```java
public interface Salutation {
    void direBonjour();
}
```

```java
// Sans classe anonyme : il faudrait créer une classe dédiée.
// Avec classe anonyme :
Salutation s = new Salutation() {
    @Override
    public void direBonjour() {
        System.out.println("Bonjour depuis une classe anonyme !");
    }
};
s.direBonjour();
```

Très fréquent pour les **comparateurs**, les **écouteurs d'événements**, etc. :

```java
import java.util.Arrays;
import java.util.Comparator;

String[] mots = {"banane", "kiwi", "pomme"};

// Trier par longueur avec un comparateur anonyme
Arrays.sort(mots, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
});
System.out.println(Arrays.toString(mots));   // [kiwi, pomme, banane]
```

> 💡 Au chapitre suivant, on verra que les **lambdas** remplacent élégamment ces classes
> anonymes quand l'interface n'a **qu'une seule méthode**.

---

## 6. La capture de variables et `final`

Une classe locale ou anonyme peut utiliser les variables de la méthode qui l'entoure,
mais **seulement si elles sont `final` ou « effectivement finales »** (jamais réassignées).

```java
public void exemple() {
    int compteur = 10;         // effectivement final (pas réassigné)

    Runnable r = new Runnable() {
        @Override
        public void run() {
            System.out.println(compteur);   // OK : capture autorisée
        }
    };
    r.run();
    // compteur = 20;  ❌ si on décommente, la capture ci-dessus devient invalide
}
```

> 🧠 **Pourquoi ?** L'objet créé peut survivre à la méthode. Java capture donc une
> **copie figée** de la variable. Pour garantir la cohérence, elle ne doit pas changer.

---

## 🧠 Ce qu'il faut retenir

- 4 types : imbriquée **static**, **interne**, **locale**, **anonyme**.
- L'imbriquée statique organise le code ; l'interne accède à l'objet englobant.
- La classe **anonyme** crée classe + objet en une fois (souvent pour une interface).
- Les variables capturées doivent être **final / effectivement finales**.
- Les **lambdas** (chapitre 17) remplacent souvent les classes anonymes.

---

[⬅️ Précédent](./15-pour-aller-plus-loin.md) | [Sommaire](./README.md) | [Suivant : Interfaces fonctionnelles & lambdas ➡️](./17-interfaces-fonctionnelles-lambdas.md)
