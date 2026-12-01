# Novedades de FactuCont

Cada publicación agrega una sección al inicio. La aplicación muestra las versiones
posteriores a la instalada cuando el usuario pulsa **Buscar actualizaciones**.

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
