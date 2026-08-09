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

