# Volume

This project is a C program that applies a volume adjustment to an audio file in **WAV format**.  
It reads an input `.wav` file, multiplies each audio sample by a scaling factor, and writes the result to a new `.wav` file.

---

## 📌 How it works

- The program takes **three command-line arguments**:
  1. The name of the input `.wav` file  
  2. The name of the output `.wav` file  
  3. A floating-point **scaling factor** (e.g., `0.5` to reduce volume, `2.0` to double it)

- It preserves the **header** of the WAV file unchanged.  
- Each audio sample in the file is multiplied by the given factor.  
- The modified samples are written into the output file.  

---

## 🛠️ Compilation

Use `gcc` to compile:

```bash
gcc -o volume volume.c
