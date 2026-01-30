# Ventas

En esta sección se describe todo lo relacionado con **ventas**: administración de ventas, presupuestos, crear venta (punto de venta), productos vendidos e informes. Es el núcleo operativo del día a día.

---

## Administración de ventas (Adm. ventas)

**Ruta:** Ventas → Adm. ventas  
**Perfil:** Administrador y Vendedor

Aquí se **listan y gestionan las ventas** ya realizadas:

- Ver ventas por fecha, cliente, caja, usuario.
- Ver detalle de cada venta (ítems, precios, total, medio de pago).
- Anular o modificar ventas (según permisos y diseño: a veces solo anulación, a veces edición limitada).
- Filtrar y exportar (Excel, PDF) si está disponible.

Es la pantalla de consulta y control de todo lo vendido.

---

## Presupuestos (Adm. presupuestos)

**Ruta:** Ventas → Adm. presupuestos  
**Perfil:** solo Administrador

Los **presupuestos** son cotizaciones o ventas en borrador que aún no se cobraron o no se convirtieron en venta definitiva. En esta pantalla se:

- Listan los presupuestos.
- Ven detalle (cliente, ítems, total).
- Convierten en venta (si el cliente acepta).
- Editan o eliminan presupuestos.

Para **crear** un presupuesto suele haber una opción “Presupuesto” o “Crear presupuesto” (por ejemplo desde Ventas → Crear presupuesto o desde Crear venta eligiendo “Presupuesto” en lugar de “Venta”).

---

## Crear venta (punto de venta / caja)

**Ruta:** Ventas → Crear venta  
**Perfil:** Administrador y Vendedor

Es la pantalla principal para **cargar una venta** en el momento: el punto de venta (POS).

### Pasos habituales

1. **Cliente (opcional):** seleccionar cliente si hay cuenta corriente o se quiere registrar la venta a nombre de alguien. Si no, venta “mostrador” o “consumidor final”.
2. **Lista de precio:** elegir la lista con la que se cobra en esta venta (Precio Público, Empleados, etc.). Solo se muestran las listas asignadas al usuario (ver [Empresa – Usuarios](Empresa#usuarios)).
3. **Cargar productos:**
   - **Por código o nombre:** escribir código de barras o parte del nombre y elegir el producto en la lista; se agrega con cantidad 1 (o la que se indique).
   - **Por código de balanza:** si tiene balanza, puede pegar o escanear el código del ticket. El sistema interpreta el código según los **Formatos de Balanza** (ver [Empresa – Formatos de Balanza](Empresa#formatos-de-balanza)) y carga producto y cantidad (peso o unidades).
4. **Cantidad:** ajustar cantidad o peso por ítem si hace falta.
5. **Precios:** los precios se calculan solos según la lista elegida (precio base + descuento % si la lista lo tiene). Si se cambia la lista en medio de la venta, el sistema puede **recalcular** los precios de todos los ítems ya cargados.
6. **Total:** el sistema muestra el total de la venta.
7. **Cobrar:** registrar el cobro (efectivo, tarjeta, Mercado Pago, etc.) y completar la venta. La venta queda registrada y el stock se descuenta.

### Detalles importantes

- **Listas de precio:** si un vendedor solo ve una lista, el Administrador debe asignarle más listas en Empresa → Usuarios y el usuario debe cerrar sesión y volver a entrar.
- **Balanza:** los códigos de balanza deben coincidir con un formato configurado en Empresa → Formatos de Balanza y el ID de producto debe existir en Administrar Productos.
- **Combos:** si hay combos, al elegir un combo se cargan los ítems del combo con su precio.

---

## Productos vendidos

**Ruta:** Ventas → Productos Vendidos  
**Perfil:** solo Administrador

Reporte o listado de **qué productos se vendieron** en un período (y a veces cantidad, monto, comparado con otro período). Sirve para análisis de ventas y reposición.

---

## Informe de rentabilidad

**Ruta:** Ventas → Informe rentabilidad  
**Perfil:** solo Administrador

Muestra la **rentabilidad** de las ventas: generalmente compara precio de venta vs. precio de compra (costo) por producto o por venta, y calcula margen o ganancia. Útil para ver qué productos o ventas dejan más margen.

---

## Informe de ventas

**Ruta:** Ventas → Informe de ventas  
**Perfil:** solo Administrador

Informe de **ventas por categoría, proveedor u otro criterio** (según implementación). Sirve para ver desempeño por línea o por proveedor.

---

## Resumen por pantalla

| Pantalla | Uso principal |
|----------|----------------|
| Adm. ventas | Ver, filtrar, anular/editar ventas realizadas. |
| Adm. presupuestos | Gestionar presupuestos y convertirlos en venta. |
| Crear venta | Cargar venta en el momento (lista, productos, cobro). |
| Productos Vendidos | Ver qué productos se vendieron. |
| Informe rentabilidad | Analizar margen/ganancia. |
| Informe de ventas | Ventas por categoría/proveedor. |

Para una **guía paso a paso** de Crear venta (búsqueda, código de balanza, cambio de lista, cobro), ver [Crear venta – Paso a paso](Crear-venta-paso-a-paso). Para **listas de precio** y **formatos de balanza**, ver [Empresa](Empresa). Para **cobro con Mercado Pago**, ver [Integraciones y cobro](Integraciones-y-cobro). Para **caja y cierres**, ver [Cajas](Cajas).
