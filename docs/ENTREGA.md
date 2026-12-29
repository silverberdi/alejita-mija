# Secuencia y aceptación

Los issues #1 a #4 se conservaron como historial. Esta es la secuencia nueva, en orden numérico y sin activar Mini me. Cada issue es un Change OpenSpec y un PR; habilitar solo el siguiente después de integrar y verificar el anterior.

| Orden | Issue | Entrega |
| --- | --- | --- |
| 1 | [#5](https://github.com/silverberdi/alejita-mija/issues/5) | API: base segura y pruebas aisladas |
| 2 | [#6](https://github.com/silverberdi/alejita-mija/issues/6) | API: guardar y buscar clientes |
| 3 | [#7](https://github.com/silverberdi/alejita-mija/issues/7) | API: registrar variantes del catálogo único |
| 4 | [#8](https://github.com/silverberdi/alejita-mija/issues/8) | API: registrar y consultar precios vigentes |
| 5 | [#9](https://github.com/silverberdi/alejita-mija/issues/9) | API: calcular y guardar la cotización |
| 6 | [#10](https://github.com/silverberdi/alejita-mija/issues/10) | API: generar el PDF de una cotización guardada |
| 7 | [#11](https://github.com/silverberdi/alejita-mija/issues/11) | Bot: acceso autorizado y selección de cliente |
| 8 | [#12](https://github.com/silverberdi/alejita-mija/issues/12) | Bot: armar una cotización y revisar su PDF |
| 9 | [#13](https://github.com/silverberdi/alejita-mija/issues/13) | Piloto: confirmar e imprimir una cotización sin duplicarla |

## Evidencia mínima
- API: base aislada, ejemplos sintéticos y pruebas de autenticación, límites, duplicados, tarifas vigentes e instantáneas inmutables. PDF verificable, sin datos reales.
- Bot: texto únicamente, Telegram y correo simulados en CI. El operador selecciona cliente, corrige una cotización de dos líneas y revisa la versión actual antes de confirmar. Un doble toque no duplica el envío. Un acuse de correo no demuestra impresión.
- Piloto físico aparte y autorizado: registrar Epson Connect y restringir remitentes; probar desde un Android fuera del Wi‑Fi con una cotización sintética de dos líneas, corregir una cantidad y confirmar papel en la Epson L375. No instalar software en los computadores del local. La prueba física no es un requisito para ejecutar CI y no se reporta como hecha sin verla.
- Después del piloto: evaluar voz y PWA. No se incluyen facturación, WhatsApp, MCP ni datos reales en estos cortes.
