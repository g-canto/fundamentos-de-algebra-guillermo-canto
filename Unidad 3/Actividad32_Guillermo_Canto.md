# Actividad 26

## Sistemas de ecuaciones por Gauss

### Ejercicio 37

```math
\begin{bmatrix} 6 & 1 & -1 & \vert & -22 \\ -1 & 3 & 3 & \vert & 22 \\ -6 & 0 & -6 & \vert & 12 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_2$ y aplicamos $F_1 = -F_1$:

```math
\begin{bmatrix} 1 & -3 & -3 & \vert & -22 \\ 6 & 1 & -1 & \vert & -22 \\ -6 & 0 & -6 & \vert & 12 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - 6F_1$ y $F_3 = F_3 + 6F_1$:

```math
\begin{bmatrix} 1 & -3 & -3 & \vert & -22 \\ 0 & 19 & 17 & \vert & 110 \\ 0 & -18 & -24 & \vert & -120 \end{bmatrix}
```

Aplicamos $F_3 = \frac{F_3}{-6}$ e intercambiamos $F_2 \leftrightarrow F_3$:

```math
\begin{bmatrix} 1 & -3 & -3 & \vert & -22 \\ 0 & 3 & 4 & \vert & 20 \\ 0 & 19 & 17 & \vert & 110 \end{bmatrix}
```

Aplicamos $F_3 = 3F_3 - 19F_2$:

```math
\begin{bmatrix} 1 & -3 & -3 & \vert & -22 \\ 0 & 3 & 4 & \vert & 20 \\ 0 & 0 & -25 & \vert & -50 \end{bmatrix}
```

Sustitución hacia atrás:

```math
-25z = -50 \implies z = 2
```

```math
3y + 4(2) = 20 \implies 3y = 12 \implies y = 4
```

```math
x - 3(4) - 3(2) = -22 \implies x - 18 = -22 \implies x = -4
```

```math
(x, y, z) = (-4, 4, 2)
```

---

### Ejercicio 38

```math
\begin{bmatrix} -4 & -3 & -2 & \vert & -8 \\ 1 & -4 & -2 & \vert & -3 \\ 4 & -2 & 1 & \vert & 6 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_2$:

```math
\begin{bmatrix} 1 & -4 & -2 & \vert & -3 \\ -4 & -3 & -2 & \vert & -8 \\ 4 & -2 & 1 & \vert & 6 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + 4F_1$ y $F_3 = F_3 - 4F_1$:

```math
\begin{bmatrix} 1 & -4 & -2 & \vert & -3 \\ 0 & -19 & -10 & \vert & -20 \\ 0 & 14 & 9 & \vert & 18 \end{bmatrix}
```

Aplicamos $F_3 = 19F_3 + 14F_2$:

```math
\begin{bmatrix} 1 & -4 & -2 & \vert & -3 \\ 0 & -19 & -10 & \vert & -20 \\ 0 & 0 & 31 & \vert & 62 \end{bmatrix}
```

Sustitución hacia atrás:

```math
31c = 62 \implies c = 2
```

```math
-19b - 10(2) = -20 \implies -19b = 0 \implies b = 0
```

```math
a - 4(0) - 2(2) = -3 \implies a - 4 = -3 \implies a = 1
```

```math
(a, b, c) = (1, 0, 2)
```

---

### Ejercicio 39

