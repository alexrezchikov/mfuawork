# Вариант 15: решения задач

## Задача 1
**Дано:** $f(x,y,z) = (x' \cdot y' \cdot z') \downarrow (x \oplus z)$.
**Решение:**
- Строим таблицу истинности для функции $f(x,y,z)$:

| x | y | z | x' | y' | z' | x'·y'·z' | x⊕z | f |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |

**Ответ:** таблица истинности построена.

## Задача 2
**Дано:** $x \mid (y \vee z) = (x \mid y) \vee (x \mid z)$.
**Решение:**
- Левая часть: $x \mid (y \vee z) = \overline{x \vee (y \vee z)} = \overline{x} \wedge \overline{y \vee z} = \overline{x} \wedge \overline{y} \wedge \overline{z}$.
- Правая часть: $(x \mid y) \vee (x \mid z) = \overline{x \vee y} \vee \overline{x \vee z} = (\overline{x} \wedge \overline{y}) \vee (\overline{x} \wedge \overline{z}) = \overline{x} \wedge (\overline{y} \vee \overline{z})$.
- Сравнение: $\overline{x} \wedge \overline{y} \wedge \overline{z} \neq \overline{x} \wedge (\overline{y} \vee \overline{z})$.
**Ответ:** равенство неверно.

## Задача 3
**Дано:** $\{x \oplus y \oplus z,\ x \rightarrow y,\ x'\}$.
**Решение:**
- $x' = 1 \Rightarrow x = 0$;
- $x \rightarrow y = 1 \Rightarrow 0 \rightarrow y = 1 \Rightarrow y$ любое;
- $x \oplus y \oplus z = 0 \oplus y \oplus z = y \oplus z$.
- Система совместна при $x=0$ и $y \oplus z = 1$, то есть $(y,z) = (0,1)$ или $(1,0)$.
**Ответ:** решения: $(0,0,1)$, $(0,1,0)$.

## Задача 4
**Дано:** $x \vee (y' \cdot z' \vee t) \vee z' \vee z \cdot (y \vee x')$.
**Решение:**
- $z' \vee z \cdot (y \vee x') = (z' \vee z) \wedge (z' \vee y \vee x') = 1 \wedge (z' \vee y \vee x') = z' \vee y \vee x'$.
- Тогда $x \vee (y'z' \vee t) \vee z' \vee y \vee x' = (x \vee x') \vee (y \vee y'z') \vee z' \vee t = 1 \vee \dots = 1$.
**Ответ:** $1$.

## Задача 5
**Дано:** Анализ схемы из симулятора (аналог задачи 3).
**Решение:**
- Схема реализует логическую функцию на элементах И, ИЛИ, НЕ.
- По схеме: верхний вход И идёт с $L$, второй вход И — с инвертора $L$ (то есть $\overline{L}$), нижний ИЛИ получает $L$ и $\overline{L}$.
- Упрощение: $L \wedge \overline{L} = 0$; нижний ИЛИ: $L \vee \overline{L} = 1$; итоговый ИЛИ: $0 \vee 1 = 1$.
**Ответ:** $L = 1$ (истина).