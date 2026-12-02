# Bitácora de uso de IA generativa (`ai_log.md`)

**Práctica:** Práctica 4 — Redes Neuronales Convolucionales (Fashion-MNIST)  
**Equipo:** Angeles Parra Argelia, Contreras Martínez Raúl, Reyna Mendoza Ian Gael  
**Grupo:** 6CV2  
**Herramienta utilizada:** Antigravity (Gemini)

---

## Registro de interacciones

### 1. Revisión de entregables faltantes en la práctica y el reporte
- **Fecha:** 29/11/2026
- **Herramienta:** Antigravity (Gemini)
- **Necesidad:** Verificar qué faltaba exactamente en `cnn_lab.py`, en la carpeta `outputs/` y en el borrador del reporte PDF frente a la rúbrica.
- **Prompt exacto:**
  > Revisa los archivos de la Práctica 4 dentro del directorio IA/P4 (`cnn_lab.py`, `outputs/`, `ai_log.md` y el borrador del reporte) y determina qué entregables y bloques de implementación faltan respecto a la rúbrica de evaluación.
- **Resumen de la respuesta:** Revisó los archivos de `IA/P4/` y señaló que faltaban dos bloques `TODO` (`augment_batch` y `confusion_matrix`), ejecutar la Parte 3 con al menos dos semillas, ejecutar la Parte 4 una sola vez en `test`, llenar `ai_log.md` y agregar resultados, gráficas y respuestas P3.1–P4.4 al reporte.
- **Qué se usó o descartó:** Se usó la lista de pendientes como guía de trabajo.
- **Cómo se verificó:** Se revisó `cnn_lab.py` directamente para confirmar que `augment_batch` y `confusion_matrix` aún tenían `raise NotImplementedError` y que `outputs/` solo tenía archivos de las Partes 1 y 2.

---

### 2. Aclaración sobre la Parte 3 y elección de la familia `bn`
- **Fecha:** 30/11/2026
- **Herramienta:** Antigravity (Gemini)
- **Necesidad:** Entender de forma sencilla qué cambia en cada familia del experimento controlado (`width`, `kernel`, `bn`, `dropout`, `augment`) para decidir cuál correr en CPU.
- **Prompt exacto:**
  > Explica el funcionamiento y las variantes de cada familia del experimento controlado (Parte 3) definidas en `ABLATIONS` dentro de `cnn_lab.py`, para seleccionar cuál ejecutar en CPU y validar con dos semillas distintas.
- **Resumen de la respuesta:** Explicó en lenguaje sencillo qué hace cada una de las 5 familias ya definidas en `ABLATIONS` dentro de `cnn_lab.py` y cuántas variantes entrena cada una. Se eligió la familia `bn` (sin vs. con `BatchNorm2d`, solo 2 variantes).
- **Qué se usó o descartó:** Se usó la explicación para seleccionar la familia `bn` y planear las dos corridas con semillas `42` y `84`. No se usó la IA para adivinar la variante ganadora: se entrenaron ambas configuraciones y se eligió `use_bn=True` por su mayor exactitud promedio en validación (`0.9073` vs. `0.9042`).
- **Cómo se verificó:** Se ejecutó `python cnn_lab.py --part ablation --ablation bn --epochs 4 --seed 42` y `--seed 84`, y se compararon las tablas y gráficas (`03_ablacion_bn.png` y JSONs) generadas por el script.

---

### 3. Simplificación de los bloques `augment_batch` y `confusion_matrix`
- **Fecha:** 30/11/2026
- **Herramienta:** Antigravity (Gemini)
- **Necesidad:** La primera propuesta de código para `augment_batch` y `confusion_matrix` usaba comprensiones de lista y condicionales `isinstance(...)` más rebuscados; se pidió una versión directa y fácil de leer y explicar línea por línea.
- **Prompt exacto:**
  > Refactoriza las funciones `augment_batch` y `confusion_matrix` en `cnn_lab.py` para usar una implementación secuencial más clara y legible (evitando expresiones compactas innecesarias), manteniendo exactamente las especificaciones de los bloques TODO y el cumplimiento de la rúbrica.
- **Resumen de la respuesta:** Reescribió `augment_batch` usando un ciclo sencillo sobre el lote con `F.pad`, `torch.randint`, `torch.stack` y `flip(-1)`, y dejó `confusion_matrix` en 5 líneas directas usando `np.zeros` y `np.add.at`. También resumió los puntos clave de las Partes 3 y 4 en un lenguaje más claro.
- **Qué se usó o descartó:** Se descartó la versión compacta anterior y se adoptó la versión simple porque cada línea corresponde directo a la pista del `TODO`.
- **Cómo se verificó:** Se corrió una prueba rápida comprobando que `SimpleCNN()(torch.randn(8,1,28,28)).shape == torch.Size([8, 10])`, `count_params(SimpleCNN()) == 105866`, `count_params(SimpleCNN(use_bn=True)) == 105914` (coincide con el cálculo a mano: −48 sesgos + 96 parámetros de `BatchNorm2d`), `augment_batch` conserva forma `(8, 1, 28, 28)` y `confusion_matrix` acumula correctamente sin ciclos sobre los ejemplos. También se ejecutó `--part interpret --epochs 5 --seed 42`, obteniendo `0.9027` en `test` y las 4 figuras.

