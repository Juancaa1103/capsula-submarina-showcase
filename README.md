# 🛰️ CápsulaSubmarina — escaparate

Cerebro software y entorno de pruebas de un **Centro de Datos Submarino Autónomo**:
infraestructura de cómputo que se **autentica, vigila y defiende sola** en el lecho marino.

**[▶ Demo interactiva](https://demo-ios-capsulasubmarina.netlify.app)**

[![Panel de la demo](docs/img/demo.png)](https://demo-ios-capsulasubmarina.netlify.app)
*Panel de la demo: telemetría en vivo, correlación multi-sensor, dead-man's switch, crypto-shredding y quórum.*

## Qué resuelve
Un centro de datos sin personal in situ debe detectar fallos e intrusiones y
responder solo, sin destruir datos por una falsa alarma ni dejar pasar un sabotaje.
Este proyecto implementa ese "cerebro" defensor con un diseño de seguridad razonado
decisión por decisión.

## Destacados (alto nivel)
- Telemetría **autenticada** (Ed25519) y con **anti-replay**.
- Respuesta **graduada**: el borrado criptográfico irreversible exige **correlación
  multi-sensor**, nunca un solo sensor.
- **Crypto-shredding real** (cifrado de sobre KEK→DEK con AES-256-GCM) ante intrusión confirmada.
- Mantenimiento con **autorización por quórum M-de-N**.
- "Pérdida de señal ≠ ataque": no confunde un cable cortado con un sabotaje.
- **Self-healing con atestación de integridad** (hash de binarios) y **log de auditoría** de cada decisión.
- **Análisis espectral de la vibración** (contrato v2): energía por banda para detectar una perforación de baja
  amplitud aunque el pico dominante apunte a otra banda; retrocompatible con emisores v1.
- **Umbrales de detección calibrables**: configuración inmutable y validada, cargable por JSON o variables de
  entorno, con un script que mide falsos positivos, tasa de detección y latencia sobre flujos sintéticos firmados.

## Calidad y números
- **220 tests** automatizados (pytest), exigidos desde el primer commit.
- `mypy --strict` y `ruff` limpios, incluidas las **reglas de seguridad de bandit**.
- **CI** en GitHub Actions sobre Python 3.10, 3.11 y 3.12.
- El cerebro autentica, valida y procesa **más de 1.000 paquetes por segundo** en un solo hilo.
- Sistema completo arrancable con `docker compose up`.
- **Modelo de amenazas**, 3 decisiones de arquitectura documentadas (ADR) y especificación de integración
  campo a campo para quien construya la cápsula.

## Stack
Python 3.10+ · asyncio · cryptography (Ed25519, AES-256-GCM) · jsonschema · Textual (TUI) · pytest ·
mypy · ruff · Docker · GitHub Actions.

## Estado
Prototipo de referencia funcional: tests, tipado estricto, CI y documentación de
arquitectura y amenazas. Métricas y madurez en [`docs/COMMERCIAL.md`](docs/COMMERCIAL.md).

## Código fuente
El código completo es **privado y propietario**. Disponible para evaluación
**bajo acuerdo de confidencialidad (NDA)**.

## Autoría
Iniciativa personal de Juan Carlos Morillo Muñoz, desarrollada **con asistencia de IA** bajo su
dirección, criterio y revisión. Ver [`NOTICE.md`](NOTICE.md).

## Contacto
Juan Carlos Morillo Muñoz — momujuanca@gmail.com · [LinkedIn](https://www.linkedin.com/in/juancamomu)

© 2026 Juan Carlos Morillo Muñoz. Todos los derechos reservados. Ver `LICENSE`.
