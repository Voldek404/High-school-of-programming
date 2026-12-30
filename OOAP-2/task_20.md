# Задание 20. Категории наследования

## 1. Наследование вариаций

При функциональной вариации потомок переопределяет метод родителя, сохраняя его сигнатуру и меняя логику работы.

```python
class Meter:
    def calculate_power(self, power: float) -> float:
        return power


class TransformerMeter(Meter):
    def __init__(self, ktt: float, ktn: float):
        self.ktt = ktt
        self.ktn = ktn

    def calculate_power(self, power: float) -> float:
        return power * self.ktt * self.ktn


direct = Meter()
indirect = TransformerMeter(ktt=120, ktn=100)

print(direct.calculate_power(0.25))    # 0.25
print(indirect.calculate_power(0.25))  # 3000.0
```

Метод `calculate_power` сохраняет сигнатуру. В примере прямого учёта значение возвращается без изменения. При трансформаторном учёте вторичная мощность умножается на коэффициенты ТТ и ТН. Предполагается, что показание ещё не приведено к первичной стороне, а вход и выход выражены в одинаковых единицах.

## 2. Наследование с конкретизацией

Абстрактный класс задаёт обязательную операцию. Конкретные классы реализуют её.

```python
from abc import ABC, abstractmethod


class Transformer(ABC):
    @abstractmethod
    def get_ratio(self) -> float:
        pass


class CurrentTransformer(Transformer):
    def __init__(self, primary: float, secondary: float):
        self.primary = primary
        self.secondary = secondary

    def get_ratio(self) -> float:
        return self.primary / self.secondary


class VoltageTransformer(Transformer):
    def __init__(self, primary: float, secondary: float):
        self.primary = primary
        self.secondary = secondary

    def get_ratio(self) -> float:
        return self.primary / self.secondary


tt = CurrentTransformer(600, 5)
tn = VoltageTransformer(10000, 100)

print(tt.get_ratio())  # 120.0
print(tn.get_ratio())  # 100.0
```

`Transformer` задаёт абстрактный метод получения номинального коэффициента трансформации. Потомки реализуют его для ТТ и ТН. Формулы совпадают, поэтому в рабочем проекте их можно вынести в родительский класс. Здесь отдельные реализации показывают механизм конкретизации.

## 3. Структурное наследование

Класс коллекции получает самостоятельную возможность итерации через интерфейс `Iterable`.

```python
from collections.abc import Iterable, Iterator


class TransformerCollection(Iterable[float]):
    def __init__(self, ratios: list[float]):
        self.ratios = ratios

    def __iter__(self) -> Iterator[float]:
        return iter(self.ratios)


transformers = TransformerCollection([120.0, 100.0, 200.0])

for ratio in transformers:
    print(ratio)
```

Коллекция реализует интерфейс `Iterable` и метод `__iter__`. Это позволяет перебирать коэффициенты трансформации в цикле `for`. Сама коллекция при этом не является итератором.
