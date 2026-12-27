# Telemetría y seguridad para Fórmula SAE

Solución a los dos retos de reclutamiento del área de adquisición de datos (DAQ) de UNAM Motorsports: un sistema que valida el pedal del acelerador con un ESP32 y un análisis que busca fallas en la telemetría de un auto.

**Demos:** [Reto 1](https://motorsports.gaxcor.space/reto1/) · [Reto 2](https://motorsports.gaxcor.space/reto2/)

![Diagrama G-G de la señal filtrada](reclutamiento-daq/telemetry-analysis/web-dashboard/fig_gg_diagram.png)

*Aceleraciones filtradas del registro. Casi no hay valores negativos, señal de que el sensor tenía mal calibrado el cero.*

## Reto 1: validar el pedal del acelerador

La regla T.4.2 de Fórmula SAE pide dos sensores independientes en el pedal. Si no coinciden, el motor debe cortarse.

- El ESP32 lee dos potenciómetros con rangos eléctricos distintos.
- Si difieren más de 10 % durante más de 100 ms, detiene el servo que representa al motor.
- Un panel web muestra los datos en vivo por USB o WiFi y permite simular la falla de cada sensor.

El circuito se armó y probó en protoboard. Una limitación conocida: no distingue un corto a tierra de la posición mínima normal del pedal. El diseño completo está en la [explicación del reto 1](reclutamiento-daq/docs/EXPLICACION_RETO1.md).

## Reto 2: encontrar fallas en la telemetría

El [pipeline](reclutamiento-daq/telemetry-analysis/notebook/pipeline.py) procesa 30,000 muestras a 100 Hz (5 minutos). Filtra la aceleración con un Butterworth de fase cero y busca tres tipos de falla que duren al menos 100 ms.

| Qué se buscó | Resultado |
|---|---|
| Fuerza G máxima | 1.46 g filtrada, contra 2.97 g en la señal cruda |
| Freno y acelerador a la vez (más de 50 %) | 1 evento de 300 ms, en t = 60.11 s |
| Sensor saturado | 1 evento de 100 ms, en t = 221.28 s |
| Pérdida de señal | 1 evento de 1.5 s, en t = 145.97 s |

Los umbrales son decisiones de análisis y están como constantes al inicio del archivo. El razonamiento está en el [notebook](reclutamiento-daq/telemetry-analysis/notebook/analisis_telemetria.ipynb).

## Correr el análisis

```bash
pip install numpy pandas scipy
cd reclutamiento-daq/telemetry-analysis/notebook
python pipeline.py
```

Para el firmware, copia `wifi_credentials.example.h` como `wifi_credentials.h` en [`apps-system/firmware/`](apps-system/firmware/), pon los datos de tu red e instala las librerías ESP32Servo y WebSockets.

## Contenido

| Ruta | Qué es |
|---|---|
| [`apps-system/firmware/`](apps-system/firmware/) | Firmware del ESP32 |
| [`reto1/`](reto1/) y [`reto2/`](reto2/) | Paneles web de cada reto |
| [`reclutamiento-daq/telemetry-analysis/`](reclutamiento-daq/telemetry-analysis/) | Datos, notebook y pipeline |

## Tecnologías

Python, NumPy, pandas, SciPy, ESP32 (C++), WebSockets y JavaScript.
