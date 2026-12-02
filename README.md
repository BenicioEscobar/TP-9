## Cálculo Numérico Aplicado a la Loopera 4/4 (TP N.º 9)

### Problema a resolver

En la versión base del mini piano, la loopera repetía la lista enlazada (`struct Nodo`) con la duración exacta hasta soltar la última tecla, sin referencia de compás 4/4 ni aviso para empezar a tocar. Además, al marcar un tempo manualmente (*Tap Tempo*), el error humano (*jitter*) distorsiona un promedio simple de intervalos porque cancela las pulsaciones intermedias ($\frac{t_3 - t_0}{3}$) y depende solo del primer y último golpe, generando loops fuera de tiempo.

---

### Método seleccionado y fundamento teórico

Se aplicó **Regresión Lineal por Mínimos Cuadrados** sobre $n = 4$ pulsaciones registradas con `millis()`, normalizadas respecto del primer golpe ($x_i = i$, $y_i = t_i - t_0$). Ajustando la recta $\hat{y}(x) = m \cdot x + b$ que minimiza el error cuadrático, se obtiene la duración óptima de una negra ($m$):

$$m = \frac{n \sum x_i y_i - (\sum x_i)(\sum y_i)}{n \sum x_i^2 - (\sum x_i)^2}, \qquad b = \frac{\sum y_i - m \sum x_i}{n}$$

Con $m$ se calculan $\text{BPM} = \frac{60000}{m}$, el compás 4/4 ($T_{\text{compás}} = 4m$) y las métricas de validación **RMSE** y **$R^2$**. Al activar el loop sobre una grabación de duración $T_{\text{total}}$, se agrega un silencio final de relleno $T_{\text{ajuste}} = T_{\text{compás}} - (T_{\text{total}} \bmod T_{\text{compás}})$ para cerrar un múltiplo exacto de 4/4.

---

### Implementación preliminar en C++

Se validó el algoritmo en un programa independiente en C++ usando un caso de prueba cercano a 120 BPM con variación humana (`{0, 515, 990, 1520}` ms):
* **Promedio simple:** `506.67 ms/pulso` (arrastra el atraso del último golpe).
* **Mínimos Cuadrados:** $m = 503.50\text{ ms/pulso}$ (`119.17 BPM`), compás 4/4 de `2014 ms`, $\text{RMSE} = 11.26\text{ ms}$ y $R^2 = 0.9996$.

Esta prueba permitió definir las adaptaciones para el ESP32: capturar `millis()` antes de emitir el clic sonoro, aplicar antirrebote (`50 ms`), limitar el rango válido a `30–240 BPM` y enviar reportes sin comas para no interferir con Processing.

---

### Integración con el Proyecto Final

* **ESP32 (`Minipiano_3.ino`):** se sumaron los comandos serie `t` (`calibrarTempo4x4()`, que mide 4 golpes en la Tecla 0 y resuelve Mínimos Cuadrados) y `c` (`iniciarGrabacion4x4()`, cuenta regresiva sonora de 4 tiempos). Al ejecutar `loopearMelodia()`, `cerrarCompas4x4()` agrega automáticamente el nodo de silencio necesario para cuadrar el compás.
* **Processing (`MiniPianoPC.pde` en `COM5`):** se agregó un panel en vivo con `BPM`, `Compás 4/4`, `RMSE`, `R^2`, 4 indicadores luminosos de pulso (`1–4`) y los botones **`TAP TEMPO 4/4 [T]`** y **`GRABAR 4/4 [C]`**. El silencio de cierre también se incorpora a los arreglos locales para que los `.wav` y `.csv` exportados respeten el compás exacto.

---

### Utilización, verificación y ajustes

**Uso:** presionar `T` en Processing, marcar 4 pulsos en la Tecla 0 (pin 27), verificar `BPM`, `RMSE` y `R^2`, esperar la cuenta regresiva (`1-2-3-4`), tocar al aparecer **`A TOCAR! (4/4)`** y presionar `L` para loopear (`S` detiene, `C` repite toma, `W`/`G` exportan).

| Parámetro | Pulso estable (`0, 515, 990, 1520 ms`) | Pulso irregular (`0, 420, 1080, 1500 ms`) |
| :--- | :--- | :--- |
| **Promedio simple** | `506.67 ms` | `500.00 ms` *(oculta el error intermedio)* |
| **Pendiente ($m$) / BPM** | `503.50 ms` (`119.17 BPM`) | `516.00 ms` (`116.28 BPM`) |
| **RMSE / $R^2$** | `11.26 ms