```math
\begin{bmatrix} 1 & 5 & -4 & \vert & -14 \\ 2 & -5 & -5 & \vert & -7 \\ 3 & 3 & 2 & \vert & -2 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - 2F_1$ y $F_3 = F_3 - 3F_1$:

```math
\begin{bmatrix} 1 & 5 & -4 & \vert & -14 \\ 0 & -15 & 3 & \vert & 21 \\ 0 & -12 & 14 & \vert & 40 \end{bmatrix}
```

Aplicamos $F_2 = \frac{F_2}{-3}$ y $F_3 = \frac{F_3}{2}$:

```math
\begin{bmatrix} 1 & 5 & -4 & \vert & -14 \\ 0 & 5 & -1 & \vert & -7 \\ 0 & -6 & 7 & \vert & 20 \end{bmatrix}
```

Aplicamos $F_3 = 5F_3 + 6F_2$:

```math
\begin{bmatrix} 1 & 5 & -4 & \vert & -14 \\ 0 & 5 & -1 & \vert & -7 \\ 0 & 0 & 29 & \vert & 58 \end{bmatrix}
```

Sustitución hacia atrás:

```math
29c = 58 \implies c = 2
```

```math
5b - 2 = -7 \implies 5b = -5 \implies b = -1
```

```math
a + 5(-1) - 4(2) = -14 \implies a - 13 = -14 \implies a = -1
```

```math
(a, b, c) = (-1, -1, 2)
```

---

### Ejercicio 40

```math
\begin{bmatrix} 6 & 6 & 5 & \vert & 16 \\ -6 & 6 & 1 & \vert & 20 \\ 2 & -2 & 3 & \vert & 0 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + F_1$ y $F_3 = 3F_3 - F_1$:

```math
\begin{bmatrix} 6 & 6 & 5 & \vert & 16 \\ 0 & 12 & 6 & \vert & 36 \\ 0 & -12 & 4 & \vert & -16 \end{bmatrix}
```

Aplicamos $F_2 = \frac{F_2}{6}$ y $F_3 = \frac{F_3}{4}$:

```math
\begin{bmatrix} 6 & 6 & 5 & \vert & 16 \\ 0 & 2 & 1 & \vert & 6 \\ 0 & -3 & 1 & \vert & -4 \end{bmatrix}
```

Aplicamos $F_3 = 2F_3 + 3F_2$:

```math
\begin{bmatrix} 6 & 6 & 5 & \vert & 16 \\ 0 & 2 & 1 & \vert & 6 \\ 0 & 0 & 5 & \vert & 10 \end{bmatrix}
```

Sustitución hacia atrás:

```math
5z = 10 \implies z = 2
```

```math
2y + 2 = 6 \implies 2y = 4 \implies y = 2
```

```math
6x + 6(2) + 5(2) = 16 \implies 6x + 22 = 16 \implies 6x = -6 \implies x = -1
```

```math
(x, y, z) = (-1, 2, 2)
```

---

### Ejercicio 41

```math
\begin{bmatrix} -2 & 1 & -4 & \vert & 7 \\ 4 & 6 & 1 & \vert & 19 \\ -6 & -6 & -5 & \vert & -17 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + 2F_1$ y $F_3 = F_3 - 3F_1$:

```math
\begin{bmatrix} -2 & 1 & -4 & \vert & 7 \\ 0 & 8 & -7 & \vert & 33 \\ 0 & -9 & 7 & \vert & -38 \end{bmatrix}
```

Aplicamos $F_3 = 8F_3 + 9F_2$:

```math
\begin{bmatrix} -2 & 1 & -4 & \vert & 7 \\ 0 & 8 & -7 & \vert & 33 \\ 0 & 0 & -7 & \vert & -7 \end{bmatrix}
```

Sustitución hacia atrás:

```math
-7c = -7 \implies c = 1
```

```math
8b - 7(1) = 33 \implies 8b = 40 \implies b = 5
```

```math
-2a + 5 - 4(1) = 7 \implies -2a = 6 \implies a = -3
```

```math
(a, b, c) = (-3, 5, 1)
```

---

### Ejercicio 42

```math
\begin{bmatrix} 5 & -3 & 5 & \vert & 22 \\ -4 & -1 & 1 & \vert & -16 \\ 2 & 4 & -1 & \vert & 11 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_3$:

