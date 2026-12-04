# Uso: usuario administrador

Es quien instala y mantiene el sistema en el servidor.

- **Instalar y actualizar**: sección [Instalación](Instalacion).
- **Cambiar usuario o contraseña**: con las variables `MONTEAURA_USUARIO` y `MONTEAURA_CLAVE` (sección [Configuración](Configuracion)) y reiniciando el dominio. En esta versión hay un solo usuario.
- **Iniciar sin datos de ejemplo**: `MONTEAURA_DATOS_EJEMPLO=no`.
- **Revisar errores**: bitácora de GlassFish en `glassfish/domains/domain1/logs/server.log`.
- **Iniciar y detener el servidor**: `asadmin start-domain` y `asadmin stop-domain`.
- **Datos**: están en memoria; reiniciar el servidor los borra. Mientras no exista la persistencia, conviene registrar en papel o en una hoja de cálculo el inventario real antes de cualquier reinicio.