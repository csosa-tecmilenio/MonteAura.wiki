# MonteAura

Sistema web para controlar los **insumos** y la **producción** de **Monte Aura**, empresa dedicada a la fabricación de velas y productos aromáticos. Proyecto integrador del certificado de Java de Tecmilenio.

## Tabla de contenidos

- [Requerimientos](Requerimientos)
- [Instalación](Instalacion)
- [Configuración](Configuracion)
- Uso: [usuario final](Usuario-final) y [administrador](Administrador)
- [Contribución](Contribucion)
- [Roadmap](Roadmap)
- [Repositorio y README](https://github.com/csosa-tecmilenio/MonteAura)

## Resumen ejecutivo

### Descripción

MonteAura es una aplicación web en Java (Jakarta EE, Servlets y JSP) que se despliega como un archivo WAR en un servidor GlassFish dentro de la red local de la empresa. Permite llevar el inventario de insumos (cera, mechas, fragancias, colorantes y envases) y registrar la producción de cada producto a partir de su receta.

### Problema identificado

Monte Aura controla hoy sus insumos y su producción de forma manual. Eso provoca que no se sepa con certeza cuánto hay de cada insumo, que se descubra tarde que algo se está acabando y que producir un lote obligue a calcular a mano cuánto material se gasta.

### Solución

| Necesidad | Qué hace el sistema |
|---|---|
| Saber qué hay en bodega | Catálogo de insumos con existencias, entradas y salidas (RF-03, RF-04) |
| No quedarse sin material | Alerta cuando un insumo llega a su nivel mínimo (RF-05) |
| Calcular el gasto de un lote | Productos con receta por pieza (RF-06) y registro de producción que descuenta los insumos automáticamente (RF-07) |
| Saber cuánto producto terminado hay | Existencias por producto, que suben al registrar producción (RF-08) |
| Que solo personal autorizado entre | Inicio de sesión con contraseña protegida y expiración de la sesión (RF-01, RF-02) |

Si al registrar una producción falta algún insumo, el sistema no descuenta nada y muestra un mensaje de error.

### Arquitectura

![Arquitectura de la solución](https://raw.githubusercontent.com/csosa-tecmilenio/MonteAura/main/docs/arquitectura.png)

- **Navegador web**: los usuarios de Monte Aura entran desde la red local.
- **Servidor GlassFish**: ejecuta `MonteAura.war` con la capa web (Servlets, JSP y Bootstrap 5) y los servicios de negocio (`InventarioService`, `ProduccionService`, `UsuarioService`).
- **Datos**: en esta versión viven en memoria y se cargan con datos de ejemplo al iniciar; la persistencia en MySQL/MariaDB está en el [roadmap](Roadmap).
- **Desarrollo**: el código está en GitHub (ramas `main`, `develop` y `feature/*`), los issues se siguen en Zube y Drone CI ejecuta las pruebas en cada push.
