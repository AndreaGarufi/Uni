# Java Funzionale: Lambda, Riferimenti e Stream (Cap. 6)

> [!abstract] Paradigma Dichiarativo vs Imperativo
> A partire da **Java 8**, lo stile funzionale affianca la OOP: invece di descrivere *come* iterare passo-passo (cicli esterni, flag, accumulatori mutabili), si dichiara *che cosa* ottenere delegando l'iterazione alla libreria tramite **espressioni lambda** e **stream**.

---

## 1. Sintassi delle Espressioni Lambda

Una **lambda** è una funzione anonima che implementa l'unico metodo astratto di un'interfaccia funzionale (`@FunctionalInterface`). Il tipo dei parametri viene ricavato dal contesto tramite **inferenza del tipo**.

**Forma generale:** `parametri -> corpo`

| Variante Sintattica | Esempio | Spiegazione | Caso d'Uso |
| :--- | :--- | :--- | :--- |
| **Nessun parametro** | `() -> System.out.println("Buongiorno")` | Parentesi tonde vuote **obbligatorie**. | `Supplier<T>` (es. `() -> Math.random()`) o `Runnable`. |
| **Parametro singolo (inferito)** | `s -> System.out.println("Ciao " + s)` | Con un solo parametro e tipo inferito, si omettono sia il tipo sia le parentesi. | Predicati (`x -> x >= 0`), trasformazioni (`x -> x.length()`), consumatori. |
| **Parametri multipli** | `(x, y) -> x + y` | Con due o più parametri le parentesi tonde sono **obbligatorie**. | Accumulatori binari (`reduce`), confronti (`Comparator`). |
| **Corpo a singola espressione** | `(acc, eta) -> acc + eta` | Restituisce automaticamente il valore dell'espressione senza graffe né `return`. | Calcoli brevi, condizioni booleane, proiezioni di campi. |
| **Corpo multi-istruzione** | `(x, y) -> { System.out.println("x: " + x); return x + y; }` | Richiede parentesi graffe `{ ... }` e la parola chiave `return` esplicita se restituisce un valore. | Logica articolata, debug/stampa prima del calcolo. |

> [!warning] Funzioni Pure ed Effetti Collaterali
> Una funzione è **pura** se, a parità di ingressi, restituisce sempre lo stesso risultato e non produce effetti osservabili esterni (nessuna modifica a stato mutabile condiviso, nessun I/O).
> * `$(x, y) -> x + y$` su numeri è **pura**.
> * La sintassi lambda in Java **non garantisce la purezza**: evitare modifiche a variabili esterne, specialmente negli stream paralleli.

---

## 2. Riferimenti a Metodi e Costruttori (`::`)

L'operatore `::` indica un comportamento esistente senza invocarlo immediatamente, rendendo più compatte le lambda che si limitano a inoltrare una chiamata.

| Forma | Sintassi | Equivalente Lambda | Spiegazione e Caso d'Uso |
| :--- | :--- | :--- | :--- |
| **Metodo statico** | `Classe::metodoStatico` | `(a, b) -> Classe.metodoStatico(a, b)` | Passa tutti gli argomenti al metodo statico. Es. `Integer::sum`, `Float::sum`, `Persona::getMax`, `Math::random`. |
| **Metodo di una specifica istanza** | `istanza::metodo` | `x -> istanza.metodo(x)` | Invoca il metodo sull'oggetto già esistente. Es. `System.out::println` in `forEach` o `peek`. |
| **Metodo di istanza di un tipo arbitrario** | `Classe::metodoDiIstanza` | `obj -> obj.metodoDiIstanza()` | Il primo argomento diventa il ricevente della chiamata. Es. `Persona::getEta`, `String::length`, `String::toUpperCase`. |
| **Costruttore** | `Classe::new` | `() -> new Classe()` | Ritarda la creazione dell'oggetto fino alla chiamata (es. `Supplier<Prodotto> s = ProdottoA::new;` oppure `ArrayList::new`). |

---

## 3. Interfacce Funzionali Principali

Un'**interfaccia funzionale** dichiara un solo metodo astratto (eventuali metodi `default` non contano). Le **funzioni di ordine superiore** accettano o restituiscono queste interfacce.

| Interfaccia | Metodo Astratto | Firma Logica | Spiegazione | Esempio & Uso nelle Pipeline |
| :--- | :--- | :--- | :--- | :--- |
| `Predicate<T>` | `test(T)` | $T \rightarrow \text{boolean}$ | Valuta una condizione booleana su un elemento. | `x -> x >= 0` (usato in `filter`) |
| `Function<T, R>` | `apply(T)` | $T \rightarrow R$ | Trasforma un elemento di tipo $T$ in un risultato di tipo $R$. | `x -> x.length()` (usato in `map`) |
| `Supplier<T>` | `get()` | $() \rightarrow T$ | Non riceve input e produce/fornisce un valore di tipo $T$. | `() -> Math.random()` (usato in `Stream.generate`, factory) |
| `Consumer<T>` | `accept(T)` | $T \rightarrow \text{void}$ | Riceve un elemento ed esegue un'azione senza restituire nulla. | `s -> System.out.print(s)` (usato in `forEach`, `peek`) |
| `Comparator<T>` | `compare(T, T)` | $(T, T) \rightarrow \text{int}$ | Stabilisce l'ordine tra due oggetti ($<0$, $0$, $>0$). | `Comparator.comparing(Persona::getEta)` (usato in `sorted`, `max`) |
| `BinaryOperator<T>` | `apply(T, T)` | $(T, T) \rightarrow T$ | Combina due valori dello stesso tipo in uno solo. | `(acc, v) -> acc + v` (usato in `reduce`) |

