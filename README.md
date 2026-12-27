# Editor de CV

Generador de CV en formato Harvard. Se edita directamente sobre la hoja y se descarga en PDF. Es un único archivo HTML, sin instalación ni servidor.

## Uso

1. Abre `index.html` en el navegador.
2. Pulsa **Importar** para cargar tus datos (`.json`), o escribe sobre la plantilla vacía.
3. Haz clic en cualquier texto para editarlo.
4. Pulsa **Descargar PDF** y elige "Guardar como PDF". Desmarca "Encabezados y pies de página".
5. Pulsa **Exportar** para guardar una copia de tus datos (`cv-datos.json`).

| Acción | Cómo |
|---|---|
| Añadir entrada o viñeta | Botones **+ entrada** y **+ viñeta** |
| Nueva viñeta debajo | `Enter` |
| Borrar una viñeta vacía | `Retroceso` |
| Quitar una entrada | Botón **×** al pasar el ratón por encima |

## Tus datos

- Se autoguardan en el navegador (`localStorage`). Se pierden si borras los datos de navegación.
- El archivo exportado es tu copia de seguridad. Si aparece "Cambios sin exportar", vuelve a exportar.
- El contenido del CV no se envía a ningún servidor. La página solo pide a Google Fonts la fuente de la barra.
- No subas tus archivos `.json` a un repositorio público. Puedes añadir `*.json` al `.gitignore` de la carpeta del editor.

## Compatibilidad

Probado en Chromium. Requiere un navegador actualizado con soporte para `contenteditable="plaintext-only"`. No se ha probado en Firefox ni Safari.

## Limitaciones

- Las secciones son fijas: se pueden renombrar, pero no añadir, quitar ni reordenar desde la página.
- Las entradas tampoco se pueden reordenar.
- La importación admite archivos de hasta 200 KB, con un máximo de 50 elementos por lista.
