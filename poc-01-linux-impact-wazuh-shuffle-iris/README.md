# PoC: Detección de Impacto en Linux con Wazuh + Automatización en Shuffle + DFIR-IRIS

## Objetivo

Demostrar un flujo automatizado de respuesta a incidentes ante eventos de impacto/disrupción en **Ubuntu Server 26.04**, desde la telemetría del agente Wazuh hasta la gestión del caso en **DFIR-IRIS** orquestada en **Shuffle Cloud**.

## Arquitectura del Laboratorio

- **Víctima:** VM Ubuntu Server 26.04 con agente Wazuh, `auditd` y FIM.
- **SIEM/XDR:** Contenedor All-in-One de Wazuh (Manager, Indexer, Dashboard).
- **SOAR:** Shuffle Cloud (free tier) expuesto mediante webhook seguro/HTTPS.
- **Case Management:** Contenedor DFIR-IRIS para trazabilidad, cronología y reportes.

## Flujo Operativo

1. El agente Wazuh recolecta eventos de sistema/archivos/servicios en Ubuntu 26.04 y los evalúa contra reglas de detección.
2. Wazuh remite la alerta a un webhook de Shuffle.
3. Shuffle crea/actualiza el caso en DFIR-IRIS, registra IoCs y ejecuta la contención definida.
4. Se valida la contención, se documenta el _rollback_ y se genera el reporte del incidente.

## Consideraciones de Red y Seguridad en el Lab

- Protege el webhook de Shuffle (autenticación/cabecera o token y TLS) y restringe el acceso a DFIR-IRIS y Wazuh.
- Usa datos de prueba o anonimizados en evidencias y reportes.
