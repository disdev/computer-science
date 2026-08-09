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

