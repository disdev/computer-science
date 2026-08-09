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

