# Proyecto AVD: reconocimiento de actividades de la vida diaria con el WT9011DCL

Implementa el protocolo *Propuesta Metodológica y Protocolo Experimental: Reconocimiento de Actividades de la Vida
Diaria mediante sensores inerciales (WT9011DCL)* en un solo notebook, `proyecto_avd.ipynb`.

| Clase | Prueba |
|---|---|
| `EstarDePie` | 1: de pie, erguido, sin hablar, 60 s |
| `Caminar` | 2: pasillo de 5 m ida y vuelta, 60 s |
| `SentarseLevantarse` | 3: sentarse, levantarse, 3 s de pie, volver a sentarse, 60 s |

Sensor en el muslo derecho (abajo de la altura del bolsillo), 50 Hz, 5 repeticiones por actividad y por sujeto, ventanas de 2.5 s con 50 % de
traslape.

## Uso

Instalar el entorno (Python 3.12) una sola vez, desde esta carpeta:

```
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt     # Windows: .venv\Scripts\python -m pip install -r requirements.txt
```

Abrir `proyecto_avd.ipynb` desde esta carpeta y elegir el kernel de `.venv`.

- **Grabar a un sujeto**: secciones 0 a 4. La sección 1 pide el ID (`001`, `002`...), verifica los criterios de
  inclusión y crea `datos/S001/`. Si la sesión se interrumpe, se vuelve a ejecutar con el mismo ID y solo graba las
  repeticiones que faltan.
- **Analizar**: sección 0 y luego de la 5 en adelante. No necesita el sensor.
- **Predicción en vivo**: secciones 0, 2, 3.1 y 13. No hace falta cargar los datos ni registrar a un sujeto; si
  se salta la 3.1 se usa la calibración guardada más reciente.

## Archivos

```
proyecto_avd.ipynb                     el notebook completo
requirements.txt                       versiones de las librerías
Consentimiento_Informado.pdf           consentimiento (y su fuente .tex) e instrucciones para el participante
datos/definitivos/                     las grabaciones de los 20 sujetos (S101–S110, S201–S210)
datos/pruebas/                         grabaciones de prueba del protocolo
datos/bitacora.csv                     una fila por repetición grabada (fecha, muestras, saturación, notas)
datos/S001/sujeto.json                 código, edad, consentimiento, eje vertical del sensor (sin nombre)
datos/S001/calibracion.json            offset del giroscopio y escala del acelerómetro
datos/calibracion_ultima.json          la última calibración (sección 3.1), con o sin sujeto
datos/S001/S001_EstarDePie_Rep1.csv    t, ax, ay, az, gx, gy, gz, sujeto, actividad, repeticion
resultados/                            control de calidad, características, validación, figuras y modelo_avd.joblib
```

Para cambiar las actividades, la duración, la frecuencia o el ventaneo, editar la celda de la sección 0.
