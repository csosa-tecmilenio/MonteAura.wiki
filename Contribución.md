# Contribución

Se trabaja con ramas: `main` es la versión estable, `develop` integra el trabajo y cada tarea se desarrolla en una rama `feature/*`.

1. **Clona el repositorio** (o haz un *fork* si no tienes permisos de escritura):
   ```
   git clone https://github.com/csosa-tecmilenio/MonteAura.git
   cd MonteAura
   git checkout develop
   ```
2. **Elige un issue** de la lista de [Issues](https://github.com/csosa-tecmilenio/MonteAura/issues) o crea uno nuevo con su descripción, análisis y solución.
3. **Crea tu rama** desde `develop`:
   ```
   git checkout -b feature/nombre-corto-de-la-tarea
   ```
4. **Haz tus cambios** y agrega o actualiza pruebas. Comprueba que pasan: `mvn test`.
5. **Haz commits pequeños** con un mensaje claro en español que diga qué cambió:
   ```
   git add .
   git commit -m "Agrega la alerta de stock mínimo en la pantalla de inicio"
   ```
6. **Sube tu rama**:
   ```
   git push -u origin feature/nombre-corto-de-la-tarea
   ```
7. **Abre el pull request** en GitHub hacia `develop`. En la descripción explica qué hiciste e indica el issue con `Refs #N`.
8. **Espera la revisión y la integración continua**: Drone debe mostrar el build en verde. Atiende los comentarios con nuevos commits en la misma rama.
9. **Merge**: cuando esté aprobado, se integra con **Create a merge commit**. Después puedes borrar la rama.
10. Para pasar a la versión estable se abre un pull request de `develop` hacia `main` con `Closes #N` de los issues terminados; al integrarlo se cierran los issues y se crea la versión (*release*) con su etiqueta.
