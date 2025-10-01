# Lab-work-2
## 1. Тема лабораторной работы

Структуры в языке программирования C

## 2. Постановка каждой задачи

### Задача 1 - создать структуру с указателем на функцию

Создайте структуру, одно из полей которой является указателем на функцию. Вызовите эту функцию через имя переменной структуры и поле указателя на функцию.

### Задача 2 - структура для вектора в трёхмерном пространстве

Реализуйте структуру для вектора в 3D пространстве и добавьте следующие функции:

- Скалярное умножение векторов;
    
- Векторное произведение;
    
- Модуль вектора;
    
- Распечатка вектора.
    

В структуре также должно быть поле для хранения имени вектора.

### Задача 3 - вычисление комплексной экспоненты

Используя структуру для представления комплексного числа, вычислите комплексную экспоненту 𝑒^𝑧 для числа 𝑧 ∈ ℂ.

### Задача 4 - Структура с битовыми полями для даты

Используя битовые поля в структуре C, создайте структуру для хранения даты (например, даты рождения).

### Задача 5 - реализация двусвязного списка

Реализуйте структуру и функции для создания и наполнения двусвязного списка, а также функции для его обхода и распечатки:

- Прямой обход списка с выводом значений;
    
- Обратный обход списка с выводом значений.
    

## 3. Математическая модель

### Задача 1

Структура содержит указатель на функцию, что позволяет хранить и вызывать функции через поля структуры.

### Задача 2

Для вектора в 3D пространстве:

- **Скалярное произведение**: `A·B = A.x*B.x + A.y*B.y + A.z*B.z`
    
- **Векторное произведение**: `A×B = (A.y*B.z - A.z*B.y, A.z*B.x - A.x*B.z, A.x*B.y - A.y*B.x)`
    
- **Модуль вектора**: `|A| = √(A.x² + A.y² + A.z²)`
    

### Задача 3

Для комплексного числа 𝑧 = 𝑎 + 𝑏𝑖:

- **Сложение**: `𝑧₁ + 𝑧₂ = (𝑎₁ + 𝑎₂) + (𝑏₁ + 𝑏₂)𝑖`
    
- **Умножение**: `𝑧₁ × 𝑧₂ = (𝑎₁𝑎₂ - 𝑏₁𝑏₂) + (𝑎₁𝑏₂ + 𝑎₂𝑏₁)𝑖`
    
- **Экспонента**: `exp(𝑧) = Σ(𝑧ⁿ/𝑛!)` для n от 0 до ∞
    

### Задача 4

Битовые поля позволяют эффективно хранить данные, используя минимальное количество памяти:

- День: 5 бит (1-31)
    
- Месяц: 4 бита (1-12)
    
- Год: 12 бит (0-4095)
    

### Задача 5

Двусвязный список: каждый узел содержит указатели на предыдущий и следующий узлы, что позволяет обход в обоих направлениях.

## 4. Список идентификаторов

### Задача 1

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`func_ptr`|`void (*)(void)`|Указатель на функцию|

### Задача 2

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`Vector3D`|`struct`|Структура вектора|
|`x, y, z`|`double`|Координаты вектора|

### Задача 3

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`Complex`|`struct`|Комплексное число|
|`real, imag`|`double`|Действительная и мнимая части|

### Задача 4

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`Date`|`struct`|Дата с битовыми полями|
|`day, month, year`|`unsigned int`|Поля даты|

### Задача 5

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`Node`|`struct`|Узел списка|
|`data`|`void*`|Данные узла|
|`prev, next`|`Node*`|Указатели на соседние узлы|
## 5. Код программы

### Задача 1
```
#include <stdio.h>

struct FunctionContainer {
    void (*func_ptr)(void);
};

void hello_function() {
    printf("Привет из функции!\n");
}

void goodbye_function() {
    printf("До свидания из функции!\n");
}

void task1() {
    printf("=== Задача 1 - Структура с указателем на функцию ===\n");
    
    struct FunctionContainer container1, container2;
    
    container1.func_ptr = hello_function;
    container2.func_ptr = goodbye_function;
    
    container1.func_ptr();
    container2.func_ptr();
    printf("\n");
}
```


### Задача 2

