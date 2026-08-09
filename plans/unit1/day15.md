## Day 15 / Día 15: Mini-Project Day — CLI Quiz Application / Día de Mini-Proyecto: Aplicación de Cuestionario CLI

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Act as a senior software mentor. Today I am designing a CLI quiz app that reads questions from a file, tracks user scores, and persists high scores. Help me architect this script structurally. Ask one question.
Start by asking: "What data structure would be best to store a collection of quiz questions, options, and correct answers?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Actúa como mentor de software. Hoy estoy diseñando una aplicación de cuestionario CLI que lee preguntas de un archivo, registra puntajes y los guarda. Ayúdame a diseñar la arquitectura. Haz una pregunta.
Comienza preguntando: "¿Qué estructura de datos sería mejor para almacenar una colección de preguntas de cuestionario, opciones y respuestas correctas?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~6 min)
* **Link:** [Structuring Larger Programs](https://www.khanacademy.org/computing/ap-computer-science-principles/programming-101/modular-software/v/organizing-programs)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a complete CLI Quiz app with file loading and score tracking.  
*Construir una aplicación completa de Cuestionario CLI con carga de archivos y seguimiento de puntuación.*

1. Create `quiz.txt`:
```text
What is 2+2?|4
What color is the sky?|blue
```
2. Create `day_15.py`:
```python
def run_quiz():
    score = 0
    total = 0
    with open("quiz.txt", "r") as f:
        for line in f:
            q, ans = line.strip().split("|")
            user_ans = input(f"{q} ")
            if user_ans.strip().lower() == ans.lower():
                print("Correct!")
                score += 1
            else:
                print(f"Incorrect. The answer was {ans}")
            total += 1
    print(f"Final Score: {score}/{total}")

if __name__ == "__main__":
    run_quiz()
```
3. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How did you handle spacing or casing issues in user input validation? 2. How are errors managed if the quiz file is missing? 3. How would you scale this to 100 questions? 4. What was the most challenging part of combining file I/O and loops?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 15 mini-project review: [Insert]`
* **ES:** `Califica mi revisión del mini-proyecto del Día 15: [Inserta]`
</details>

---

