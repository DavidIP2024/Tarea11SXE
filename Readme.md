### Ejercicio 1. Dependencias de Facturación

Al instalar el módulo Facturación (`account`), se instalaron las siguientes dependencias:

- `onboarding`
- `product`
- `analytic`
- `portal`
- `digest`

El módulo `base_setup` también figura como dependencia, pero ya estaba instalado antes de instalar Facturación.

## Ejercicio 2. Configuración de la empresa

### 1. Datos de la empresa

Configuré los datos de ParguelaPlus S.L., incluyendo el NIF, la dirección, el teléfono, el correo, la página web y la moneda EUR.
![Datos1.png](Capturas/Datos1.png)


### 2. Ajustes de facturación

Comprobé la localización fiscal de España, el plan contable de PYMEs y los impuestos predeterminados del 21 % para ventas y compras.
![Datos2.png](Capturas/Datos2.png)


### 3. Cuenta bancaria

Configuré el diario bancario con el IBAN indicado en la hoja Empresa.
![Datos3.png](Capturas/Datos3.png)


### 4. Diseño de las facturas

La configuración del diseño de las facturas se realizará al generar la primera factura, comprobando que aparecen correctamente los datos de ParguelaPlus S.L.

### 5. Funciones contables

Activé el permiso para mostrar todas las funciones contables, permitiendo acceder a las opciones contables necesarias para la tarea.
![Datos4.png](Capturas/Datos4.png)
![Datos5.png](Capturas/Datos5.png)

## 5. Importar contactos y productos

### 1. Etiquetas de contacto

Creé e importé las 13 etiquetas necesarias para clasificar los clientes y proveedores.
![Datos7.png](Capturas/Datos7.png)


### 2. Empresas y autónomos

Importé los 8 clientes y los 5 proveedores, incluyendo sus datos principales y las etiquetas correspondientes.

![Datos6.png](Capturas/Datos6.png)
![Datos8.png](Capturas/Datos8.png)
### 3. Personas de contacto

Importé las 12 personas de contacto y las asocié con sus respectivas empresas.
![Datos9.png](Capturas/Datos9.png)

### 4. Categorías de producto y cuentas contables

Creé e importé las seis categorías de productos: Hardware, Periféricos, Redes, Formación, Software y Servicios.

Configuré las cuentas contables correspondientes:

- Hardware, Periféricos, Redes, Formación y Software: ingresos `700000` y gastos `600000`.
- Servicios: ingresos `705000` y gastos `600000`.
![Datos10.png](Capturas/Datos10.png)
![Datos11.png](Capturas/Datos11.png)

### 5. Productos

Importé los 13 productos en Odoo con sus precios, costes, categorías, impuestos y proveedores correspondientes.
![Datos12.png](Capturas/Datos12.png)

### 6. Ajustes manuales de productos

Configuré la unidad de medida del producto SV-001 como horas y añadí al KIT-001 los cuatro productos que forman el pack, según la hoja Composición de packs.

El pack tiene un precio de venta de 1.199 €.

## 6. Facturas emitidas y recibidas

### 1. Facturas emitidas

Creé las seis facturas emitidas de octubre, respetando la numeración, los productos y los impuestos correspondientes.
![Datos16.png](Capturas/Datos16.png)


### 2. Facturas recibidas

Registré las cinco facturas de proveedores utilizando sus referencias originales y comprobando que los importes coincidieran con el enunciado.
![Datos17.png](Capturas/Datos17.png)


## Comparación y verificación de las exportaciones

| Tipo de datos | Registros esperados | Registros exportados | Observaciones |
|---|---:|---:|---|
| Clientes | 8 | 8 | Se han exportado los 8 clientes. |
| Proveedores | 5 | 5 | Se han exportado los 5 proveedores. Algunos campos de contacto y dirección aparecen vacíos. |
| Personas de contacto | 12 | 11 | Falta 1 persona de contacto respecto a los datos esperados. |
| Productos | 13 | 13 | 11 productos aparecen con la referencia interna vacía, precio de venta de 1 € y coste de 0 €. |
| Facturas emitidas | 6 | 6 | Todas aparecen en estado «Registrado». El importe total exportado es de 10.507,25 €. |
| Facturas recibidas | 5 | 5 | Todas aparecen en estado «Registrado». El importe total exportado es de -10.089,32 €. |

**Comprobación de importes:**

- Total de facturas emitidas: **10.507,25 €**.
- Total de facturas recibidas: **-10.089,32 €**.

Los importes negativos de las facturas recibidas corresponden al signo utilizado por Odoo en la exportación.

## 8. Copia de seguridad final

- **Fichero entregado:** `real.zip`
- **Fecha de realización:** 01/12/2026
- **Formato:** ZIP (base de datos y filestore).
- **Destino:** Aula virtual.

La copia de seguridad se ha realizado desde el gestor de bases de datos de Odoo. Se ha guardado para la entrega y como punto de restauración para la UD3.

## 9. Incidencias

| Fecha | Síntoma | Causa | Solución |
|---|---|---|---|
| 24/11/2026 | Error al iniciar Docker Compose. | La estructura del archivo `docker-compose.yml` no estaba correctamente organizada. | Se corrigió la indentación y la ubicación de los servicios. |
| 24/11/2026 | Dificultad para acceder a algunas aplicaciones de Odoo. | Algunas aplicaciones todavía no estaban instaladas o activadas. | Se instalaron y activaron los módulos necesarios. |
| 26/11/2026 | Dificultad para localizar algunos campos de información técnica de los módulos. | La información no aparecía directamente en la vista inicial. | Se accedió a la ficha de información del módulo. |
| 01/12/2026 | Diferencias detectadas al revisar la exportación de contactos y productos. | La exportación contiene 11 personas de contacto en lugar de las 12 esperadas y varios productos aparecen sin referencia interna. | Se identificaron los registros que necesitan una revisión adicional. |

## 10. Declaración de uso de IA

Durante la realización de esta tarea se ha utilizado **ChatGPT (OpenAI)** como herramienta de apoyo.

Se ha utilizado para:
- Resolver dudas sobre la configuración de Odoo 19 y Docker Compose.
- Recibir ayuda para localizar opciones y configurar los módulos.
- Orientar la creación de clientes, proveedores, contactos, productos y facturas.
- Revisar las exportaciones y organizar la documentación del README.
- Resolver errores y comprender los pasos necesarios para realizar la copia de seguridad.

Las respuestas de la IA se han utilizado como orientación. He realizado los pasos en mi propio entorno de Odoo, comprobado los resultados y adaptado las indicaciones a los requisitos de la actividad.