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