**Justificación del apoyo en bloques TODO (≥ 150 palabras):**  
Para completar los dos bloques `TODO` faltantes (`augment_batch` y `confusion_matrix`) recurrimos a la IA principalmente para revisar la sintaxis exacta de PyTorch (`F.pad` con valor de fondo normalizado y `flip(-1)` sobre el eje horizontal) y de NumPy (`np.add.at` para acumular conteos sin ciclos `for`), en lugar de perder tiempo buscando errores de dimensiones entre tensores. Después de aplicarla, verificamos cada función de forma independiente comprobando las formas de entrada y salida, el conteo exacto de parámetros contra la tabla calculada a mano (`105,866` en la CNN base y `105,914` al activar `BatchNorm2d`), y finalmente ejecutando el flujo completo de las Partes 3 y 4 en CPU. Entendemos exactamente qué hace cada línea: `augment_batch` rellena el borde de la imagen, recorta una ventana de `28×28` desplazada al azar y voltea horizontalmente la mitad del lote; `confusion_matrix` inicializa una matriz de ceros de `10×10` y suma `1` en cada coordenada `(real, predicha)`.

---

### 4. Ajuste de formato y extensión del reporte (4–6 páginas)
- **Fecha:** 30/11/2026
- **Herramienta:** Antigravity (Gemini)
- **Necesidad:** Acomodar las tablas y las 6 gráficas nuevas dentro del documento `.docx` sin rebasar el límite de 4–6 páginas pedido en la práctica.
- **Prompt exacto:**
  > Ajusta el formato, los márgenes y la disposición de las tablas y figuras en el documento del reporte para cumplir con la extensión máxima requerida de 4 a 6 páginas en PDF sin omitir métricas, comandos ni respuestas a las preguntas guía.
- **Resumen de la respuesta:** Ajustó márgenes y acomodó las gráficas lado a lado para reducir el reporte a 5 páginas y exportarlo a PDF.
- **Qué se usó o descartó:** Se usó la estructura compacta en 5 páginas, pero primero se corrigieron dos fallos que cometió el script de la IA (ver reflexión).
- **Cómo se verificó:** Se abrió el `.docx` en Microsoft Word, se exportó a PDF y se revisaron visualmente las 5 páginas completas para confirmar que las tablas, gráficas y textos se vieran bien.

---

## Reflexión individual

En esta práctica la herramienta de IA fue útil sobre todo para destrabar dudas puntuales y ahorrar tiempo en tareas mecánicas. Un caso concreto donde sí ayudó bastante fue cuando no teníamos claro cómo elegir ni estructurar el experimento controlado de la Parte 3: nos explicó de forma directa qué probaba cada familia (`width`, `kernel`, `bn`, `dropout` y `augment`), cómo correr dos semillas distintas sin sobrescribir los archivos de `outputs/` y cómo organizar las mediciones de parámetros, exactitud, brecha `train − val` y segundos por época. También ayudó a comprender código como pistas de `augment_batch` y `confusion_matrix` para poder entender cada línea sin depender de soluciones rebuscadas.

Sin embargo, también vimos casos claros donde la herramienta se equivocó o pudo habernos hecho entregar algo mal si no verificábamos. Primero, al modificar el documento `.docx` mediante un script, la primera versión rompió los namespaces XML y Microsoft Word marcó error al abrir el archivo; y una vez corregido eso, al revisar visualmente el PDF notamos que las dos tablas tenían todas las filas duplicadas por un error de lógica en su función `make_table`. Si hubiéramos confiado a ciegas sin abrir el archivo y revisar página por página, habríamos entregado un reporte dañado o con tablas repetidas.

Lo más importante que aprendí ejecutando los experimentos reales —y que no habría aprendido solo leyendo respuestas de la IA— fue ver de primera mano cuánto influye la semilla aleatoria y el costo computacional real. En teoría parecía obvio que `BatchNorm` siempre ganaría claramente, pero al correr las dos semillas vimos que en la semilla `42` incluso quedó ligeramente abajo (`0.9016` vs. `0.9036`), mientras que en la `84` subió (`0.9130` vs. `0.9048`) y además tardó cerca de 28% más por época en CPU. También al revisar las imágenes mal clasificadas de la Parte 4 comprobé visualmente que varios fallos entre `Camisa`, `Camiseta`, `Suéter` y `Abrigo` vienen de la propia ambigüedad de imágenes de `28×28` en escala de grises, algo que solo se entiende mirando las figuras y la matriz de confusión.
