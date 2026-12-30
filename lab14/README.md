# Лабораторная работа №14

МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ  
РОССИЙСКОЙ ФЕДЕРАЦИИ

Федеральное государственное автономное образовательное учреждение  
высшего образования

«СЕВЕРО-КАВКАЗСКИЙ ФЕДЕРАЛЬНЫЙ УНИВЕРСИТЕТ»

Институт перспективной инженерии  
Департамент цифровых робототехнических систем и электроники

## Отчёт к лабораторной работе № 14

Динамическое программирование. Задача о рюкзаке. Наибольшая общая подпоследовательность (LCS)

Дисциплина: Алгоритмы и структуры данных  
Вариант 8

Выполнил: Ванян Давид Егорович
2 курс, группа ПИЖ-б-о-25-2  
Направление 09.03.04 «Программная инженерия»  
  
Проверил: Новикова Е. Н.  
Заведующая Межинститутской базовой кафедрой ДЦРСЭИПИ

Ставрополь 2026

## Цель работы

Изучить оптимальную подструктуру, перекрывающиеся подзадачи и мемоизацию. Реализовать рюкзак 0/1 с восстановлением предметов и табличный LCS с восстановлением подпоследовательности; организовать пользовательский ввод и вывод таблиц ДП.

## Полный листинг программы с комментариями

### dp.hpp

```cpp
#pragma once
#include <algorithm>
#include <functional>
#include <stdexcept>
#include <vector>

namespace lab14 {

// Таблица ДП: строки — состояния по предметам/префиксам, столбцы — по вместимости/второму префиксу.
using Table = std::vector<std::vector<int>>;

// Предмет рюкзака: вес и ценность.
struct Item { int weight, value; };

// Результат рюкзака: лучшая ценность, индексы выбранных предметов, таблица ДП.
struct KnapsackResult { int value; std::vector<int> selected; Table dp; };

// Задача о рюкзаке 0/1: каждый предмет берётся не более одного раза.
// N ≤ 100, W ≤ 1000; вес в [1, 10^6], ценность в [0, 10^6].
inline KnapsackResult knapsack(const std::vector<Item>& items, int capacity) {
    if (items.size() > 100 || capacity < 0 || capacity > 1000)
        throw std::invalid_argument("Expected N<=100 and 0<=W<=1000");
    for (auto item : items)
        if (item.weight <= 0 || item.weight > 1000000 || item.value < 0 || item.value > 1000000)
            throw std::invalid_argument("Expected 1<=weight<=1000000, 0<=value<=1000000");
    int n = static_cast<int>(items.size());
    // -1 отмечает невычисленное состояние; допустимые стоимости неотрицательны.
    Table memo(n + 1, std::vector<int>(capacity + 1, -1));
    // Состояние: первые i предметов и доступная вместимость w.
    std::function<int(int, int)> solve = [&](int i, int w) -> int {
        int& answer = memo[i][w];
        // Повторный запрос возвращает готовое значение без новой рекурсии.
        if (answer != -1) return answer;
        if (i == 0 || w == 0) return answer = 0;
        // Вариант «не брать» — пропускаем предмет.
        answer = solve(i - 1, w);
        // Вариант «взять» — сравниваем, если предмет помещается.
        const auto item = items[i - 1];
        if (item.weight <= w)
            answer = std::max(answer, solve(i - 1, w - item.weight) + item.value);
        return answer;
    };
    int best = solve(n, capacity), w = capacity;
    std::vector<int> selected;
    // Восстановление: идём от последнего предмета к первому.
    // При равенстве выбираем решение без текущего предмета.
    for (int i = n; i > 0; --i) {
        if (solve(i, w) != solve(i - 1, w)) {
            selected.push_back(i - 1);
            w -= items[i - 1].weight;
        }
    }
    // Индексы получены в обратном порядке — разворачиваем.
    std::reverse(selected.begin(), selected.end());
    // Дозаполняем мемоизацию тем же рекурсивным методом для печати таблицы.
    for (int i = 0; i <= n; ++i)
        for (int c = 0; c <= capacity; ++c) solve(i, c);
    return {best, selected, memo};
}

// Результат LCS: сама подпоследовательность и таблица ДП.
template<class T> struct LcsResult { std::vector<T> sequence; Table dp; };

// Один шаблон вычисляет LCS как для символов, так и для целых чисел.
// Длины последовательностей ≤ 100.
template<class T>
LcsResult<T> lcs(const std::vector<T>& x, const std::vector<T>& y) {
    if (x.size() > 100 || y.size() > 100)
        throw std::invalid_argument("Sequence length must be <=100");
    int m = static_cast<int>(x.size()), n = static_cast<int>(y.size());
    // Нулевая строка и столбец описывают LCS с пустым префиксом.
    Table dp(m + 1, std::vector<int>(n + 1, 0));
    // При совпадении берём диагональ плюс один, иначе максимум соседних состояний.
    for (int i = 1; i <= m; ++i)
        for (int j = 1; j <= n; ++j)
            dp[i][j] = x[i - 1] == y[j - 1] ? dp[i - 1][j - 1] + 1
                         : std::max(dp[i - 1][j], dp[i][j - 1]);
    std::vector<T> sequence;
    int i = m, j = n;
    // Обратный проход по таблице; при равенстве двух вариантов идём влево.
    while (i > 0 && j > 0) {
        if (x[i - 1] == y[j - 1]) {                                  // Символ вошёл в LCS.
            sequence.push_back(x[i - 1]); --i; --j;
        } else if (dp[i - 1][j] > dp[i][j - 1]) --i;                 // Лучше сверху.
        else --j;                                                    // Лучше слева.
    }
    std::reverse(sequence.begin(), sequence.end());
    return {sequence, dp};
}

} // namespace lab14
```

