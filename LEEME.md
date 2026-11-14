# JG Clinic · Tienda online

## Archivos
| Archivo | Qué es |
|---|---|
| `index.html` | La tienda completa (portada, colecciones, producto, carrito, checkout, confirmación). Un solo archivo; se puede alojar en cualquier hosting estático (Netlify, Vercel, GitHub Pages, Hostinger…). |
| `gas/Code.gs` | Backend en Google Apps Script: catálogo, pedidos, comprobantes, correos, panel admin. |
| `gas/Admin.html` | Panel para editar precios, fotos, descripciones, concerns y pedidos. |
| `gas/WEB_CATALOGO.csv` | Catálogo ya curado (157 SKUs, nombres limpios, segmentados en las 5 necesidades). |

## Puesta en marcha (≈15 min)
1. **En tu Google Sheet de inventario**: Extensiones › Apps Script. Pegá `Code.gs`, creá un archivo HTML llamado `Admin` y pegá `Admin.html`.
   - Si tu hoja de inventario no se llama `Inventario`, cambiá `INVENTORY_SHEET` al inicio de `Code.gs`.
2. **Importá el catálogo curado**: Archivo › Importar › Subir `WEB_CATALOGO.csv` › *Insertar hojas nuevas*. Renombrá la pestaña a `WEB_CATALOGO`.
   (Si te saltás este paso, "Configurar tienda" arma el catálogo automático desde el inventario, pero con los nombres originales del Sheet).
3. Recargá el Sheet → menú **JG Tienda › Configurar tienda**. Crea `PEDIDOS`, `CONFIG_TIENDA` y te muestra el **token del panel admin**.
4. Completá **CONFIG_TIENDA**: WhatsApp, SINPE, IBAN, correo de avisos, costos de envío y (opcional) link de pago con tarjeta.
5. Completá **Precio_CRC** (IVA incluido) en `WEB_CATALOGO` o desde el panel admin. Sin precio el producto se muestra como "Precio en consulta" y el pedido queda para confirmar por WhatsApp.
6. **Implementar › Nueva implementación › Aplicación web** — Ejecutar como: *Yo* · Acceso: *Cualquier usuario*. Autorizá los permisos.
7. Copiá la URL `/exec` en `CONFIG.API_URL` dentro de `index.html` y subí el archivo a tu hosting.
8. Panel admin: `<URL /exec>?page=admin` + token.
9. (Opcional) **JG Tienda › Activar sincronización cada hora** para que el stock siga a la hoja de inventario.

## Cómo fluyen los datos
- **Stock**: se lee de la columna *Inventory* del inventario. La tienda no descuenta inventario; registrá la salida como siempre al despachar.
- **Precios**: se recalculan en el servidor al crear el pedido (el navegador no puede alterarlos).
- **Cambios en el Sheet o panel** se publican al instante (la caché se limpia sola al editar).
- **Productos nuevos** del inventario entran a `WEB_CATALOGO` con clasificación automática; revisalos en el panel (filtro *Por revisar*).

## Decisiones tomadas sobre el catálogo (revisables en el panel)
- **Ocultos (18)**: Serecur y Forebrain (no son skincare); 3 duplicados (T002, BES017, A0380002); 13 productos sin marca o descripción identificable (Blend/Naked Nuevo, Proven, Light/Medium Tint, Intense Dry Touch, Enzyme Peeling, Exfoliating Night Gel, Double Correction, Treatment Moisturizer, Etern, Tint du Soleil, EGF Value Set).
- **Con aviso de consulta médica**: Zudenina PB y F, Alopexil, Cosmelan 2, Dermamelan 2.
- **SKUs dañados por Sheets** (`8.10169E+16`, `8.42875E+17`): Color Balm Savana y Kit Madre. Corregí el SKU real en ambas hojas.
- **Cicaplast** tiene inventario negativo (-4): se muestra como agotado.

## Pago con tarjeta
El checkout redirige al `cardPaymentUrl` con `?ref=<pedido>&amount=<total>`. Para cobro integrado (Tilopay, ONVO, etc.) hace falta una cuenta y credenciales de prueba del procesador; con eso se agrega la confirmación automática del pago.
