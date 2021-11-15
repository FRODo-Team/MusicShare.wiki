# Стиль написания исходного кода

## Основные положения
Базируемся на гайде по C++ от google, но с некоторыми поправками. Моменты, которые не будут описаны ниже, уточняем [здесь](https://google.github.io/styleguide/cppguide.html).

* максимальная длинна строки = 80 символов
* открывающая скобка `{` располагается на той же строке с отступом в 1 пробел.
```
void Function(int arg) {
    // code ...
    if (arg > 0) {
        // ...
    } else { 
        // ...
    }
}    
```

## Правила именования
### Файлы
**Расширения**
* компилируемые - `.cc`
* заголовочные - `.h`

Для **названий** файлов всегда используем snake_case. Например, определим некий класс:

```
class SomeClassWithCoolName {
public:
    ...
};
...
```

соответствующие ему файлы:
`some_class_with_cool_name.h`
`some_class_with_cool_name.cc`

### Пользовательские типы
Для всех пользовательских типов используем `CamelCase`

`class SomeRepository { ... };`

`struct FunnyStruct { ... };`

в том числе при определении псевдонимов через `using`

`using FunnyStructContainer = std::vector<FunnyStruct>;`

`using Id = uint64_t;`

### Названия функций, методов
Используем `CamelCase`

```
class SomeClass {
...
    void Method(int arg_1, int arg_2);
}

int Function(int arg_1, int argc_2) { }
```

### Переменные
#### Локальные
В целом используем `snake_case`

```
FunnyStruct server_data;
```

#### Поля классов
Для приватных членов классов используем префикс `m_`

Для статических - префикс `s_`

```
class Human {
public:
    static const Human *s_god_of_humanity;
private:
    Human *m_parrent;
    std::vector<Human *> m_children;
};
```

#### Аргументы функций, методов
Если входной аргумент изменяется в результате выполнения функции/метода, используем префикс `out_`
```
Error ReadFile(const std::string &filepath, std::string &out_filedata) {
    // запись данных из файла в out_filedata
    return Error::Ok;
}
```

#### Пространства имен
используем `snake_case`. После объявления пространства имен, отступ сохраняется
```
#include <somelib.h>

namespace music_share {

struct User {
    uint32_t id;
    std::string name;
    ...
};

} // namespace music_share
```

_примечание: самый верхний неймспейс нашего проекта - `music_share`_


## Стражи включений и макросы
В заголовочных файлах используем стандартные стражи включений, директиву `#pragma once` не используем. Макрос стража формируется по следующему паттерну:
`<Аббревиатура Проекта>_<Путь от корневой папки проекта>_<название файла>_H_`

Пусть имеем файл со следующим расположением `src/common/some_subdir/irepository.h`, тогда макрос выглядит следующим образом:

```
#ifndef MUS_COMMON_SOME_SUBDIR_IREPOSITORY_H_
#define MUS_COMMON_SOME_SUBDIR_IREPOSITORY_H_
#endif // MUS_COMMON_SOME_SUBDIR_IREPOSITORY_H_
```
_p.s_ директории `src`, `lib` в именование инклюд-гварда не включаются

_p.p.s_: аббревиатура для нашего проекта - **MUS**, ее можно использовать и для определения неких макросов

```
#define MUS_LOG_WARNING(msg) \ 
    ...
```

## Рекомендации по написанию кода
### Использование пространства имен
В заголовочных файлах (особенно в глобальном скопе) ни в коем случае не используем using namespace.
Но, в крайних случаях (если неймспейс очень длинный), это можно делать внутри тела функций, например:
```
void SomeFunction() {
    using namespace DirectX::Math::Geometry;
    Vector3 a = {1, 2, 3};
}
```
вместо
```
void SomeFunction() {
    DirectX::Math::Geometry::Vector3 a = {1, 2, 3};
}
```
### Использование C++11 auto
Допускается использование ключевого слова auto только в тех местах, где явным образом понятно, какой тип у переменной. Например, при конструировании объектов, завернутых в умный указатель:

```
auto user_repository = std::make_unique<UserRepositoryPostgres>(connection_to_database);
```
вместо
```
UserRepositoryPostgres user_repository = std::make_unique<UserRepositoryPostgres>(connection_to_database);
```

недопустимо:
```
auto x = FunctionThatReturnsSomething();
for (auto i = 0; i < 10; ++i) { };
// и т. д.
```

### Расположение заголовочных файлов
В случае, если компонент - это библиотека, публичные заголовки выносим в директорию `include`, приватные заголовки, используемые только внутри реализации библиотеки, располагаем вместе с компилируемыми .cc файлами в директории `src`.

В случае, если компонент - исполняемый файл, располагаем заголовочные файлы вместе с компилируемыми в `src`.

### enum vs class enum
Используем class enum
```

enum class UrlTableError {
  Ok = 0,
  OutOfMemory,
  MalformedInput,
};

UrlTableError err = UrlTableError::Ok;
```

### Указатели
Используем умные указатели из C++ 11
* `std::unique_ptr<T>`
* `std::shared_ptr<T>`
* `std::weak_ptr<T>`

Конструируем объекты через `make`-функции:
```
struct A {
    int data;
};

auto a_1 = std::make_unique<A>(/* параметры конструктора */);
auto a_2 = std::make_shared<A>(/* параметры конструктора */);

std::weak_ptr<A> a_2_ref = a_2;
if (shared_ptr<A> sp_a = a_2_ref.lock()) {
    sp_a->data = 10;
}

```

### Ссылки `&`
По возможности используем ссылки, вместо указателей:

```
struct A {
    int data;
};

void InitA(A& a) {
    a.data = 15;
}

auto a = std::make_unique<A>();
InitA(*a);                     // передаем &-ссылку
std::cout << a->data;
```
