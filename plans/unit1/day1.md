Here is the fully revised **Day 1** plan with **all AI prompts provided in both English and Spanish**, ensuring a smooth bilingual learning experience.

---

# Day 1 / Día 1: Welcome to Computer Science & The Power of Abstraction / Bienvenidos a la Ciencia de la Computación y el Poder de la Abstracción

---

## 1. AI Socratic Discussion Prompt / Consola de Aprendizaje con IA

> **Student Task / Tarea del Estudiante:**  
> Copy and paste the prompt below into ChatGPT, Claude, or your preferred AI assistant. Choose the language version you prefer to start with, or let the AI guide you in both.
>
> *Copia y pega el mensaje a continuación en tu asistente de IA preferido.*

<details>
<summary><strong>English Prompt / Mensaje en Inglés</strong></summary>

```text
Act as an encouraging and expert Computer Science professor. Today is my very first day studying CS. 

Help me understand two core ideas:
1. What Computer Science actually is (and why it is much more than just writing code).
2. What "Abstraction" means in computer science, and why humans need abstraction to build complex systems.

Rules for our conversation:
- Explain these concepts simply using everyday analogies (like driving a car or using a smartphone).
- Ask me one guiding question at a time to test my understanding.
- Keep responses short (under 3 paragraphs) and pause for my response.
- Use both English and Spanish when summarizing key points.

Start by introducing yourself and asking me: "In your own words, what do you think a computer scientist actually does all day?"
```
</details>

<details>
<summary><strong>Spanish Prompt / Mensaje en Español</strong></summary>

```text
Actúa como un profesor de Ciencias de la Computación experto y entusiasta. Hoy es mi primer día estudiando computación. 

Ayúdame a entender dos ideas principales:
1. Qué es realmente la Ciencia de la Computación (y por qué es mucho más que solo escribir código).
2. Qué significa "Abstracción" en la informática y por qué los humanos necesitamos la abstracción para construir sistemas complejos.

Reglas para nuestra conversación:
- Explica estos conceptos de manera sencilla usando analogías cotidianas (como conducir un auto o usar un teléfono inteligente).
- Hazme una sola pregunta orientadora a la vez para comprobar si lo entendí.
- Mantén las respuestas breves (menos de 3 párrafos) y espera mi respuesta.
- Utiliza tanto inglés como español al resumir los puntos clave.

¡Comienza presentándote y haciéndome esta pregunta: "En tus propias palabras, ¿qué crees que hace un científico informático todo el día?"!
```
</details>

---

## 2. Daily Video / Video del Día

