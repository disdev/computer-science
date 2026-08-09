## Day 14 / Día 14: File I/O and Persistence / E/S de Archivos y Persistencia

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain data persistence, reading/writing text files, and why RAM data is volatile while disk data persists. Ask one question.
Start by asking: "Why do we lose all variables in a running Python program when the terminal closes, and how do files solve this?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la persistencia de datos, lectura/escritura de archivos de texto y por qué la memoria RAM es volátil. Haz una pregunta.
Comienza preguntando: "¿Por qué perdemos todas las variables de un programa cuando se cierra la terminal y cómo resuelven esto los archivos?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy / General CS (~7 min)
* **Link:** [File Input/Output Concepts](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/data-security/v/data-storage-persistance)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a mini Contact Book that saves and loads entries from a text file.  
*Construir una mini agenda de contactos que guarda y carga entradas desde un archivo de texto.*

1. Create `day_14.py`:
```python
def save_contact(name, phone):
    with open("contacts.txt", "a") as f:
        f.write(f"{name},{phone}\n")

def load_contacts():
    try:
        with open("contacts.txt", "r") as f:
            for line in f:
                name, phone = line.strip().split(",")
                print(f"Contact: {name} - Phone: {phone}")
    except FileNotFoundError:
        print("No contacts file found yet.")

if __name__ == "__main__":
    save_contact("Alice", "555-0192")
    load_contacts()
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is the difference between reading mode (`'r'`) and appending mode (`'a'`)? 2. Why is closing a file (or using a context manager like `with`) important? 3. What is CSV format? 4. What is volatile vs non-volatile storage?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 14 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 14: [Inserta]`
</details>

---

