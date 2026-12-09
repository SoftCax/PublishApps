# Novedades de FactuCont

Cada publicación agrega una sección al inicio. La aplicación muestra las versiones
posteriores a la instalada cuando el usuario pulsa **Buscar actualizaciones**.

## 1.0.0.4 — 08/12/2026
- **La numeración de prueba ya no se mezcla con la de producción.** Cada empresa guarda
  series y correlativos independientes para Producción (F001/B001…) y para Prueba
  (F999/B999/FC99/BC99…).
- En la ficha de la empresa, al marcar **Prueba** o **Producción** se muestran y editan las
  series de ese ambiente; cambiar de ambiente no altera las del otro.
- La emisión individual, la emisión masiva, las notas de crédito/débito, las
  retenciones/percepciones y la plantilla de carga masiva usan la serie y el correlativo
  del ambiente activo.
- El historial muestra la columna **Ambiente**, lo indica en el detalle y lo incluye al
  exportar a Excel. Los comprobantes anteriores quedan marcados como Producción.
- WhatsApp: al iniciar el gateway se cierran los procesos antiguos que dejaban el puerto
  21465 ocupado; si ya hay un gateway de FactuCont en marcha se reutiliza, y el error
  muestra el detalle del registro. El gateway se apaga solo cuando la aplicación se cierra.
- Pruebas nuevas de numeración por ambiente, series de prueba e historial.

## 1.0.0.3 — 01/12/2026
- El PDF se genera con **MigraDoc + PDFsharp** (licencia MIT), la misma tecnología que usa
  ContaPlus, con tipografías del sistema. Ya no depende de la fuente Lato ni de archivos de
  fuentes empaquetados, así que funciona en cualquier equipo con Windows.
- El paquete de la aplicación baja unos **12 MB** (se retiran QuestPDF, `questpdf_skia` y `questpdf_qpdf`).
- **El código QR vuelve a salir** en el PDF (antes aparecía el texto «Image has no valid type»).
- **El total es el precio por la cantidad**: si vende un producto de 65.00, el comprobante
  totaliza 65.00 exactos (antes quedaba 64.99 por el redondeo del valor unitario). El PDF
  muestra V.UNIT y P.UNIT en A4.
- Al regenerar el PDF de una **boleta** desde el historial ahora dice «BOLETA ELECTRÓNICA»
  (antes decía factura).
- **Carga masiva**: en la plantilla basta `item_precio_unitario`; el total de la línea es
  precio × cantidad y el valor unitario se calcula solo. Si se llenan los dos, manda el precio.
- El IGV se toma de la **configuración de la empresa** (18 %, 10,5 % o sin IGV en el RUS),
  también en la carga masiva y en la importación de productos. En el RUS las líneas se
  emiten como exoneradas.
- Pruebas nuevas del PDF: tamaño de página A4 y ticket, texto del comprobante, cronograma
  de pagos, logo inexistente, comprobantes de muchas líneas, QR, importes y fuente incrustada.

## 1.0.0.2 — 01/12/2026
- Corregido el error "The text uses font families that are not available: Lato" al generar el
  PDF. QuestPDF 2026.9 ya no usa las fuentes del sistema por defecto y el archivo de la fuente
  no llegaba en la instalación; ahora el PDF usa **Segoe UI** del sistema.

## 1.0.0.1 — 01/12/2026
- Si el PDF no se generó al emitir, el historial permite regenerarlo: el botón **PDF**
  aparece como **Generar PDF**.
- Si el logo no se puede leer, el PDF se genera sin logo en lugar de fallar.
- El error del PDF se reintenta una vez, se muestra al emitir y queda en `Logs\pdf.log`.
- WhatsApp: se usa la versión de WhatsApp Web, lo que evita el cierre 405 y permite
  generar el QR.
- WhatsApp: botones **Generar QR nuevo**, **Iniciar servicio** y **Ver log**.
- Icono de la aplicación, del instalador y de los accesos con el logo de FactuCont.

## 1.0.0.0 — 30/11/2026
- Primera versión: facturación electrónica ante SUNAT con facturas, boletas, notas de
  crédito y notas de débito.
- Emisión individual y carga masiva desde Excel, con validación por fila.
- Clientes, productos y configuración de empresa con series y numeración.
- Historial con filtros, exportación a Excel y reenvío de comprobantes.
- Representación impresa en A4 o ticket, con logo, QR y hash.
- Envío por correo con adjuntos PDF, XML y CDR seleccionables y mensaje propio.
- Envío por WhatsApp, vinculación por QR y adjuntos seleccionables.
- Licencia por equipo con activación en línea.
- Actualizaciones desde Acerca de, accesos directos y datos en %LOCALAPPDATA%.
