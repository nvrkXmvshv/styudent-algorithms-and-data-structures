МИНИСТЕРСТВО НАУКИ И ВЫСШЕГО ОБРАЗОВАНИЯ РОССИЙСКОЙ ФЕДЕРАЦИИ
Федеральное государственное автономное образовательное учреждение высшего образования
«СЕВЕРО-КАВКАЗСКИЙ ФЕДЕРАЛЬНЫЙ УНИВЕРСИТЕТ»
Институт перспективной инженерии
Департамент цифровых, робототехнических систем и электроники
Межинститутская базовая кафедра 

# Отчет по лабораторной работе № 4
**Вариант 8**
**Тема:** «Односвязный и двусвязный списки»

**Выполнил:** 
Студент группы ПИЖ-б-о-25-2 (1),
направление подготовки: 09.03.04 «Программная инженерия»
Ванян Давид Егорович

**Проверила:** 
Ассистент межинститутской базовой кафедры ДЦРСиЭ
Белик Ангелина Игоревна 

Ставрополь 
2026

---

## Цель работы:
1. Реализовать шаблонный класс односвязного списка (SinglyLinkedList) с базовыми операциями.
2. Реализовать шаблонный класс двусвязного списка (DoublyLinkedList) с базовыми операциями.
3. Освоить операции вставки, удаления, поиска и обхода элементов в списках.
4. Сравнить производительность и особенности использования односвязного и двусвязного списков.
5. Научиться правильно управлять памятью при работе со списками (удаление узлов).
---

## Выполнение индивидуального задания (Средний уровень)

**Задание:** Реализовать класс двусвязного списка с указанными методами и дополнительной функциональностью.

**Вариант 8:** Метод `isPalindrome()` — проверка, является ли список палиндромом.

```cpp
#include <iostream>

class DoublyLinkedList {
private:
    struct Node {
        int data;
        Node* next;
        Node* prev;
        Node(int val) : data(val), next(nullptr), prev(nullptr) {}
    };

    Node* head;
    Node* tail;

public:
    DoublyLinkedList() : head(nullptr), tail(nullptr) {}

    // Метод для добавления элемента в конец
    void push_back(int val) {
        Node* newNode = new Node(val);
        if (head == nullptr) {
            head = tail = newNode;
        } else {
            tail->next = newNode;
            newNode->prev = tail;
            tail = newNode;
        }
    }

    // --- МЕТОД ПРОВЕРКИ НА ПАЛИНДРОМ ---
    bool isPalindrome() {
        if (head == nullptr || head == tail) {
            return true;
        }

        Node* left = head;
        Node* right = tail;

        // Условие left != right для нечетных, left->prev != right для четных
        while (left != right && left->prev != right) {
            if (left->data != right->data) {
                return false;
            }
            left = left->next;
            right = right->prev;
        }
        return true;
    }

    // Деструктор
    ~DoublyLinkedList() {
        Node* current = head;
        while (current != nullptr) {
            Node* next = current->next;
            delete current;
            current = next;
        }
    }
};

int main() {
    // Тест 1: Палиндром
    DoublyLinkedList list1;
    list1.push_back(1);
    list1.push_back(2);
    list1.push_back(3);
    list1.push_back(2);
    list1.push_back(1);

    std::cout << "List 1 is palindrome: "
              << (list1.isPalindrome() ? "Yes" : "No") << std::endl;

    // Тест 2: Не палиндром
    DoublyLinkedList list2;
    list2.push_back(1);
    list2.push_back(2);
    list2.push_back(3);
    list2.push_back(4);

    std::cout << "List 2 is palindrome: "
              << (list2.isPalindrome() ? "Yes" : "No") << std::endl;

    return 0;
}
