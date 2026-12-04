# Actividad 35

## Resuelve las ecuaciones por la regla de Cramer (53 - 60)

### **Ejercicio 53**

$$
\begin{cases} -3x - 3y + 3z = -12 \\\\ 5x + y - z = 8 \\\\ 2x = 2 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} -3 & -3 & 3 \\\\ 5 & 1 & -1 \\\\ 2 & 0 & 0 \end{vmatrix} = 2 \begin{vmatrix} -3 & 3 \\\\ 1 & -1 \end{vmatrix} = 2(3 - 3) = 0
$$

Dado que $\det(A) = 0$, verificamos si el sistema es indeterminado o inconsistente.

**Resultado:** **El sistema tiene infinitas soluciones**

### **Ejercicio 54**

$$
\begin{cases} 5b - 5c = 10 \\\\ a - 2c = -13 \\\\ -4a + 2b - 6c = 8 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} 0 & 5 & -5 \\\\ 1 & 0 & -2 \\\\ -4 & 2 & -6 \end{vmatrix} = -5(-6 - 8) - 5(2 - 0) = -5(-14) - 10 = 70 - 10 = 60
$$

2. **Determinante para** $a$ **(** $\det(A_a)$ **):**

$$
\det(A_a) = \begin{vmatrix} 10 & 5 & -5 \\\\ -13 & 0 & -2 \\\\ 8 & 2 & -6 \end{vmatrix} = 10(4) - 5(78 + 16) - 5(-26) = 40 - 470 + 130 = -300
$$

3. **Determinante para** $b$ **(** $\det(A_b)$ **):**

$$
\det(A_b) = \begin{vmatrix} 0 & 10 & -5 \\\\ 1 & -13 & -2 \\\\ -4 & 8 & -6 \end{vmatrix} = -10(-6 - 8) - 5(8 - 52) = 140 + 220 = 360
$$

4. **Determinante para** $c$ **(** $\det(A_c)$ **):**

$$
\det(A_c) = \begin{vmatrix} 0 & 5 & 10 \\\\ 1 & 0 & -13 \\\\ -4 & 2 & 8 \end{vmatrix} = -5(8 - 52) + 10(2 - 0) = 220 + 20 = 240
$$

**Resultado:**

$$
a = \frac{\det(A_a)}{\det(A)} = \frac{-300}{60} = -5, \quad b = \frac{\det(A_b)}{\det(A)} = \frac{360}{60} = 6, \quad c = \frac{\det(A_c)}{\det(A)} = \frac{240}{60} = 4
$$

**Solución:** $(-5, 6, 4)$

### **Ejercicio 55**

$$
\begin{cases} x - z = 2 \\\\ -4x + 6y = -10 \\\\ -6x + 5y - z = -21 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} 1 & 0 & -1 \\\\ -4 & 6 & 0 \\\\ -6 & 5 & -1 \end{vmatrix} = 1(-6) - 1(-20 + 36) = -6 - 16 = -22
$$

2. **Determinante para** $x$ **(** $\det(A_x)$ **):**

$$
\det(A_x) = \begin{vmatrix} 2 & 0 & -1 \\\\ -10 & 6 & 0 \\\\ -21 & 5 & -1 \end{vmatrix} = 2(-6) - 1(-50 + 126) = -12 - 76 = -88
$$

3. **Determinante para** $y$ **(** $\det(A_y)$ **):**

$$
\det(A_y) = \begin{vmatrix} 1 & 2 & -1 \\\\ -4 & -10 & 0 \\\\ -6 & -21 & -1 \end{vmatrix} = 1(10) - 2(4) - 1(84 - 60) = 10 - 8 - 24 = -22
$$

4. **Determinante para** $z$ **(** $\det(A_z)$ **):**

$$
\det(A_z) = \begin{vmatrix} 1 & 0 & 2 \\\\ -4 & 6 & -10 \\\\ -6 & 5 & -21 \end{vmatrix} = 1(-126 + 50) + 2(-20 + 36) = -76 + 32 = -44
$$

