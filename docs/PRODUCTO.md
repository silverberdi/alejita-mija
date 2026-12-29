# Producto y recorrido del piloto

## Problema y resultado
El producto es para las personas que gestionan el negocio, no para sus clientes. Deben poder cotizar sin pedirle a otra persona que prepare o imprima el documento. Optimizar para teléfono Android, texto claro y pocas decisiones por paso. La validación del piloto es práctica: una persona prepara una cotización de dos líneas, corrige una cantidad y obtiene el papel sin acompañamiento.

## Recorrido
1. El operador autorizado inicia una cotización usando texto en Telegram. Un mensaje puede aportar varios datos; no volver a pedir los que ya estén confirmados.
2. El bot busca por parte del nombre del cliente. Ante varias coincidencias, muestra pocas opciones y pide elegir; si no hay resultados, permite buscar otra vez. Nunca escoge por parecido sin confirmación.
3. Para una línea: **venta de extintor nuevo o recarga → categoría → tamaño → cantidad**. Mostrar únicamente combinaciones activas disponibles en el catálogo. Una categoría o tamaño es un dato del negocio, no una inferencia técnica del bot.
4. Mostrar cliente, concepto, cantidad, precio unitario y total por línea. Permitir agregar otra línea, editar, quitar o cancelar. No imprimir al recibir una solicitud de cotización.
5. Mostrar vista previa, con **Imprimir** y **Corregir**. Imprimir exige confirmación expresa y usa los valores mostrados. Informar si la solicitud se envió, sigue pendiente o necesita revisión.
6. Impresión objetivo: Epson L375 ya existente, con Epson Connect Email Print. La impresora debe estar en el Wi‑Fi del local. No se instala software en los computadores.

## Decisiones de alcance
- Piloto: cotizaciones, un negocio, una impresora, operadores autorizados y un catálogo acotado.
- El bot es la primera interfaz **después de la API**. La nota de voz y la PWA se evalúan después de la prueba con operadores; la lógica de negocio no se duplica.
- Facturación es una fase posterior. Si ya hay un sistema emisor, definir integración y representación impresa antes de implementar. No presentar un PDF de cotización como factura emitida.
- Fuera del piloto: facturación fiscal, WhatsApp, PWA, MCP, alta de clientes desde el bot, catálogo administrable, inventario, pagos, múltiples sedes y autenticación compleja.
