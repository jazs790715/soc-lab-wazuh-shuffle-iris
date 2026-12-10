# Laboratorio SOC End-to-End (Por Pruebas de Concepto): Wazuh + DFIR-IRIS

Colección de pruebas de concepto (PoC) independientes que simulan el ciclo operativo completo de un analista SOC sobre entornos Linux, Windows y redes virtualizadas: **ingesta de logs -> detección y correlación en Wazuh -> creación y gestión de casos en DFIR-IRIS -> contención controlada -> reporte post-incidente**.

> **Demo en video:** [Enlace a video corto mostrando el flujo completo]

---

## Pruebas de Concepto Disponibles

Cada carpeta `poc-XX-*` es autocontenida e incluye su propio `README.md`, reglas/decoders de Wazuh, scripts de contención y *rollback*, y evidencias/reportes anonimizados.

| PoC | Escenario | Enfoque técnico | MITRE ATT&CK | Carpeta |
| :--- | :--- | :--- | :--- | :--- |
| **PoC-01** | Detección de técnicas de impacto comunes en Linux con Wazuh  simulando la tactica MITRE ATT&CK TA0040 y las tecnicas T1485 Data destruction
T1489 Service stop
T1490 Inhibit system recovery
T1529 System shutdown/reboot
T1561 Disk wipe
T1531 Account access removal|

---

## Base Compartida del Laboratorio

* [`lab-foundation/network-and-vm-notes.md`](lab-foundation/network-and-vm-notes.md): diseño de red, zonas/VLANs, máquinas virtuales y puertos.
* [`lab-foundation/iris-integration/push_alert_to_iris.py`](lab-foundation/iris-integration/push_alert_to_iris.py): integración que transforma alertas de Wazuh en alertas/casos en DFIR-IRIS.

---

## Criterios de Seguridad y Anonimización

* No se almacenan credenciales, API keys, certificados privados ni datos sensibles en el repositorio.
* Las direcciones IP y nombres de equipos en reportes y capturas corresponden a entornos de laboratorio o rangos documentados (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`).
