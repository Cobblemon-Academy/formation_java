# Chapitre 24 — La Concurrence (Threads & multithreading)

[⬅️ Précédent](./23-reflexion.md) | [Sommaire](./README.md) | [Suivant ➡️](./25-io-fichiers.md)

---

## 🎯 Objectifs

- Comprendre threads, parallélisme et concurrence.
- Créer et lancer des threads.
- Identifier et résoudre les problèmes de **synchronisation**.
- Utiliser les outils modernes : `ExecutorService`, `Future`, `CompletableFuture`.
- Découvrir les **threads virtuels** (Java 21).

---

## 1. Pourquoi la concurrence ?

Un **thread** (fil d'exécution) est une suite d'instructions qui s'exécute. Par défaut,
ton programme a **un** thread (celui de `main`). Le **multithreading** permet d'exécuter
**plusieurs tâches en même temps** :

- exploiter les **plusieurs cœurs** du processeur (calculs en parallèle) ;
- rester **réactif** (ne pas figer l'interface pendant une tâche longue) ;
- gérer plusieurs **clients** simultanément (serveurs).

> ⚠️ La concurrence est l'un des sujets les **plus difficiles** de la programmation. Les
> bugs y sont sournois (non déterministes). Avance pas à pas.

---

## 2. Créer un thread

### Méthode 1 — avec un `Runnable` (recommandée)

```java
Runnable tache = () -> {
    for (int i = 0; i < 3; i++) {
        System.out.println("Thread : " + i);
    }
};

Thread t = new Thread(tache);
t.start();   // démarre le thread (⚠️ start(), pas run() !)

System.out.println("Main continue en parallèle");
```

> ⚠️ Appelle **`start()`** (qui lance un nouveau thread), **jamais `run()`** directement
> (qui exécuterait dans le thread courant, sans parallélisme).

### Méthode 2 — en héritant de `Thread`

```java
class MonThread extends Thread {
    public void run() {
        System.out.println("Exécution dans " + getName());
    }
}
new MonThread().start();
```

### `join` : attendre la fin d'un thread

```java
Thread t = new Thread(() -> { /* travail long */ });
t.start();
t.join();   // le thread courant attend que t soit terminé
System.out.println("t est fini");
```

---

## 3. Le problème : les conditions de course (*race conditions*)

Quand plusieurs threads modifient une **donnée partagée**, le résultat devient
imprévisible.

```java
class Compteur {
    int valeur = 0;
    void incrementer() { valeur++; }   // PAS thread-safe !
}
```

```java
Compteur c = new Compteur();
Runnable tache = () -> {
    for (int i = 0; i < 100_000; i++) c.incrementer();
};

Thread t1 = new Thread(tache);
Thread t2 = new Thread(tache);
t1.start(); t2.start();
t1.join();  t2.join();

System.out.println(c.valeur);   // ATTENDU 200000... mais souvent MOINS !
```

**Pourquoi ?** `valeur++` n'est pas atomique : c'est *lire → ajouter → écrire*. Deux
threads peuvent lire la même valeur en même temps et écraser le travail de l'autre.

---

## 4. La solution 1 : `synchronized`

Le mot-clé `synchronized` garantit qu'**un seul thread à la fois** exécute le bloc : on
parle de **verrou** (*lock*).

```java
class Compteur {
    private int valeur = 0;

    public synchronized void incrementer() {   // un seul thread à la fois
        valeur++;
    }

    public synchronized int getValeur() {
        return valeur;
    }
}
```

Maintenant le résultat est **toujours** 200000. On peut aussi synchroniser un **bloc** :

```java
private final Object verrou = new Object();
public void incrementer() {
    synchronized (verrou) {
        valeur++;
    }
}
```

---

## 5. La solution 2 : les classes atomiques

Pour les compteurs simples, `AtomicInteger` est plus performant que `synchronized` :

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger compteur = new AtomicInteger(0);
compteur.incrementAndGet();   // atomique, thread-safe
System.out.println(compteur.get());
```

### Collections thread-safe

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

// Au lieu de HashMap / ArrayList en contexte multithread :
var map = new ConcurrentHashMap<String, Integer>();
var liste = new CopyOnWriteArrayList<String>();
```

---

## 6. `volatile` et la visibilité

Un autre piège : un thread peut ne **pas voir** une modification faite par un autre (à
cause des caches CPU). `volatile` garantit la **visibilité** d'une variable entre threads.

```java
class Service {
    private volatile boolean actif = true;   // visible par tous les threads

    public void arreter() { actif = false; }

    public void boucle() {
        while (actif) {           // sans volatile, pourrait boucler à l'infini
            // travail
        }
    }
}
```

> 🧠 `volatile` assure la **visibilité**, pas l'**atomicité**. Pour `x++`, il faut quand
> même `synchronized` ou `Atomic*`.

---

## 7. L'approche moderne : `ExecutorService`

Créer des threads à la main est lourd. Un **pool de threads** (`ExecutorService`) les
réutilise et simplifie la gestion.

```java
import java.util.concurrent.*;

ExecutorService executor = Executors.newFixedThreadPool(4);   // 4 threads

// Soumettre des tâches
for (int i = 0; i < 10; i++) {
    final int num = i;
    executor.submit(() -> System.out.println("Tâche " + num
                          + " sur " + Thread.currentThread().getName()));
}

executor.shutdown();   // n'accepte plus de tâches, finit les en cours
executor.awaitTermination(1, TimeUnit.MINUTES);
```

### Récupérer un résultat avec `Future`

Une tâche qui **renvoie** une valeur utilise `Callable` ; on récupère le résultat via
`Future`.

```java
ExecutorService ex = Executors.newSingleThreadExecutor();

Future<Integer> futur = ex.submit(() -> {
    Thread.sleep(1000);
    return 42;
});

System.out.println("Calcul lancé...");
Integer resultat = futur.get();   // BLOQUE jusqu'à ce que le résultat soit prêt
System.out.println("Résultat : " + resultat);
ex.shutdown();
```

---

## 8. `CompletableFuture` : enchaîner l'asynchrone

`CompletableFuture` permet de composer des traitements asynchrones sans bloquer.

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture
    .supplyAsync(() -> "données")            // tâche async
    .thenApply(String::toUpperCase)          // transformer
    .thenApply(s -> s + " !")                // encore
    .thenAccept(System.out::println);        // consommer → DONNÉES !

// On peut combiner plusieurs futures, gérer les erreurs avec exceptionally(), etc.
```

---

## 9. Les threads virtuels (Java 21)

Nouveauté majeure : les **threads virtuels** sont des threads ultra-légers. On peut en
créer des **millions** (contre quelques milliers de threads classiques), idéal pour les
serveurs gérant énormément de connexions.

```java
// Un thread virtuel
Thread.startVirtualThread(() -> System.out.println("Léger !"));

// Un executor à threads virtuels (un thread virtuel par tâche)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        executor.submit(() -> { Thread.sleep(1000); return null; });
    }
}   // le try-with-resources attend la fin de toutes les tâches
```

> 🧠 Les threads virtuels rendent le code « bloquant » (simple à écrire) aussi
> performant que le code asynchrone complexe, pour les tâches d'**E/S**.

---

## 10. ⚠️ Bonnes pratiques

✅ **À faire :**
- Préférer `ExecutorService` aux threads créés à la main.
- Minimiser les données **partagées mutables**.
- Privilégier l'**immutabilité** (records, `final`) : pas de partage → pas de bug.
- Utiliser `AtomicInteger`, `ConcurrentHashMap`, etc.

❌ **À éviter :**
- Appeler `run()` au lieu de `start()`.
- Oublier de synchroniser un accès partagé.
- Les **interblocages** (*deadlocks*) : deux threads attendant chacun le verrou de l'autre.
- `Thread.sleep` pour « synchroniser » : c'est un anti-pattern.

---

## 📝 Exercices

1. Lance 3 threads qui affichent chacun leur nom 5 fois. Observe l'entrelacement.
2. Reproduis le bug de la *race condition*, puis corrige-le avec `synchronized`.
3. Utilise un `ExecutorService` (3 threads) pour calculer en parallèle les carrés de 1 à 10.
4. Avec `CompletableFuture`, simule deux appels lents qui s'additionnent, sans bloquer.

<details>
<summary>Corrigés (indications)</summary>

```java
// 1
for (int i = 1; i <= 3; i++) {
    final int id = i;
    new Thread(() -> {
        for (int j = 0; j < 5; j++) System.out.println("Thread " + id + " - " + j);
    }).start();
}

