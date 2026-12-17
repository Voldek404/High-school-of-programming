# Задание 16. Полиморфный и ковариантный вызовы методов

> Если используемый вами язык программирования это допускает, напишите примеры полиморфного и ковариантного вызовов метода.

Язык — Python 3.12. В обоих примерах использую одну модель — драйверы счётчиков.

## 1. Полиморфный вызов

```python
from abc import ABC, abstractmethod


class MeterDriver(ABC):
    @abstractmethod
    def read_energy(self) -> float:
        ...


class MercuryDriver(MeterDriver):
    def read_energy(self) -> float:
        return 125.0


class ElsterDriver(MeterDriver):
    def read_energy(self) -> float:
        return 240.0


def poll(driver: MeterDriver) -> float:
    return driver.read_energy()


assert poll(MercuryDriver()) == 125.0
assert poll(ElsterDriver()) == 240.0
```

В `poll()` параметр имеет тип `MeterDriver`. Вызов `driver.read_energy()` выполняет реализацию фактического драйвера. Оба класса соблюдают один контракт `read_energy() -> float`.

## 2. Вызов метода с ковариантным типом результата

Код продолжает первый пример.

```python
from typing import override


class DriverFactory(ABC):
    @abstractmethod
    def open_driver(self) -> MeterDriver:
        ...


class MercuryFactory(DriverFactory):
    @override
    def open_driver(self) -> MercuryDriver:
        return MercuryDriver()


def open_and_poll(factory: DriverFactory) -> float:
    driver = factory.open_driver()
    return driver.read_energy()


assert open_and_poll(MercuryFactory()) == 125.0
```

Базовый метод возвращает `MeterDriver`, а переопределённый — более конкретный `MercuryDriver`. Это допустимо, потому что `MercuryDriver` подходит везде, где вызывающему коду обещан `MeterDriver`.

Вызов `factory.open_driver()` использует динамическое связывание. Ковариантность здесь относится к типу результата переопределённого метода.

## Как это связано с `foo<T>(T z)` из статьи

```python
class DriverTools:
    @staticmethod
    def keep_driver[T: MeterDriver](driver: T) -> T:
        return driver


mercury = DriverTools.keep_driver(MercuryDriver())  # MercuryDriver
elster = DriverTools.keep_driver(ElsterDriver())    # ElsterDriver
```

Это обобщённый метод. Анализатор выводит `T` из аргумента, поэтому статический тип результата совпадает с конкретным типом переданного драйвера. Запись с `T` сама по себе выражает параметризацию типом. В примере с фабрикой ковариантность выражена уточнением типа результата при переопределении.

Конфликт из статьи возник бы, если бы переопределение сузило **входной** параметр с `MeterDriver` до `MercuryDriver`. Через базовый контракт вызывающий код вправе передать и `ElsterDriver`, поэтому статический анализатор должен отклонить такое переопределение.
