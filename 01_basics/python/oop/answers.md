# OOP — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes an object responsible for its own invariants?

**Answer**  
An object enforces its invariants when its `__init__` and mutating methods validate every state transition and refuse invalid states (e.g., rejecting a negative bank balance or `start > end` interval) instead of trusting external callers to check. Keeping fields private (or exposed via `@property`) guarantees callers can never silently corrupt the object's state behind its back.

## 2. How is an instance related to the class that created it?

**Answer**  
A class is the blueprint defining shared methods, descriptors, and class attributes; each instance is a distinct object with its own memory identity (`id()`) and per-instance attribute dict (`__dict__`). When you access `obj.attr`, Python searches the instance first, then its class, then parent classes via the Method Resolution Order (MRO), binding functions into methods automatically.

## 3. How would you explain the difference between abstraction and encapsulation?

**Answer**  
**Abstraction** focuses on *what* an object does—exposing a minimal, meaningful interface (`payment.charge(amount)`) while hiding irrelevant domain complexity. **Encapsulation** focuses on *how* state is protected—bundling data with behavior and controlling access (`_balance`, validation setters) so internal representation can change (e.g., cents `int` vs. `Decimal`) without breaking callers.

## 4. How do overriding and overloading differ?

**Answer**  
**Overriding** redefines an inherited method in a subclass with the same name and compatible contract to specialize runtime behavior (e.g., `Dog.speak()` overriding `Animal.speak()`). **Overloading** defines multiple methods sharing a name with different parameter signatures. Python does **not** dispatch repeated `def` blocks by signature—the later definition simply overwrites the earlier one; use default arguments, `@singledispatch`, or `@typing.overload` for type hints.

## 5. What distinguishes inheritance from composition?

**Answer**  
**Inheritance** models an *is-a* subtype relationship (`Square` extends `Shape`), tightly coupling subclass internals to parent changes and creating fragile deep hierarchies. **Composition** models a *has-a* relationship (`Order` holds a `PricingPolicy`), delegating behavior to interchangeable collaborators. Prefer composition by default—it enables runtime swapping, simpler unit testing, and avoids unintended Liskov Substitution violations.

## 6. When would you choose abstract base classes over structural protocols?

**Answer**  
Choose `abc.ABC` when you want **nominal inheritance**—explicit opt-in membership (`isinstance` checks), shared template methods/default logic, and runtime enforcement that incomplete subclasses cannot be instantiated. Choose `typing.Protocol` when **structural typing** ("if it has `.read()` and `.close()`, it qualifies") suffices, decoupling unrelated classes or third-party types without forcing a shared parent class.

## 7. What changes if you replace class attributes with instance attributes?

**Answer**  
A class attribute lives once on the class object and is shared across all instances—dangerous for mutable defaults like `tags = []`, where one instance's `.append()` mutates every other instance's view. Moving it into `self.tags = []` inside `__init__` gives each instance its own independent value at slightly higher per-object memory cost (unless `__slots__` is used).

## 8. How would you explain the difference between polymorphism and conditional dispatch?

**Answer**  
**Polymorphism** sends the same message (`shape.area()`) to different objects and lets each type run its own method, keeping callers closed to modification when new types arrive (Open/Closed Principle). **Conditional dispatch** inspects types or tags inside `if`/`elif`/`isinstance` chains—simpler for a fixed, small set of cases, yet fragile because adding one type forces editing every branch across the codebase.

## 9. How does Python implement duck typing?

**Answer**  
Python resolves attributes dynamically at runtime instead of checking declared base classes beforehand: if a function calls `stream.read()`, *any* object providing a working `.read()` method succeeds (a file handle, `io.StringIO`, or test fake). Formalize duck-typed expectations with `typing.Protocol` for static type checkers, and catch `AttributeError` only when fallback behavior is explicitly intended.

## 10. What can go wrong when a subclass strengthens a precondition?

**Answer**  
Strengthening a precondition—demanding stricter inputs than the base class promises (e.g., `Base.withdraw(amount)` accepts any positive float, while `StrictAccount.withdraw(amount)` rejects amounts under `100`)—violates the **Liskov Substitution Principle (LSP)**. Callers written safely against the base contract suddenly crash or fail unpredictably when handed the subclass, breaking polymorphism.

## 11. How would you spot a violation of the single responsibility principle?

**Answer**  
Ask "how many distinct stakeholders or reasons can force this class to change?" If a single `Invoice` class computes tax rules, queries PostgreSQL, renders HTML emails, and parses JSON, every schema, legal, or layout change risks breaking unrelated logic and forces heavy mocks in tests. Split cohesive responsibilities into focused classes or modules.

## 12. How does dependency inversion help test a payment service?

**Answer**  
By having `CheckoutService` depend on a narrow `PaymentGateway` interface (Protocol/ABC) passed into `__init__` rather than instantiating `StripeClient` directly, unit tests can inject a lightweight fake gateway that deterministically simulates approvals, declines, timeouts, or network errors—running in milliseconds with zero external API keys, network flakiness, or accidental charges.

## 13. When should an interface be split by consumer?

**Answer**  
Apply the **Interface Segregation Principle (ISP)** whenever a client is forced to depend on or stub out methods it never calls (e.g., a read-only dashboard depending on a fat `Repository` with `delete()` and `bulk_purge()`, or raising `NotImplementedError`). Splitting into focused protocols (`Reader`, `Writer`, `Deleter`) keeps implementations minimal, honest, and easy to compose.

