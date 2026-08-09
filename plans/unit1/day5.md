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

