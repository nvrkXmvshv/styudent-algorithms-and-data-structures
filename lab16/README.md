# Лабораторная работа №16

МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ  
РОССИЙСКОЙ ФЕДЕРАЦИИ

Федеральное государственное автономное образовательное учреждение  
высшего образования

«СЕВЕРО-КАВКАЗСКИЙ ФЕДЕРАЛЬНЫЙ УНИВЕРСИТЕТ»

Институт перспективной инженерии  
Департамент цифровых робототехнических систем и электроники

## Отчёт к лабораторной работе № 16

Проектирование иерархии классов. Наследование и полиморфизм

Дисциплина: Алгоритмы и структуры данных  
Вариант 8

Выполнил: Ванян Давид Егорович
2 курс, группа ПИЖ-б-о-25-2  
Направление 09.03.04 «Программная инженерия»  
  
Проверил: Новикова Е. Н.  
Заведующая Межинститутской базовой кафедрой ДЦРСЭИПИ

Ставрополь 2026

## Цель работы

Спроектировать иерархию классов, применить открытое наследование, абстрактный базовый класс, виртуальные методы и безопасное полиморфное владение объектами. Построить диаграмму UML.

##  Полный листинг программы с комментариями

### device.hpp

```cpp
#pragma once
#include <cmath>
#include <ostream>
#include <stdexcept>
#include <string>
#include <utility>

namespace lab16 {

// Проверка текста: не пустой и не состоит из одних пробельных символов.
inline void checkText(const std::string& text) {
    if (text.empty() || text.find_first_not_of(" \t\r\n") == std::string::npos)
        throw std::invalid_argument("Text must not be empty");
}

// Абстрактный базовый класс: бренд, модель, цена.
class Device {
protected:
    std::string brand, model;
    double price;

public:
    // Конструктор: текст проверяется, цена — конечная и неотрицательная.
    Device(std::string b, std::string m, double p)
        : brand(std::move(b)), model(std::move(m)), price(p) {
        checkText(brand); checkText(model);
        if (!std::isfinite(price) || price < 0)
            throw std::invalid_argument("Price must be finite and nonnegative");
    }

    // Виртуальный деструктор: удаление наследника через указатель Device вызовет его деструктор.
    virtual ~Device() = default;

    // Тип устройства — определяется в наследниках.
    virtual const char* getType() const = 0;

    // Детали устройства — определяются в наследниках.
    virtual void printDetails(std::ostream& out) const = 0;

    // Общая печать: тип, бренд, модель, цена + детали из наследника.
    // Конкретная реализация printDetails выбирается во время выполнения.
    void printInfo(std::ostream& out) const {
        out << getType() << ": " << brand << ' ' << model << ", price=" << price << '\n';
        printDetails(out);
    }
};

// Ноутбук: дополнительно хранит ОС.
class Laptop final : public Device {
    std::string os = "not installed";

public:
    using Device::Device;                                            // Наследуем конструктор базового класса.

    const char* getType() const override { return "Laptop"; }

    // Установка ОС: текст проверяется.
    void installOS(const std::string& name) { checkText(name); os = name; }

    void printDetails(std::ostream& out) const override { out << "OS: " << os << '\n'; }
};

// Смартфон: дополнительно хранит номер последнего вызова.
class Smartphone final : public Device {
    std::string lastCall = "none";

public:
    using Device::Device;

    const char* getType() const override { return "Smartphone"; }

    // Совершение звонка: номер — необязательный '+' и от 3 до 15 цифр.
    void makeCall(const std::string& number) {
        const std::size_t start = !number.empty() && number[0] == '+' ? 1 : 0;
        if (number.size() < start + 3 || number.size() > start + 15 ||
            number.find_first_not_of("0123456789", start) != std::string::npos)
            throw std::invalid_argument("Invalid phone number");
        lastCall = number;
    }

    void printDetails(std::ostream& out) const override { out << "Last call: " << lastCall << '\n'; }
};

// Планшет: дополнительно хранит заметку от стилуса.
class Tablet final : public Device {
    std::string note = "empty";

public:
    using Device::Device;

    const char* getType() const override { return "Tablet"; }

    // Запись стилусом: текст проверяется.
    void stylusWrite(const std::string& text) { checkText(text); note = text; }

    void printDetails(std::ostream& out) const override { out << "Stylus note: " << note << '\n'; }
};

} // namespace lab16
```