```math
\begin{bmatrix} 2 & 4 & -1 & \vert & 11 \\ -4 & -1 & 1 & \vert & -16 \\ 5 & -3 & 5 & \vert & 22 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + 2F_1$ y $F_3 = 2F_3 - 5F_1$:

```math
\begin{bmatrix} 2 & 4 & -1 & \vert & 11 \\ 0 & 7 & -1 & \vert & 6 \\ 0 & -26 & 15 & \vert & -11 \end{bmatrix}
```

Aplicamos $F_3 = 7F_3 + 26F_2$:

```math
\begin{bmatrix} 2 & 4 & -1 & \vert & 11 \\ 0 & 7 & -1 & \vert & 6 \\ 0 & 0 & 79 & \vert & 79 \end{bmatrix}
```

Sustitución hacia atrás:

```math
79c = 79 \implies c = 1
```

```math
7b - 1 = 6 \implies 7b = 7 \implies b = 1
```

```math
2a + 4(1) - 1 = 11 \implies 2a = 8 \implies a = 4
```

```math
(a, b, c) = (4, 1, 1)
```

---

### Ejercicio 43

```math
\begin{bmatrix} -3 & 5 & 0 & \vert & 26 \\ -6 & 4 & 1 & \vert & 26 \\ 3 & 5 & 3 & \vert & 8 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - 2F_1$ y $F_3 = F_3 + F_1$:

```math
\begin{bmatrix} -3 & 5 & 0 & \vert & 26 \\ 0 & -6 & 1 & \vert & -26 \\ 0 & 10 & 3 & \vert & 34 \end{bmatrix}
```

Aplicamos $F_3 = 3F_3 + 5F_2$:

```math
\begin{bmatrix} -3 & 5 & 0 & \vert & 26 \\ 0 & -6 & 1 & \vert & -26 \\ 0 & 0 & 14 & \vert & -28 \end{bmatrix}
```

Sustitución hacia atrás:

```math
14c = -28 \implies c = -2
```

```math
-6b + (-2) = -26 \implies -6b = -24 \implies b = 4
```

```math
-3a + 5(4) = 26 \implies -3a = 6 \implies a = -2
```

```math
(a, b, c) = (-2, 4, -2)
```

---

### Ejercicio 44

```math
\begin{bmatrix} 5 & -5 & -1 & \vert & -30 \\ 5 & -6 & -1 & \vert & -29 \\ -5 & 4 & -4 & \vert & 6 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - F_1$ y $F_3 = F_3 + F_1$:

```math
\begin{bmatrix} 5 & -5 & -1 & \vert & -30 \\ 0 & -1 & 0 & \vert & 1 \\ 0 & -1 & -5 & \vert & -24 \end{bmatrix}
```

Aplicamos $F_3 = F_3 - F_2$:

```math
\begin{bmatrix} 5 & -5 & -1 & \vert & -30 \\ 0 & -1 & 0 & \vert & 1 \\ 0 & 0 & -5 & \vert & -25 \end{bmatrix}
```

Sustitución hacia atrás:

```math
-5c = -25 \implies c = 5
```

```math
-b = 1 \implies b = -1
```

```math
5a - 5(-1) - 5 = -30 \implies 5a = -30 \implies a = -6
```

```math
(a, b, c) = (-6, -1, 5)
```

---

## Sistemas de ecuaciones por Gauss-Jordan

### Ejercicio 45

```math
\begin{bmatrix} 4 & -5 & -1 & \vert & -20 \\ -1 & 2 & 1 & \vert & -1 \\ -1 & 1 & 0 & \vert & -4 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_3$ y aplicamos $F_1 = -F_1$:

