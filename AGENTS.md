# Guía para trabajar en el repositorio

1. Lee README y los tres documentos que enlaza, además del issue autorizado.
2. Este repositorio tiene contexto inicial, no producto implementado. Orden: **API → bot → decisión sobre PWA**. No incorporar dependencias de fases futuras en la primera.
3. Trabaja mediante el flujo nativo de OpenSpec que corresponda al entorno de Mini me: un Change por issue y criterios Given / When / Then. No dupliques inicialización ni reemplaces una configuración existente. No archives una implementación que no pasó las pruebas.
4. Cambios por PR, base PostgreSQL aislada, datos sintéticos y servicios externos simulados en las pruebas automáticas. Nunca leer, publicar o enviar a herramientas externas información real del negocio como parte de QA.
5. Para cerrar un cambio deja comandos reproducibles, resultados, límites y evidencia. Distingue “PDF generado”, “correo enviado” y “papel impreso”. No declares listo el piloto por una respuesta HTTP.
6. No registrar el proyecto en Mini me, activar su scheduler, configurar cuentas externas ni hacer un despliegue desde esta base documental. La activación depende de que el equipo inicie el trabajo multiproyecto.
