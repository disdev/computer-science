## Day 3 / Día 3: Boolean Logic & Truth Tables / Lógica Booleana y Tablas de Verdad

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a computer science professor. Teach me Boolean Logic (AND, OR, NOT) and how truth tables work. Use real-world analogies like electrical switches or security rules. Ask one guiding question at a time.
Start by asking: "If a security system requires BOTH a keycard AND a PIN code to open a door, which logical gate does that represent?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como profesor de informática. Enséñame Lógica Booleana (AND, OR, NOT) y las tablas de verdad. Usa analogías del mundo real. Haz una pregunta a la vez.
Comienza preguntando: "Si un sistema de seguridad requiere AMBOS una tarjeta y un PIN para abrir una puerta, ¿qué compuerta lógica representa?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Boolean Logic](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/ids-conceptual-challenges/v/boolean-logic)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Write a script that prints truth tables for AND, OR, and NOT.  
*Escribir un script que imprima tablas de verdad para AND, OR y NOT.*

1. Create `day_3.py`:
```python
def truth_table_and():
    print("--- AND Table ---")
    for a in [True, False]:
        for b in [True, False]:
            print(f"{a} AND {b} = {a and b}")

if __name__ == "__main__":
    truth_table_and()
```
2. Run: `python day_3.py` and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What does `True OR False` evaluate to? 2. When does an AND gate return True? 3. What does the NOT operator do? 4. Give a real-life example of an XOR (exclusive OR) condition.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Act as my tutor. Grade my Day 3 quiz answers: [Insert]`
* **ES:** `Actúa como mi tutor. Califica mis respuestas del Día 3: [Inserta]`
</details>

---

