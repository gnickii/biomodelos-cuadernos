# Cuadernos de Modelos biomatemáticos

Material didáctico abierto para las asignaturas **Modelos biomatemáticos I** y **Modelos biomatemáticos II** de la Licenciatura en Biología (Facultad de Ciencias, UNAM, plan 2025).

Está pensado para estudiantes de biología **sin experiencia previa en programación**: cada cuaderno parte de una pregunta biológica, se ejecuta de principio a fin, explica lo que hace cada paso y termina con ejercicios.

## ¿Por dónde empiezo?

1. Lee la [guía de primer día](guia/primer-dia.md) (5 minutos).
2. Abre un cuaderno con el botón **Open in Colab** que aparece al inicio de cada uno. No necesitas instalar nada: solo una cuenta de Google.

## Contenido

| Asignatura | Temas | Estado |
|---|---|---|
| [**Modelos biomatemáticos I**](modelos-I/) (clave 1242) | 1. La modelación matemática · 2. Proporciones, concentraciones y soluciones · 3. Genética y herencia: probabilidad | Listos |
| | 4. Alometría · 5. Sistemas dinámicos discretos | Borrador por revisar |
| | 6. Modelos matriciales | Por desarrollar |
| [**Modelos biomatemáticos II**](modelos-II/) (clave 1342) | 1 a 4 | Por desarrollar |
| | 5. Competencia entre especies (Lotka-Volterra) | Borrador por revisar |

## Estructura del repositorio

```
modelos-I/
  tema-01-modelacion/              cuadernos del tema
  tema-02-proporciones/
  tema-03-probabilidad-genetica/
  soluciones/                      soluciones de los ejercicios (por tema)
modelos-II/
guia/                              guía de primer día
```

## Uso en la computadora (opcional)

```bash
conda env create -f environment.yml
conda activate biomodelos
jupyter lab
```

o, sin conda: `pip install -r requirements.txt` y `jupyter lab`.

## Notas

- Los datos de los cuadernos son **simulados** salvo que se indique lo contrario (los datos históricos de Mendel y los valores de referencia de salinidad y CO₂ se señalan en el propio cuaderno).
- Autora: Nicole A. González Rangel (Instituto de Fisiología Celular, UNAM), 2026.
- Los borradores se elaboraron con apoyo de un asistente de inteligencia artificial (Claude, Anthropic) y fueron revisados y ajustados por la autora.
- Licencias: **código** bajo [MIT](LICENSE); **texto, ejercicios y figuras** bajo [CC BY 4.0](LICENSE-CONTENIDO.md). Puedes reutilizar el material dando crédito a la autora.
