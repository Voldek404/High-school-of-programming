# Задание 15. Наследование вместо поля с вариантами

Для примера взял трансформаторы. Если хранить вид трансформатора в поле `kind`, а потом в разных местах проверять его через `if/else`, при добавлении нового вида придётся искать и менять эти проверки.

## Было

```python
class Transformer:
    def __init__(self, kind: str) -> None:
        self.kind = kind

    def measure(self) -> str:
        if self.kind == "current":
            return "Измеряем ток"
        elif self.kind == "voltage":
            return "Измеряем напряжение"
        else:
            raise ValueError("Неизвестный тип трансформатора")
```

Вся разница между видами трансформатора зашита в условной цепочке.

## Стало

```python
class Transformer:
    def measure(self) -> str:
        raise NotImplementedError


class CurrentTransformer(Transformer):
    def measure(self) -> str:
        return "Измеряем ток"


class VoltageTransformer(Transformer):
    def measure(self) -> str:
        return "Измеряем напряжение"


def inspect_transformer(transformer: Transformer) -> None:
    print(transformer.measure())


inspect_transformer(CurrentTransformer())
inspect_transformer(VoltageTransformer())
```

Результат:

```text
Измеряем ток
Измеряем напряжение
```

Теперь общий код просто вызывает `measure()`. Нужная реализация выбирается по классу объекта, а проверять `kind` через `if/else` не приходится.

Новый класс здесь нужен потому, что разные виды трансформаторов выполняют разную работу. Если бы `kind` использовался только для подписи или статистики, отдельные классы были бы лишними.