### main.cpp

```cpp
#include "device.hpp"
#include <iomanip>
#include <iostream>
#include <memory>
#include <vector>

int main() {
    try {
        using namespace lab16;
        auto laptop = std::make_unique<Laptop>("Lenovo", "ThinkPad", 85000);
        auto phone = std::make_unique<Smartphone>("Samsung", "Galaxy", 50000);
        auto tablet = std::make_unique<Tablet>("Apple", "iPad", 65000);
        laptop->installOS("Linux");
        phone->makeCall("+79001234567");
        tablet->stylusWrite("Algorithms and data structures");

        // Одна коллекция владеет объектами разных производных типов.
        std::vector<std::unique_ptr<Device>> devices;
        devices.push_back(std::move(laptop));
        devices.push_back(std::move(phone));
        devices.push_back(std::move(tablet));
        std::cout << std::fixed << std::setprecision(2);
        for (const auto& device : devices) {
            device->printInfo(std::cout);
            std::cout << '\n';
        }
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << '\n';
        return 1;
    }
}
```

### tests.cpp

```cpp
#include "device.hpp"
#include <iostream>
#include <limits>
#include <memory>
#include <sstream>
#include <type_traits>

void require(bool ok) { if (!ok) throw std::runtime_error("Test failed"); }
template<class F> void rejects(F action) {
    try { action(); } catch (const std::invalid_argument&) { return; }
    throw std::runtime_error("Expected invalid_argument");
}

int main() {
    using namespace lab16;
    static_assert(std::is_abstract_v<Device>);
    static_assert(std::has_virtual_destructor_v<Device>);
    Laptop laptop("Lenovo", "ThinkPad", 85000);
    Smartphone phone("Samsung", "Galaxy", 50000);
    Tablet tablet("Apple", "iPad", 65000);
    laptop.installOS("Linux"); phone.makeCall("+79001234567"); tablet.stylusWrite("Hello");
    std::ostringstream out;
    // Проверяем позднее связывание через общий базовый интерфейс.
    const Device* devices[] = {&laptop, &phone, &tablet};
    for (const Device* p : devices) p->printInfo(out);
    require(out.str().find("Laptop: Lenovo ThinkPad") != std::string::npos);
    require(out.str().find("OS: Linux") != std::string::npos);
    require(out.str().find("Last call: +79001234567") != std::string::npos);
    require(out.str().find("Stylus note: Hello") != std::string::npos);
    rejects([] { Laptop("", "X", 1); });
    rejects([] { Tablet("X", " ", 1); });
    rejects([] { Smartphone("X", "Y", -1); });
    rejects([] { Laptop("X", "Y", std::numeric_limits<double>::infinity()); });
    rejects([] { Laptop("X", "Y", std::numeric_limits<double>::quiet_NaN()); });
    rejects([&] { laptop.installOS(""); });
    rejects([&] { tablet.stylusWrite(" "); });
    for (const auto* number : {"", "+", "12", "abc", "123x", "1234567890123456"})
        rejects([&] { phone.makeCall(number); });
    phone.makeCall("123");
    Laptop freeDevice("A", "B", 0);
    // Деструктор наследника должен вызываться при удалении через Device.
    bool destroyed = false;
    struct Probe : Device {
        bool& flag;
        explicit Probe(bool& f) : Device("A", "B", 0), flag(f) {}
        ~Probe() override { flag = true; }
        const char* getType() const override { return "Probe"; }
        void printDetails(std::ostream&) const override {}
    };
    { std::unique_ptr<Device> p = std::make_unique<Probe>(destroyed); }
    require(destroyed);
    std::cout << "PASS: abstract base and virtual destructor\n"
              << "PASS: polymorphic output and all three specific methods\n"
              << "PASS: invalid price, text, phone; zero price\n"
              << "PASS: destruction through base pointer\nAll tests passed\n";
}
```

