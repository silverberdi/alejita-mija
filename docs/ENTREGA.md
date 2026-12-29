# Secuencia y aceptación

Esta lista define cortes listos para convertirse en issues, no autoriza su ejecución. Mini me los tomará cuando se habilite el proyecto.

## Corte 1 · API y cotización lista para consumir
- Entregar esquema/migración y semilla sintética, búsqueda de clientes, catálogo por variante, cálculo autoritativo y PDF.
- **Dado** un operador autorizado y dos clientes parecidos, **cuando** busca parte del nombre, **entonces** aparecen coincidencias distinguibles y no se confirma nadie por defecto.
- **Dado** una recarga y una venta con precios de prueba diferentes, **cuando** solicita cantidades válidas, **entonces** la API multiplica y suma con precisión y el PDF concuerda. Cantidades inválidas, variante ausente o falta de precio devuelven errores y no imprimen.
- **Dado** que el precio cambia después de guardar una cotización, **cuando** vuelve a descargar el documento, **entonces** conserva los valores confirmados.
- Evidencia: prueba de integración con PostgreSQL aislado, un PDF sintético y comandos para repetir el flujo. No requiere registrar Telegram ni Epson.

## Corte 2 · Bot y piloto de impresión
- Texto y nota de voz; buscar y corregir sin reiniciar; mostrar vista previa y confirmar. Encaminar trabajos a Epson Connect con un adaptador del servidor, sin programa en los computadores del negocio.
- **Dado** un pedido ambiguo o una transcripción incompleta, **cuando** llega un mensaje, **entonces** el bot pide solo lo que falta y no imprime.
- **Dado** una cotización de dos líneas, **cuando** el operador corrige cantidad y confirma dos veces, **entonces** se imprime la versión corregida una sola vez y se informa el estado real.
- Prerrequisito operativo: confirmar que la L375 imprime un PDF de prueba recibido por Epson Connect mientras el Android usa datos móviles. Registrar impresora y remitente no son cambios de código y no se simulan como prueba física.
- Evidencia: recorrido de bot con datos sintéticos, reintento y doble toque, más confirmación del papel en la impresora. No activar facturas.

## Corte 3 · Decisión sobre PWA
Revisar el piloto: ¿pudieron encontrar cliente, corregir una cantidad e imprimir sin ayuda? Si les cuesta revisar varias líneas en el chat, añadir PWA con resumen editable y la misma API. Si el bot ya resuelve el trabajo, dejar la PWA en pausa.
