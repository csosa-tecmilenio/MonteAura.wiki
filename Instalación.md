# Instalación

### Ambiente de desarrollo

1. Instala un JDK 17 o superior, Maven y GlassFish 8 (o NetBeans, que puede descargar GlassFish).
2. Clona el repositorio y entra a la carpeta:
   ```
   git clone https://github.com/csosa-tecmilenio/MonteAura.git
   cd MonteAura
   git checkout develop
   ```
3. Con NetBeans: **File → Open Project**, elige la carpeta `MonteAura` y registra tu servidor en **Services → Servers → Add Server → GlassFish**. Pulsa **Run** (F6) para compilar, desplegar y abrir el navegador.
4. Con línea de comandos: `mvn clean package` genera `target/MonteAura.war`; se despliega como se explica más abajo.

### Cómo ejecutar las pruebas

Automáticas (JUnit 5: pruebas de dominio, servicios y del flujo del demo):

```
mvn test
```

En NetBeans: clic derecho al proyecto → **Test**. Drone CI las ejecuta también en cada push y pull request (archivo `.drone.yml`).

Manuales: sigue la lista de [docs/pruebas-aceptacion.md](https://github.com/csosa-tecmilenio/MonteAura/blob/main/docs/pruebas-aceptacion.md) con la aplicación desplegada y anota el resultado de cada caso.

### Implementación en producción (ambiente local)

Se despliega en el servidor de Monte Aura, dentro de su red local. Para la versión actual no se requiere la nube.

1. Genera el WAR: `mvn clean package` (queda en `target/MonteAura.war`) o descárgalo de la sección *Releases* del repositorio.
2. Inicia GlassFish: `asadmin start-domain`.
3. Despliega el WAR. Con la consola web (`http://servidor:4848`): **Applications → Deploy…** y elige el archivo. Con línea de comandos:
   ```
   asadmin deploy --force=true --contextroot MonteAura target/MonteAura.war
   ```
4. Abre `http://servidor:8080/MonteAura/` desde cualquier equipo de la red local. El puerto HTTP depende de tu instalación de GlassFish (por defecto 8080; si tu servidor usa otro, por ejemplo 8081, usa ese).
5. Para actualizar a una versión nueva repite el paso 3 con el WAR nuevo.

> Los datos viven en memoria: al reiniciar GlassFish o volver a desplegar el WAR se pierden y vuelven los datos de ejemplo (o el sistema vacío si se desactivan). La persistencia en base de datos está pendiente en el roadmap.
