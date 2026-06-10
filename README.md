# Tip Calculator — Python

## Descripción

Este proyecto consiste en una calculadora de propinas desarrollada en Python como parte del curso **100 Days of Code: Python** de Angela Yu.

El programa:

* solicita el total de una cuenta
* solicita el porcentaje de propina
* solicita la cantidad de personas
* calcula la propina
* calcula el total final
* divide el resultado entre las personas
* muestra cuánto debe pagar cada una

---

# Objetivo del ejercicio

Aunque técnicamente es un programa simple, el objetivo principal de este ejercicio fue trabajar:

* pensamiento algorítmico
* comprensión de transformaciones
* separación entre problema humano y computacional
* flujo lógico
* estados dentro de un programa

El foco no estuvo solamente en escribir código, sino en entender cómo una computadora procesa información paso a paso.

---

# Inputs y outputs

## Inputs

* total de la cuenta (`bill`)
* porcentaje de propina (`tip`)
* cantidad de personas (`people`)

---

## Output

* monto final que debe pagar cada persona presentado de manera clara pensando en UX

---

# Algoritmo humano

1. pedir el valor de la cuenta
2. pedir porcentaje de propina
3. pedir cantidad de personas
4. convertir porcentaje a decimal
5. calcular propina
6. sumar cuenta + propina
7. dividir total entre personas
8. mostrar resultado

---

# Conceptos trabajados

## Variables

Cada variable representa un estado distinto del problema.

Ejemplos:

* `bill`
* `tip_decimal`
* `tip_amount`
* `total_final`
* `final_amount_per_person`

---

## Transformaciones

Uno de los descubrimientos importantes del ejercicio fue comprender que un programa no es solo una serie de líneas, sino una secuencia de transformaciones.

Ejemplo:

```text id="kcywt6"
12 → 0.12
```

El porcentaje cambia de representación para poder ser utilizado computacionalmente.

---

## Pensamiento por capas

Durante el ejercicio apareció la idea de distintas capas de pensamiento:

* problema humano
* inputs y outputs
* algoritmo humano
* algoritmo computacional
* implementación
* presentación / UX

Esto permitió comprender el programa globalmente y no solo línea por línea.

---

# Dificultades encontradas

La mayor dificultad apareció en los porcentajes y operaciones con decimales.

Esto evidenció una falta de base matemática sólida, especialmente en:

* porcentajes
* división decimal
* multiplicación con decimales

Actualmente estoy retomando matemáticas desde niveles básicos mediante Khan Academy, después de muchos años enfocado principalmente en áreas humanistas y con la creencia histórica de que era “malo para las matemáticas”.

---

# Descubrimientos importantes

Uno de los momentos clave del ejercicio fue comprender que:

* cada estado del programa implica transformaciones
* las variables representan estados distintos
* programar no es escribir líneas aisladas
* un programa puede/¿debe? entenderse como un sistema completo.

También apareció una comprensión más abstracta sobre distintas capas y formas de pensamiento computacional.

---

# Tan malo no soy

Este ejercicio terminó siendo mucho más que una calculadora de propinas.

Fue un acercamiento real a:

* pensar algoritmos antes de programar
* entender transformaciones
* observar cómo una computadora procesa información
* detectar vacíos conceptuales propios

Más que aprender la correcta sintaxis de Python (que también es valioso pese al tsunami de la IA), fue importante comenzar a desarrollar pensando el problema.

---

# Estructura del proyecto

```text id="ycykfv"
tip-calculator/
├── python/
│   └── tip_calculator.py
└── README.md
```

---

# Cómo ejecutar el programa

## Requisitos

* Python 3 instalado

---

## Ejecutar desde terminal

```bash
python tip_calculator.py
```

o dependiendo del sistema:

```bash
python3 tip_calculator.py
```

---

# Código principal

```python
print("Welcome to the tip calculator!")

bill = float(input("What was the total bill? $"))
tip = int(input("What percentage tip would you like to give? 10 12 15 "))
people = int(input("How many people to split the bill? "))

tip_decimal = tip / 100

tip_amount = bill * tip_decimal

total_final = bill + tip_amount

final_amount_per_person = total_final / people

print(f"Each person should pay: ${final_amount_per_person:.2f}")
```