### Confronto: Classi vs Lambda (Stesso Contratto)
```java
@FunctionalInterface
interface Hello { void greetings(String s); }

// 1. Classe nominata:   new Sera(new Saluti());
// 2. Classe anonima:    new Sera(new Hello() { public void greetings(String s) { System.out.println("Ciao, " + s); } });
// 3. Espressione lambda:
Sera sr = new Sera(s -> System.out.println("Ciao, " + s));
```

---

## 4. Pipeline di Stream: Sorgenti, Operazioni Intermedie e Terminali

Uno `Stream<T>` è un flusso di elementi (non un contenitore dati) elaborato lungo una **pipeline**: `Sorgente` $\rightarrow$ `0..N Operazioni Intermedie (lazy)` $\rightarrow$ `1 Operazione Terminale (eager)`.

### A. Sorgenti dello Stream
* **Da Collection:** `lista.stream()` (sequenziale) oppure `lista.parallelStream()` (parallelo).
* **Da valori espliciti:** `Stream.of("a", "b", "c")` o liste immutabili `List.of(...)`.
* **Sequenza infinita iterativa:** `Stream.iterate(seme, f)` — produce `seme`, `f(seme)`, `f(f(seme))`... (es. `Stream.iterate(2, n -> n * 2).limit(10)`).
* **Sequenza infinita da generatore:** `Stream.generate(supplier)` — valori indipendenti (es. `Stream.generate(Math::random).limit(5)`).
* **Intervalli primitivi:** `IntStream.range(a, b)` ($b$ escluso) e `IntStream.rangeClosed(a, b)` ($b$ incluso).

### B. Operazioni Intermedie (Lazy — restituiscono uno Stream)

| Operazione | Parametro | Stato | Spiegazione e Caso d'Uso |
| :--- | :--- | :--- | :--- |
| `filter(p)` | `Predicate<T>` | Stateless | Seleziona solo gli elementi per cui `p.test(e)` è `true`. Es. `.filter(s -> s.length() == 5)` |
| `map(f)` | `Function<T, R>` | Stateless | Trasformazione 1-a-1 di ogni elemento (può cambiare il tipo). Es. `.map(Persona::getEta)` |
| `sorted(c)` | `Comparator<T>` | **Stateful** | Ordina gli elementi secondo il comparatore. Es. `.sorted(Comparator.comparing(Persona::nome))` |
| `distinct()` | — | **Stateful** | Rimuove i duplicati confrontando gli elementi tramite `equals()`. |
| `limit(k)` | `long k` | **Stateful** (short-circuit) | Tronca il flusso al più a $k$ elementi. Indispensabile per rendere finiti `iterate` e `generate`. |
| `peek(c)` | `Consumer<T>` | Stateless | Esegue un'azione su ogni elemento senza alterare lo stream. Usato solo per **debug** della pipeline. |
| `mapToInt(f)` | `ToIntFunction<T>` | Stateless | Converte uno `Stream<T>` in un `IntStream` primitivo (evita boxing). Es. `.mapToInt(String::length)` |
| `mapToObj(f)` | `IntFunction<R>` | Stateless | Converte un `IntStream` in uno `Stream<R>` di oggetti. Es. `.mapToObj(i -> amici.get(i))` |
| `boxed()` | — | Stateless | Converte un `IntStream` in `Stream<Integer>`. |

> [!tip] Stateless vs Stateful e Valutazione Lazy
> * **Stateless** (`filter`, `map`, `peek`): elaborano ogni elemento in isolamento senza memoria degli altri.
> * **Stateful** (`sorted`, `distinct`, `limit`): richiedono stato sull'insieme degli elementi attraversati.
> * **Lazy**: le operazioni intermedie non eseguono alcun calcolo finché non viene invocata un'operazione terminale; gli elementi attraversano la catena uno per uno (evitando strutture intermedie inutili).

### C. Operazioni Terminali (Eager — consumano lo Stream)

