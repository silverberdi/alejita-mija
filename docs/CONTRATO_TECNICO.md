# Contrato técnico del piloto

## Límites de componentes
Un repositorio, tres componentes separados cuando se necesiten: `api/`, `bot/` y `pwa/`. La API es la fuente de verdad y la única que lee o escribe PostgreSQL. Bot/PWA consumen HTTPS autenticado; no conocen credenciales de base de datos, correo de la impresora ni lógica de cálculo. No se necesita un servidor MCP para este piloto; puede añadirse encima de la misma API.

## Datos y operaciones
- **Clientes:** identificador, nombre visible, dato discriminador mínimo y estado activo. Búsqueda parcial sin sensibilidad a mayúsculas o tildes, resultados limitados y orden estable.
- **Catálogo:** identificador, tipo (venta o recarga), categoría, tamaño y unidad. Devuelve variantes activas y precio vigente en COP. Usar decimal exacto o centavos enteros; no usar punto flotante. No inferir impuestos, descuentos o precios inexistentes.
- **Cotización:** cliente seleccionado, líneas de variante y cantidad entera positiva, precio unitario tomado del catálogo, subtotales y total. El servidor calcula y guarda la instantánea: cliente, conceptos y valores para reproducir el PDF aunque cambie el catálogo. Si no hay precio, devolver un error accionable y no generar un total incompleto.
- **Impresión:** una solicitud confirmada referencia una versión de cotización. La API conserva el PDF y registra un trabajo con clave de idempotencia; doble toque o reenvío de Telegram devuelve el mismo trabajo. “Reimprimir” es una acción explícita distinta. Un envío ambiguo no se reintenta automáticamente si podría imprimir dos veces.
- Rutas iniciales de referencia: `GET /v1/clients?q=`, `GET /v1/catalog?kind=&category=&size=`, `POST /v1/quotes`, `GET /v1/quotes/{id}/pdf`. Reservar `POST /v1/quotes/{id}/print-jobs` y consulta de estado para el incremento de integración; no crear rutas ficticias para darlo por hecho.

## Impresión y privacidad
- El servidor entrega solo PDF a la dirección Epson Connect de la impresora mediante un remitente de servicio autorizado. Habilitar la lista de remitentes aprobados de Epson y no publicar esa dirección.
- Estados mínimos: pendiente, enviado al servicio, fallo conocido y resultado de entrega incierto. Un envío aceptado **no** prueba que salió papel. La aceptación operativa se comprueba observando el documento en el destino.
- Bot restringido a operadores autorizados por identificador de Telegram. No confiar en el nombre visible. El servidor vuelve a validar cliente/variante/cantidad; un transcriptor o modelo solo propone datos. Sin confirmación no hay impresión.
- Secretos por configuración del entorno, nunca en Git ni en logs. No persistir el audio de voz como parte del piloto; eliminar temporales tras transcribir. No pasar nombres de clientes ni catálogo a un proveedor de IA si no es necesario. Todavía no autorizar el tratamiento de voz o de clientes reales sin acordar proveedor y alcance.
- QA: base independiente, datos sintéticos, correo y Telegram simulados. El único ensayo físico debe ser explícito, con un PDF sintético y un remitente autorizado. [Compatibilidad oficial Epson L375](https://epson.com.co/connect/compatibilidad).
