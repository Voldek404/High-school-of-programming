# Задание 10. Запрет переопределения методов в Python

## Простое объяснение

Иногда спецификация требует, чтобы определённое поведение было одинаковым у всех объектов. Тогда общий метод размещают в родительском классе и помечают как запрещённый для переопределения.

В Python для этого есть декоратор `@final` из модуля `typing`. Он сообщает статическим анализаторам типов, например mypy, что потомок не должен переопределять этот метод. Это полезно для принципа Открыт–Закрыт: базовый алгоритм остаётся неизменным, а классы-потомки добавляют свои особенности через отдельные методы.

Важно: Python не запрещает такое переопределение во время выполнения. `@final` — это ограничение для статической проверки и подсказка разработчикам; сам интерпретатор его не блокирует.

## Пример с трансформаторами

```python
from typing import final


class Transformer:
    """Общий тип трансформатора."""

    def __init__(self, brand: str, model: str) -> None:
        self.brand = brand
        self.model = model

    @final
    def describe(self) -> str:
        """Общее описание в едином формате."""
        return f"{self.brand} {self.model}"


class CurrentTransformer(Transformer):
    """Трансформатор тока."""

    def measure_current(self) -> float:
        return 5.0


class VoltageTransformer(Transformer):
    """Трансформатор напряжения."""

    def measure_voltage(self) -> float:
        return 100.0


current_transformer = CurrentTransformer("Энергия", "ТТ-100")
voltage_transformer = VoltageTransformer("Энергия", "ТН-200")

print(current_transformer.describe())  # Энергия ТТ-100
print(voltage_transformer.describe())  # Энергия ТН-200
print(current_transformer.measure_current())  # 5.0
print(voltage_transformer.measure_voltage())  # 100.0
```

Метод `describe` общий и помечен `@final`: обе специализации используют одинаковый формат описания. При этом они по-прежнему могут добавлять собственное поведение — например, `measure_current` и `measure_voltage`.

Если попытаться переопределить `describe`, mypy должен сообщить об ошибке:

```python
class SpecialTransformer(Transformer):
    def describe(self) -> str:  # Ошибка: переопределяется final-метод
        return "Особый трансформатор"
```

Проверка:

```bash
mypy task_13_open_closed.py
```

## Вывод

В Python запрет переопределения методов поддерживается через `typing.final` на уровне статической проверки. Этот механизм помогает зафиксировать методы, которые по спецификации должны сохранять единое поведение. Сам Python во время выполнения ограничение не обеспечивает.
