# Задание 14. Наследование, полиморфизм и обобщённые типы

## Что требуется

Нужно определить `Vector[T]`, где элементы `T` наследуются от `General`. Векторы одинаковой длины складываются поэлементно. Если длины отличаются, результат - `None`.

Отдельно нужно показать, что сложение работает для вложенных векторов, например `Vector[Vector[Vector[T]]]`.

## Идея решения

Самого наследования от `General` недостаточно: из него не следует, что у любого `T` есть операция сложения. Поэтому вводится промежуточный класс `Addable`, наследник `General`. Он обозначает типы, для которых сложение предусмотрено.

`Vector` тоже наследуется от `Addable`. Поэтому вектор сам может быть элементом другого вектора. Когда складываются вложенные векторы, операция рекурсивно применяется к их элементам.

В Python `None` используется как результат для векторов разной длины. `NotImplemented` означает, что операция сложения для переданного типа не поддерживается.

## Реализация

```python
from __future__ import annotations

from types import NotImplementedType
from typing import Generic, TypeVar, cast


class General:
    """Корневой класс проектной иерархии."""


class Addable(General):
    """Базовый класс для типов, значения которых можно складывать."""

    def __add__(
        self,
        other: object,
    ) -> Addable | None | NotImplementedType:
        return NotImplemented


T = TypeVar("T", bound=Addable)


class Vector(Addable, Generic[T]):
    """Линейный массив элементов, поддерживающих сложение."""

    def __init__(self, values: list[T]) -> None:
        if not all(isinstance(value, Addable) for value in values):
            raise TypeError("Элементы вектора должны поддерживать сложение")

        self.values = values

    def __add__(
        self,
        other: object,
    ) -> Vector[T] | None | NotImplementedType:
        if not isinstance(other, Vector):
            return NotImplemented

        if len(self.values) != len(other.values):
            return None

        result: list[T] = []

        for left, right in zip(self.values, other.values):
            value = left + right

            if value is None:
                return None

            if value is NotImplemented:
                return NotImplemented

            result.append(cast(T, value))

        return Vector(result)

    def __repr__(self) -> str:
        return f"Vector({self.values!r})"


class Integer(Addable):
    """Пример собственного складываемого типа."""

    def __init__(self, value: int) -> None:
        self.value = value

    def __add__(self, other: object) -> Integer | NotImplementedType:
        if not isinstance(other, Integer):
            return NotImplemented

        return Integer(self.value + other.value)

    def __repr__(self) -> str:
        return f"Integer({self.value})"
```

## Проверка сложения

```python
first = Vector([Integer(1), Integer(2)])
second = Vector([Integer(10), Integer(20)])
different_length = Vector([Integer(10)])

print(first + second)
# Vector([Integer(11), Integer(22)])

print(first + different_length)
# None
```

Первый вектор складывается со вторым по соответствующим индексам. При разной длине операция возвращает `None`.

## Проверка тройной вложенности

```python
first_nested = Vector([
    Vector([
        Vector([Integer(1), Integer(2)])
    ])
])

second_nested = Vector([
    Vector([
        Vector([Integer(10), Integer(20)])
    ])
])

print(first_nested + second_nested)
# Vector([Vector([Vector([Integer(11), Integer(22)])])])
```

Сложение проходит от внешнего вектора внутрь. Каждый уровень вызывает ту же операцию `+` у своих элементов. Если на любом уровне длины не совпадут, `None` вернётся как результат сложения всего выражения.

## Вывод

`T` ограничен классом `Addable`, который наследуется от `General`. Такое ограничение гарантирует, что элементы вектора умеют складываться. Поскольку `Vector` также является `Addable`, его можно использовать как тип элементов другого `Vector`. Поэтому один и тот же алгоритм работает и для `Vector[T]`, и для `Vector[Vector[Vector[T]]]`.
