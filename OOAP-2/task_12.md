# Задание 12. Попытка присваивания

## Простыми словами

Обычная проверка `isinstance` отвечает на вопрос: «Подходит ли этот объект по типу?» Она возвращает `True` или `False`.

Попытка присваивания объединяет проверку с самим присваиванием: если объект подходит для ожидаемого типа, операция возвращает этот объект. Если не подходит, возвращает пустое значение `None` — аналог `Void` из описанной модели.

Вместо того чтобы разбирать конкретные классы цепочкой условий, мы проверяем совместимость с одним ожидаемым типом. Например, экземпляр `CurrentTransformer` подходит для типа `Transformer`, потому что трансформатор тока является трансформатором.

## Пример на трансформаторах

```python
from typing import Self


class General:
    """Общая база проекта с попыткой присваивания."""

    @classmethod
    def assignment_attempt(cls, source: object) -> Self | None:
        """Возвращает source, если он совместим с классом-приёмником."""
        if isinstance(source, cls):
            return source
        return None


class Any(General):
    """Общий открытый промежуточный класс проекта."""

    pass


class Transformer(Any):
    """Общий тип трансформатора."""

    pass


class CurrentTransformer(Transformer):
    """Трансформатор тока."""

    pass


class VoltageTransformer(Transformer):
    """Трансформатор напряжения."""

    pass


source: object = CurrentTransformer()

# CurrentTransformer является Transformer, поэтому объект подходит.
as_transformer = Transformer.assignment_attempt(source)

# Объект также подходит для своего конкретного типа.
as_current_transformer = CurrentTransformer.assignment_attempt(source)

# CurrentTransformer не является VoltageTransformer, поэтому результат None.
as_voltage_transformer = VoltageTransformer.assignment_attempt(source)

print(type(as_transformer).__name__ if as_transformer is not None else None)
print(type(as_current_transformer).__name__ if as_current_transformer is not None else None)
print(as_voltage_transformer)
```

Результат:

```text
CurrentTransformer
CurrentTransformer
None
```

## Что здесь происходит

Метод `assignment_attempt` определён один раз в `General`. Так как `Any`, `Transformer` и конкретные виды трансформаторов наследуются от `General`, метод им доступен без повторного копирования.

Когда мы пишем `Transformer.assignment_attempt(source)`, класс `Transformer` становится ожидаемым типом. Метод проверяет, является ли переданный объект экземпляром `Transformer` или его потомка. Если да, возвращает тот же объект; если нет — `None`.

## Важное уточнение про Python

В Python нет встроенной операции `assignment_attempt`. Это примерная реализация идеи статьи. Внутри неё используется `isinstance`, а результат объединяет проверку совместимости с возвратом объекта или `None`.

То есть здесь мы не избавились от проверки типа вообще, а собрали её в одной общей операции вместо цепочек проверок конкретных классов по всему коду. В языках со статической системой типов часть совместимости может проверяться компилятором; Python сам по себе такую проверку при обычном присваивании не делает.
