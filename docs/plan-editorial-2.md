# Segunda revisión editorial: plan de cambios

Revisión completa del libro (16 capítulos, 5 apéndices, portada y preliminares)
sobre el PDF de 333 páginas generado desde `589a824`, además de las fuentes.
La primera revisión (`informe-editorial-dsp.md`) ya está aplicada; este plan
recoge lo que queda para que el libro sea publicable.

**Criterio.** Riguroso y a la vez legible para quien ve DSP por primera vez y
no ha estudiado variable compleja. Se conserva el estilo actual: motivación,
experimento ejecutable, enunciado formal, demostración cuando las herramientas
bastan, resumen y ejercicios.

**Prioridades.** A: error o defecto que impide publicar. B: laguna de
contenido. C: claridad, ejemplos y acabado.

## A. Errores y defectos

### A1. Matemáticas y afirmaciones técnicas

| Dónde | Problema | Cambio |
|---|---|---|
| cap. 5, FFT | «un millón de veces menos» para N = 48 000: el cociente real es unas 6 000 veces; radix-2 exige potencia de 2 | corregir cifra y decir qué N se usa |
| cap. 3, DCT | «demostración por cálculo salvo redondeo»: una comprobación numérica no demuestra | decir que es una comprobación y remitir al ejercicio 5 |
| cap. 3, autocorrelación | se define en ℓ² y se aplica a señales periódicas | definir la autocorrelación periódica |
| cap. 3, retardo | la estimación por el máximo requiere ganancia a > 0; el *Try it* usa 0,2 y la figura 0,4 | declarar la hipótesis y unificar |
| cap. 3, detector de notas | la combinación coseno/seno solo es aproximadamente invariante a la fase | decirlo |
| cap. 4, Euler | redacción confusa de la demostración (2); el límite (1 + jθ/N)^N no se demuestra | reescribir y señalar que es observación numérica |
| cap. 7 | los experimentos miden «tras el transitorio», pero el teorema supone entrada desde −∞ | nueva proposición de régimen permanente (B3) |
| cap. 10, Wiener | enunciado mal redactado («se minimiza el espectro del criterio») y ejercicio 6 repite la proposición | reescribir enunciado y cambiar ejercicio |
| cap. 12 | «Partes II y III y @sec-noise» (el cap. 10 está en la Parte III) | corregir |
| cap. 15, resumen | «alcanza la cota de Cramér–Rao», contradice el texto | «queda en el orden de la cota» |
| cap. 15, peaking EQ | remite a las condiciones de Jury del cap. 8, que no existen | añadirlas al cap. 8 (B5) |

### A2. Maquetación (PDF)

1. Las salidas de las celdas no se parten: `tcolorbox` carga `verbatim` y anula
   el ajuste. Hasta 208 pt fuera de página (caps. 15, 16 y apéndices).
2. Listas numeradas fantasma por líneas que empiezan con `@ref.` dentro de un
   elemento de lista (caps. 1, 3 y 13).
3. Números de página de tres cifras desbordan la columna del índice (mayoría de
   los 166 avisos `Overfull`).
4. Fórmulas en línea demasiado largas: caps. 6, 7 (dos), 8 (título de la
   definición 8.1 y demostración) y apéndice C.
5. Líneas de código de hasta 219 columnas que se parten de cualquier manera
   (caps. 16, 15, apéndice C, caps. 14 y 10 sobre todo).
6. Diagrama de la figura 16.1 con texto de 6,4 pt, ilegible en papel; rótulo del
   diagrama de la figura 1.4 muy pequeño.

## B. Lagunas de contenido

| | Tema | Dónde | Por qué falta |
|---|---|---|---|
| B1 | Tabla de símbolos y convenciones | prefacio / apéndice B | Δ significa cuatro cosas; β, tres |
| B2 | Retardo de grupo y de fase | cap. 7 | se usan en 8, 9, 14 y 15 sin definición |
| B3 | Respuesta transitoria y permanente | cap. 7 | justifica cada medida «tras el arranque» |
| B4 | Sistemas paso-todo y fase mínima | cap. 8 | el cap. 15 depende de paso-todo |
| B5 | Estabilidad de segundo orden (Jury) | cap. 8 | referencia rota desde el cap. 15 |
| B6 | Prototipo Butterworth y transformada bilineal | cap. 9 | el diseño IIR solo remite a otro libro |
| B7 | Fase lineal antisimétrica (cuatro tipos) | cap. 9 | el diferenciador del cap. 11 es antisimétrico |
| B8 | Señal analítica y transformador de Hilbert | cap. 11 | el cap. 16 la usa sin definirla |

Cada adición lleva definición, resultado con hipótesis, demostración (o
remisión exacta) y experimento ejecutable.

## C. Claridad, ejemplos y acabado

- **cap. 1.** Quitar números escritos a mano («equation (1.1)», «Definition
  1.1») de los comentarios de código (también cap. 12); explicar la SNR como
  cociente de potencias antes de usar la esperanza; añadir el filtro de
  reconstrucción a la cadena DSP; aligerar el resumen.
- **cap. 2.** Avisar de que Δ es aquí la primera diferencia.
- **cap. 6.** Sacar la fórmula de inversión a una ecuación aparte.
- **cap. 8 y 9.** Ejemplos nuevos ligados a B4–B7.
- **cap. 14.** Distinguir la ganancia β del PLL del factor de caída β.
- **cap. 16.** Uniformar la tabla del proyecto; acortar las impresiones; marcar
  las medidas de Sídney como ejecuciones del autor (la compilación no las
  reproduce).
- **Ejercicios.** Las secciones nuevas llevan ejercicios; se sustituyen el que
  repetía la proposición de Wiener y el de fase mínima, que ahora demuestra el
  texto.

## Fuera de este plan

- Reorganizar la estructura en partes o capítulos: funciona.
- Demostrar el teorema de Wiener–Khinchin en más generalidad o desarrollar
  variable compleja: contradice el alcance fijado.
- Registrar un ISBN, maquetación de imprenta a sangre y revisión de estilo por
  un corrector nativo: son tareas editoriales que no se resuelven en el código.

## Verificación

1. PDF y HTML generados sin red, sin avisos ni referencias sin resolver.
2. Sin `Overfull \hbox` en `index.log`.
3. Todas las celdas ejecutan; las aserciones sobre azar valen para cualquier
   semilla.
4. Inspección visual de las páginas modificadas.