```

#include <stdio.h>
#include <math.h>
#include <string.h>

struct Vector3D {
    char name[20];
    double x;
    double y;
    double z;
};

double dot_product(struct Vector3D v1, struct Vector3D v2) {
    return v1.x * v2.x + v1.y * v2.y + v1.z * v2.z;
}

struct Vector3D cross_product(struct Vector3D v1, struct Vector3D v2) {
    struct Vector3D result;
    strcpy(result.name, "Векторное_произведение");
    result.x = v1.y * v2.z - v1.z * v2.y;
    result.y = v1.z * v2.x - v1.x * v2.z;
    result.z = v1.x * v2.y - v1.y * v2.x;
    return result;
}

double magnitude(struct Vector3D v) {
    return sqrt(v.x * v.x + v.y * v.y + v.z * v.z);
}

void print_vector(struct Vector3D v) {
    printf("Вектор %s: (%.2f, %.2f, %.2f)\n", v.name, v.x, v.y, v.z);
}

void task2() {
    printf("=== Задача 2 - Векторы в 3D пространстве ===\n");
    
    struct Vector3D vec1, vec2;
    
    strcpy(vec1.name, "Вектор_A");
    vec1.x = 1.0;
    vec1.y = 2.0;
    vec1.z = 3.0;
    
    strcpy(vec2.name, "Вектор_B");
    vec2.x = 4.0;
    vec2.y = 5.0;
    vec2.z = 6.0;
    
    print_vector(vec1);
    print_vector(vec2);
    
    double dot = dot_product(vec1, vec2);
    printf("Скалярное произведение: %.2f\n", dot);
    
    struct Vector3D cross = cross_product(vec1, vec2);
    print_vector(cross);
    
    printf("Модуль вектора %s: %.2f\n", vec1.name, magnitude(vec1));
    printf("Модуль вектора %s: %.2f\n\n", vec2.name, magnitude(vec2));
}
```

### Задача 3
```

#include <stdio.h>
#include <math.h>

struct Complex {
    double real;
    double imag;
};

double factorial(int n) {
    double result = 1.0;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}

struct Complex complex_add(struct Complex a, struct Complex b) {
    struct Complex result;
    result.real = a.real + b.real;
    result.imag = a.imag + b.imag;
    return result;
}

struct Complex complex_multiply(struct Complex a, struct Complex b) {
    struct Complex result;
    result.real = a.real * b.real - a.imag * b.imag;
    result.imag = a.real * b.imag + a.imag * b.real;
    return result;
}

struct Complex complex_scale(struct Complex a, double scalar) {
    struct Complex result;
    result.real = a.real * scalar;
    result.imag = a.imag * scalar;
    return result;
}

struct Complex complex_power(struct Complex a, int n) {
    struct Complex result;
    result.real = 1.0;
    result.imag = 0.0;
    
    for (int i = 0; i < n; i++) {
        result = complex_multiply(result, a);
    }
    return result;
}

struct Complex complex_exp(struct Complex z, int terms) {
    struct Complex result;
    result.real = 0.0;
    result.imag = 0.0;
    
    for (int n = 0; n < terms; n++) {
        struct Complex term;
        if (n == 0) {
            term.real = 1.0;
            term.imag = 0.0;
        } else {
            struct Complex z_power = complex_power(z, n);
            double fact = factorial(n);
            term = complex_scale(z_power, 1.0 / fact);
        }
        result = complex_add(result, term);
    }
    return result;
}

void print_complex(struct Complex c) {
    if (c.imag >= 0) {
        printf("%.6f + %.6fi", c.real, c.imag);
    } else {
        printf("%.6f - %.6fi", c.real, -c.imag);
    }
}

void task3() {
    printf("=== Задача 3 - Вычисление комплексной экспоненты ===\n");
    
    struct Complex z1 = {1.0, 2.0};
    struct Complex z2 = {0.0, 3.14159};
    struct Complex z3 = {2.0, 0.0};
    
    int terms = 20;
    
    printf("Вычисление exp(z) с использованием %d членов ряда Тейлора:\n\n", terms);
    
    printf("z1 = ");
    print_complex(z1);
    printf("\n");
    struct Complex exp_z1 = complex_exp(z1, terms);
    printf("exp(z1) = ");
    print_complex(exp_z1);
    printf("\n\n");
    
    printf("z2 = ");
    print_complex(z2);
    printf(" (πi)\n");
    struct Complex exp_z2 = complex_exp(z2, terms);
    printf("exp(z2) = ");
    print_complex(exp_z2);
    printf(" (ожидается ~ -1)\n\n");
    
    printf("z3 = ");
    print_complex(z3);
    printf("\n");
    struct Complex exp_z3 = complex_exp(z3, terms);
    printf("exp(z3) = ");
    print_complex(exp_z3);
    printf(" (ожидается ~ 7.389)\n\n");
}
```

### Задача 4
```

#include <stdio.h>

struct Date {
    unsigned int day : 5;      // 5 бит для дня (1-31)
    unsigned int month : 4;    // 4 бита для месяца (1-12)
    unsigned int year : 12;    // 12 бит для года (0-4095)
};

void print_date(struct Date d) {
    printf("Дата: %02u.%02u.%u\n", d.day, d.month, d.year + 2000);
}

void task4() {
    printf("=== Задача 4 - Структура с битовыми полями для даты ===\n");
    
    struct Date birth_date;
    
    // Установка даты рождения
    birth_date.day = 15;
    birth_date.month = 8;
    birth_date.year = 25;  // 2025 год
    
    printf("Размер структуры Date: %zu байт(а)\n", sizeof(struct Date));
    print_date(birth_date);
    
    // Демонстрация нескольких дат
    struct Date dates[] = {
        {1, 1, 0},    // 01.01.2000
        {31, 12, 99}, // 31.12.2099
        {15, 6, 23}   // 15.06.2023
    };
    
    printf("\nПримеры дат:\n");
    for (int i = 0; i < 3; i++) {
        print_date(dates[i]);
    }
    printf("\n");
}
```