```math
\begin{bmatrix} 1 & -1 & 0 & \vert & 4 \\ -1 & 2 & 1 & \vert & -1 \\ 4 & -5 & -1 & \vert & -20 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + F_1$ y $F_3 = F_3 - 4F_1$:

```math
\begin{bmatrix} 1 & -1 & 0 & \vert & 4 \\ 0 & 1 & 1 & \vert & 3 \\ 0 & -1 & -1 & \vert & -36 \end{bmatrix}
```

Aplicamos $F_3 = F_3 + F_2$:

```math
\begin{bmatrix} 1 & -1 & 0 & \vert & 4 \\ 0 & 1 & 1 & \vert & 3 \\ 0 & 0 & 0 & \vert & -33 \end{bmatrix}
```

```math
0 = -33 \implies \text{Sin solución (sistema inconsistente)}
```

---

### Ejercicio 46

```math
\begin{bmatrix} -5 & -5 & 5 & \vert & 10 \\ -6 & 0 & -2 & \vert & -16 \\ -6 & 0 & 1 & \vert & -19 \end{bmatrix}
```

Aplicamos $F_1 = \frac{F_1}{-5}$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & -2 \\ -6 & 0 & -2 & \vert & -16 \\ -6 & 0 & 1 & \vert & -19 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + 6F_1$ y $F_3 = F_3 + 6F_1$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & -2 \\ 0 & 6 & -8 & \vert & -28 \\ 0 & 6 & -5 & \vert & -31 \end{bmatrix}
```

Aplicamos $F_3 = F_3 - F_2$ y luego $F_3 = \frac{F_3}{3}$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & -2 \\ 0 & 6 & -8 & \vert & -28 \\ 0 & 0 & 1 & \vert & -1 \end{bmatrix}
```

Aplicamos $F_1 = F_1 + F_3$, $F_2 = F_2 + 8F_3$ y luego $F_2 = \frac{F_2}{6}$:

```math
\begin{bmatrix} 1 & 1 & 0 & \vert & -3 \\ 0 & 1 & 0 & \vert & -6 \\ 0 & 0 & 1 & \vert & -1 \end{bmatrix}
```

Aplicamos $F_1 = F_1 - F_2$:

```math
\begin{bmatrix} 1 & 0 & 0 & \vert & 3 \\ 0 & 1 & 0 & \vert & -6 \\ 0 & 0 & 1 & \vert & -1 \end{bmatrix}
```

```math
(a, b, c) = (3, -6, -1)
```

---

### Ejercicio 47

```math
\begin{bmatrix} 0 & -3 & -2 & \vert & -26 \\ 1 & 0 & 2 & \vert & 1 \\ 2 & -3 & 2 & \vert & 3 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_2$:

```math
\begin{bmatrix} 1 & 0 & 2 & \vert & 1 \\ 0 & -3 & -2 & \vert & -26 \\ 2 & -3 & 2 & \vert & 3 \end{bmatrix}
```

Aplicamos $F_3 = F_3 - 2F_1$:

```math
\begin{bmatrix} 1 & 0 & 2 & \vert & 1 \\ 0 & -3 & -2 & \vert & -26 \\ 0 & -3 & -2 & \vert & 1 \end{bmatrix}
```

Aplicamos $F_3 = F_3 - F_2$:

```math
\begin{bmatrix} 1 & 0 & 2 & \vert & 1 \\ 0 & -3 & -2 & \vert & -26 \\ 0 & 0 & 0 & \vert & 27 \end{bmatrix}
```

```math
0 = 27 \implies \text{Sin solución (sistema inconsistente)}
```

---

### Ejercicio 48

```math
\begin{bmatrix} 3 & 0 & -1 & \vert & 8 \\ -2 & 1 & 0 & \vert & -5 \\ -3 & -3 & 5 & \vert & -1 \end{bmatrix}
```

