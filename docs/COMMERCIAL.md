# CápsulaSubmarina — Resumen comercial

## El problema

Los centros de datos submarinos autónomos operan sin personal en el sitio: deben
detectar fallos e intrusiones y responder **solos**. Un fallo de criterio (una
falsa alarma que destruye datos, o un sabotaje no detectado) es catastrófico e
irreversible.

## La solución

Un **cerebro defensor** y su **entorno de simulación**, con un diseño de
seguridad defendible decisión por decisión:

- Telemetría **autenticada** (Ed25519) y con **anti-replay**.
- Respuesta **graduada**: el borrado criptográfico irreversible exige
  **correlación multi-sensor con histéresis**, nunca un solo sensor.
- **Crypto-shredding real** (cifrado de sobre KEK→DEK): ante intrusión confirmada,
  los datos quedan irrecuperables; ante una falsa alarma, no se actúa.
- Mantenimiento con **autorización por quórum M-de-N**, granular y con expiración.
- **Pérdida de señal ≠ ataque**: dead-man's switch que no confunde un cable
  cortado con un sabotaje.

## Qué se vende

Código fuente y propiedad intelectual: la librería de protocolo, el simulador
(Pieza A) y el cerebro (Pieza B), con tests, tipado estricto, CI y documentación
de arquitectura y amenazas.

## Madurez y números

- Prototipo de referencia funcional, con **189 tests**, `mypy --strict` y `ruff`
  limpios, CI en 3 versiones de Python.
- El cerebro procesa **~1.500 paquetes/segundo en un solo hilo** (limitado por la
  validación de schema; optimizable).
- Sistema arrancable de extremo a extremo con `docker compose up`.

## Hoja de ruta hacia producto

Ver `docs/ROADMAP.md` (calibración de umbrales con datos reales, análisis
espectral con FFT, atestación remota real, escalado horizontal del cerebro).

## Contacto

Juan Carlos Morillo Muñoz — momujuanca@gmail.com · [LinkedIn](https://www.linkedin.com/in/juancamomu)