### main.cpp

```cpp
#include "dp.hpp"
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>

using namespace lab14;

// Ширина столбца учитывает и индексы, и максимальное число в таблице.
void printTable(const Table& dp) {
    int width = std::max(4, static_cast<int>(std::to_string(dp.front().size()-1).size())+1);
    for (const auto& row : dp)
        for (int value : row)
            width = std::max(width, static_cast<int>(std::to_string(value).size())+1);
    std::cout << "DP table (row / column):\n    ";
    for (std::size_t j = 0; j < dp.front().size(); ++j) std::cout << std::setw(width) << j;
    std::cout << '\n';
    for (std::size_t i = 0; i < dp.size(); ++i) {
        std::cout << std::setw(4) << i;
        for (int value : dp[i]) std::cout << std::setw(width) << value;
        std::cout << '\n';
    }
}
// Выводим оптимальную ценность, индексы, суммарный вес и полную таблицу ДП.
void printKnapsack(const std::vector<Item>& items, int capacity) {
    auto result = knapsack(items, capacity);
    std::cout << "KNAPSACK 0/1: N=" << items.size() << ", W=" << capacity << '\n';
    for (std::size_t i = 0; i < items.size(); ++i)
        std::cout << "Item " << i << ": weight=" << items[i].weight << ", value=" << items[i].value << '\n';
    std::cout << "Maximum value: " << result.value << "\nSelected indices:";
    int weight = 0;
    for (int id : result.selected) { std::cout << ' ' << id; weight += items[id].weight; }
    std::cout << "\nTotal weight: " << weight << '\n';
    printTable(result.dp);
}
template<class T>
// Показываем исходные последовательности, восстановленную LCS и таблицу длин.
void printLcs(const std::vector<T>& x, const std::vector<T>& y) {
    auto result = lcs(x, y);
    std::cout << "X: "; for (auto v : x) std::cout << v << ' ';
    std::cout << "\nY: "; for (auto v : y) std::cout << v << ' ';
    std::cout << "\nLCS length: " << result.sequence.size() << "\nLCS: ";
    for (auto v : result.sequence) std::cout << v << ' ';
    std::cout << '\n'; printTable(result.dp);
}
// getline сохраняет пробелы внутри строк, а EOF считается неполным вводом.
std::string line() {
    std::string s;
    if (!std::getline(std::cin, s)) throw std::runtime_error("Unexpected EOF");
    if (!s.empty() && s.back() == '\r') s.pop_back();
    return s;
}
// Разбираем целые числа по токенам; пустая строка задаёт пустой массив.
std::vector<int> numbers() {
    std::istringstream input(line()); std::vector<int> result; std::string token;
    while (input >> token) {
        std::istringstream field(token); int value; char extra;
        if (!(field >> value) || (field >> extra)) throw std::runtime_error("Expected integers");
        result.push_back(value);
        if (result.size() > 100) throw std::runtime_error("Too many numbers");
    }
    return result;
}
// Обрабатываем рюкзак, затем LCS двух строк и LCS двух числовых массивов.
void interactive() {
    std::cout << "Enter N W (N<=100, W<=1000):\n";
    auto sizes = numbers();
    if (sizes.size() != 2 || sizes[0] < 0 || sizes[0] > 100 || sizes[1] < 0 || sizes[1] > 1000)
        throw std::runtime_error("Invalid N W");
    std::vector<Item> items;
    for (int i = 0; i < sizes[0]; ++i) {
        std::cout << "Item " << i << ": enter weight value:\n";
        auto pair = numbers();
        if (pair.size() != 2) throw std::runtime_error("Expected weight value");
        items.push_back({pair[0], pair[1]});
    }
    printKnapsack(items, sizes[1]);
    std::cout << "Enter string X (ASCII, <=100 characters):\n"; auto x = line();
    std::cout << "Enter string Y (ASCII, <=100 characters):\n"; auto y = line();
    for (const auto& s : {x,y}) for (unsigned char c : s)
        if (c < 32 || c > 126) throw std::runtime_error("Expected printable ASCII");
    printLcs(std::vector<char>(x.begin(),x.end()), std::vector<char>(y.begin(),y.end()));
    std::cout << "Enter integer array X (<=100 integers, one line):\n"; auto a = numbers();
    std::cout << "Enter integer array Y (<=100 integers, one line):\n"; auto b = numbers();
    printLcs(a,b);
}
int main(int argc, char** argv) {
    try {
        std::string mode = argc == 1 ? "--demo" : argv[1];
        if (argc > 2) throw std::runtime_error("Too many arguments");
        if (mode == "--interactive") interactive();
        else if (mode == "--demo") {
            printKnapsack({{2,3},{3,4},{4,5},{5,8}}, 10);
            std::cout << "\nSTRING LCS\n";
            std::string x="ABCBDAB", y="BDCABA";
            printLcs(std::vector<char>(x.begin(),x.end()), std::vector<char>(y.begin(),y.end()));
            std::cout << "\nINTEGER ARRAY LCS\n";
            printLcs<int>({1,2,3,2,4,1,2},{2,4,3,1,2,1});
        } else throw std::runtime_error("Use --demo or --interactive");
    } catch (const std::exception& e) { std::cerr << "Error: " << e.what() << '\n'; return 1; }
}
```

