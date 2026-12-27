## Contexto y nivel de conocimientos
- Conocimientos intermedios de electrónica y solo experiencia básica en Arduino IDE. NUNCA se programó C++ embebido.
- El código debe ser MINIMALISTA, legible y con comentarios descriptivos en ESPAÑOL.
- Prohibido: clases propias complejas, FreeRTOS/tareas, punteros avanzados, plantillas, interrupciones
  innecesarias. Usar estilo "Arduino": setup(), loop(), funciones simples, variables globales con nombres claros.
- Es una practica hobbista, no un producto: priorizar claridad sobre optimización.

## Entorno
- VSCode + PlatformIO, framework Arduino, placa nodemcu esp32-S.
- Monitor serie a 115200. Verificar qué versión del core Arduino-ESP32 instala la plataforma y usar la
  API LEDC correspondiente a esa versión (2.x: ledcSetup/ledcAttachPin; 3.x: ledcAttach). Fijar versiones en lib_deps.
- Después de cada cambio compilar con `pio run -e <entorno>`. NO subir a la placa salvo que se pida.

## Mapa de pines (definitivo, no cambiar)
| Función | GPIO |
|---|---|
| DHT11 | 21 |
| Módulo Relé PORTON | 5 |
| Módulo Relé FAN1 | 26 |
| Módulo Relé FAN2 | 27 |

## Reglas de código
- En main.cpp NO usar delay() mayores a 20 ms. Las esperas (5 s de inicio, rampas, 3 s de "libre",
  patrones de LED y buzzer) se hacen con millis().

## Estructura de archivos
- include/config.h → TODOS los pines y parámetros ajustables, cada uno con comentario y unidad.
- src/main.cpp → programa final.