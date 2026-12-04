# Requerimientos

| Componente | Requerimiento |
|---|---|
| Java | JDK 17 o superior para compilar (el proyecto compila a Java 17). Ejecuta GlassFish con la versión de JDK que pida tu versión del servidor (GlassFish 8 se recomienda con JDK 21). |
| Servidor de aplicaciones | GlassFish compatible con Jakarta EE 11 (GlassFish 8) |
| Servidor web | No hace falta: GlassFish entrega también las páginas |
| Base de datos | No se necesita en esta versión (datos en memoria) |
| Construcción | Maven 3.9 o superior (NetBeans incluye uno) |
| Paquetes | `jakarta.jakartaee-api` 11 (lo aporta GlassFish, alcance `provided`) y JUnit 5.10 para las pruebas. Bootstrap 5.3 se carga desde un CDN, por lo que los estilos requieren acceso a Internet. |
| IDE (opcional) | Apache NetBeans con soporte Jakarta EE |
| Navegador | Cualquiera actual (Chrome, Firefox, Edge, Safari) |
