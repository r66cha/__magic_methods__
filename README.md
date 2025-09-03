# Магические методы Python

## Конструкторы и жизненный цикл

- `__new__(cls, ...)` — создание нового объекта
- `__init__(self, ...)` — инициализация объекта
- `__del__(self)` — деструктор, вызывается при сборке мусора
- `__init_subclass__(cls, **kwargs)` — вызывается при наследовании
- `__class_getitem__(cls, key)` — поддержка generic-типов
- `__mro_entries__(self, bases)` — корректировка MRO при наследовании
- `__subclasshook__(cls, subclass)` — проверка подклассов ABC
- `__instancecheck__(self, instance)` — проверка isinstance для ABC
- `__subclasscheck__(self, subclass)` — проверка issubclass для ABC
- `__prepare__(mcls, name, bases, **kw)` — подготовка пространства имён класса

## Представление и преобразования

- `__repr__(self)` — официальное представление объекта
- `__str__(self)` — строковое представление
- `__format__(self, spec)` — форматирование через f-string или format()
- `__bytes__(self)` — преобразование в байты
- `__bool__(self)` — преобразование в логическое значение
- `__hash__(self)` — хэш объекта
- `__sizeof__(self)` — размер объекта в памяти
- `__fspath__(self)` — путь для os.PathLike

## Атрибуты и дескрипторы

- `__getattr__(self, name)` — вызывается при отсутствии атрибута
- `__getattribute__(self, name)` — вызывается при любом доступе к атрибуту
- `__setattr__(self, name, value)` — установка атрибута
- `__delattr__(self, name)` — удаление атрибута
- `__dir__(self)` — возвращает список атрибутов объекта
- `__get__(self, instance, owner)` — получение значения дескриптора
- `__set__(self, instance, value)` — установка значения дескриптора
- `__delete__(self, instance)` — удаление значения дескриптора
- `__set_name__(self, owner, name)` — имя атрибута при использовании дескриптора

## Вызываемость и контекст

- `__call__(self, *args, **kwargs)` — делает объект вызываемым
- `__enter__(self)` — начало контекстного менеджера
- `__exit__(self, exc_type, exc, tb)` — завершение контекстного менеджера
- `__aenter__(self)` — async-версия `__enter__`
- `__aexit__(self, exc_type, exc, tb)` — async-версия `__exit__`

## Итераторы и контейнеры

- `__iter__(self)` — возвращает итератор
- `__next__(self)` — возвращает следующий элемент итератора
- `__reversed__(self)` — поддержка `reversed()`
- `__len__(self)` — длина объекта
- `__length_hint__(self)` — подсказка длины итератора
- `__contains__(self, item)` — проверка `in`
- `__getitem__(self, key)` — доступ по индексу или срезу
- `__setitem__(self, key, value)` — установка по индексу или срезу
- `__delitem__(self, key)` — удаление по индексу или срезу
- `__missing__(self, key)` — для dict-подклассов при отсутствии ключа

## Сравнение

- `__lt__(self, other)` — меньше `<`
- `__le__(self, other)` — меньше или равно `<=`
- `__eq__(self, other)` — равно `==`
- `__ne__(self, other)` — не равно `!=`
- `__gt__(self, other)` — больше `>`
- `__ge__(self, other)` — больше или равно `>=`

## Арифметика и операции

- `__add__(self, other)` — сложение `+`
- `__sub__(self, other)` — вычитание `-`
- `__mul__(self, other)` — умножение `*`
- `__matmul__(self, other)` — матричное умножение `@`
- `__truediv__(self, other)` — деление `/`
- `__floordiv__(self, other)` — целочисленное деление `//`
- `__mod__(self, other)` — остаток `%`
- `__divmod__(self, other)` — деление с остатком
- `__pow__(self, other[, modulo])` — возведение в степень `**`
- `__lshift__(self, other)` — сдвиг влево `<<`
- `__rshift__(self, other)` — сдвиг вправо `>>`
- `__and__(self, other)` — побитовое И `&`
- `__xor__(self, other)` — побитовое XOR `^`
- `__or__(self, other)` — побитовое ИЛИ `|`
- `__neg__(self)` — унарный минус `-obj`
- `__pos__(self)` — унарный плюс `+obj`
- `__abs__(self)` — абсолютное значение `abs(obj)`
- `__invert__(self)` — побитовое отрицание `~obj`

## Реверсные операции

- `__radd__(self, other)` — `other + self`
- `__rsub__(self, other)` — `other - self`
- `__rmul__(self, other)` — `other * self`
- …и так далее для всех арифметических методов

## Прочее

- `__copy__(self)` — shallow copy
- `__deepcopy__(self, memo)` — deepcopy