Aplicamos $F_1 = F_1 + F_2$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & 3 \\ -2 & 1 & 0 & \vert & -5 \\ -3 & -3 & 5 & \vert & -1 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + 2F_1$ y $F_3 = F_3 + 3F_1$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & 3 \\ 0 & 3 & -2 & \vert & 1 \\ 0 & 0 & 2 & \vert & 8 \end{bmatrix}
```

Aplicamos $F_3 = \frac{F_3}{2}$:

```math
\begin{bmatrix} 1 & 1 & -1 & \vert & 3 \\ 0 & 3 & -2 & \vert & 1 \\ 0 & 0 & 1 & \vert & 4 \end{bmatrix}
```

Aplicamos $F_1 = F_1 + F_3$, $F_2 = F_2 + 2F_3$ y luego $F_2 = \frac{F_2}{3}$:

```math
\begin{bmatrix} 1 & 1 & 0 & \vert & 7 \\ 0 & 1 & 0 & \vert & 3 \\ 0 & 0 & 1 & \vert & 4 \end{bmatrix}
```

Aplicamos $F_1 = F_1 - F_2$:

```math
\begin{bmatrix} 1 & 0 & 0 & \vert & 4 \\ 0 & 1 & 0 & \vert & 3 \\ 0 & 0 & 1 & \vert & 4 \end{bmatrix}
```

```math
(r, s, t) = (4, 3, 4)
```

---

### Ejercicio 49

```math
\begin{bmatrix} 0 & -6 & 3 & \vert & 15 \\ -3 & -6 & 0 & \vert & -6 \\ 1 & -6 & 4 & \vert & 22 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_3$, aplicamos $F_2 = \frac{F_2}{-3}$ y $F_3 = \frac{F_3}{3}$:

```math
\begin{bmatrix} 1 & -6 & 4 & \vert & 22 \\ 1 & 2 & 0 & \vert & 2 \\ 0 & -2 & 1 & \vert & 5 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - F_1$ y luego $F_2 = \frac{F_2}{4}$:

```math
\begin{bmatrix} 1 & -6 & 4 & \vert & 22 \\ 0 & 2 & -1 & \vert & -5 \\ 0 & -2 & 1 & \vert & 5 \end{bmatrix}
```

Aplicamos $F_3 = F_3 + F_2$ y $F_1 = F_1 + 3F_2$:

```math
\begin{bmatrix} 1 & 0 & 1 & \vert & 7 \\ 0 & 2 & -1 & \vert & -5 \\ 0 & 0 & 0 & \vert & 0 \end{bmatrix}
```

Aplicamos $F_2 = \frac{F_2}{2}$:

```math
\begin{bmatrix} 1 & 0 & 1 & \vert & 7 \\ 0 & 1 & -\frac{1}{2} & \vert & -\frac{5}{2} \\ 0 & 0 & 0 & \vert & 0 \end{bmatrix}
```

```math
x = 7 - z, \quad y = \frac{1}{2}z - \frac{5}{2}, \quad z \in \mathbb{R} \implies \text{Infinitas soluciones}
```

---

### Ejercicio 50

```math
\begin{bmatrix} 0 & -3 & 0 & \vert & 3 \\ 2 & -2 & -6 & \vert & -6 \\ 5 & 1 & 4 & \vert & -21 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_2$, aplicamos $F_1 = \frac{F_1}{2}$ y $F_2 = \frac{F_2}{-3}$:

```math
\begin{bmatrix} 1 & -1 & -3 & \vert & -3 \\ 0 & 1 & 0 & \vert & -1 \\ 5 & 1 & 4 & \vert & -21 \end{bmatrix}
```

Aplicamos $F_3 = F_3 - 5F_1$:

```math
\begin{bmatrix} 1 & -1 & -3 & \vert & -3 \\ 0 & 1 & 0 & \vert & -1 \\ 0 & 6 & 19 & \vert & -6 \end{bmatrix}
```

Aplicamos $F_1 = F_1 + F_2$ y $F_3 = F_3 - 6F_2$:

```math
\begin{bmatrix} 1 & 0 & -3 & \vert & -4 \\ 0 & 1 & 0 & \vert & -1 \\ 0 & 0 & 19 & \vert & 0 \end{bmatrix}
```

Aplicamos $F_3 = \frac{F_3}{19}$ y luego $F_1 = F_1 + 3F_3$:

