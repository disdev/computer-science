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

