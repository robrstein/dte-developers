# PowerBee DTE Developers

**El sitio para desarrolladores de PowerBee DTE**, la API REST para emitir facturas, boletas, notas y guías electrónicas del SII de Chile.

- **Sitio:** [developers.powerbeetech.cl](https://developers.powerbeetech.cl)
- **API:** `https://api.powerbeetech.cl/api/v1`
- **Para asistentes de IA:** [`llms.txt`](https://developers.powerbeetech.cl/llms.txt), [`llms-full.txt`](https://developers.powerbeetech.cl/llms-full.txt) y el [servidor MCP](https://developers.powerbeetech.cl/integracion-ia/)

> Ambiente de pruebas (`SIMULADO`): los documentos no tienen validez tributaria, se borran a los 7 días y no llegan al SII. **No ingreses datos reales.**

## Qué encuentras

| Página | Contenido |
|---|---|
| [Empezar en 5 minutos](https://developers.powerbeetech.cl/) | Tu primera boleta de prueba, sin registrarte. |
| [Guía de integración](https://developers.powerbeetech.cl/guia/) | Autenticación, emisión, validación, consulta, PDF, receptores e idempotencia. |
| [Referencia de la API](https://developers.powerbeetech.cl/referencia/) | Todas las rutas, parámetros, respuestas y esquemas, generados del contrato OpenAPI. |
| [Ambientes](https://developers.powerbeetech.cl/ambientes/) | `SIMULADO`, certificación y producción. |
| [Casos de prueba](https://developers.powerbeetech.cl/casos/) | Claves de API públicas de `SIMULADO`, RUT de prueba y kits con certificado y CAF. |
| [Valores mágicos](https://developers.powerbeetech.cl/valores-magicos/) | Valores que provocan un resultado conocido. |
| [Errores y límites](https://developers.powerbeetech.cl/errores/) | Códigos de error y qué hacer con cada uno. |
| [Siimulator](https://developers.powerbeetech.cl/siimulator/) | El SII simulado, para quien tiene su propio software de facturación. |
| [Protocolo del SII](https://developers.powerbeetech.cl/protocolo-sii/) | Semilla, token, envío y consulta del SII, paso a paso. |
| [Integración con IA](https://developers.powerbeetech.cl/integracion-ia/) | Conectar Claude Code, Cursor o VS Code al servidor MCP. |
| [Preguntas frecuentes](https://developers.powerbeetech.cl/faq/) | Lo que más se pregunta. |

Los ejemplos están en **Node.js, Python y C#**, y la referencia se genera del contrato OpenAPI de la API.

## Empezar

1. En [Casos de prueba](https://developers.powerbeetech.cl/casos/) copia la clave pública de `DEMO_ACEPTA` y guárdala en la variable de entorno `DTE_API_KEY`.
2. Emite una boleta:

```bash
curl -X POST https://api.powerbeetech.cl/api/v1/documentos \
  -H "X-Api-Key: $DTE_API_KEY" \
  -H "Idempotency-Key: prueba-$(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"tipo":39,"medioPago":"PAGO_ELECTRONICO","detalle":[{"nombre":"Suscripción mensual","cantidad":1,"precioUnitario":11900,"unidad":"UN"}]}'
```

3. Sigue con la [guía](https://developers.powerbeetech.cl/guia/) para consultar el estado, bajar el PDF y manejar los errores.

Las claves públicas las comparten todos los usuarios del sitio: el límite por minuto, el límite por IP y el tope diario son comunes. Nunca dejes una clave en un archivo que vaya a tu repositorio.

## Reportar un problema

Abre un *issue* en este repositorio con la página, el ejemplo o la llamada a la API y la respuesta recibida (sin la clave de API). **No adjuntes claves, certificados ni datos reales.**