```math
\begin{bmatrix} 1 & 0 & 0 & \vert & -4 \\ 0 & 1 & 0 & \vert & -1 \\ 0 & 0 & 1 & \vert & 0 \end{bmatrix}
```

```math
(r, s, t) = (-4, -1, 0)
```

---

### Ejercicio 51

```math
\begin{bmatrix} -5 & 0 & 1 & \vert & -16 \\ -2 & 2 & 1 & \vert & -7 \\ 5 & 2 & 4 & \vert & 11 \end{bmatrix}
```

Aplicamos $F_3 = F_3 + F_1$:

```math
\begin{bmatrix} -5 & 0 & 1 & \vert & -16 \\ -2 & 2 & 1 & \vert & -7 \\ 0 & 2 & 5 & \vert & -5 \end{bmatrix}
```

Aplicamos $F_2 = F_2 - F_3$ y luego $F_2 = \frac{F_2}{-2}$:

```math
\begin{bmatrix} -5 & 0 & 1 & \vert & -16 \\ 1 & 0 & 2 & \vert & 1 \\ 0 & 2 & 5 & \vert & -5 \end{bmatrix}
```

Intercambiamos $F_1 \leftrightarrow F_2$ y aplicamos $F_2 = F_2 + 5F_1$:

```math
\begin{bmatrix} 1 & 0 & 2 & \vert & 1 \\ 0 & 0 & 11 & \vert & -11 \\ 0 & 2 & 5 & \vert & -5 \end{bmatrix}
```

Intercambiamos $F_2 \leftrightarrow F_3$ y aplicamos $F_3 = \frac{F_3}{11}$:

```math
\begin{bmatrix} 1 & 0 & 2 & \vert & 1 \\ 0 & 2 & 5 & \vert & -5 \\ 0 & 0 & 1 & \vert & -1 \end{bmatrix}
```

Aplicamos $F_1 = F_1 - 2F_3$, $F_2 = F_2 - 5F_3$ y luego $F_2 = \frac{F_2}{2}$:

```math
\begin{bmatrix} 1 & 0 & 0 & \vert & 3 \\ 0 & 1 & 0 & \vert & 0 \\ 0 & 0 & 1 & \vert & -1 \end{bmatrix}
```

```math
(r, s, t) = (3, 0, -1)
```

---

### Ejercicio 52

```math
\begin{bmatrix} 1 & 1 & -5 & \vert & 11 \\ -1 & -2 & -3 & \vert & 7 \\ 6 & -5 & 0 & \vert & 28 \end{bmatrix}
```

Aplicamos $F_2 = F_2 + F_1$, $F_3 = F_3 - 6F_1$ y luego $F_2 = -F_2$:

```math
\begin{bmatrix} 1 & 1 & -5 & \vert & 11 \\ 0 & 1 & 8 & \vert & -18 \\ 0 & -11 & 30 & \vert & -38 \end{bmatrix}
```

Aplicamos $F_1 = F_1 - F_2$ y $F_3 = F_3 + 11F_2$:

```math
\begin{bmatrix} 1 & 0 & -13 & \vert & 29 \\ 0 & 1 & 8 & \vert & -18 \\ 0 & 0 & 118 & \vert & -236 \end{bmatrix}
```

Aplicamos $F_3 = \frac{F_3}{118}$:

```math
\begin{bmatrix} 1 & 0 & -13 & \vert & 29 \\ 0 & 1 & 8 & \vert & -18 \\ 0 & 0 & 1 & \vert & -2 \end{bmatrix}
```

Aplicamos $F_1 = F_1 + 13F_3$ y $F_2 = F_2 - 8F_3$:

```math
\begin{bmatrix} 1 & 0 & 0 & \vert & 3 \\ 0 & 1 & 0 & \vert & -2 \\ 0 & 0 & 1 & \vert & -2 \end{bmatrix}
```

```math
(x, y, z) = (3, -2, -2)
```