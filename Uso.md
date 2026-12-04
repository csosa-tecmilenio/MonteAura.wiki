# Uso: usuario final

Entra a `http://servidor:8080/MonteAura/` e inicia sesión. La sesión se cierra sola tras 30 minutos sin actividad.

Es la persona de Monte Aura que lleva el inventario y la producción.

**Inicio.** Muestra cuántos insumos y productos hay registrados y una lista de los insumos que están en su nivel mínimo o por debajo.

**Insumos** (menú *Insumos*)
- *Crear un insumo*: captura nombre, categoría, unidad (kg, pieza, ml…) y stock mínimo, y pulsa **Crear**. Empieza con existencia 0.
- *Registrar una entrada* (llegó material): escribe la cantidad en la fila del insumo y pulsa **Entrada**.
- *Registrar una salida* (se usó o se perdió material): escribe la cantidad y pulsa **Salida**. No permite sacar más de lo que hay.
- Las filas en amarillo con la etiqueta **En mínimo** indican que hay que reabastecer.
- *Eliminar*: quita un insumo del catálogo (pide confirmación).

**Productos** (menú *Productos*)
- Escribe el nombre del producto y, en cada insumo que use, la cantidad **por pieza**. Deja en blanco los que no use. Pulsa **Crear producto**. Un producto necesita al menos un insumo en su receta.

**Producción** (menú *Producción*)
- En la fila del producto escribe cuántas piezas se produjeron y pulsa **Registrar**. El sistema descuenta de inventario los insumos de la receta y suma las piezas al producto terminado.
- Si falta algún insumo, no se descuenta nada y se muestra un mensaje de error.
- La columna *Existencia* muestra el producto terminado disponible.

**Cerrar sesión**: botón arriba a la derecha.