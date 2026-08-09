## Day 9 / Día 9: Strings and Text Processing / Cadenas y Procesamiento de Texto

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain string manipulation, indexing, slicing, and ASCII/Unicode encoding. How do computers represent text as numbers? Ask one question.
Start by asking: "How does a computer know that the number 65 represents the letter 'A'?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica la manipulación de cadenas, indexación, slicing y la codificación ASCII/Unicode. ¿Cómo representan las computadoras el texto como números? Haz una pregunta.
Comienza preguntando: "¿Cómo sabe una computadora que el número 65 representa la letra 'A'?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~5 min)
* **Link:** [Strings and Text Data](https://www.khanacademy.org/computing/ap-computer-science-principles/the-internet/ids-conceptual-challenges/v/text-representation)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a Caesar Cipher encoder/decoder in Python.  
*Construir un codificador/decodificador de Cifrado César en Python.*

1. Create `day_9.py`:
```python
def caesar_cipher(text: str, shift: int) -> str:
    result = ""
    for char in text:
        if char.isalpha():
            ascii_offset = ord('A') if char.isupper() else ord('a')
            shifted = (ord(char) - ascii_offset + shift) % 26 + ascii_offset
            result += chr(shifted)
        else:
            result += char
    return result

if __name__ == "__main__":
    msg = "Hello CS"
    encrypted = caesar_cipher(msg, 3)
    print("Encrypted:", encrypted)
    print("Decrypted:", caesar_cipher(encrypted, -3))
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. What is an index offset in string arrays? 2. What is the difference between ASCII and Unicode? 3. What does string immutability mean in Python? 4. How does the Caesar cipher shift characters?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 9 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 9: [Inserta]`
</details>

---

