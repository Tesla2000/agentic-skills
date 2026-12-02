---
name: branded-typeguard-actions
description: action base class, can_be_performed, perform, TypeGuard, TypeIs, brand, Never member, generic Proven type, type parameter bound, Protocol, precondition, validated input, unchecked perform
---

- An action is split into a check and an execution. The check proves a precondition once and hands the proof to the execution through the type system. Execution cannot be reached with unchecked input, so it contains no validation.
- The base class is generic over the proven type. `Input` is the project's broad input type (a model or a Protocol), `Proven` is a type that narrows it:

```python
class Action[Proven: Input](BaseModel):
    @abstractmethod
    def can_be_performed(self, value: Input) -> TypeGuard[Proven]: ...

    @abstractmethod
    def perform(self, value: Proven) -> Input: ...
```

- A subclass fixes `Proven` to its own brand, a private type in the subclass's module that narrows `Input`. When `Input` is a concrete class, the brand is a `NewType`:

```python
_ShippableOrder = NewType("_ShippableOrder", Order)


class _Ship(Action[_ShippableOrder]):
    def can_be_performed(self, value: Order) -> TypeGuard[_ShippableOrder]:
        return value.paid and value.stock >= self.quantity

    def perform(self, value: _ShippableOrder) -> Order:
        return value.model_copy(update={"stock": value.stock - self.quantity})
```

- When `Input` is a Protocol, `NewType` cannot wrap it (mypy: "NewType cannot be used with protocol classes"). The brand is then a private class that extends the Protocol and declares one member, `__: Never`:

```python
class _ShippableOrder(OrderProtocol):
    __: Never
```

- The `Never` member is a workaround for Protocols only. Without it every value that structurally matches the Protocol also matches the brand, so the `TypeGuard` would prove nothing. With it no value matches by accident and only the `TypeGuard` produces a brand. A concrete `Input` uses `NewType`, not `__: Never`.
- `NewType` cannot wrap a union type either. Use one `NewType` per member combined in a union alias, or give the members a common base class.
- `can_be_performed` takes the broad `Input` and returns `TypeGuard[Proven]`. Never `TypeIs`: it also narrows the negative branch, which makes the `else` of a same-type check `Never`.
- `perform` takes the brand and returns the broad `Input`. The result is unbranded and must pass a check again before another action runs.
- mypy does not narrow a `TypeIs` to a `NewType`, another reason to return `TypeGuard`.
- One brand per action. Never share a brand between actions, export it, or use it as another action's type argument.
- Never create a brand by calling it (`_ShippableOrder(value)`), by `cast`, or by silencing the checker. Only the `TypeGuard` produces one.
- `can_be_performed` checks every precondition `perform` relies on: a lookup that can miss, a value that can be absent, a quantity, a time, a capacity. A lookup in `perform` that can miss means the check is incomplete.
- `perform` has no validity branches: no early return of the unchanged input, no `is None` check, no bounds branch, no `try` over a rejected state. It calls only helpers whose return types contain no `None`.
- `can_be_performed` has no side effects and does not build the result. `perform` builds it once.
- An action with no precondition fixes `Proven` to `Input`, returns `True`, and has no brand.
- A brand proves that the class's check passed, not which instance ran it. Call the check and `perform` on the same action instance.
- The type parameter syntax needs `requires-python` 3.12 or higher. Below that, use a `TypeVar` with the same bound.