**Resultado:**

$$
x = \frac{\det(A_x)}{\det(A)} = \frac{-88}{-22} = 4, \quad y = \frac{\det(A_y)}{\det(A)} = \frac{-22}{-22} = 1, \quad z = \frac{\det(A_z)}{\det(A)} = \frac{-44}{-22} = 2
$$

**Solución:** $(4, 1, 2)$

### **Ejercicio 56**

$$
\begin{cases} 4x - 6y + z = -3 \\\\ 2x = -6 \\\\ 3x - 4y - 2z = 5 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} 4 & -6 & 1 \\\\ 2 & 0 & 0 \\\\ 3 & -4 & -2 \end{vmatrix} = -2(12 + 4) = -32
$$

2. **Determinante para** $x$ **(** $\det(A_x)$ **):**

$$
\det(A_x) = \begin{vmatrix} -3 & -6 & 1 \\\\ -6 & 0 & 0 \\\\ 5 & -4 & -2 \end{vmatrix} = 6(12 + 4) = 96
$$

3. **Determinante para** $y$ **(** $\det(A_y)$ **):**

$$
\det(A_y) = \begin{vmatrix} 4 & -3 & 1 \\\\ 2 & -6 & 0 \\\\ 3 & 5 & -2 \end{vmatrix} = -2(6 - 5) - 6(-8 - 3) = -2 + 66 = 64
$$

4. **Determinante para** $z$ **(** $\det(A_z)$ **):**

$$
\det(A_z) = \begin{vmatrix} 4 & -6 & -3 \\\\ 2 & 0 & -6 \\\\ 3 & -4 & 5 \end{vmatrix} = -2(-30 - 12) + 6(-16 + 18) = 84 + 12 = 96
$$

**Resultado:**

$$
x = \frac{\det(A_x)}{\det(A)} = \frac{96}{-32} = -3, \quad y = \frac{\det(A_y)}{\det(A)} = \frac{64}{-32} = -2, \quad z = \frac{\det(A_z)}{\det(A)} = \frac{96}{-32} = -3
$$

**Solución:** $(-3, -2, -3)$

### **Ejercicio 57**

$$
\begin{cases} -x + 2y - 5z = 26 \\\\ -x - 4y + z = -16 \\\\ -y + z = -7 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} -1 & 2 & -5 \\\\ -1 & -4 & 1 \\\\ 0 & -1 & 1 \end{vmatrix} = -1(-4 + 1) - 2(-1) - 5(1) = 3 + 2 - 5 = 0
$$

**Resultado:** **El sistema tiene infinitas soluciones**

### **Ejercicio 58**

$$
\begin{cases} -3x - 5y - z = 11 \\\\ -4z = -12 \\\\ 5x - y + z = 17 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} -3 & -5 & -1 \\\\ 0 & 0 & -4 \\\\ 5 & -1 & 1 \end{vmatrix} = 4(3 + 25) = 112
$$

2. **Determinante para** $x$ **(** $\det(A_x)$ **):**

$$
\det(A_x) = \begin{vmatrix} 11 & -5 & -1 \\\\ -12 & 0 & -4 \\\\ 17 & -1 & 1 \end{vmatrix} = 12(-5 - 1) + 4(-11 + 85) = -72 + 296 = 224
$$

3. **Determinante para** $y$ **(** $\det(A_y)$ **):**

$$
\det(A_y) = \begin{vmatrix} -3 & 11 & -1 \\\\ 0 & -12 & -4 \\\\ 5 & 17 & 1 \end{vmatrix} = -12(-3 + 5) + 4(-51 - 55) = -24 - 424 = -448
$$

4. **Determinante para** $z$ **(** $\det(A_z)$ **):**

$$
\det(A_z) = \begin{vmatrix} -3 & -5 & 11 \\\\ 0 & 0 & -12 \\\\ 5 & -1 & 17 \end{vmatrix} = 12(3 + 25) = 336
$$

