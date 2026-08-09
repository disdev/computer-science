## Day 20 / Día 20: Mini-Project Day — Fractal Generator / Día de Mini-Proyecto: Generador de Fractales

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a senior software mentor. Today I am wrapping up Unit 1 by building a recursive text-based pattern/fractal generator. Help me conceptualize how self-similarity works in code. Ask one question.
Start by asking: "How does a recursive drawing or text pattern repeat itself at smaller scales?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como mentor. Hoy estoy terminando la Unidad 1 construyendo un generador de patrones/fractales recursivos en texto. Ayúdame a conceptualizar la autosimilitud. Haz una pregunta.
Comienza preguntando: "¿Cómo se repite a sí mismo un patrón de dibujo o texto recursivo en escalas más pequeñas?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy / CS Visuals (~7 min)
* **Link:** [Fractals and Recursion](https://www.khanacademy.org/computing/computer-science/algorithms/recursive-functions/v/fractals)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a text-based recursive triangle or pyramid generator in Python.  
*Construir un generador de triángulos o pirámides recursivas en texto usando Python.*

1. Create `day_20.py`:
```python
def draw_triangle(n: int, current: int = 1):
    """Recursive pattern generator / Generador de patrones recursivos"""
    if current > n:
        return
    print("*" * current)
    draw_triangle(n, current + 1)
    # Print ascending back down to form a pattern symmetry if desired
    print("*" * current)

if __name__ == "__main__":
    print("--- Fractal Pattern Output ---")
    draw_triangle(4)
```
2. Run, test, verify via terminal output, and commit to GitHub.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How did recursion control the depth and shape of your pattern today? 2. What were the biggest hurdles you faced across Unit 1 concepts (Variables, Loops, Big-O, Recursion)? 3. How do base cases prevent infinite recursion in complex patterns? 4. Why are fractals a great demonstration of computer science principles?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Unit 1 final project review (Day 20): [Insert]`
* **ES:** `Califica mi revisión final del proyecto de la Unidad 1 (Día 20): [Inserta]`
</details>
