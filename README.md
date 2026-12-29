# Cotizaciones e impresión remota

Herramienta interna para que las personas que operan un negocio de extintores puedan preparar e imprimir una cotización desde su teléfono, sin depender de otra persona ni instalar software en los computadores del local.

**Estado:** base documental, sin implementación ni despliegue.

## Secuencia
1. **API:** consultar clientes, catálogo y precios y generar una cotización verificable.
2. **Bot de Telegram:** preparar la cotización por texto o voz, corregirla y enviarla a la impresora después de confirmar.
3. **PWA:** evaluar después del piloto. Consumirá el mismo contrato si se desarrolla.

La primera entrega funcional es una cotización impresa en la Epson L375 desde un Android fuera de la red del local. Facturación, WhatsApp, PWA y MCP no son requisitos para entregar ese piloto.

## Contexto para el primer cambio
- [Guía de trabajo y alcance para OpenSpec](AGENTS.md)
- [Producto y recorrido del piloto](docs/PRODUCTO.md)
- [Contrato técnico, datos y seguridad](docs/CONTRATO_TECNICO.md)
- [Secuencia y criterios de aceptación](docs/ENTREGA.md)

El repositorio es público. Usa únicamente ejemplos sintéticos; no subas clientes, precios reales, credenciales, audios de usuarios, ni el correo de la impresora.
