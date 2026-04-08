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

Subscribe to `CrudEvent`s from a repository using a `Consumer` (Java lambda):

```java
var repo = new ProductRepository();

var subscription = repo.subscribe(event -> {
    System.out.println("Event type: " + event.getType());
    System.out.println("Entities: " + event.getEntities().values());
});

repo.create(1, "Widget");       // prints: Event type: CREATE ...
repo.remove(repo.findById(1).get()); // prints: Event type: DELETE ...

subscription.cancel();
repo.close();
```

The `Consumer` overload (`subscribe(Consumer<CrudEvent<K, T>>)`) is the idiomatic Java entry point — no suspend functions involved. Subscriptions are cancellable via `subscription.cancel()`.

---

## Entity-Level Subscriptions in Java

Subscribe to `MutationEvent`s on an individual entity:

```java
var product = new Product(1, "Widget");

var subscription = product.subscribe(event -> {
    System.out.println(
        event.getOldEntity().getPrice() + " -> " + event.getNewEntity().getPrice()
    );
});

product.updatePrice(29.99);
// prints: 0.0 -> 29.99

subscription.cancel();
product.close();
```

`getOldEntity()` and `getNewEntity()` return snapshots of the entity before and after the mutation. Use standard Java getter syntax to access their properties.

**Filtering by event type:**

```java
var subscription = product.subscribe(
    MutationEvent.Type.PROPERTY_CHANGED,
    event -> System.out.println("Changed: " + event.getNewEntity().getName())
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
var subscription = serverName.subscribe(event -> {
    System.out.println(
        event.getOldEntity().getValue() + " -> " + event.getNewEntity().getValue()
    );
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
import net.transgressoft.lirp.event.ReactiveMutationEvent;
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

Filters the entity's event stream to `ReactiveMutationEvent` instances only, excluding `AggregateMutationEvent` (collection changes and bubble-up events):

```java
CollectionChangeEventExtensionsKt.subscribeToMutations(entity,
    (Consumer<ReactiveMutationEvent<Integer, MyEntity>>) event -> {
        System.out.println("Old: " + event.getOldEntity());
        System.out.println("New: " + event.getNewEntity());
    });
```

Both methods return a `LirpEventSubscription` handle with a `cancel()` method to stop receiving events.

---

## Key Differences from Kotlin

| Concern | Kotlin | Java |
|---------|--------|------|
| Subscribe lambda | `suspend (Event) -> Unit` | `Consumer<Event>` |
| Property access | `product.price` | `product.getPrice()` |
| Event data | `event.newEntity.price` | `event.getNewEntity().getPrice()` |
| findById / findFirst | Returns `Optional<T>` | Same — works naturally |
| searchStream | Returns `Sequence<T>` | Returns `Stream<T>` |
| `@Aggregate` ref | `item.product.resolve()` | `item.getProductRef().resolve()` |
| Close | `use { }` block | try-with-resources |

- Use `Consumer` overloads for subscriptions — no Kotlin suspend functions needed from Java
- `getEntities()`, `getOldEntity()`, `getNewEntity()` replace Kotlin property syntax
- `Optional<T>` from `findById`, `findFirst`, `findByUniqueId` is idiomatic in Java
- `searchStream(predicate)` returns `java.util.stream.Stream<T>` for Java callers

---

**Previous: [Persistence](Persistence) | Next: [Architecture Overview](Architecture-Overview)**