* **Source / Fuente:** Khan Academy
* **Topic / Tema:** *Welcome to AP Computer Science Principles (Intro to CS)* / *Bienvenidos a los Principios de Ciencias de la Computación*
* **Duration / Duración:** ~5-7 minutes / ~5-7 minutos
* **Link:** [Khan Academy - Welcome to AP CSP](https://www.khanacademy.org/computing/ap-computer-science-principles/all-about-ap-csp/welcome-ap-csp/v/welcome-to-ap-csp)

> **Instructions / Instrucciones:**  
> Watch this short introductory video to set the stage for how computational thinking shapes the modern world.  
> *Mira este video introductorio corto para comprender cómo el pensamiento computacional da forma al mundo moderno.*

---

## 3. Hands-On Activity (GitHub Codespaces) / Actividad Práctica

**Goal / Objetivo:** Spin up your first cloud development environment using GitHub Codespaces, run a Python script that demonstrates **abstraction**, and save your work.  
*Iniciar tu primer entorno de desarrollo en la nube usando GitHub Codespaces, ejecutar un script de Python que demuestra **abstracción** y guardar tu trabajo.*

### Step-by-Step Instructions / Instrucciones Paso a Paso:

1. **Launch GitHub Codespaces / Iniciar GitHub Codespaces:**
   * Open your course GitHub repository.
   * Click **Code** $\rightarrow$ **Codespaces** $\rightarrow$ **Create codespace on main**. (Wait a few seconds for your cloud container to spin up).

2. **Create Your Script / Crear tu Script:**
   * Click the **New File** icon in the file explorer sidebar.
   * Name the file `day_1.py`.
   * Copy and paste the following Python code into `day_1.py`:

```python
# Day 1: Abstraction in Python / Día 1: Abstracción en Python

def calculate_total_cost(item_price: float, tax_rate: float) -> float:
    """
    ABSTRACTION LAYER / CAPA DE ABSTRACCIÓN:
    The user of this function doesn't need to know the exact internal math 
    formula; they just pass the price and tax, and get the final total.
    
    El usuario de esta función no necesita saber la fórmula matemática interna 
    exacta; solo pasa el precio y el impuesto, y obtiene el total final.
    """
    tax_amount = item_price * tax_rate
    return item_price + tax_amount

def main():
    print("--- Welcome to Day 1! / ¡Bienvenidos al Día 1! ---")
    
    # We call our abstraction function / Llamamos a nuestra función de abstracción
    price = 50.0
    tax = 0.08
    total = calculate_total_cost(price, tax)
    
    print(f"Item Price / Precio del artículo: ${price}")
    print(f"Total with Tax (handled by abstraction) / Total con impuesto: ${total}")

if __name__ == "__main__":
    main()
```

3. **Run the Code / Ejecutar el Código:**
   * Open the built-in terminal at the bottom of Codespaces.
   * Type the following command and press Enter:
     ```bash
     python day_1.py
     ```

4. **Save Your Work / Guardar tu Trabajo:**
   * Use the **Source Control** tab on the left panel (the branching icon) to stage (`+`) your changes, type a commit message like `feat: complete day 1 abstraction script`, and click **Commit** / **Sync Changes**.

---

## 4. AI-Guided Quiz & Review / Cuestionario y Revisión Guiada por IA

> **Instructions / Instrucciones:** Read the 4 questions below, write down your answers in a notebook or text file, and then copy the review prompt into your AI assistant to get graded and discuss any gaps in your understanding.
>
> *Lee las 4 preguntas a continuación, escribe tus respuestas y luego copia el mensaje de revisión en tu asistente de IA para ser calificado.*

### Quiz Questions / Preguntas del Cuestionario:
1. In your own words, what is the primary goal of Computer Science beyond just writing syntax? / *En tus propias palabras, ¿cuál es el objetivo principal de la informática más allá de escribir sintaxis?*
2. What is "abstraction," and why is it essential for humans to build large software systems? / *¿Qué es la "abstracción" y por qué es esencial para que los humanos construyan grandes sistemas de software?*
3. In today's Python code (`day_1.py`), what specific part of the code acted as an abstraction layer? / *En el código de Python de hoy (`day_1.py`), ¿qué parte específica actuó como capa de abstracción?*
4. Why is using a cloud environment like GitHub Codespaces helpful for learning software development? / *¿Por qué es útil utilizar un entorno en la nube como GitHub Codespaces para aprender desarrollo de software?*

---

> **AI Review Prompt / Mensaje para Revisar con la IA:**  
> *Copy and paste this text into your AI assistant along with your answers.*  
> *Copia y pega este texto en tu asistente de IA junto con tus respuestas.*

<details>
<summary><strong>English Review Prompt / Mensaje de Revisión en Inglés</strong></summary>

```text
Act as my computer science tutor. I just completed Day 1. Here are my answers to today's quiz. 

Please evaluate each answer as Correct, Partially Correct, or Incorrect. Explain any misconceptions clearly in both English and Spanish. Do not just give me the answers—ask follow-up questions to guide me if I make a mistake.

My Answers:
1. [Insert your answer to Q1 here]
2. [Insert your answer to Q2 here]
3. [Insert your answer to Q3 here]
4. [Insert your answer to Q4 here]
```
</details>

<details>
<summary><strong>Spanish Review Prompt / Mensaje de Revisión en Español</strong></summary>

```text
Actúa como mi tutor de ciencias de la computación. Acabo de terminar el Día 1. Aquí están mis respuestas al cuestionario de hoy. 

Por favor, evalúa cada respuesta como Correcta, Parcialmente Correcta o Incorrecta. Explica cualquier malentendido claramente tanto en inglés como en español. No me des simplemente las respuestas; hazme preguntas de seguimiento para guiarme si cometo un error.

Mis Respuestas:
1. [Inserta tu respuesta a la P1 aquí]
2. [Inserta tu respuesta a la P2 aquí]
3. [Inserta tu respuesta a la P3 aquí]
4. [Inserta tu respuesta a la P4 aquí]
```
</details>