### tests.cpp

```cpp
#include "dp.hpp"
#include <iostream>
#include <random>
#include <set>
#include <string>
using namespace lab14;
void check(bool ok) { if (!ok) throw std::runtime_error("Test failed"); }
// Проверяем подпоследовательность двумя индексами, сохраняя исходный порядок.
template<class T> bool subsequence(const std::vector<T>& sub, const std::vector<T>& seq) {
    std::size_t i=0;
    for (auto v:seq) if (i<sub.size() && v==sub[i]) ++i;
    return i==sub.size();
}
int main() {
    try {
        check(knapsack({{2,3},{3,4},{4,5},{5,8}},10).value==15);
        check(knapsack({},0).value==0);
        check(knapsack({{1,5}},2).value==5); // Предмет нельзя брать повторно.
        check(knapsack({{5,9}},4).selected.empty());
        check(knapsack({{1,0}},0).value==0);
        check(lcs<int>({}, {1}).sequence.empty());
        check(lcs<int>({1,1,1}, {1,1}).sequence.size()==2);
        std::mt19937 rng(1408);
        // Перебор всех наборов предметов даёт точный эталон стоимости рюкзака.
        for (int t=0;t<300;++t) {
            int n=rng()%11, capacity=rng()%21;
            std::vector<Item> items;
            for(int i=0;i<n;++i) items.push_back({1+int(rng()%9),int(rng()%25)});
            int best=0;
            for(int mask=0;mask<(1<<n);++mask) {
                int w=0,v=0;
                for(int i=0;i<n;++i) if(mask&(1<<i)) { w+=items[i].weight; v+=items[i].value; }
                if(w<=capacity) best=std::max(best,v);
            }
            auto r=knapsack(items,capacity);
            // Восстановленный набор должен иметь оптимальную цену и не содержать повторов.
            int w=0,v=0; std::set<int> unique;
            for(int id:r.selected) { check(id>=0 && id<n); unique.insert(id); w+=items[id].weight; v+=items[id].value; }
            check(r.value==best && v==best && w<=capacity && unique.size()==r.selected.size());
            for(int i=0;i<=n;++i) for(int c=0;c<=capacity;++c) check(r.dp[i][c]>=0);
        }
        std::cout << "Knapsack: 300 exhaustive reference comparisons + boundary cases PASS\n";
        // Перебираем подпоследовательности первого массива и проверяем их во втором.
        for(int t=0;t<300;++t) {
            std::vector<int> a(rng()%11), b(rng()%11);
            for(auto& v:a) v=int(rng()%5)-2;
            for(auto& v:b) v=int(rng()%5)-2;
            std::size_t best=0;
            for(int mask=0;mask<(1<<a.size());++mask) {
                std::vector<int> s;
                for(std::size_t i=0;i<a.size();++i) if(mask&(1<<i)) s.push_back(a[i]);
                if(subsequence(s,b)) best=std::max(best,s.size());
            }
            auto r=lcs(a,b);
            check(r.sequence.size()==best && subsequence(r.sequence,a) && subsequence(r.sequence,b));
            check(r.dp.back().back()==int(best));
        }
        std::cout << "LCS: 300 exhaustive reference comparisons + boundary cases PASS\nALL TESTS PASSED\n";
    } catch(const std::exception& e) { std::cerr<<e.what()<<'\n'; return 1; }
}
```

