# Snack-Univo — Máquina Expendedora de Refrigerios

## Integrantes
* **Juan José Saravia Soto** — Código: `U20260774`
* **Didier Humberto Zamora Palacios** — Código: `U20260716`
* **Jeferson Isai Ramirez Mata** — Código: `U20261005`
* **Manuel De Jesús Villalobos Meza** — Código: `U20260797`

## Descripción del Proyecto
Aplicación para gestionar el inventario, catálogo y ventas de una máquina expendedora de refrigerios (**Snack-Univo**), desarrollada con TypeScript e interfaces tipadas. Incluye una versión de consola con operaciones CRUD y persistencia en JSON, y una versión web con formularios, búsqueda y filtrado de productos, cálculo de ingresos y unidades vendidas, y actualización del DOM a partir de un catálogo inicial de al menos seis registros.

## Reglas Principales
* Acepta cantidades enteras mayores que cero.
* No vende más unidades que las disponibles.
* Las reposiciones de inventario no generan ingresos; cambiar el precio de un producto no altera las ventas anteriores.

## Instrucciones de Ejecución

### Versión de Consola
1. Compilar el código TypeScript:
   ```bash
   npx tsc
   ```
2. Ejecutar el archivo compilado de consola:
   ```bash
   node dist/consola.js
   ```

## Registro de Pruebas

| Caso | Datos Utilizados | Resultado Esperado | Resultado Obtenido / Evidencia |
| :--- | :--- | :--- | :--- |
| **Consultar productos (Consola)** | Archivo JSON inicial con 6 registros | Muestra el catálogo completo con ID, nombre, categoría, precio y stock | **Aprobado.** Se listaron los 6 productos correctamente en consola. |
| **Crear producto (Consola)** | ID: `SNK-07`, Nombre: `"Refresco"`, Categoría: `"Bebidas"`, Precio: `0.75`, Stock: `10` | Registra el nuevo producto y actualiza el archivo JSON | **Aprobado.** Producto agregado y visible al consultar el catálogo. |
| **Actualizar producto (Consola)** | ID: `SNK-02`, Nuevo precio: `0.70`, Nuevo stock: `15` | Actualiza los datos del producto sin alterar ventas previas | **Aprobado.** Valores actualizados correctamente en el JSON. |
| **Eliminar producto (Consola)** | ID: `SNK-07` | Elimina el producto del inventario y guarda el cambio en JSON | **Aprobado.** El registro fue eliminado del catálogo. |
| **Compra válida (Consola y Web)** | Producto: `SNK-01` (`$0.75`, stock `12`), Cantidad: `2` | Descuenta 2 del stock, suma `$1.50` a ingresos y registra movimiento | **Aprobado.** Stock quedó en `10`, ingresos en `$1.50` e historial actualizado. |
| **Compra sin stock suficiente** | Producto: `SNK-06` (`Chocolate con Maní`, stock `0`), Cantidad: `1` | Rechaza la venta con mensaje de error y no altera inventario ni ingresos | **Aprobado.** Mostró mensaje de stock insuficiente sin modificar datos. |
| **Cantidad inválida** | Producto: `SNK-03`, Cantidad: `0` o `-1` | Rechaza la operación solicitando una cantidad mayor a cero | **Aprobado.** Mostró mensaje de validación sin ejecutar operación. |
| **Reposición de inventario** | Producto: `SNK-06` (stock `0`), Cantidad: `5` | Incrementa stock a `5`, registra reposición y mantiene ingresos sin cambios | **Aprobado.** Stock subió a `5` e ingresos se mantuvieron intactos. |
| **Búsqueda y filtro en Web** | Búsqueda: `"Agua"` / Filtro: `"Agotados"` | Filtra dinámicamente los productos mostrados en el catálogo | **Aprobado.** Se mostraron únicamente los productos coincidentes. |

## Resumen de Aportes por Integrante

| Integrante | Código | Aportes Principales | Commits / Cambios Identificables |
| :--- | :--- | :--- | :--- |
| **Manuel De Jesús Villalobos Meza** | `U20260797` | Estructura de interfaz web (`index.html`), estilos (`estilos.css`), catálogo inicial JSON y redacción de documentación (`README.md`). | `feat: estructura html y estilos css`, `docs: documentacion readme y pruebas` |
| **Juan José Saravia Soto** | `U20260774` | Definición de interfaces TypeScript (`Producto`, `Movimiento`), lógica de compras, reposiciones y validaciones de negocio. | `feat: interfaces y logica de inventario`, `feat: validaciones de compra y reposicion` |
| **Didier Humberto Zamora Palacios** | `U20260716` | Desarrollo de la versión de consola, menú interactivo, operaciones CRUD y persistencia en JSON. | `feat: version consola y operaciones crud`, `feat: persistencia en archivo json` |
| **Jeferson Isai Ramirez Mata** | `U20261005` | Conexión de TypeScript con el DOM, renderizado dinámico de catálogo e historial, y filtros de búsqueda en web. | `feat: renderizado dom y filtros web`, `fix: integracion de eventos e historial` |