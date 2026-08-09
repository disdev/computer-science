## Day 7 / Día 7: Control Flow — Conditionals & Loops / Control de Flujo — Condicionales y Ciclos

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain control flow (if/else statements, while loops, for loops). How do they alter the linear path of execution? Ask one question.
Start by asking: "When would you choose a 'while' loop over a 'for' loop in a program?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica el control de flujo (sentencias if/else, ciclos while y for). ¿Cómo alteran la ruta lineal de ejecución? Haz una pregunta.
Comienza preguntando: "¿Cuándo elegirías un ciclo 'while' en lugar de un ciclo 'for' en un programa?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Conditionals and Loops](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/conditional-logic/v/conditionals)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a number guessing game using loops and conditionals.  
*Construir un juego de adivinanzas de números usando ciclos y condicionales.*

1. Create `day_7.py`:
```python
import random

def guessing_game():
    target = random.randint(1, 10)
    guess = 0
    print("Guess a number between 1 and 10!")
    
    while guess != target:
        guess = int(input("Your guess: "))
        if guess < target:
            print("Too low! / Muy bajo!")
        elif guess > target:
            print("Too high! / Muy alto!")
        else:
            print("You got it! / ¡Lo lograste!")

if __name__ == "__main__":
    guessing_game()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What causes an infinite loop? 2. What is the syntax difference between `if`, `elif`, and `else`? 3. How does a `for` loop iterate over a sequence? 4. Write out the logic flow for a simple password checker.
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 7 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 7: [Inserta]`
</details>

---

