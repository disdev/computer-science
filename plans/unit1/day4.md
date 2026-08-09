## Day 4 / Día 4: Combinational Circuits / Circuitos Combinacionales

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain combinational circuits like half-adders and full-adders. How do logic gates combine to do basic math? Ask one question at a time.
Start by asking: "If you add binary 1 + 1, what is the sum and what is the carry-out bit?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica los circuitos combinacionales como sumadores (adders). ¿Cómo se combinan las compuertas lógicas para hacer matemáticas básicas? Haz una pregunta a la vez.
Comienza preguntando: "Si sumas binario 1 + 1, ¿cuál es la suma y cuál es el bit de acarreo (carry)?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~8 min)
* **Link:** [Circuits and Bits](https://www.khanacademy.org/computing/ap-computer-science-principles/computers/circuits-and-bits/v/circuits-and-binary)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Implement a software simulation of a half-adder function in Python.  
*Implementar una simulación por software de una función de medio sumador en Python.*

1. Create `day_4.py`:
```python
def half_adder(a: int, b: int):
    """Returns (sum, carry) / Devuelve (suma, acarreo)"""
    s = a ^ b  # XOR for sum
    c = a & b  # AND for carry
    return s, c

if __name__ == "__main__":
    print("A=0, B=0 -> Sum, Carry:", half_adder(0, 0))
    print("A=1, B=1 -> Sum, Carry:", half_adder(1, 1))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between a half-adder and a full-adder? 2. Which logic gate computes the sum bit in a half-adder? 3. Which logic gate computes the carry bit? 4. Why are these circuits foundational to a CPU?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 4 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 4: [Inserta]`
</details>

---

