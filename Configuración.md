# Configuración

La aplicación se configura con variables de entorno o propiedades del sistema de la JVM (`-D`). No hay archivos de contraseñas en el repositorio.

| Variable | Qué configura | Valor por defecto |
|---|---|---|
| `MONTEAURA_USUARIO` | Usuario inicial | `admin` |
| `MONTEAURA_CLAVE` | Contraseña inicial (mínimo 8 caracteres) | `MonteAura2026` |
| `MONTEAURA_DATOS_EJEMPLO` | `no` para iniciar sin datos de ejemplo | `si` |

**Cambia la contraseña por defecto antes de poner el sistema en uso.** En GlassFish se configura así y luego se reinicia el dominio:

```
asadmin create-jvm-options "-DMONTEAURA_USUARIO=admin"
asadmin create-jvm-options "-DMONTEAURA_CLAVE=UnaClaveLargaYPropia1"
asadmin create-jvm-options "-DMONTEAURA_DATOS_EJEMPLO=no"
asadmin restart-domain
```

Otros archivos de configuración del producto:

| Archivo | Para qué sirve |
|---|---|
| `pom.xml` | Dependencias, versión de Java y nombre del WAR (`MonteAura.war`) |
| `src/main/webapp/WEB-INF/web.xml` | Expiración de la sesión (30 minutos), cookie de sesión `HttpOnly` y codificación UTF-8 de las páginas |
| `.drone.yml` | Pipeline de integración continua (compila y ejecuta `mvn -B test`) |

Configuración de los requerimientos: GlassFish se instala descomprimiendo su paquete; el puerto de la aplicación es el `8080` y el de administración el `4848`. Si el servidor de Monte Aura tiene un firewall, abre el `8080` solo para la red local.
