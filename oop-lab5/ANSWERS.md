# Lab 5 — UML, Part 1: Class Diagrams (`ANSWERS.md`)

## Step 1

```mermaid
classDiagram
    class Restaurant {
        -name: string
        -address: string
        +getName() string
    }
```

---

## Step 4

| Line | Will it be underlined in red? Which symbol in the diagrams of Steps 1 and 3 tells you? | The error message |
|---|---|---|
| (a) | **Yes** — The `<<abstract>>` stereotype on `MenuItem` indicates an abstract class that cannot be instantiated directly. | `Cannot create an instance of an abstract class. (2511)` |
| (b) | **Yes** — The `#` visibility symbol on `#category() string` indicates a `protected` member, accessible only inside `MenuItem` and its subclasses. | `Property 'category' is protected and only accessible within class 'MenuItem' and its subclasses. (2445)` |
| (c) | **Yes** — The `-` visibility symbol on `-name: string` in `Customer` indicates a `private` member, accessible only inside `Customer`. | `Property 'name' is private and only accessible within class 'Customer'. (2341)` |

---

## Step 5

- **(a) Yes** — Multiplicity `0..*`, at the `Order` end (one customer may place zero or more orders).
- **(b) No** — Multiplicity `1`, at the `Customer` end (each order is placed by exactly one customer).
- **(c) Yes** — Multiplicity `0..*`, at the `OrderLine` end (a menu item can be referred to by zero or more order lines).
- **(d) No** — Multiplicity `1`, at the `MenuItem` end (each order line refers to exactly one menu item).

---

## Step 6

If `Order` simply kept a `MenuItem[]` list without `OrderLine`, there would be no place to store the **quantity** of each item ordered without duplicating the same `MenuItem` object multiple times in the array, which also makes computing line subtotals and updating quantities awkward.

---

## Step 7

The filled diamond (`*--`) on `Order` represents **composition** because an `Order` owns its `OrderLine` parts (creating and destroying them with the order), whereas an `OrderLine` only references a shared `MenuItem` on the restaurant's menu without owning its lifecycle.

---

## Step 8

- **(a) No, the code is not wrong.** In UML, a plain association (`Customer "1" -- "0..*" Order`) expresses a conceptual relationship without specifying navigation direction; storing a `customer: Customer` reference inside `Order` is sufficient to represent the link in code without requiring a reverse `orders` array on `Customer`.
- **(b) Neither is strictly wrong, though there is a temporary lifecycle mismatch** (an empty order exists before its first line is added). To make them agree, either change the multiplicity on the diagram from `1..*` to `0..*` at the `OrderLine` end, or require an initial `(item, quantity)` pair in the `Order` constructor so an order is never created with zero lines.

---

## Part B diagram

```mermaid
classDiagram
    direction TB
    class Trackable {
        <<interface>>
        +location() string
    }
    class Courier {
        -name: string
        -position: string
        +getName() string
        +moveTo(place: string) void
        +location() string
    }
    class DeliveryBike {
        -plate: string
        -gpsFix: string
        +location() string
    }
    class DeliveryZone {
        -name: string
        -couriers: Courier[]
        +getName() string
        +addCourier(courier: Courier) void
        +removeCourier(courier: Courier) boolean
        +firstAvailable() Courier | undefined
    }
    class Dispatcher {
        +assign(orderRef: string, zone: DeliveryZone) string | undefined
    }
    Trackable <|.. Courier
    Trackable <|.. DeliveryBike
    DeliveryZone "0..*" o-- "0..*" Courier
    Dispatcher ..> DeliveryZone
    Dispatcher ..> Courier
```

---

## Step 10

**Prediction 2:**

```text
Moussa
undefined Moussa Médina
```

**Question 5:**
The lines `plateau.removeCourier(moussa);` followed by `medina.addCourier(moussa);` and `console.log(..., medina.firstAvailable()?.getName(), moussa.location());` prove composition is wrong: `moussa` is removed from `plateau`, continues to exist independently, and is added to `medina` without being destroyed.

*(Multiplicity note: `DeliveryZone` holds `0..*` couriers in its array, and `addCourier` imposes no restriction preventing the same `Courier` instance from being added to `0..*` zones.)*

---

## Step 11

**Question 6:**
To justify a solid association line instead of a dashed dependency arrow, `Dispatcher` would need to store a `DeliveryZone` (or `DeliveryZone[]`) as a **field** (attribute) across method calls rather than merely receiving it as a temporary parameter in `assign()`.

---

## Step 12

| Relationship | Line number in `dispatch.ts` | That line of code |
|---|---|---|
| `Courier` realizes `Trackable` | 5 | `class Courier implements Trackable {` |
| `DeliveryBike` realizes `Trackable` | 26 | `class DeliveryBike implements Trackable {` |
| `DeliveryZone` aggregates `Courier` | 42 | `private couriers: Courier[] = [];` |
| `Dispatcher` depends on `DeliveryZone` | 67 | `assign(orderRef: string, zone: DeliveryZone): string | undefined {` |
| `Dispatcher` depends on `Courier` | 68 | `const courier = zone.firstAvailable();` |

---

## Step 13

**Prediction 3:**

```text
6500 2500
true false (Wait: Step 13 prints 6500 2500 then 26500 22500)
```
Exact two output lines from Step 13 test snippet (`copy` only had `order.getLines()[0]` added, worth `2 * 2500 = 5000`):
```text
6500 5000
26500 25000
```

**Checkpoint 13:**
`copy.addExistingLine(order.getLines()[0])` stored a reference to the **exact same `OrderLine` object** in both orders rather than copying it, so mutating `quantity` from `2` to `10` through `order` increased the subtotal of that shared line by `20000 FCFA` in both `order` and `copy`.