**Resultado:**

$$
x = \frac{\det(A_x)}{\det(A)} = \frac{224}{112} = 2, \quad y = \frac{\det(A_y)}{\det(A)} = \frac{-448}{112} = -4, \quad z = \frac{\det(A_z)}{\det(A)} = \frac{336}{112} = 3
$$

**Solución:** $(2, -4, 3)$

### **Ejercicio 59**

$$
\begin{cases} -6r + s - 3t = -2 \\\\ 3r - t = -15 \\\\ 6r - 5s = -8 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} -6 & 1 & -3 \\\\ 3 & 0 & -1 \\\\ 6 & -5 & 0 \end{vmatrix} = -3\begin{vmatrix} 1 & -3 \\\\ -5 & 0 \end{vmatrix} + 1\begin{vmatrix} -6 & 1 \\\\ 6 & -5 \end{vmatrix} = -3(-15) + 1(30 - 6) = 45 + 24 = 69
$$

2. **Determinante para** $r$ **(** $\det(A_r)$ **):**

$$
\det(A_r) = \begin{vmatrix} -2 & 1 & -3 \\\\ -15 & 0 & -1 \\\\ -8 & -5 & 0 \end{vmatrix} = 15\begin{vmatrix} 1 & -3 \\\\ -5 & 0 \end{vmatrix} + 1\begin{vmatrix} -2 & 1 \\\\ -8 & -5 \end{vmatrix} = 15(-15) + 1(10 + 8) = -225 + 18 = -207
$$

3. **Determinante para** $s$ **(** $\det(A_s)$ **):**

$$
\det(A_s) = \begin{vmatrix} -6 & -2 & -3 \\\\ 3 & -15 & -1 \\\\ 6 & -8 & 0 \end{vmatrix} = -3(0 - 24) - 15(0 + 18) + 1(48 + 12) = 72 - 270 + 60 = -138
$$

4. **Determinante para** $t$ **(** $\det(A_t)$ **):**

$$
\det(A_t) = \begin{vmatrix} -6 & 1 & -2 \\\\ 3 & 0 & -15 \\\\ 6 & -5 & -8 \end{vmatrix} = -3(-8 - 10) + 15(30 - 6) = 54 + 360 = 414
$$

**Resultado:**

$$
r = \frac{\det(A_r)}{\det(A)} = \frac{-207}{69} = -3, \quad s = \frac{\det(A_s)}{\det(A)} = \frac{-138}{69} = -2, \quad t = \frac{\det(A_t)}{\det(A)} = \frac{414}{69} = 6
$$

**Solución:** $(-3, -2, 6)$

### **Ejercicio 60**

$$
\begin{cases} 5a + 4b = -16 \\\\ 2a + 4b + 4c = -24 \\\\ 6a + c = -2 \end{cases}
$$

1. **Determinante del sistema (** $\det(A)$ **):**

$$
\det(A) = \begin{vmatrix} 5 & 4 & 0 \\\\ 2 & 4 & 4 \\\\ 6 & 0 & 1 \end{vmatrix} = 5(4) - 4(2 - 24) = 20 + 88 = 108
$$

2. **Determinante para** $a$ **(** $\det(A_a)$ **):**

$$
\det(A_a) = \begin{vmatrix} -16 & 4 & 0 \\\\ -24 & 4 & 4 \\\\ -2 & 0 & 1 \end{vmatrix} = -16(4) - 4(-24 + 8) = -64 + 64 = 0
$$

3. **Determinante para** $b$ **(** $\det(A_b)$ **):**

$$
\det(A_b) = \begin{vmatrix} 5 & -16 & 0 \\\\ 2 & -24 & 4 \\\\ 6 & -2 & 1 \end{vmatrix} = 5(-24 + 8) + 16(2 - 24) = -80 - 352 = -432
$$

