## Day 6 / Día 6: Variables, Types, and Expressions / Variables, Tipos y Expresiones

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain programming variables, data types (integers, floats, strings, booleans), and basic expressions. Use storage box analogies. Ask one question.
Start by asking: "Why do programming languages require us to specify or know the data type of a variable?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica las variables, los tipos de datos y las expresiones básicas en programación. Usa analogías de cajas de almacenamiento. Haz una pregunta.
Comienza preguntando: "¿Por qué los lenguajes de programación exigen especificar o conocer el tipo de datos de una variable?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Variables](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/vars-and-expression/v/variables)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a robust unit conversion tool in Python utilizing various data types.  
*Construir una herramienta de conversión de unidades robusta usando varios tipos de datos.*

1. Create `day_6.py`:
```python
def celsius_to_fahrenheit(c: float) -> float:
    return (c * 9/5) + 32

if __name__ == "__main__":
    c_input = float(input("Enter temperature in Celsius: "))
    f_output = celsius_to_fahrenheit(c_input)
    print(f"{c_input}°C is equal to {f_output}°F")
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between an integer and a float? 2. What happens if you add a string `"5"` and an integer `5` in Python? 3. What is an expression? 4. What is static vs dynamic typing?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 6 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 6: [Inserta]`
</details>

---

