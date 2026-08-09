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