### test_cli.py

```python
"""Запуск: python test_cli.py путь_к_lab14.exe"""
import subprocess
import sys

exe = sys.argv[1]
valid = '4 10\n2 3\n3 4\n4 5\n5 8\nABCBDAB\nBDCABA\n1 2 3\n2 3 4\n'
# Каждый сценарий задаёт ввод, ожидаемый код завершения и фрагмент результата.
cases = [
    ('example', valid, 0, 'Maximum value: 15'),
    ('empty', '0 0\n\n\n\n\n', 0, 'LCS length: 0'),
    ('large values', '2 2\n1 1000000\n1 1000000\n\n\n\n\n', 0, 'Maximum value: 2000000'),
    ('wide capacity', '0 1000\n\n\n\n\n', 0, 'W=1000'),
    ('N negative', '-1 0\n', 1, 'Invalid N W'),
    ('N limit', '101 0\n', 1, 'Invalid N W'),
    ('W negative', '0 -1\n', 1, 'Invalid N W'),
    ('W limit', '0 1001\n', 1, 'Invalid N W'),
    ('zero weight', '1 5\n0 4\n', 1, 'Expected 1<=weight'),
    ('negative value', '1 5\n1 -1\n', 1, 'Expected 1<=weight'),
    ('extra field', '0 0 1\n', 1, 'Invalid N W'),
    ('garbage', '0 q\n', 1, 'Expected integers'),
    ('overflow', '0 999999999999999999999\n', 1, 'Expected integers'),
    ('missing input', '', 1, 'Unexpected EOF'),
    ('long string', '0 0\n'+'a'*101+'\na\n', 1, 'Sequence length'),
    ('long array', '0 0\na\na\n'+'1 '*101+'\n', 1, 'Too many numbers'),
]
# Запускаем программу отдельным процессом и проверяем также сообщения об ошибках.
for name, data, code, fragment in cases:
    p = subprocess.run([exe, '--interactive'], input=data, text=True, capture_output=True, timeout=10)
    if p.returncode != code or fragment not in p.stdout+p.stderr:
        raise RuntimeError((name, p.returncode, p.stdout, p.stderr))
    if name in ('large values', 'wide capacity'):
        table = p.stdout.split('DP table (row / column):\n', 1)[1].split('Enter string', 1)[0]
        rows = [list(map(int, row.split())) for row in table.strip().splitlines()]
        width = 3 if name == 'large values' else 1001
        if rows[0] != list(range(width)) or any(len(row) != width+1 for row in rows[1:]):
            raise RuntimeError((name, 'DP table columns are not separated'))
        if name == 'large values' and rows[-1] != [2, 0, 1000000, 2000000]:
            raise RuntimeError((name, 'wrong DP table values'))
    print('PASS:', name)
for args in (['--unknown'], ['--demo', 'extra']):
    p = subprocess.run([exe]+args, capture_output=True, timeout=10)
    if p.returncode != 1:
        raise RuntimeError(args)
print(f'CLI: {len(cases)+2}/{len(cases)+2} PASSED')
```

## Результаты работы

### Рюкзак

| Индекс | Вес | Ценность | Включён |
| --- | --- | --- | --- |
| 0 | 2 | 3 | Да |
| 1 | 3 | 4 | Да |
| 2 | 4 | 5 | Нет |
| 3 | 5 | 8 | Да |

Вместимость 10. Выбран набор {0,1,3}: вес 2+3+5=10, стоимость 3+4+8=15. Значение 13, указанное в примере методических материалов, не является максимумом для этих данных.

| i / вместимость | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| 2 | 0 | 0 | 3 | 4 | 4 | 7 | 7 | 7 | 7 | 7 | 7 |
| 3 | 0 | 0 | 3 | 4 | 5 | 7 | 8 | 9 | 9 | 12 | 12 |
| 4 | 0 | 0 | 3 | 4 | 5 | 8 | 8 | 11 | 12 | 13 | 15 |

![Вывод рюкзака и таблица ДП](screenshots/knapsack.png)

### Подпоследовательности

