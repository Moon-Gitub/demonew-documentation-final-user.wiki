# Crear venta – Paso a paso (detalle)

Esta página describe con **máximo detalle** el flujo de **Crear venta** (punto de venta): búsqueda de productos, uso de código de balanza, listas de precio y cobro.

---

## Acceso

- **Ruta:** Ventas → Crear venta  
- **Perfil:** Administrador y Vendedor  
- **Requisito:** el usuario debe tener al menos una **lista de precio** asignada (en Empresa → Usuarios). Si solo ve una lista y necesita más, el Administrador debe asignarlas y el usuario debe cerrar sesión y volver a entrar.

---

## Antes de cargar ítems

1. **Cliente (opcional):** si la venta es a un cliente con cuenta corriente o quiere registrar la venta a nombre de alguien, seleccione el cliente en el campo correspondiente. Si no, deje “Consumidor final” o “Mostrador”.
2. **Lista de precio:** elija la lista con la que cobrará en esta venta (ej.: Precio Público, Empleados, Trabajadores Valle Grande). Solo se muestran las listas que el Administrador le asignó a su usuario. El precio de cada producto se calculará según esta lista (precio base + descuento % si la lista lo tiene).

---

## Cargar productos

Hay varias formas de agregar productos al ticket.

### Por código de barras o búsqueda por nombre

1. Ubique el campo de búsqueda (suele decir “Código” o “Producto” o tener un ícono de lupa).
2. Escriba el **código de barras** del producto o parte del **nombre** del producto.
3. Aparecerá una lista de productos que coinciden; seleccione el que corresponda.
4. El producto se agrega a la grilla con **cantidad 1** (o la que esté por defecto). Si necesita más unidades, cambie la cantidad en la fila del producto.
5. El **precio unitario** y el **total** de la fila se calculan solos según la lista de precio elegida.

### Por código de balanza (ticket de balanza)

Si usa **balanza** y el producto tiene un **código de barras impreso por la balanza**:

1. En el mismo campo de búsqueda, **escanee** el código del ticket de la balanza o **pegue** el código si lo tiene en otro lado.
2. El sistema interpreta el código según los **Formatos de Balanza** configurados en Empresa → Formatos de Balanza:
   - Detecta el **prefijo** del código (ej.: 20, 21, 20000).
   - Extrae el **ID de producto** y la **cantidad** (peso en kg o unidades, según el formato).
   - Si el formato indica **peso**, la cantidad se calcula a partir del código (ej.: gramos divididos por 1000 = kg).
   - Si el formato indica **unidad**, se carga cantidad fija (normalmente 1).
3. El producto se agrega a la grilla con la **cantidad** obtenida del código (o 1 si es por unidad).
4. El **precio unitario** se calcula según la lista de precio; el total de la fila = precio unitario × cantidad.

**Importante:** el **ID de producto** que trae el código debe existir en Administrar Productos. Si la balanza imprime un código con un ID que no está cargado, el sistema no podrá cargar el producto. En ese caso debe dar de alta el producto con ese ID o ajustar el formato de balanza (Administrador).

### Cambiar cantidad o precio manualmente

- **Cantidad:** en la grilla suele haber una columna “Cantidad”; puede editarla para aumentar o disminuir las unidades (o el peso) del ítem.
- **Precio:** según configuración, el precio puede ser solo de lectura (calculado por la lista) o editable. Si puede editarlo, tenga en cuenta que al cambiar la lista de precio los precios se recalculan (ver más abajo).

---

## Cambiar la lista de precio en medio de la venta

Si después de cargar varios productos se da cuenta de que debe usar **otra lista de precio** (ej.: pasó de Precio Público a Empleados):

1. Cambie la **lista de precio** en el selector (radio o desplegable de listas).
2. El sistema **recalcula automáticamente** los precios de **todos** los ítems ya cargados:
   - Nuevo precio unitario según la nueva lista (base + descuento % si aplica).
   - Nuevo total por fila y nuevo **total general** de la venta.
3. No es necesario volver a cargar los productos; solo verifique que los montos sean los correctos antes de cobrar.

---

## Ver total y cobrar

1. El sistema muestra el **total** de la venta (suma de los totales de cada fila).
2. Puede haber campos para **descuento global** o **observaciones** (según implementación).
3. Para **cobrar**:
   - Seleccione o registre el **medio de pago** (efectivo, tarjeta, Mercado Pago, etc.). Los medios disponibles se configuran en Empresa → Cargar Medios de Pago.
   - Ingrese el monto cobrado si aplica (o confirme que coincide con el total).
   - Confirme o finalice la venta (botón “Cobrar”, “Finalizar”, “Guardar venta”, etc.).
4. Al confirmar:
   - La venta queda registrada.
   - El **stock** de los productos se descuenta.
   - Si eligió un cliente con cuenta corriente y la venta es “a cuenta”, el saldo del cliente aumenta (débito).

---

## Errores frecuentes y qué revisar

| Problema | Qué revisar |
|----------|-------------|
| No ve todas las listas de precio | El Administrador debe asignarle más listas en Empresa → Usuarios; luego cerrar sesión y volver a entrar. |
| El código de balanza no carga el producto | Que el producto exista en Administrar Productos con el ID que trae el código; que el prefijo del código coincida con un Formato de Balanza activo en Empresa → Formatos de Balanza. |
| El precio no cambia al cambiar la lista | Debe elegir otra lista en el selector; el sistema recalcula solo al cambiar la lista seleccionada. |
| No puede cobrar / no hay medios de pago | El Administrador debe cargar medios de pago en Empresa → Cargar Medios de Pago. |

---

## Resumen del flujo

1. Elegir cliente (opcional) y lista de precio.  
2. Cargar productos por código, nombre o código de balanza.  
3. Ajustar cantidades si hace falta.  
4. Si cambia la lista, el sistema recalcula todos los precios.  
5. Ver total y cobrar con el medio de pago correspondiente.  
6. Al confirmar, la venta se registra y el stock se descuenta.

Para **listas de precio** y **formatos de balanza**, ver [Empresa](Empresa). Para **administración de ventas** y **presupuestos**, ver [Ventas](Ventas).
