# RIVÉLIA Platform v0.2

Portal público de demostración desarrollado por VALTRENO. Catálogo, búsqueda, filtros, fichas, Business Travel, preguntas frecuentes, perfil local, favoritos y solicitudes de cotización.

## Publicación
Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save. URL esperada: https://agenis99.github.io/rivelia-platform/ . La activación de Pages debe verificarse antes de compartir.

## Seguridad y alcance
Solo datos ficticios. No hay autenticación real, correo, pagos, reservas, conexión CRM ni sincronización. El CRM previo queda fuera de la navegación pública. Los datos locales no son compartidos entre dispositivos. Catálogo ilustrativo, no ofertas confirmadas.

## Contratos futuros
El registro local genera id, agencyId, name, email, profile, createdAt. Solicitudes: id, travelerId, agencyId, destino, preferencias, status. En producción el id definitivo será el usuario autenticado y se relacionará con el cliente del CRM y las licencias/itinerarios mediante claves foráneas. Las licencias se activarán al confirmar una venta; no por registro. Implementar autenticación, deduplicación de clientes, consentimiento, permisos por agencia y protección de datos antes de usar información real. El CRM y VALTRENO Travel no se conectan en esta fase.