4. **Determinante para** $c$ **(** $\det(A_c)$ **):**

$$
\det(A_c) = \begin{vmatrix} 5 & 4 & -16 \\\\ 2 & 4 & -24 \\\\ 6 & 0 & -2 \end{vmatrix} = 5(-8) - 4(-4 + 144) - 16(-24) = -40 - 560 + 384 = -216
$$

**Resultado:**

$$
a = \frac{\det(A_a)}{\det(A)} = \frac{0}{108} = 0, \quad b = \frac{\det(A_b)}{\det(A)} = \frac{-432}{108} = -4, \quad c = \frac{\det(A_c)}{\det(A)} = \frac{-216}{108} = -2
$$

**Solución:** $(0, -4, -2)$

## Resuelve las siguientes ecuaciones matriciales (61 - 68)

### **Ejercicio 61**

$$
\begin{bmatrix} 0 & 0 \\\\ 5 & -5 \end{bmatrix} X - \begin{bmatrix} 6 \\\\ 2 \end{bmatrix} = \begin{bmatrix} -6 \\\\ 8 \end{bmatrix}
$$

1. **Despejamos el término con** $X$**:**

$$
\begin{bmatrix} 0 & 0 \\\\ 5 & -5 \end{bmatrix} X = \begin{bmatrix} -6 \\\\ 8 \end{bmatrix} + \begin{bmatrix} 6 \\\\ 2 \end{bmatrix} = \begin{bmatrix} 0 \\\\ 10 \end{bmatrix}
$$

2. **Analizamos la matriz de coeficientes** $A$**:**

$$
\det(A) = 0(-5) - 0(5) = 0
$$

**Resultado:** **Infinitas soluciones**

### **Ejercicio 62**

$$
\begin{bmatrix} 10 & 5 \\\\ 2 & 0 \end{bmatrix} Z + \begin{bmatrix} -1 & 1 \\\\ -2 & -7 \end{bmatrix} = \begin{bmatrix} 29 & 16 \\\\ 14 & -7 \end{bmatrix}
$$

1. **Restamos la matriz constante:**

$$
\begin{bmatrix} 10 & 5 \\\\ 2 & 0 \end{bmatrix} Z = \begin{bmatrix} 29 - (-1) & 16 - 1 \\\\ 14 - (-2) & -7 - (-7) \end{bmatrix} = \begin{bmatrix} 30 & 15 \\\\ 16 & 0 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = 10(0) - 5(2) = -10
$$

$$
A^{-1} = -\frac{1}{10} \begin{bmatrix} 0 & -5 \\\\ -2 & 10 \end{bmatrix}
$$

3. **Multiplicamos por** $A^{-1}$**:**

$$
Z = -\frac{1}{10} \begin{bmatrix} 0 & -5 \\\\ -2 & 10 \end{bmatrix} \begin{bmatrix} 30 & 15 \\\\ 16 & 0 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} -80 & 0 \\\\ -60 + 160 & -30 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} -80 & 0 \\\\ 100 & -30 \end{bmatrix}
$$

**Resultado:**

$$
Z = \begin{bmatrix} 8 & 0 \\\\ -10 & 3 \end{bmatrix}
$$

### **Ejercicio 63**

$$
\begin{bmatrix} 6 \\\\ 0 \end{bmatrix} = \begin{bmatrix} -3 & -2 \\\\ 7 & 8 \end{bmatrix} C + \begin{bmatrix} 5 \\\\ -11 \end{bmatrix}
$$

1. **Despejamos el término con** $C$**:**

$$
\begin{bmatrix} -3 & -2 \\\\ 7 & 8 \end{bmatrix} C = \begin{bmatrix} 6 - 5 \\\\ 0 - (-11) \end{bmatrix} = \begin{bmatrix} 1 \\\\ 11 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (-3)(8) - (-2)(7) = -24 + 14 = -10
$$