| Тип | X | Y | Одна LCS | Длина |
| --- | --- | --- | --- | --- |
| Строки | ABCBDAB | BDCABA | BDAB | 4 |
| Массивы | 1 2 3 2 4 1 2 | 2 4 3 1 2 1 | 2 4 1 2 | 4 |
| Ввод массивов | 1 2 3 | 2 3 4 | 2 3 | 2 |

![LCS строк и массивов с таблицами](screenshots/lcs.png)

![Интерактивный режим: строки и массивы](screenshots/interactive.png)


## Анализ сложности

| Метод | Время | Дополнительная память |
| --- | --- | --- |
| Рюкзак: рекурсия без кеша, для сравнения | O(2^N) | O(N) стек |
| Рюкзак: мемоизация с полной таблицей | O((N+1)(W+1)) | O((N+1)(W+1)) и стек O(N) |
| Восстановление предметов | O(N) | O(N) ответ |
| LCS: табличный метод | O((m+1)(n+1)) | O((m+1)(n+1)) |
| Восстановление LCS | O(m+n) | O(min(m,n)) ответ |

Печать посещает все ячейки таблиц. При положительных размерах обычные обозначения - O(NW) и O(mn). Рюкзак имеет псевдополиномиальную сложность: зависимость идёт от численного значения W, а не количества бит его записи. Мемоизация может вычислять лишь достижимые состояния, но для полной визуализации здесь заполняется вся таблица. Оптимизация рюкзака до O(W) памяти и LCS до двух строк возможна для вычисления значения; в данной работе сохраняются таблицы для простого восстановления и печати.

## Ответы на контрольные вопросы

1. **Что такое ДП?** Метод решения через сохранённые ответы подзадач. Основные свойства - оптимальная подструктура и перекрывающиеся подзадачи.
2. **Top-down и bottom-up.** Мемоизация запускается из требуемого состояния и использует рекурсию; табличный метод заранее выбирает порядок, в котором зависимости уже вычислены.
3. **Рюкзак 0/1.** Найти подмножество предметов максимальной ценности с общим весом не более W, каждый предмет берётся один раз.
4. **Время рюкзака.** O(NW) для целочисленной вместимости; это псевдополиномиальная оценка.
5. **Зачем обратный проход по весам?** В одномерном рюкзаке 0/1 он сохраняет значения предыдущего набора предметов и предотвращает повторный выбор текущего предмета.
6. **Восстановление предметов.** Сравнивать F(i,w) с F(i−1,w); при различии включать i−1 и уменьшать w на его вес.
7. **Задача LCS.** Найти максимальную по длине последовательность, которая входит в обе входные последовательности с сохранением порядка и возможными пропусками.
8. **Время LCS.** Стандартная таблица вычисляется за O(mn).
9. **Подпоследовательность и подстрока.** Подстрока непрерывна, подпоследовательность допускает пропуски. Например, AC - подпоследовательность ABC, но не подстрока.
10. **Восстановление LCS.** От (m,n) двигаться по диагонали при совпадении элементов, иначе к соседу с большей длиной; затем развернуть накопленные элементы.
11. **Другие задачи ДП.** Расстояние Левенштейна, размен монет, умножение цепочки матриц, пути в DAG, наибольшая возрастающая подпоследовательность.
12. **Рюкзак с повторениями.** В нём один тип предмета разрешено выбирать неоднократно; в 0/1 каждый индекс используется не более одного раза.
13. **Можно ли ускорить LCS?** Для специальных входов - да, например, при малом числе совпадений; битовые методы ускоряют вычисление длины на машинных словах. Стандартное решение для произвольных данных имеет O(mn); общего гарантированного существенно субквадратичного алгоритма для всех строк здесь не используется.
14. **Три строки.** Нужна таблица L(i,j,k). При совпадении трёх последних символов берётся диагональ плюс 1, иначе максимум состояний с уменьшением одного индекса. Время и память O(mnp).
15. **Несколько копий предмета.** При неограниченном количестве использовать F(i,w−weight[i−1])+value[i−1] или прямой проход по весам в 1D. При ограниченном количестве рассматривать допустимое число копий либо разбивать количество на группы степеней двойки.

## Выводы

Реализованы базовые задачи варианта 8: рюкзак с мемоизацией и восстановлением предметов, LCS числовых массивов табличным методом. Добавлены ввод строк и печать таблиц. В примере рюкзака получена стоимость 15 и предметы 0,1,3; LCS строк ABCBDAB и BDCABA имеет длину 4. Перебор на 600 случайных примерах и проверки консольного ввода подтверждают результаты на проверенных данных. Сохранение таблиц упрощает восстановление ответа ценой O(NW) и O(mn) памяти.

