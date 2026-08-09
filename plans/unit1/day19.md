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

