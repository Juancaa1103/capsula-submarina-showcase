# 🛰️ CápsulaSubmarina — escaparate

Cerebro software y entorno de pruebas de un **Centro de Datos Submarino Autónomo**:
infraestructura de cómputo que se **autentica, vigila y defiende sola** en el lecho marino.

**[▶ Demo interactiva](https://demo-ios-capsulasubmarina.netlify.app)**

## Qué resuelve
Un centro de datos sin personal in situ debe detectar fallos e intrusiones y
responder solo, sin destruir datos por una falsa alarma ni dejar pasar un sabotaje.
Este proyecto implementa ese "cerebro" defensor con un diseño de seguridad razonado
decisión por decisión.

## Destacados (alto nivel)
- Telemetría **autenticada** (Ed25519) y con **anti-replay**.
- Respuesta **graduada**: el borrado criptográfico irreversible exige **correlación
  multi-sensor**, nunca un solo sensor.
- **Crypto-shredding real** (cifrado de sobre) ante intrusión confirmada.
- Mantenimiento con **autorización por quórum M-de-N**.
- "Pérdida de señal ≠ ataque": no confunde un cable cortado con un sabotaje.

## Estado
Prototipo de referencia funcional: tests, tipado estricto, CI y documentación de
arquitectura y amenazas. Métricas y madurez en [`docs/COMMERCIAL.md`](docs/COMMERCIAL.md).

## Código fuente
El código completo es **privado y propietario**. Disponible para evaluación
**bajo acuerdo de confidencialidad (NDA)**.

## Contacto
Juan Carlos Morillo Muñoz — momujuanca@gmail.com · [LinkedIn](https://www.linkedin.com/in/juancamomu)

© 2026 Juan Carlos Morillo Muñoz. Todos los derechos reservados. Ver `LICENSE`.