$$
A^{-1} = -\frac{1}{10} \begin{bmatrix} 8 & 2 \\\\ -7 & -3 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
C = -\frac{1}{10} \begin{bmatrix} 8 & 2 \\\\ -7 & -3 \end{bmatrix} \begin{bmatrix} 1 \\\\ 11 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} 8 + 22 \\\\ -7 - 33 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} 30 \\\\ -40 \end{bmatrix}
$$

**Resultado:**

$$
C = \begin{bmatrix} -3 \\\\ 4 \end{bmatrix}
$$

### **Ejercicio 64**

$$
\begin{bmatrix} 6 & -37 \\\\ -4 & -47 \end{bmatrix} = \begin{bmatrix} 11 & -2 \\\\ 5 & -2 \end{bmatrix} - \left( \begin{bmatrix} -2 & 3 \\\\ -3 & 3 \end{bmatrix} Y \right)
$$

1. **Despejamos el término con** $Y$**:**

$$
\begin{bmatrix} -2 & 3 \\\\ -3 & 3 \end{bmatrix} Y = \begin{bmatrix} 11 - 6 & -2 - (-37) \\\\ 5 - (-4) & -2 - (-47) \end{bmatrix} = \begin{bmatrix} 5 & 35 \\\\ 9 & 45 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (-2)(3) - (3)(-3) = -6 + 9 = 3
$$

$$
A^{-1} = \frac{1}{3} \begin{bmatrix} 3 & -3 \\\\ 3 & -2 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
Y = \frac{1}{3} \begin{bmatrix} 3 & -3 \\\\ 3 & -2 \end{bmatrix} \begin{bmatrix} 5 & 35 \\\\ 9 & 45 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} 15 - 27 & 105 - 135 \\\\ 15 - 18 & 105 - 90 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} -12 & -30 \\\\ -3 & 15 \end{bmatrix}
$$

**Resultado:**

$$
Y = \begin{bmatrix} -4 & -10 \\\\ -1 & 5 \end{bmatrix}
$$

### **Ejercicio 65**

$$
\begin{bmatrix} -23 & -5 \\\\ 31 & -5 \end{bmatrix} = \begin{bmatrix} -2 & 5 \\\\ 2 & -6 \end{bmatrix} C - \begin{bmatrix} -3 & -2 \\\\ 3 & 9 \end{bmatrix}
$$

1. **Sumamos la matriz constante a ambos lados:**

$$
\begin{bmatrix} -2 & 5 \\\\ 2 & -6 \end{bmatrix} C = \begin{bmatrix} -23 + (-3) & -5 + (-2) \\\\ 31 + 3 & -5 + 9 \end{bmatrix} = \begin{bmatrix} -26 & -7 \\\\ 34 & 4 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (-2)(-6) - (5)(2) = 12 - 10 = 2
$$

$$
A^{-1} = \frac{1}{2} \begin{bmatrix} -6 & -5 \\\\ -2 & -2 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
C = \frac{1}{2} \begin{bmatrix} -6 & -5 \\\\ -2 & -2 \end{bmatrix} \begin{bmatrix} -26 & -7 \\\\ 34 & 4 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} 156 - 170 & 42 - 20 \\\\ 52 - 68 & 14 - 8 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} -14 & 22 \\\\ -16 & 6 \end{bmatrix}
$$

**Resultado:**

$$
C = \begin{bmatrix} -7 & 11 \\\\ -8 & 3 \end{bmatrix}
$$

### **Ejercicio 66**

$$
\begin{bmatrix} 11 & 9 \\\\ 4 & -8 \end{bmatrix} + \begin{bmatrix} 2 & 6 \\\\ -1 & -1 \end{bmatrix} X = \begin{bmatrix} 1 & -13 \\\\ 7 & -5 \end{bmatrix}
$$

1. **Restamos la matriz constante:**