| Operazione        | Parametro                | Tipo Ritorno              | Spiegazione e Caso d'Uso                                                                                                                                         |
| :---------------- | :----------------------- | :------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `toList()`        | —                        | `List<T>`                 | Materializza lo stream in una lista **non modificabile** (da Java 16).                                                                                           |
| `collect(col)`    | `Collector`              | `R` (es. `List<T>`)       | Raccoglie gli elementi: `Collectors.toList()` oppure `Collectors.toCollection(ArrayList::new)` per avere un `ArrayList` modificabile.                            |
| `reduce(id, acc)` | `T`, `BinaryOperator<T>` | `T`                       | Riduce a un singolo valore partendo dall'identità $I$: $a_0 = I$, $a_i = g(a_{i-1}, v_i)$. Se lo stream è vuoto restituisce `id`. Es. `.reduce(0, Integer::sum)` |
| `reduce(acc)`     | `BinaryOperator<T>`      | `Optional<T>`             | Riduce senza valore iniziale; restituisce `Optional` vuoto se lo stream è vuoto. Es. `.reduce(Persona::getMax)`                                                  |
| `forEach(c)`      | `Consumer<T>`            | `void`                    | Esegue un effetto finale su ciascun elemento. Es. `.forEach(System.out::println)`                                                                                |
| `count()`         | —                        | `long`                    | Conta gli elementi che raggiungono il termine della pipeline.                                                                                                    |
| `max(comp)`       | `Comparator<T>`          | `Optional<T>`             | Trova l'elemento massimo secondo il criterio. Es. `.max(Comparator.comparingInt(Persona::getEta))`                                                               |
| `findFirst()`     | —                        | `Optional<T>`             | **Short-circuiting**: restituisce il primo elemento rispettando l'ordine d'incontro.                                                                             |
| `findAny()`       | —                        | `Optional<T>`             | **Short-circuiting**: restituisce un elemento qualsiasi (più flessibile in parallelo).                                                                           |
| `sum()`           | —                        | `int` / `long` / `double` | Disponibile solo sugli stream primitivi (`IntStream`, `LongStream`, `DoubleStream`).                                                                             |

---

## 5. Casi d'Uso Pratici (Esempi del Capitolo 6)

### 1. Selezione, Ordinamento e Stampa su Record
```java
record Persona(String nome, int eta, String ruolo) {}

team.stream()
    .filter(p -> p.eta() < 26)
    .filter(p -> p.ruolo().equals("Programmer"))
    .sorted(Comparator.comparing(Persona::nome))
    .forEach(p -> System.out.print(p.nome() + " "));
```

### 2. Trasformazione e Riduzione (Somma e Massimo)
```java
// Somma delle età (map + reduce con identità)
int sommaEta = amici.stream()
    .map(Persona::getEta)
    .reduce(0, Integer::sum);

// Massimo con filtro e gestione Optional
Optional<Persona> pmax = amici.stream()
    .filter(p -> p.getEta() < 20)
    .max(Comparator.comparingInt(Persona::getEta));

pmax.ifPresent(p -> System.out.println(p.getNome()));
```

### 3. Stream Primitivi e Indicizzazione (`IntStream`)
```java
// Verificare se una lista è ordinata (cerca una violazione e nega)
boolean ordinata = !IntStream.rangeClosed(0, lista.size() - 2)
    .filter(i -> lista.get(i) > lista.get(i + 1))
    .findAny()
    .isPresent();

// Trovare terne contigue che formano un triangolo (a < b + c per ogni lato)
IntStream.rangeClosed(0, lista.size() - 3)
    .mapToObj(i -> new int[]{lista.get(i), lista.get(i + 1), lista.get(i + 2)})
    .filter(t -> t[0] < (long) t[1] + t[2])
    .filter(t -> t[1] < (long) t[0] + t[2])
    .filter(t -> t[2] < (long) t[1] + t[0])
    .forEach(t -> System.out.println(t[0] + " " + t[1] + " " + t[2]));
```

### 4. Debug della Pipeline con `peek`
```java
List<Integer> risultato = numbers.stream()
    .map(x -> x + 17)
    .peek(x -> System.out.println("after map: " + x))
    .filter(x -> x % 2 == 0)
    .peek(x -> System.out.println("after filter: " + x))
    .limit(3)
    .toList();
```

---

## 6. Regole d'Oro e Stream Paralleli (`parallelStream`)

> [!danger] Attenzione a Insidie Comuni e Parallelismo
> 1. **Consumo unico:** Uno stream si consuma con una sola operazione terminale; riutilizzarlo solleva un'eccezione (occorre richiederne uno nuovo alla sorgente).
> 2. **Ordine di `limit` su stream infiniti:** Mettere `filter` impossibile prima di `limit` su `Stream.generate` causa un ciclo infinito (`Stream.generate(() -> 0).filter(n -> n < 0).limit(10)` non termina mai).
> 3. **Associatività e Identità in `reduce`:** In parallelo, l'operatore deve essere **associativo** (la somma sì, la sottrazione no) e l'identità deve essere **neutra** ($0 + x = x$; usare un valore non neutro falsifica il risultato unendo le partizioni).
> 4. **Costo delle sorgenti in parallelo:** `parallelStream()` rende al meglio su milioni di elementi, core multipli, operazioni pure senza stato condiviso e sorgenti facilmente partizionabili (`ArrayList`, `Vector`, `TreeSet` hanno costi di accesso/divisione migliori rispetto a `LinkedList`, dove `get` costa $O(n)$).
> 5. **Ordine non garantito:** `parallelStream().forEach(...)` non garantisce l'ordine di elaborazione degli elementi.