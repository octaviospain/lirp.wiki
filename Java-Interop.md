# Java Interop

lirp is designed for full Java interoperability. All public API types are callable from Java without wrapping or adapters. This page covers the Java-specific patterns you need to use lirp from Java code.

For runnable examples covering all scenarios described here, see [`JavaInteroperabilityTest.java`](https://github.com/octaviospain/lirp/blob/master/lirp-core/src/test/java/net/transgressoft/lirp/JavaInteroperabilityTest.java) in the repository.

---

## Creating Reactive Entities in Java

Define your entity in Kotlin (or Java via a Kotlin-defined base class). The `ReactiveEntityBase` is a Kotlin abstract class and can be extended in Kotlin to produce entities that are fully usable from Java.

```kotlin
// Product.kt — define in Kotlin
@Serializable
data class Product(override val id: Int, var name: String, initialPrice: Double = 0.0) : ReactiveEntityBase<Int, Product>() {
    var price: Double by reactiveProperty(initialPrice)

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price)

    fun updatePrice(newPrice: Double) { price = newPrice }
    fun updateName(newName: String) { name = newName }
}
```

```java
// Java usage
var product = new Product(1, "Widget");

System.out.println(product.getId());    // 1
System.out.println(product.getName());  // Widget
```

Property access from Java uses generated getters (`getId()`, `getName()`). For reactive properties backed by `reactiveProperty()`, the Kotlin delegate handles notification — Java callers should use the named update methods (`updatePrice()`, `updateName()`) which simply assign to the delegate-backed property and trigger the reactive notification automatically.

---

## Repository Operations in Java

Define your repository in Kotlin and use it from Java:

```kotlin
// ProductRepository.kt
@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>(name = "Products") {
    fun create(id: Int, name: String): Product {
        val product = Product(id, name)
        add(product)
        return product
    }
}
```

```java
var repo = new ProductRepository();

var widget = repo.create(1, "Widget");
var gadget = repo.create(2, "Gadget");

System.out.println(repo.size());                     // 2
System.out.println(repo.findById(1).isPresent());    // true
System.out.println(widget.getName());                // Widget

repo.remove(widget);
System.out.println(repo.size());                     // 1

repo.removeAll(List.of(gadget));
System.out.println(repo.isEmpty());                  // true

repo.close();
```

---

## Repository-Level Subscriptions in Java

Subscribe to `CrudEvent`s from a repository using a `Consumer` (Java lambda). Use `subscribeAsync` for the async delivery path — `Consumer`-based subscriptions always deliver on a coroutine:

```java
var repo = new ProductRepository();

var subscription = repo.subscribeAsync(event -> {
    System.out.println("Event type: " + event.getType());
    System.out.println("Entities: " + event.getEntities().values());
});

repo.create(1, "Widget");       // prints: Event type: CREATE ...
repo.remove(repo.findById(1).get()); // prints: Event type: DELETE ...

subscription.cancel();
repo.close();
```

The `subscribeAsync(Consumer<CrudEvent<K, T>>)` overload is the idiomatic Java entry point for async delivery — no suspend functions involved. Subscriptions are cancellable via `subscription.cancel()`.

For synchronous delivery (callback runs inline on the calling thread before the mutation returns), use the Kotlin `subscribe(Function1)` overload. This is typically done from Kotlin code; Java callers needing synchronous delivery can cast to the underlying `FlowEventPublisher` or use the Kotlin interop form.

---

## Entity-Level Subscriptions in Java

Subscribe to `MutationEvent`s on an individual entity. The base `MutationEvent` interface exposes only `getEntity()` and `getType()`; before/after values live on the typed subtypes. Use `instanceof` pattern matching to access them.

`subscribeAsync` (Java `Consumer` overload) delivers events on a coroutine — use it for any work that could be slow or do I/O:

```java
var product = new Product(1, "Widget");

var subscription = product.subscribeAsync(event -> {
    if (event instanceof PropertyChanged<?, ?, ?> pc) {
        System.out.println(
            pc.getProperty().getName() + ": " + pc.getOldValue() + " -> " + pc.getNewValue()
        );
    }
});

product.updatePrice(29.99);
// prints: price: 0.0 -> 29.99

subscription.cancel();
product.close();
```

`PropertyChanged` is emitted for a single reactive-property assignment. Its `getOldValue()` / `getNewValue()` return the immutable scalar values captured synchronously at assignment time — the value type is erased at the star-projected use site, so both accessors return `Object`. `getProperty()` returns the Kotlin `KProperty1` for the changed field. There is no full-entity snapshot: deferred subscribers see the exact captured values, never a drifted clone.

`BatchChanged` is emitted once per `mutateAndPublish` block that net-changed at least one field. It carries a `List<FieldChange>` via `getChanges()`, where each `FieldChange` exposes `getProperty()`, `getOldValue()`, and `getNewValue()`:

```java
var subscription = product.subscribeAsync(event -> {
    if (event instanceof PropertyChanged<?, ?, ?> pc) {
        System.out.println(pc.getProperty().getName() + ": " + pc.getOldValue() + " -> " + pc.getNewValue());
    } else if (event instanceof BatchChanged<?, ?> bc) {
        bc.getChanges().forEach(c ->
            System.out.println(c.getProperty().getName() + ": " + c.getOldValue() + " -> " + c.getNewValue()));
    } else {
        // ReactiveMutationEvent / AggregateMutationEvent — only event.getEntity() is available
    }
});
```

**Filtering by event type:**

The `MutationEvent.Type` values are `MUTATE`, `PROPERTY_CHANGED`, and `BATCH_CHANGED`. Filter the stream to a single type and read the entity from `getEntity()`:

```java
var subscription = product.subscribeAsync(
    MutationEvent.Type.PROPERTY_CHANGED,
    event -> System.out.println("Changed: " + event.getEntity().getName())
);
```

---

## Aggregate References in Java

If your entity uses `@Aggregate`, access the reference via the generated getter and call `resolve()`:

```kotlin
// OrderItem.kt — entity with a reference to a Product
data class OrderItem(override val id: Long, val productId: Int) : ReactiveEntityBase<Long, OrderItem>() {
    @Aggregate(onDelete = CascadeAction.DETACH)
    val product by aggregate<Int, Product> { productId }

    override val uniqueId = "orderitem-$id"
    override fun clone() = copy()
    fun getProductRef(): ReactiveEntityReference<Int, Product> = product
}

@LirpRepository
class OrderItemRepository(name: String = "OrderItems") : VolatileRepository<Long, OrderItem>(name) {
    fun create(id: Long, productId: Int): OrderItem {
        val item = OrderItem(id, productId)
        add(item)
        return item
    }
}
```

```java
var productRepo = new ProductRepository("Products");
var orderItemRepo = new OrderItemRepository("OrderItems");

productRepo.create(1, "Widget");
var item = orderItemRepo.create(10L, 1);

ReactiveEntityReference<Integer, Product> ref = item.getProductRef();
Optional<Product> product = ref.resolve();

if (product.isPresent()) {
    System.out.println(product.get().getName()); // Widget
}

orderItemRepo.close();
productRepo.close();
```

`resolve()` returns `Optional<T>` which is idiomatic in Java. If the referenced entity has not been added to its repository yet, `resolve()` returns `Optional.empty()`.

---

## JSON Persistence in Java

Use `FlexibleJsonFileRepository` for key/value config persistence:

```java
var configFile = new File("config.json");
configFile.createNewFile();

var config = new FlexibleJsonFileRepository(configFile);

var serverName = config.getReactiveString("server.name", "MainServer");
var maxConns   = config.getReactiveInt("max.connections", 100);
var debugMode  = config.getReactiveBoolean("debug.mode", false);

serverName.setValue("BackupServer");
maxConns.setValue(150);
config.close();

// Reload from disk
var reloaded = new FlexibleJsonFileRepository(configFile);
System.out.println(reloaded.findById("server.name").get().getValue()); // BackupServer
reloaded.close();
```

Subscribe to config value changes from Java:

```java
var subscription = serverName.subscribeAsync(event -> {
    if (event instanceof PropertyChanged<?, ?, ?> pc) {
        System.out.println(pc.getOldValue() + " -> " + pc.getNewValue());
    }
});
serverName.setValue("NewServer");
// prints: BackupServer -> NewServer
subscription.cancel();
```

---

## Registry Queries in Java

All registry search operations work from Java:

```java
var repo = new ProductRepository();
repo.create(1, "Widget");
repo.create(2, "Gadget");
repo.create(3, "Widget Pro");

// Predicate search
var result = repo.search(p -> p.getName().startsWith("Widget"));
// result: [Widget, Widget Pro]

// Size-limited search
var topTwo = repo.search(2, p -> true);

// findFirst
Optional<Product> first = repo.findFirst(p -> p.getPrice() > 10.0);

// contains
boolean hasWidget = repo.contains(p -> p.getName().equals("Widget"));

// searchStream — returns java.util.stream.Stream<Product>
repo.searchStream(p -> p.getPrice() > 0)
    .limit(5)
    .forEach(p -> System.out.println(p.getName()));

repo.close();
```

---

## AutoCloseable Lifecycle

Both entities and repositories implement `AutoCloseable`. Use try-with-resources in Java:

```java
try (var repo = new ProductRepository()) {
    var widget = repo.create(1, "Widget");
    widget.updatePrice(19.99);
} // repo.close() called automatically

// After close: isClosed() returns true
// Subscribing throws IllegalStateException
```

---

## Subscription Extension Functions

The extension functions `subscribeToCollectionChanges` and `subscribeToMutations` are Kotlin extensions on `ReactiveEntity`. From Java they are callable as static methods on `CollectionChangeEventExtensionsKt`:

```java
import net.transgressoft.lirp.entity.CollectionChangeEventExtensionsKt;
import net.transgressoft.lirp.event.CollectionChangeEvent;
import net.transgressoft.lirp.event.MutationEvent;
import net.transgressoft.lirp.event.PropertyChanged;
import java.util.function.Consumer;
```

### subscribeToCollectionChanges

Filters the entity's event stream to `CollectionChangeEvent` diffs. Pass `null` for all collections, or a collection property name to filter to one collection:

```java
// Subscribe to all collection changes
CollectionChangeEventExtensionsKt.subscribeToCollectionChanges(entity, null,
    (Consumer<CollectionChangeEvent<?>>) event -> {
        System.out.println("Type: " + event.getType());
        System.out.println("Added: " + event.getAdded());
        System.out.println("Removed: " + event.getRemoved());
    });

// Subscribe to changes on a specific collection
CollectionChangeEventExtensionsKt.subscribeToCollectionChanges(entity, "tracks",
    (Consumer<CollectionChangeEvent<?>>) event -> {
        System.out.println("Tracks changed: +" + event.getAdded().size()
            + " -" + event.getRemoved().size());
    });
```

### subscribeToMutations

Filters the entity's event stream to direct property mutations, excluding `AggregateMutationEvent` (collection changes and bubble-up events). The delivered events are `MutationEvent` subtypes — `PropertyChanged`, `BatchChanged`, or `ReactiveMutationEvent` — so match on the concrete type to read the captured values:

```java
CollectionChangeEventExtensionsKt.subscribeToMutations(entity,
    (Consumer<MutationEvent<Integer, MyEntity>>) event -> {
        if (event instanceof PropertyChanged<?, ?, ?> pc) {
            System.out.println(pc.getProperty().getName() + ": "
                + pc.getOldValue() + " -> " + pc.getNewValue());
        }
    });
```

Both methods return a `LirpEventSubscription` handle with a `cancel()` method to stop receiving events.

---

## Key Differences from Kotlin

| Concern | Kotlin | Java |
|---------|--------|------|
| Sync subscribe | `subscribe { (Event) -> Unit }` | Not a `Consumer` — use Kotlin interop |
| Async subscribe | `subscribeAsync { suspend (Event) -> Unit }` | `subscribeAsync(Consumer<Event>)` |
| Property access | `product.price` | `product.getPrice()` |
| Mutation event data | `(event as PropertyChanged).newValue` | `((PropertyChanged) event).getNewValue()` |
| findById / findFirst | Returns `Optional<T>` | Same — works naturally |
| searchStream | Returns `Sequence<T>` | Returns `Stream<T>` |
| `@Aggregate` ref | `item.product.resolve()` | `item.getProductRef().resolve()` |
| Close | `use { }` block | try-with-resources |

- Use `subscribeAsync(Consumer<E>)` for async subscriptions from Java — delivers events on a coroutine, no suspend functions needed
- The synchronous `subscribe` overload takes a Kotlin `Function1`; Java callers that need sync delivery should use Kotlin interop annotations or call from a Kotlin wrapper
- `getEntities()` (on `CrudEvent`) and `getEntity()` (on `MutationEvent`) replace Kotlin property syntax; mutation before/after values come from the typed subtypes via `getOldValue()` / `getNewValue()`
- `Optional<T>` from `findById`, `findFirst`, `findByUniqueId` is idiomatic in Java
- `searchStream(predicate)` returns `java.util.stream.Stream<T>` for Java callers

---

**Previous: [Persistence](Persistence) | Next: [Performance Benchmarks](Performance-Benchmarks)**