---

## Step 14

The broken claim is that **each order line belongs to at most one order (exclusive ownership)**.
- `getLines()` breaks encapsulation by handing references to internal `OrderLine` parts **out** to external callers.
- `addExistingLine(line)` breaks exclusive ownership by taking an externally owned `OrderLine` part **in** and aliasing it inside a second order.

---

## Step 16

- **Is-a test:** **Fails first.** A courier is *not* a kind of customer (a customer places and pays for orders; a courier delivers them). Sharing fields (`name`, `phone`) is coincidental attribute overlap, not subtype specialization.
- **Substitutability test:** Also fails—passing a `Courier` where a `Customer` is expected (e.g., placing orders or billing) violates domain semantics.
- **Stability test:** Also fails—a person could be both a customer and a courier at different times, which inheritance cannot model dynamically.
- **Better design:** Either keep `Customer` and `Courier` as independent classes (or have both implement a shared interface / compose a `ContactInfo` value object for `name` and `phone`).

---

## Step 17

```mermaid
classDiagram
    direction LR
    class PromoCalculator
    class Order
    PromoCalculator ..> Order : uses

    class Menu
    class MenuSection
    Menu "1" *-- "1..*" MenuSection : contains

    class MenuSection2["MenuSection"]
    class MenuItem
    MenuSection2 "0..*" o-- "0..*" MenuItem : lists

    class Restaurant
    class Courier
    Restaurant "0..*" -- "0..*" Courier : works with
```

| # | Relationship | Reason, in one sentence |
|---|---|---|
| 1 | Dependency (`..>`) | `PromoCalculator` temporarily receives an `Order` parameter to compute a discount without keeping a reference to it. |
| 2 | Composition (`*--`) | `Menu` creates and exclusively owns its `MenuSection` parts, which have no meaning outside their menu. |
| 3 | Aggregation (`o--`) | `MenuSection` groups `MenuItem` objects into a whole-part list, while the same `MenuItem` can be shared across multiple sections. |
| 4 | Association (`--`) | `Restaurant` and `Courier` are independent peer entities that collaborate in a many-to-many relationship without whole-part ownership. |

---

## Part E — first draft

```mermaid
classDiagram
    direction TB
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus {
        +insuranceExpiry() Date
    }
    class Taxi {
        -farePerKm: number
        +insuranceExpiry() Date
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +calculatePrice(route: Route, stopsTravelled: number) number
    }
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }

    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver : driven by
    Trip "0..*" --> "1" Vehicle : uses
    Trip "0..*" --> "1" Route : follows
    Trip "1" *-- "0..*" Ticket : sells
    Route "0..*" o-- "1..*" Stop : ordered stops
    FareCalculator ..> Route : computes from
```

---

## Part E — final

```mermaid
classDiagram
    direction TB
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus {
        +insuranceExpiry() Date
    }
    class Taxi {
        -farePerKm: number
        +insuranceExpiry() Date
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +calculatePrice(route: Route, stopsTravelled: number) number
    }

    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver : driven by
    Trip "0..*" --> "1" Vehicle : uses
    Trip "0..*" --> "1" Route : follows
    Trip "1" *-- "0..*" Ticket : sells
    Route "0..*" o-- "2..*" Stop : ordered stops
    FareCalculator ..> Route : computes from
```

| Classes | Relationship | Requirement sentence that justifies it |
|---|---|---|
| `Minibus`, `Vehicle` | Generalization | "Each vehicle is either a minibus … or a taxi. There is no such thing as a plain vehicle." |
| `Taxi`, `Vehicle` | Generalization | "Each vehicle is either a minibus … or a taxi. There is no such thing as a plain vehicle." |
| `Vehicle`, `Insurable` | Realization | "Vehicles and drivers must both be able to report `insuranceExpiry(): Date`. They are not the same kind of thing." |
| `Driver`, `Insurable` | Realization | "Vehicles and drivers must both be able to report `insuranceExpiry(): Date`. They are not the same kind of thing." |
| `Minibus`, `Route` | Association | "a minibus (which serves one fixed route)" |
| `Trip`, `Driver` | Association | "A trip records a date, the driver, the vehicle and the route. A driver makes many trips" |
| `Trip`, `Vehicle` | Association | "A trip records a date, the driver, the vehicle and the route. … and so does a vehicle." |
| `Trip`, `Route` | Association | "A trip records a date, the driver, the vehicle and the route." |
| `Trip`, `Ticket` | Composition | "During a trip, tickets are sold. A ticket has a number and a price, belongs to exactly one trip, and means nothing without it." |
| `Route`, `Stop` | Aggregation | "A route has a name and an ordered list of stops. The same stop, for example Colobane, is used by several routes." |
| `FareCalculator`, `Route` | Dependency | "A fare calculator computes a ticket price from a route and a number of stops travelled. It keeps nothing." |

- **(a) Hardest relationship to choose:** `Route` to `Stop` (aggregation vs. plain association). Because stops are shared across many routes ("used by several routes"), composition was ruled out immediately; aggregation (`o--`) was chosen over a plain association because a route is conceptually a whole ordered sequence composed of stops.
- **(b) Comparison between first draft and final diagram:**
  1. Changed the `Stop` multiplicity on `Route` from `1..*` to `2..*` because a transport route must connect at least an origin stop and a destination stop to allow travel across stops.
  2. Verified that `Insurable` is realized at the `Vehicle` level (inherited by both `Minibus` and `Taxi`) rather than duplicated on each concrete subclass, keeping the model DRY while satisfying the requirement that all vehicles and drivers report `insuranceExpiry(): Date`.