## Результаты работы

| Тип | Бренд и модель | Цена | Специфичный метод | Новое состояние |
| --- | --- | --- | --- | --- |
| Laptop | Lenovo ThinkPad | 85000 | installOS("Linux") | ОС Linux |
| Smartphone | Samsung Galaxy | 50000 | makeCall("+79001234567") | Последний звонок +79001234567 |
| Tablet | Apple iPad | 65000 | stylusWrite(...) | Заметка Algorithms and data structures |

![Полиморфный вывод устройств](screenshots/demo.png)

Проверены абстрактность базового класса, наличие виртуального деструктора, вызовы через базовые указатели и фактическое выполнение деструктора наследника. Отдельно проверены пустые поля, отрицательная цена, бесконечность, NaN, допустимая нулевая цена и неверные номера телефонов. Все проверки прошли.

![Проверки классов и полиморфизма](screenshots/tests.png)

![UML-диаграмма](screenshots/uml.png)

## Ответы на контрольные вопросы

1. **Что такое наследование и какие его виды есть в C++?**

   Наследование создаёт производный тип на основе базового. По доступу бывает public, protected и private; по структуре - одиночным, множественным и многоуровневым. Виртуальное наследование устраняет дублирование общего базового подобъекта.

2. **Что выражает public-наследование?**

   Отношение «является»: наследник можно использовать там, где ожидается базовый тип. Публичные члены остаются публичными, защищённые - защищёнными.

3. **Что такое виртуальный метод?**

   Метод с динамическим выбором реализации при вызове через базовый указатель или ссылку. Он позволяет разным наследникам отвечать на один интерфейс.

4. **Что такое чисто виртуальный метод и абстрактный класс?**

   Метод с `=0` задаёт обязательную операцию интерфейса. Класс с непереопределённым чисто виртуальным методом абстрактен и не допускает создания своих объектов.

5. **Почему деструктор базового класса должен быть виртуальным?**

   Если через базовый указатель удаляется наследник, виртуальный деструктор обеспечивает вызов деструкторов конкретного типа и его базы. При невиртуальном деструкторе такое удаление имеет неопределённое поведение.

6. **Что такое позднее связывание?**

   Выбор реализации виртуального метода во время выполнения по динамическому типу объекта, например `printDetails()` в общем цикле устройств.

7. **Как переопределить метод и что делает override?**

   Объявить в наследнике метод с совместимой сигнатурой и указать `override`. Компилятор сообщит об ошибке, если базового виртуального метода с такой сигнатурой нет.

8. **Что такое RTTI и dynamic_cast?**

   RTTI предоставляет информацию о динамическом типе полиморфного объекта. Неуспешный `dynamic_cast` указателя возвращает nullptr, ссылки - выбрасывает std::bad_cast. В работе нужное поведение вызывается виртуально без приведения.

9. **Как вызвать метод базового класса?**

   Использовать квалифицированное имя, например `Device::printInfo(out)`. Для вызова конструктора базы используют список инициализации наследника.

10. **Что показывает диаграмма классов UML?**

   Классы, их поля, операции, видимость и связи. Наследование рисуют сплошной линией с пустым треугольником к базе, агрегацию - пустым ромбом, композицию - закрашенным.

11. **Что такое паттерн «Стратегия»?**

   Семейство взаимозаменяемых алгоритмов задаётся общим интерфейсом. Контекст владеет выбранной стратегией и делегирует ей работу, например сортировку или сжатие.

12. **Что такое виртуальный деструктор и почему он важен?**

   `virtual ~Device() = default` участвует в динамической диспетчеризации уничтожения. Благодаря ему `unique_ptr<Device>` корректно уничтожает Laptop, Smartphone и Tablet.

## Выводы

Спроектирована и реализована иерархия Device с тремя производными типами. Виртуальные методы обеспечивают общий вывод, специфичные операции меняют состояние устройств, а unique_ptr и виртуальный деструктор обеспечивают управление временем жизни объектов.

