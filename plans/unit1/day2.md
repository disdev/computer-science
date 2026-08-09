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