### Задача 5
```

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Узел двусвязного списка
struct Node {
    void *data;
    struct Node *prev;
    struct Node *next;
};

// Структура списка
struct LinkedList {
    struct Node *head;
    struct Node *tail;
    int size;
};

// Создание нового узла
struct Node* create_node(void *data, size_t data_size) {
    struct Node *new_node = (struct Node*)malloc(sizeof(struct Node));
    new_node->data = malloc(data_size);
    memcpy(new_node->data, data, data_size);
    new_node->prev = NULL;
    new_node->next = NULL;
    return new_node;
}

// Инициализация списка
struct LinkedList* create_list() {
    struct LinkedList *list = (struct LinkedList*)malloc(sizeof(struct LinkedList));
    list->head = NULL;
    list->tail = NULL;
    list->size = 0;
    return list;
}

// Добавление элемента в конец списка
void append(struct LinkedList *list, void *data, size_t data_size) {
    struct Node *new_node = create_node(data, data_size);
    
    if (list->head == NULL) {
        list->head = new_node;
        list->tail = new_node;
    } else {
        list->tail->next = new_node;
        new_node->prev = list->tail;
        list->tail = new_node;
    }
    list->size++;
}

// Прямой обход списка
void traverse_forward(struct LinkedList *list, void (*print_func)(void*)) {
    printf("Прямой обход: ");
    struct Node *current = list->head;
    while (current != NULL) {
        print_func(current->data);
        if (current->next != NULL) printf(" <-> ");
        current = current->next;
    }
    printf("\n");
}

// Обратный обход списка
void traverse_backward(struct LinkedList *list, void (*print_func)(void*)) {
    printf("Обратный обход: ");
    struct Node *current = list->tail;
    while (current != NULL) {
        print_func(current->data);
        if (current->prev != NULL) printf(" <-> ");
        current = current->prev;
    }
    printf("\n");
}

// Функции для печати разных типов данных
void print_int(void *data) {
    printf("%d", *(int*)data);
}

void print_double(void *data) {
    printf("%.1f", *(double*)data);
}

void print_string(void *data) {
    printf("\"%s\"", (char*)data);
}

// Освобождение памяти
void free_list(struct LinkedList *list) {
    struct Node *current = list->head;
    while (current != NULL) {
        struct Node *next = current->next;
        free(current->data);
        free(current);
        current = next;
    }
    free(list);
}

void task5() {
    printf("=== Задача 5 - Реализация двусвязного списка ===\n");
    
    // Создание списка для целых чисел
    struct LinkedList *int_list = create_list();
    
    int numbers[] = {10, 20, 30, 40, 50};
    for (int i = 0; i < 5; i++) {
        append(int_list, &numbers[i], sizeof(int));
    }
    
    printf("Список целых чисел:\n");
    traverse_forward(int_list, print_int);
    traverse_backward(int_list, print_int);
    printf("Размер списка: %d\n\n", int_list->size);
    
    // Создание списка для строк
    struct LinkedList *string_list = create_list();
    
    char *strings[] = {"Hello", "World", "C", "Programming", "List"};
    for (int i = 0; i < 5; i++) {
        append(string_list, strings[i], strlen(strings[i]) + 1);
    }
    
    printf("Список строк:\n");
    traverse_forward(string_list, print_string);
    traverse_backward(string_list, print_string);
    printf("Размер списка: %d\n\n", string_list->size);
    
    // Создание списка для дробных чисел
    struct LinkedList *double_list = create_list();
    
    double doubles[] = {1.1, 2.2, 3.3, 4.4, 5.5};
    for (int i = 0; i < 5; i++) {
        append(double_list, &doubles[i], sizeof(double));
    }
    
    printf("Список дробных чисел:\n");
    traverse_forward(double_list, print_double);
    traverse_backward(double_list, print_double);
    printf("Размер списка: %d\n\n", double_list->size);
    
    // Освобождение памяти
    free_list(int_list);
    free_list(string_list);
    free_list(double_list);
}
```

## 6. Результат выполненной работы.
![](https://github.com/artbutilkin/Lab-work-2/blob/main/Pasted%20image%2020251001100536.png)
![](https://github.com/artbutilkin/Lab-work-2/blob/main/Pasted%20image%2020251001100552.png)
![](https://github.com/artbutilkin/Lab-work-2/blob/main/Pasted%20image%2020251001100556.png)




## 7. Данные о студенте.
Сибель Максим, 1 курс, ПОО
