## Day 12 / Día 12: 2D Arrays and Matrices / Arreglos Bidimensionales y Matrices

### 1. AI Socratic Discussion / Discusión Socrática con IA
<details>
<summary><strong>English Prompt</strong></summary>

```text
Explain 2D arrays (matrices), grids, rows, and columns. Give an example like a spreadsheet or chess board. Ask one question.
Start by asking: "How do you navigate to row `r` and column `c` in a 2D grid representation?"
```
</details>
<details>
<summary><strong>Spanish Prompt</strong></summary>

```text
Explica arreglos 2D (matrices), cuadrículas, filas y columnas. Da un ejemplo como una hoja de cálculo. Haz una pregunta.
Comienza preguntando: "¿Cómo navegas a la fila `r` y columna `c` en una representación de cuadrícula 2D?"
```
</details>

### 2. Daily Video / Video del Día
* **Source:** Khan Academy (~7 min)
* **Link:** [2D Lists/Arrays](https://www.khanacademy.org/computing/ap-computer-science-principles/lists-ap-csp/arrays-vs-lists/v/2d-arrays)

### 3. Hands-On Activity / Actividad Práctica
**Goal:** Build a Tic-Tac-Toe board initializer and printer using a 2D list.  
*Construir un inicializador e impresor de tablero de Gato (Tic-Tac-Toe) usando una lista 2D.*

1. Create `day_12.py`:
```python
def create_board():
    return [["-" for _ in range(3)] for _ in range(3)]

def print_board(board):
    for row in board:
        print(" ".join(row))

if __name__ == "__main__":
    my_board = create_board()
    my_board[1][1] = "X"
    print_board(my_board)
```
2. Run and commit.

### 4. Quiz & Review / Cuestionario y Revisión
* **Questions:** 1. How many total elements are in a $3 \times 3$ matrix? 2. What is nested iteration used for in 2D arrays? 3. How do you access the bottom-right corner of a matrix? 4. What is a sparse matrix?
<details>
<summary><strong>AI Review Prompts</strong></summary>

* **EN:** `Grade my Day 12 quiz: [Insert]`
* **ES:** `Califica mi cuestionario del Día 12: [Inserta]`
</details>

---