// 2 : voir sections 3 (bug) et 4 (correction avec synchronized).

// 3
ExecutorService ex = Executors.newFixedThreadPool(3);
List<Future<Integer>> futures = new ArrayList<>();
for (int i = 1; i <= 10; i++) {
    final int n = i;
    futures.add(ex.submit(() -> n * n));
}
for (Future<Integer> f : futures) System.out.println(f.get());
ex.shutdown();

// 4
var a = CompletableFuture.supplyAsync(() -> { sleep(500); return 10; });
var b = CompletableFuture.supplyAsync(() -> { sleep(500); return 20; });
a.thenCombine(b, Integer::sum).thenAccept(System.out::println);   // 30
```

</details>

---

## 🧠 Ce qu'il faut retenir

- Un **thread** exécute du code ; le multithreading permet le **parallélisme**.
- Lance un thread avec **`start()`** (pas `run()`).
- Les données partagées mutables créent des **race conditions** → `synchronized`, `Atomic*`, collections concurrentes.
- `volatile` assure la **visibilité**, pas l'atomicité.
- Préfère **`ExecutorService`** / `Future` / `CompletableFuture` aux threads bruts.
- Les **threads virtuels** (Java 21) permettent une concurrence massive et simple.

---

[⬅️ Précédent](./23-reflexion.md) | [Sommaire](./README.md) | [Suivant : E/S et fichiers ➡️](./25-io-fichiers.md)