## 14. What is the risk of invoking overridable methods during construction?

**Answer**  
Calling `self.setup()` inside `Base.__init__` before `Sub.__init__` finishes invokes the **subclass override** while subclass attributes don't exist yet, causing `AttributeError` or subtle reads of uninitialized state. Keep constructors simple—assign fields directly and validate invariants—and defer polymorphic hooks to an explicit post-construction step or factory classmethod.

## 15. How could you model an immutable money value with currency checks?

**Answer**  
Use a `@dataclass(frozen=True)` with `Decimal` (never binary `float`, which introduces `0.1 + 0.2 != 0.3` rounding bugs), validating currency codes in `__post_init__` and refusing arithmetic across mismatched currencies.

```python
from dataclasses import dataclass
from decimal import Decimal

@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str

    def __post_init__(self) -> None:
        if len(self.currency) != 3 or not self.currency.isalpha():
            raise ValueError(f"Invalid currency code: {self.currency!r}")
        object.__setattr__(self, "currency", self.currency.upper())

    def __add__(self, other: "Money") -> "Money":
        if not isinstance(other, Money):
            return NotImplemented
        if self.currency != other.currency:
            raise ValueError(f"Currency mismatch: {self.currency} vs {other.currency}")
        return Money(self.amount + other.amount, self.currency)
```

## 16. What approach would you take to design interchangeable PDF and DOCX parsers?

**Answer**  
Define a `DocumentParser` `Protocol` returning a normalized dataclass (text, metadata, pages), implement independent `PdfParser` and `DocxParser` classes, and select the parser at the application boundary by file extension or MIME type. New formats (e.g., Markdown) plug in without touching downstream consumers.

## 17. How would you add a storage provider without editing every caller?

**Answer**  
Hide storage behind a narrow `BlobStore` interface (`put`, `get`, `delete`), implement the new provider (e.g., GCS alongside S3 and local disk), and wire the chosen provider once in a **composition root** or factory driven by configuration. Callers depend solely on `BlobStore`, so adding providers leaves business logic untouched.

## 18. How would you write code to substitute an in-memory repository in a unit test?

**Answer**  
Inject the repository into the service constructor and provide a simple dict-backed fake matching the same interface—copying stored records if you want to mimic database isolation against caller mutations.

```python
from typing import Protocol

class OrderRepo(Protocol):
    def save(self, order_id: str, data: dict) -> None: ...
    def get(self, order_id: str) -> dict | None: ...

class InMemoryOrderRepo:
    def __init__(self) -> None:
        self._store: dict[str, dict] = {}

    def save(self, order_id: str, data: dict) -> None:
        self._store[order_id] = data.copy()

    def get(self, order_id: str) -> dict | None:
        found = self._store.get(order_id)
        return found.copy() if found is not None else None
```

## 19. How would you refactor a long type switch into a strategy?

**Answer**  
Extract each `if`/`elif` branch into a small function (or callable class) sharing one signature, register them in a dictionary keyed by strategy name, and raise a clear `ValueError` on unknown keys.

```python
from collections.abc import Callable

PricingStrategy = Callable[[float], float]

STRATEGIES: dict[str, PricingStrategy] = {
    "standard": lambda price: price,
    "vip": lambda price: price * 0.85,
    "clearance": lambda price: price * 0.50,
}

def apply_pricing(price: float, tier: str) -> float:
    if tier not in STRATEGIES:
        raise ValueError(f"Unknown pricing tier: {tier!r}")
    return STRATEGIES[tier](price)
```

## 20. How could you prevent a mutable default from leaking across objects?

**Answer**  
Default arguments are evaluated **once** at definition time, so `def __init__(self, tags=[])` shares one list across all instances. Fix it using `field(default_factory=list)` in dataclasses or `tags: list[str] | None = None` with `self.tags = list(tags) if tags is not None else []` in plain classes (which also shields against external mutation of a caller's list).

```python
from dataclasses import dataclass, field

@dataclass
class Ticket:
    title: str
    tags: list[str] = field(default_factory=list)
```

## 21. When does a factory reduce coupling?

**Answer**  
A factory pays off when object creation involves conditional selection, configuration parsing, multi-step wiring, or hiding concrete third-party classes so callers depend solely on an abstract interface (e.g., `create_notifier(config)` returning email, Slack, or SMS). Avoid factories for simple, stable value objects where `Order(...)` directly is clearer and less indirect.

## 22. How would you introduce audit behavior without changing every service?

**Answer**  
Wrap services sharing a common interface with a **Decorator** class that delegates each call while logging actor, action, timestamp, and outcome (including exceptions)—keeping auditing orthogonal to core business logic and easy to toggle or compose via dependency injection.

```python
import logging

class AuditedService:
    def __init__(self, inner, logger: logging.Logger) -> None:
        self._inner = inner
        self._log = logger

    def execute(self, actor: str, payload: dict) -> dict:
        try:
            result = self._inner.execute(actor, payload)
            self._log.info("action=execute actor=%s status=ok", actor)
            return result
        except Exception:
            self._log.exception("action=execute actor=%s status=error", actor)
            raise
```

## 23. What makes a singleton difficult to test under concurrency?

**Answer**  
A singleton acts as hidden global mutable state: mutations from one test bleed unpredictably into subsequent tests (breaking test isolation and parallel execution), and concurrent threads/coroutines can trigger race conditions during initialization or shared-field updates without locks. Prefer passing explicit, scoped instances through dependency injection and letting the application's entry point control lifetime.