$$
\begin{bmatrix} 2 & 6 \\\\ -1 & -1 \end{bmatrix} X = \begin{bmatrix} 1 - 11 & -13 - 9 \\\\ 7 - 4 & -5 - (-8) \end{bmatrix} = \begin{bmatrix} -10 & -22 \\\\ 3 & 3 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (2)(-1) - (6)(-1) = -2 + 6 = 4
$$

$$
A^{-1} = \frac{1}{4} \begin{bmatrix} -1 & -6 \\\\ 1 & 2 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
X = \frac{1}{4} \begin{bmatrix} -1 & -6 \\\\ 1 & 2 \end{bmatrix} \begin{bmatrix} -10 & -22 \\\\ 3 & 3 \end{bmatrix} = \frac{1}{4} \begin{bmatrix} 10 - 18 & 22 - 18 \\\\ -10 + 6 & -22 + 6 \end{bmatrix} = \frac{1}{4} \begin{bmatrix} -8 & 4 \\\\ -4 & -16 \end{bmatrix}
$$

**Resultado:**

$$
X = \begin{bmatrix} -2 & 1 \\\\ -1 & -4 \end{bmatrix}
$$

### **Ejercicio 67**

$$
\begin{bmatrix} -25 \\\\ -9 \end{bmatrix} = \begin{bmatrix} -2 \\\\ 10 \end{bmatrix} + \begin{bmatrix} -4 & -11 \\\\ -2 & -7 \end{bmatrix} Y
$$

1. **Restamos el vector constante:**

$$
\begin{bmatrix} -4 & -11 \\\\ -2 & -7 \end{bmatrix} Y = \begin{bmatrix} -25 - (-2) \\\\ -9 - 10 \end{bmatrix} = \begin{bmatrix} -23 \\\\ -19 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (-4)(-7) - (-11)(-2) = 28 - 22 = 6
$$

$$
A^{-1} = \frac{1}{6} \begin{bmatrix} -7 & 11 \\\\ 2 & -4 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
Y = \frac{1}{6} \begin{bmatrix} -7 & 11 \\\\ 2 & -4 \end{bmatrix} \begin{bmatrix} -23 \\\\ -19 \end{bmatrix} = \frac{1}{6} \begin{bmatrix} 161 - 209 \\\\ -46 + 76 \end{bmatrix} = \frac{1}{6} \begin{bmatrix} -48 \\\\ 30 \end{bmatrix}
$$

**Resultado:**

$$
Y = \begin{bmatrix} -8 \\\\ 5 \end{bmatrix}
$$

### **Ejercicio 68**

$$
\begin{bmatrix} 0 \\\\ -4 \end{bmatrix} - \left( \begin{bmatrix} 3 & 2 \\\\ 1 & 3 \end{bmatrix} X \right) = \begin{bmatrix} 9 \\\\ 6 \end{bmatrix}
$$

1. **Despejamos el término con** $X$**:**

$$
\begin{bmatrix} 3 & 2 \\\\ 1 & 3 \end{bmatrix} X = \begin{bmatrix} 0 - 9 \\\\ -4 - 6 \end{bmatrix} = \begin{bmatrix} -9 \\\\ -10 \end{bmatrix}
$$

2. **Calculamos** $A^{-1}$**:**

$$
\det(A) = (3)(3) - (2)(1) = 9 - 2 = 7
$$

$$
A^{-1} = \frac{1}{7} \begin{bmatrix} 3 & -2 \\\\ -1 & 3 \end{bmatrix}
$$

3. **Multiplicamos:**

$$
X = \frac{1}{7} \begin{bmatrix} 3 & -2 \\\\ -1 & 3 \end{bmatrix} \begin{bmatrix} -9 \\\\ -10 \end{bmatrix} = \frac{1}{7} \begin{bmatrix} -27 + 20 \\\\ 9 - 30 \end{bmatrix} = \frac{1}{7} \begin{bmatrix} -7 \\\\ -21 \end{bmatrix}
$$

**Resultado:**

$$
X = \begin{bmatrix} -1 \\\\ -3 \end{bmatrix}
$$
