# Guía de primer día

No necesitas saber programar para usar estos cuadernos. Esta guía te dice cómo abrirlos, qué hacer si algo falla y los pocos trucos de Python que vas a ver.

## 1. ¿Qué es un cuaderno?

Un cuaderno (*notebook*, archivo `.ipynb`) mezcla **texto** y **celdas de código** que se pueden ejecutar una por una. Al ejecutar una celda de código, el resultado (números, tablas, gráficas) aparece justo debajo. Lees, ejecutas, observas y contestas las preguntas.

## 2. Opción recomendada: Google Colab (sin instalar nada)

1. Abre el cuaderno en GitHub y haz clic en el botón **Open in Colab** del inicio.
2. Inicia sesión con tu cuenta de Google.
3. **Antes de editar nada:** *Archivo → Guardar una copia en Drive*. Los cambios que hagas en el cuaderno original no se guardan; los de tu copia, sí.
4. Ejecuta cada celda con `Shift + Enter` (o con el botón ▶ a la izquierda de la celda), **en orden, de arriba hacia abajo**.

## 3. Opción en tu computadora

1. Instala [Miniconda](https://docs.conda.io/en/latest/miniconda.html).
2. En una terminal, dentro de la carpeta del repositorio:
   ```bash
   conda env create -f environment.yml
   conda activate biomodelos
   jupyter lab
   ```

## 4. Si algo falla

| Lo que ves | Qué pasó | Qué hacer |
|---|---|---|
| `NameError: name 'xxx' is not defined` | No ejecutaste una celda anterior | Ejecuta todo desde la primera celda (en Colab: *Entorno de ejecución → Ejecutar todo*) |
| Los resultados no coinciden con el texto | Ejecutaste celdas en desorden | Igual: ejecutar todo en orden |
| `SyntaxError` | Algo quedó mal escrito al editar | Compara con el original; busca paréntesis, comillas o dos puntos que falten |
| Colab dice que la sesión caducó | Pasó mucho tiempo sin usarse | Vuelve a ejecutar todo |

**Leer un error.** Python muestra muchas líneas, pero la información útil está en **la última**: dice el tipo de error y qué esperaba.

## 5. Mini-guía de Python (lo que verás en los cuadernos)

```python
# Esto es un comentario: Python lo ignora. Sirven para explicar el código.

x = 5                      # guardar un valor con un nombre
y = 2 ** 3                 # potencia: 2 elevado a 3 = 8
z = 10 / 4                 # división: 2.5

import numpy as np         # librería para cálculo con arreglos
t = np.arange(0, 10)       # [0, 1, 2, ..., 9]
cuadrados = t ** 2         # opera sobre todos los elementos a la vez
np.mean(cuadrados)         # promedio

def doble(x):              # definir una función
    return 2 * x

print(f"El doble de {x} es {doble(x)}")   # imprimir texto con valores adentro

for n in range(3):         # repetir: n toma los valores 0, 1, 2
    print(n)

import matplotlib.pyplot as plt
plt.plot(t, cuadrados)     # graficar y contra x
plt.xlabel("t"); plt.ylabel("t al cuadrado")
plt.show()
```

**Regla de oro:** no se aprende a programar leyendo. Cambia un número, vuelve a ejecutar y observa qué cambió. Equivocarte no rompe nada: siempre puedes volver a ejecutar todo desde el inicio.
