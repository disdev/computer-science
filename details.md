Here is the complete curriculum plan for **Unit 1: Foundations & Computational Thinking (Days 1–20)**. Each day follows the exact format established in Day 1: bilingual instruction, an AI Socratic prompt (in both English and Spanish), a Khan Academy video (5–20 minutes), a hands-on activity inside GitHub Codespaces, and an AI-guided quiz with prompts in both languages.

---

# Unit 1: Foundations & Computational Thinking (Days 1–20)

---

## Day 1: What is Computer Science? & Abstraction
* **Video:** [Khan Academy - Welcome to AP CSP](https://www.khanacademy.org/computing/ap-computer-science-principles/all-about-ap-csp/welcome-ap-csp/v/welcome-to-ap-csp) (~6 min)
* **AI Prompt & Quiz:** *See previous prompt.*
* **Activity:** Write a Python script (`day_1.py`) utilizing a function to demonstrate an abstraction layer, execute it in GitHub Codespaces, and commit the code.

---

## Day 2 / Día 2: Number Systems — Binary & Hexadecimal / Sistemas Numéricos — Binario y Hexadecimal

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a computer science professor. Today I am learning about number systems (Binary, Decimal, Hexadecimal) and why computers use binary. 
Explain base-2 and base-16 simply using analogies (like how counting works with fingers or groups of items). Ask me one guiding question at a time. Keep it under 3 paragraphs. Respond in English and Spanish summaries.
Start by asking: "Why do you think computers use 0s and 1s instead of our normal 0-9 decimal system?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como profesor de informática. Hoy estoy aprendiendo sobre sistemas numéricos (binario, decimal, hexadecimal) y por qué las computadoras usan binario. 
Explica la base-2 y base-16 usando analogías sencillas. Haz una pregunta orientadora a la vez. Resumen en inglés y español.
Comienza preguntando: "¿Por qué crees que las computadoras usan 0s y 1s en lugar de nuestro sistema decimal normal de 0 a 9?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [Binary Data](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/any-name-023847/v/binary-data)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a simple CLI tool in Python that converts a decimal number to binary and hex.  
*Crear una herramienta CLI simple en Python que convierta un número decimal a binario y hexadecimal.*

1. Create `day_2.py`:
```python
def convert_number(decimal_num: int):
    print(f"Decimal: {decimal_num}")
    print(f"Binary (Binario): {bin(decimal_num)}")
    print(f"Hexadecimal: {hex(decimal_num)}")

if __name__ == "__main__":
    val = int(input("Enter an integer / Ingresa un número entero: "))
    convert_number(val)
```
2. Run: `python day_2.py` and commit changes.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. Why do computers rely on binary? 2. What is the hexadecimal value of decimal 15? 3. How many bits are in a byte? 4. What does base-16 mean?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Act as my CS tutor. Grade my Day 2 quiz answers. [Insert answers]`
* **ES:** `Actúa como mi tutor. Califica mis respuestas del cuestionario del Día 2. [Inserta respuestas]`
</details>

---

## Day 3 / Día 3: Boolean Logic & Truth Tables / Lógica Booleana y Tablas de Verdad

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a computer science professor. Teach me Boolean Logic (AND, OR, NOT) and how truth tables work. Use real-world analogies like electrical switches or security rules. Ask one guiding question at a time.
Start by asking: "If a security system requires BOTH a keycard AND a PIN code to open a door, which logical gate does that represent?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como profesor de informática. Enséñame Lógica Booleana (AND, OR, NOT) y las tablas de verdad. Usa analogías del mundo real. Haz una pregunta a la vez.
Comienza preguntando: "Si un sistema de seguridad requiere AMBOS una tarjeta y un PIN para abrir una puerta, ¿qué compuerta lógica representa?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Boolean Logic](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/ids-conceptual-challenges/v/boolean-logic)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Write a script that prints truth tables for AND, OR, and NOT.  
*Escribir un script que imprima tablas de verdad para AND, OR y NOT.*

1. Create `day_3.py`:
```python
def truth_table_and():
    print("--- AND Table ---")
    for a in [True, False]:
        for b in [True, False]:
            print(f"{a} AND {b} = {a and b}")

if __name__ == "__main__":
    truth_table_and()
```
2. Run: `python day_3.py` and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What does `True OR False` evaluate to? 2. When does an AND gate return True? 3. What does the NOT operator do? 4. Give a real-life example of an XOR (exclusive OR) condition.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Act as my tutor. Grade my Day 3 quiz answers: [Insert]`
* **ES:** `Actúa como mi tutor. Califica mis respuestas del Día 3: [Inserta]`
</details>

---

## Day 4 / Día 4: Combinational Circuits / Circuitos Combinacionales

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain combinational circuits like half-adders and full-adders. How do logic gates combine to do basic math? Ask one question at a time.
Start by asking: "If you add binary 1 + 1, what is the sum and what is the carry-out bit?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica los circuitos combinacionales como sumadores (adders). ¿Cómo se combinan las compuertas lógicas para hacer matemáticas básicas? Haz una pregunta a la vez.
Comienza preguntando: "Si sumas binario 1 + 1, ¿cuál es la suma y cuál es el bit de acarreo (carry)?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~8 min)
* **Link:** [Circuits and Bits](https://www.khanacademy.org/computing/ap-computer-science-principles/computers/circuits-and-bits/v/circuits-and-binary)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Implement a software simulation of a half-adder function in Python.  
*Implementar una simulación por software de una función de medio sumador en Python.*

1. Create `day_4.py`:
```python
def half_adder(a: int, b: int):
    """Returns (sum, carry) / Devuelve (suma, acarreo)"""
    s = a ^ b  # XOR for sum
    c = a & b  # AND for carry
    return s, c

if __name__ == "__main__":
    print("A=0, B=0 -> Sum, Carry:", half_adder(0, 0))
    print("A=1, B=1 -> Sum, Carry:", half_adder(1, 1))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between a half-adder and a full-adder? 2. Which logic gate computes the sum bit in a half-adder? 3. Which logic gate computes the carry bit? 4. Why are these circuits foundational to a CPU?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 4 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 4: [Inserta]`
</details>

---

## Day 5 / Día 5: Algorithms & Pseudocode / Algoritmos y Pseudocódigo

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain what an algorithm is and why we write pseudocode before coding. Use a cooking recipe analogy. Ask one guiding question.
Start by asking: "Why might writing out an algorithm in plain English (pseudocode) first save time before writing actual code?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica qué es un algoritmo y por qué escribimos pseudocódigo antes de codificar. Usa una analogía de receta de cocina. Haz una pregunta a la vez.
Comienza preguntando: "¿Por qué escribir un algoritmo en español simple primero puede ahorrar tiempo antes de escribir código real?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [What is an Algorithm?](https://www.khanacademy.org/computing/computer-science/algorithms/intro-to-algorithms/v/what-are-algorithms)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Write pseudocode in a comment block, then translate it into executable Python code.  
*Escribir pseudocódigo en un bloque de comentarios y luego traducirlo a código Python ejecutable.*

1. Create `day_5.py`:
```python
# PSEUDOCODE:
# 1. Ask user for a list of numbers
# 2. Set max_val to the first number
# 3. For each number in the list, if it's greater than max_val, update max_val
# 4. Return max_val

def find_maximum(numbers):
    max_val = numbers[0]
    for num in numbers:
        if num > max_val:
            max_val = num
    return max_val

if __name__ == "__main__":
    nums = [4, 2, 9, 1, 7]
    print("Max:", find_maximum(nums))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What are the core criteria of a valid algorithm (e.g., finiteness)? 2. What is pseudocode? 3. Why is pseudocode language-agnostic? 4. Translate a simple "make a cup of tea" procedure into 3 pseudocode steps.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 5 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 5: [Inserta]`
</details>

---

## Day 6 / Día 6: Variables, Types, and Expressions / Variables, Tipos y Expresiones

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain programming variables, data types (integers, floats, strings, booleans), and basic expressions. Use storage box analogies. Ask one question.
Start by asking: "Why do programming languages require us to specify or know the data type of a variable?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica las variables, los tipos de datos y las expresiones básicas en programación. Usa analogías de cajas de almacenamiento. Haz una pregunta.
Comienza preguntando: "¿Por qué los lenguajes de programación exigen especificar o conocer el tipo de datos de una variable?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Variables](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/vars-and-expression/v/variables)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a robust unit conversion tool in Python utilizing various data types.  
*Construir una herramienta de conversión de unidades robusta usando varios tipos de datos.*

1. Create `day_6.py`:
```python
def celsius_to_fahrenheit(c: float) -> float:
    return (c * 9/5) + 32

if __name__ == "__main__":
    c_input = float(input("Enter temperature in Celsius: "))
    f_output = celsius_to_fahrenheit(c_input)
    print(f"{c_input}°C is equal to {f_output}°F")
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between an integer and a float? 2. What happens if you add a string `"5"` and an integer `5` in Python? 3. What is an expression? 4. What is static vs dynamic typing?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 6 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 6: [Inserta]`
</details>

---

## Day 7 / Día 7: Control Flow — Conditionals & Loops / Control de Flujo — Condicionales y Ciclos

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain control flow (if/else statements, while loops, for loops). How do they alter the linear path of execution? Ask one question.
Start by asking: "When would you choose a 'while' loop over a 'for' loop in a program?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica el control de flujo (sentencias if/else, ciclos while y for). ¿Cómo alteran la ruta lineal de ejecución? Haz una pregunta.
Comienza preguntando: "¿Cuándo elegirías un ciclo 'while' en lugar de un ciclo 'for' en un programa?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Conditionals and Loops](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/conditional-logic/v/conditionals)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a number guessing game using loops and conditionals.  
*Construir un juego de adivinanzas de números usando ciclos y condicionales.*

1. Create `day_7.py`:
```python
import random

def guessing_game():
    target = random.randint(1, 10)
    guess = 0
    print("Guess a number between 1 and 10!")
    
    while guess != target:
        guess = int(input("Your guess: "))
        if guess < target:
            print("Too low! / Muy bajo!")
        elif guess > target:
            print("Too high! / Muy alto!")
        else:
            print("You got it! / ¡Lo lograste!")

if __name__ == "__main__":
    guessing_game()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What causes an infinite loop? 2. What is the syntax difference between `if`, `elif`, and `else`? 3. How does a `for` loop iterate over a sequence? 4. Write out the logic flow for a simple password checker.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 7 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 7: [Inserta]`
</details>

---

## Day 8 / Día 8: Functions, Scope, and Modularity / Funciones, Ámbito y Modularidad

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain functions, parameters, return values, and variable scope (local vs global). Use a factory machinery analogy. Ask one question.
Start by asking: "What is the danger of using global variables everywhere in a large program?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica las funciones, parámetros, valores de retorno y ámbito de variables (local vs global). Usa una analogía de fábrica. Haz una pregunta.
Comienza preguntando: "¿Cuál es el peligro de usar variables globales en todas partes en un programa grande?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [Creating Functions](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/functions/v/defining-functions)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Refactor a modular calculator application using dedicated functions with parameters.  
*Refactorizar una aplicación de calculadora modular usando funciones dedicadas.*

1. Create `day_8.py`:
```python
def add(a: float, b: float) -> float: return a + b
def subtract(a: float, b: float) -> float: return a - b

def calculator():
    print("1. Add\n2. Subtract")
    choice = input("Select option: ")
    x = float(input("Num 1: "))
    y = float(input("Num 2: "))
    
    if choice == '1':
        print("Result:", add(x, y))
    elif choice == '2':
        print("Result:", subtract(x, y))

if __name__ == "__main__":
    calculator()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between a parameter and an argument? 2. Can a local variable inside a function be accessed outside of it? 3. What does `return` do inside a function? 4. Why is modularity important?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 8 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 8: [Inserta]`
</details>

---

## Day 9 / Día 9: Strings and Text Processing / Cadenas y Procesamiento de Texto

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain string manipulation, indexing, slicing, and ASCII/Unicode encoding. How do computers represent text as numbers? Ask one question.
Start by asking: "How does a computer know that the number 65 represents the letter 'A'?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la manipulación de cadenas, indexación, slicing y la codificación ASCII/Unicode. ¿Cómo representan las computadoras el texto como números? Haz una pregunta.
Comienza preguntando: "¿Cómo sabe una computadora que el número 65 representa la letra 'A'?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~5 min)
* **Link:** [Strings and Text Data](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/ids-conceptual-challenges/v/text-representation)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a Caesar Cipher encoder/decoder in Python.  
*Construir un codificador/decodificador de Cifrado César en Python.*

1. Create `day_9.py`:
```python
def caesar_cipher(text: str, shift: int) -> str:
    result = ""
    for char in text:
        if char.isalpha():
            ascii_offset = ord('A') if char.isupper() else ord('a')
            shifted = (ord(char) - ascii_offset + shift) % 26 + ascii_offset
            result += chr(shifted)
        else:
            result += char
    return result

if __name__ == "__main__":
    msg = "Hello CS"
    encrypted = caesar_cipher(msg, 3)
    print("Encrypted:", encrypted)
    print("Decrypted:", caesar_cipher(encrypted, -3))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is an index offset in string arrays? 2. What is the difference between ASCII and Unicode? 3. What does string immutability mean in Python? 4. How does the Caesar cipher shift characters?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 9 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 9: [Inserta]`
</details>

---

## Day 10 / Día 10: Debugging and Testing Basics / Depuración y Pruebas Básicas

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain debugging strategies, syntax errors vs logic errors, and unit testing basics. Use a detective analogy. Ask one question.
Start by asking: "What is the difference between a syntax error and a runtime/logic error?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica estrategias de depuración (debugging), errores de sintaxis vs lógica y pruebas unitarias básicas. Usa una analogía de detective. Haz una pregunta.
Comienza preguntando: "¿Cuál es la diferencia entre un error de sintaxis y un error de lógica?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Debugging code](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/debugging/v/debugging)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Write a module with an intentional bug, fix it using debugging steps, and write a basic test script.  
*Escribir un módulo con un error intencional, corregirlo y escribir un script de prueba básico.*

1. Create `day_10.py`:
```python
def multiply(a, b):
    # Intentional bug: returns addition instead of multiplication
    return a + b  # FIXED: change to a * b

def test_multiply():
    assert multiply(2, 3) == 6, "Test Failed: 2 * 3 should be 6"
    print("All tests passed! / ¡Todas las pruebas pasaron!")

if __name__ == "__main__":
    test_multiply()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is a breakpoint in a debugger? 2. Why are assertions helpful? 3. What is rubber duck debugging? 4. Why should you test edge cases?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 10 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 10: [Inserta]`
</details>

---

## Day 11 / Día 11: Arrays and Lists / Listas y Arreglos

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain linear arrays/lists, memory allocation layout, and basic operations like indexing and appending. Ask one question.
Start by asking: "Why do array indices start at 0 instead of 1 in most programming languages?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica los arreglos/listas lineales, la memoria y operaciones básicas como indexación y agregar elementos. Haz una pregunta.
Comienza preguntando: "¿Por qué los índices de los arreglos comienzan en 0 en lugar de 1 en la mayoría de los lenguajes?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Introduction to Lists](https://www.khanacademy.org/computing/ap-computer-science-principles/lists-ap-csp/arrays-vs-lists/v/lists)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a statistical calculator that computes the mean, median, and mode of a list.  
*Construir una calculadora estadística que calcule media, mediana y moda.*

1. Create `day_11.py`:
```python
def calculate_stats(numbers):
    mean = sum(numbers) / len(numbers)
    sorted_nums = sorted(numbers)
    mid = len(sorted_nums) // 2
    median = sorted_nums[mid] if len(sorted_nums) % 2 != 0 else (sorted_nums[mid-1] + sorted_nums[mid]) / 2
    return mean, median

if __name__ == "__main__":
    data = [12, 4, 5, 19, 8, 5]
    mean, median = calculate_stats(data)
    print(f"Mean: {mean}, Median: {median}")
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the time complexity of accessing an element in an array by its index? 2. How does appending to a dynamic array work? 3. What is the median of `[3, 1, 4, 2]`? 4. What is out-of-bounds error?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 11 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 11: [Inserta]`
</details>

---

## Day 12 / Día 12: 2D Arrays and Matrices / Arreglos Bidimensionales y Matrices

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain 2D arrays (matrices), grids, rows, and columns. Give an example like a spreadsheet or chess board. Ask one question.
Start by asking: "How do you navigate to row `r` and column `c` in a 2D grid representation?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica arreglos 2D (matrices), cuadrículas, filas y columnas. Da un ejemplo como una hoja de cálculo. Haz una pregunta.
Comienza preguntando: "¿Cómo navegas a la fila `r` y columna `c` en una representación de cuadrícula 2D?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [2D Lists/Arrays](https://www.khanacademy.org/computing/ap-computer-science-principles/lists-ap-csp/arrays-vs-lists/v/2d-arrays)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a Tic-Tac-Toe board initializer and printer using a 2D list.  
*Construir un inicializador e impresor de tablero de Gato (Tic-Tac-Toe) usando una lista 2D.*

1. Create `day_12.py`:
```python
def create_board():
    return [["-" for _ in range(3)] for _ in range(3)]

def print_board(board):
    for row in board:
        print(" ".join(row))

if __name__ == "__main__":
    my_board = create_board()
    my_board[1][1] = "X"
    print_board(my_board)
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How many total elements are in a $3 \times 3$ matrix? 2. What is nested iteration used for in 2D arrays? 3. How do you access the bottom-right corner of a matrix? 4. What is a sparse matrix?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 12 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 12: [Inserta]`
</details>

---

## Day 13 / Día 13: Dictionaries and Hash Maps (Intro) / Diccionarios y Tablas Hash (Intro)

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain key-value pairs, dictionaries, and hash maps. Compare them with sequential lists. Ask one question.
Start by asking: "Why is looking up a value by its key in a dictionary generally faster than searching through a long list item by item?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica pares clave-valor, diccionarios y tablas hash. Compáralos con listas secuenciales. Haz una pregunta.
Comienza preguntando: "¿Por qué buscar un valor por su clave en un diccionario suele ser más rápido que buscar elemento por elemento en una lista?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Dictionaries / Maps](https://www.khanacademy.org/computing/computer-science/algorithms/hash-tables/v/hash-tables-intro)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a word frequency counter using a dictionary.  
*Construir un contador de frecuencia de palabras usando un diccionario.*

1. Create `day_13.py`:
```python
def word_frequency(text: str):
    words = text.lower().split()
    freq = {}
    for word in words:
        freq[word] = freq.get(word, 0) + 1
    return freq

if __name__ == "__main__":
    sample = "apple banana apple orange banana apple"
    print(word_frequency(sample))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What are keys and values in a hash map? 2. What makes a data type a valid dictionary key in Python? 3. What happens if you look up a missing key without handling it? 4. What is hashing conceptually?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 13 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 13: [Inserta]`
</details>

---

## Day 14 / Día 14: File I/O and Persistence / E/S de Archivos y Persistencia

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain data persistence, reading/writing text files, and why RAM data is volatile while disk data persists. Ask one question.
Start by asking: "Why do we lose all variables in a running Python program when the terminal closes, and how do files solve this?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la persistencia de datos, lectura/escritura de archivos de texto y por qué la memoria RAM es volátil. Haz una pregunta.
Comienza preguntando: "¿Por qué perdemos todas las variables de un programa cuando se cierra la terminal y cómo resuelven esto los archivos?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy / General CS (~7 min)
* **Link:** [File Input/Output Concepts](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/data-security/v/data-storage-persistance)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a mini Contact Book that saves and loads entries from a text file.  
*Construir una mini agenda de contactos que guarda y carga entradas desde un archivo de texto.*

1. Create `day_14.py`:
```python
def save_contact(name, phone):
    with open("contacts.txt", "a") as f:
        f.write(f"{name},{phone}\n")

def load_contacts():
    try:
        with open("contacts.txt", "r") as f:
            for line in f:
                name, phone = line.strip().split(",")
                print(f"Contact: {name} - Phone: {phone}")
    except FileNotFoundError:
        print("No contacts file found yet.")

if __name__ == "__main__":
    save_contact("Alice", "555-0192")
    load_contacts()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between reading mode (`'r'`) and appending mode (`'a'`)? 2. Why is closing a file (or using a context manager like `with`) important? 3. What is CSV format? 4. What is volatile vs non-volatile storage?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 14 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 14: [Inserta]`
</details>

---

## Day 15 / Día 15: Mini-Project Day — CLI Quiz Application / Día de Mini-Proyecto: Aplicación de Cuestionario CLI

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a senior software mentor. Today I am designing a CLI quiz app that reads questions from a file, tracks user scores, and persists high scores. Help me architect this script structurally. Ask one question.
Start by asking: "What data structure would be best to store a collection of quiz questions, options, and correct answers?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como mentor de software. Hoy estoy diseñando una aplicación de cuestionario CLI que lee preguntas de un archivo, registra puntajes y los guarda. Ayúdame a diseñar la arquitectura. Haz una pregunta.
Comienza preguntando: "¿Qué estructura de datos sería mejor para almacenar una colección de preguntas de cuestionario, opciones y respuestas correctas?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Structuring Larger Programs](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/modular-software/v/organizing-programs)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a complete CLI Quiz app with file loading and score tracking.  
*Construir una aplicación completa de Cuestionario CLI con carga de archivos y seguimiento de puntuación.*

1. Create `quiz.txt`:
```text
What is 2+2?|4
What color is the sky?|blue
```
2. Create `day_15.py`:
```python
def run_quiz():
    score = 0
    total = 0
    with open("quiz.txt", "r") as f:
        for line in f:
            q, ans = line.strip().split("|")
            user_ans = input(f"{q} ")
            if user_ans.strip().lower() == ans.lower():
                print("Correct!")
                score += 1
            else:
                print(f"Incorrect. The answer was {ans}")
            total += 1
    print(f"Final Score: {score}/{total}")

if __name__ == "__main__":
    run_quiz()
```
3. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How did you handle spacing or casing issues in user input validation? 2. How are errors managed if the quiz file is missing? 3. How would you scale this to 100 questions? 4. What was the most challenging part of combining file I/O and loops?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 15 mini-project review: [Insert]`
* **ES:** `Califica mi revisión del mini-proyecto del Día 15: [Inserta]`
</details>

---

## Day 16 / Día 16: Introduction to Big-O Notation / Introducción a la Notación Big-O

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain Big-O notation, $O(1)$, $O(n)$, and $O(n^2)$ complexity simply. Why do we care about scalability rather than exact execution seconds? Ask one question.
Start by asking: "If doubling the input size quadruples the execution time, what Big-O complexity class does that suggest?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la notación Big-O, $O(1)$, $O(n)$ y $O(n^2)$ de manera sencilla. ¿Por qué nos importa la escalabilidad y no los segundos exactos? Haz una pregunta.
Comienza preguntando: "¿Si duplicar el tamaño de la entrada cuadruplica el tiempo de ejecución, qué clase de complejidad Big-O sugiere?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~8 min)
* **Link:** [Asymptotic Notation / Big-O](https://www.khanacademy.org/computing/computer-science/algorithms/asymptotic-notation/a/asymptotic-notation)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Empirically benchmark an $O(n)$ loop vs an $O(n^2)$ nested loop using Python's `time` module.  
*Medir empíricamente un bucle $O(n)$ frente a uno anidado $O(n^2)$ usando el módulo `time`.*

1. Create `day_16.py`:
```python
import time

def benchmark():
    n = 10000
    # O(n) loop
    start = time.time()
    total = 0
    for i in range(n):
        total += i
    print(f"O(n) time: {time.time() - start:.6f} seconds")

    # O(n^2) nested loop (reduced n to avoid long waits)
    n_sq = 1000
    start = time.time()
    for i in range(n_sq):
        for j in range(n_sq):
            total += i * j
    print(f"O(n^2) time: {time.time() - start:.6f} seconds")

if __name__ == "__main__":
    benchmark()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What does $O(1)$ constant time mean? 2. Why do we drop lower-order terms and coefficients in Big-O? 3. What is worst-case complexity? 4. Give an example of an $O(n^2)$ problem.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 16 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 16: [Inserta]`
</details>

---

## Day 17 / Día 17: Big-O ($O(\log n)$ & Space Complexity) / Big-O ($O(\log n)$ y Complejidad Espacial)

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain logarithmic complexity $O(\log n)$ using a phonebook / binary search tree analogy, and introduce space complexity (memory usage). Ask one question.
Start by asking: "If a problem cuts the search space in half with every step, what time complexity does it have?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la complejidad logarítmica $O(\log n)$ usando una analogía de guía telefónica e introduce la complejidad espacial (memoria). Haz una pregunta.
Comienza preguntando: "Si un problema reduce el espacio de búsqueda a la mitad en cada paso, ¿qué complejidad de tiempo tiene?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [Logarithmic Time Complexity](https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Implement an iterative binary search algorithm and analyze its time and space complexity.  
*Implementar un algoritmo de búsqueda binaria iterativa y analizar su complejidad de tiempo y espacio.*

1. Create `day_17.py`:
```python
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1
    
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

if __name__ == "__main__":
    sorted_list = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
    print("Found at index:", binary_search(sorted_list, 23))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. Why is binary search $O(\log n)$? 2. What is the difference between time complexity and space complexity? 3. What is the space complexity of iterative binary search? 4. Can binary search run on an unsorted array?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 17 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 17: [Inserta]`
</details>

---

## Day 18 / Día 18: Recursion Basics / Fundamentos de la Recursión

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain recursion: base case, recursive case, and how the call stack handles function frames. Use a mirror reflection or Russian nesting dolls analogy. Ask one question.
Start by asking: "What happens if a recursive function is written without a base case?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la recursión: caso base, caso recursivo y cómo el stack de llamadas maneja marcos de funciones. Usa una analogía de espejos. Haz una pregunta.
Comienza preguntando: "¿Qué sucede si una función recursiva se escribe sin un caso base?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [Recursive Functions](https://www.khanacademy.org/computing/computer-science/algorithms/recursive-functions/v/recursive-functions)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Write recursive functions for factorial calculation and sum computation.  
*Escribir funciones recursivas para cálculo de factoriales y sumas.*

1. Create `day_18.py`:
```python
def recursive_factorial(n: int) -> int:
    # Base case
    if n == 0 or n == 1:
        return 1
    # Recursive case
    return n * recursive_factorial(n - 1)

if __name__ == "__main__":
    print("Factorial of 5:", recursive_factorial(5))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is a base case and why is it mandatory? 2. What is a stack overflow error? 3. How does the call stack store active function frames? 4. Write the base case for a recursive Fibonacci function.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 18 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 18: [Inserta]`
</details>

---

## Day 19 / Día 19: Recursion — Divide & Conquer / Recursión — Dividir y Vencerás

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain the "Divide and Conquer" paradigm using merge sort or binary search as examples. Ask one question.
Start by asking: "What are the three core steps of any Divide and Conquer algorithm?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica el paradigma "Dividir y Vencerás" usando búsqueda binaria o merge sort. Haz una pregunta.
Comienza preguntando: "¿Cuáles son los tres pasos principales de cualquier algoritmo de Dividir y Vencerás?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~8 min)
* **Link:** [Divide and Conquer](https://www.khanacademy.org/computing/computer-science/algorithms/merge-sort/a/divide-and-conquer-algorithms)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Implement a recursive binary search algorithm.  
*Implementar un algoritmo de búsqueda binaria recursiva.*

1. Create `day_19.py`:
```python
def recursive_binary_search(arr, target, low, high):
    if low > high:
        return -1
    mid = (low + high) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] > target:
        return recursive_binary_search(arr, target, low, mid - 1)
    else:
        return recursive_binary_search(arr, target, mid + 1, high)

if __name__ == "__main__":
    arr = [1, 3, 5, 7, 9, 11]
    print("Index of 7:", recursive_binary_search(arr, 7, 0, len(arr)-1))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What makes Divide and Conquer efficient for large datasets? 2. How does recursive binary search differ from iterative binary search in space complexity? 3. What is the merge step in sorting? 4. Give another real-world problem suited for divide and conquer.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 19 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 19: [Inserta]`
</details>

---

## Day 20 / Día 20: Mini-Project Day — Fractal Generator / Día de Mini-Proyecto: Generador de Fractales

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a senior software mentor. Today I am wrapping up Unit 1 by building a recursive text-based pattern/fractal generator. Help me conceptualize how self-similarity works in code. Ask one question.
Start by asking: "How does a recursive drawing or text pattern repeat itself at smaller scales?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como mentor. Hoy estoy terminando la Unidad 1 construyendo un generador de patrones/fractales recursivos en texto. Ayúdame a conceptualizar la autosimilitud. Haz una pregunta.
Comienza preguntando: "¿Cómo se repite a sí mismo un patrón de dibujo o texto recursivo en escalas más pequeñas?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy / CS Visuals (~7 min)
* **Link:** [Fractals and Recursion](https://www.khanacademy.org/computing/computer-science/algorithms/recursive-functions/v/fractals)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a text-based recursive triangle or pyramid generator in Python.  
*Construir un generador de triángulos o pirámides recursivas en texto usando Python.*

1. Create `day_20.py`:
```python
def draw_triangle(n: int, current: int = 1):
    """Recursive pattern generator / Generador de patrones recursivos"""
    if current > n:
        return
    print("*" * current)
    draw_triangle(n, current + 1)
    # Print ascending back down to form a pattern symmetry if desired
    print("*" * current)

if __name__ == "__main__":
    print("--- Fractal Pattern Output ---")
    draw_triangle(4)
```
2. Run, test, verify via terminal output, and commit to GitHub.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How did recursion control the depth and shape of your pattern today? 2. What were the biggest hurdles you faced across Unit 1 concepts (Variables, Loops, Big-O, Recursion)? 3. How do base cases prevent infinite recursion in complex patterns? 4. Why are fractals a great demonstration of computer science principles?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Unit 1 final project review (Day 20): [Insert]`
* **ES:** `Califica mi revisión final del proyecto de la Unidad 1 (Día 20): [Inserta]`
</details>