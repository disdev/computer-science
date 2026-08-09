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

