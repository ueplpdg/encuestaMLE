# Encuesta MLE – Profesionales

Cuestionario web para arquitectos, ingenieros civiles y constructores. Forma parte del trabajo de titulación de Pablo Tadeo Sanango Jara (Maestría en Gerencia de Proyectos BIM, Universidad de Cuenca) sobre vigas de MLE (madera laminada encolada).

- La página se publica gratis con **GitHub Pages**.
- Las respuestas se guardan en una hoja de **Google Sheets** a través de **Google Apps Script**.

## Contenido del paquete

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La encuesta completa (página única) |
| `apps-script/Code.gs` | El receptor que escribe cada respuesta en Google Sheets |
| `README.md` | Esta guía |

**Importante:** antes de compartir el enlace hay que hacer las Partes 1 y 2. Mientras `SCRIPT_URL` esté vacío, la página funciona en **modo de prueba** y las respuestas quedan guardadas solo en el navegador de quien la responde.

---

## Parte 1 – Crear la hoja de respuestas (Google Sheets + Apps Script)

1. Entre a <https://sheets.google.com> con la cuenta de Google donde quiere recibir las respuestas y cree una hoja en blanco. Llámela, por ejemplo, **Respuestas Encuesta MLE Profesionales**.
2. Abra el menú **Extensiones → Apps Script**. Se abre el editor en una pestaña nueva.
3. Borre todo el código de ejemplo (`function myFunction() {}`).
4. Abra `apps-script/Code.gs` de este paquete, copie **todo** su contenido, péguelo en el editor y guarde con el ícono de disquete o con Ctrl + S.
5. *(Opcional, recomendado)* Haga una prueba:
   - Elija la función **probarEnvio** en la lista desplegable de arriba y pulse **Ejecutar**.
   - La primera vez Google pide permisos: **Revisar permisos** → elija su cuenta → **Configuración avanzada** → **Ir a … (no seguro)** → **Permitir**. El aviso aparece porque el script es suyo y no está verificado por Google; es normal.
   - Vuelva a la hoja: debe aparecer la pestaña **Encuesta profesionales** con una fila de prueba. Puede borrar esa fila después.
6. Publique el receptor:
   - Pulse **Implementar → Nueva implementación**.
   - En el engranaje ⚙ de "Seleccionar tipo", elija **Aplicación web**.
   - Descripción: `v1`.
   - **Ejecutar como:** Yo.
   - **Quién tiene acceso:** **Cualquier persona**. Esto es obligatorio; con otra opción, las respuestas no llegan.
   - Pulse **Implementar** y autorice si se lo pide.
7. Copie la **URL de la aplicación web**. Termina en `/exec` y tiene esta forma: `https://script.google.com/macros/s/AKfy…/exec`.
8. *(Comprobación)* Pegue esa URL en el navegador. Debe ver `{"ok":true,"mensaje":"Receptor de la Encuesta MLE activo"}`.

## Parte 2 – Conectar la página con la hoja

1. Abra `index.html` con un editor de texto (Bloc de notas, VS Code, o directamente en GitHub en la Parte 3).
2. Busque la línea:
   ```js
   const SCRIPT_URL = "";
   ```
3. Pegue su URL entre las comillas:
   ```js
   const SCRIPT_URL = "https://script.google.com/macros/s/AKfy…/exec";
   ```
4. Guarde el archivo.

## Parte 3 – Crear el repositorio nuevo y publicarlo (GitHub Pages)

1. Entre a <https://github.com> y pulse **+ → New repository**.
2. Ponga un nombre, por ejemplo `encuesta-mle-profesionales`, y elija visibilidad **Public**. En el plan gratuito, GitHub Pages solo funciona con repositorios públicos. Pulse **Create repository**.
3. En el repositorio vacío, pulse **uploading an existing file**.
4. Arrastre `index.html`, `README.md` y la carpeta `apps-script`, que es solo de respaldo y no afecta a la página. Pulse **Commit changes**.
   - Si no pegó la URL en la Parte 2, ábrala ahora en GitHub: `index.html` → ícono del lápiz ✏ → edite la línea `SCRIPT_URL` → **Commit changes**.
5. Vaya a **Settings → Pages** y configure:
   - **Source:** Deploy from a branch.
   - **Branch:** `main` y carpeta `/ (root)`.
   - Pulse **Save**.
6. Espere uno o dos minutos y recargue. Aparecerá el enlace público:
   `https://SU-USUARIO.github.io/encuesta-mle-profesionales/`
   Ese es el enlace que se comparte por WhatsApp o correo.

## Parte 4 – Probar antes de difundir

1. Abra el enlace en el celular y en la computadora.
2. Responda la encuesta completa. Pruebe:
   - en B11, marcar "Otro" y escribir una madera;
   - en B19, "Sí, virtual", para que aparezca la pregunta del correo.
3. Revise la hoja: debe aparecer una fila nueva en **Encuesta profesionales**, con una columna por pregunta.
4. Repita con B5 = "No y no la usaría". La encuesta salta a "Motivo" y termina allí.
5. Borre las filas de prueba antes de enviar el enlace a los participantes.

## Cómo leer los resultados

- Cada fila es una respuesta. Las columnas `Fecha y hora` e `ID de respuesta` se crean solas.
- Las preguntas de calificación (B4, B7, B10, B12, B15, B17) tienen **una columna por fila**. Por ejemplo, `B10 Luces más frecuentes – 4 m` contiene un valor de 1 a 5, así que se puede sacar el promedio directamente.
- Las preguntas de selección múltiple (B8, B11, B13, B14) guardan las opciones separadas por `; `. Para contarlas use **Datos → Dividir texto en columnas** o la fórmula `=CONTAR.SI(rango;"*Vivienda*")`.
- Si una pregunta no se mostró porque la persona tomó otra ruta, su celda queda vacía.
- Para analizar los datos: **Archivo → Descargar → Microsoft Excel (.xlsx)**.

## Estructura de la encuesta

| Bloque | Preguntas |
|---|---|
| 1 – Perfil | B1 Profesión · B2 Años de experiencia · B3 Provincia · B4 Uso de programas |
| 2 – Experiencia con MLE | B5 ¿Ha usado MLE? → "No y no la usaría" salta a **B5.1 Motivos** y termina |
| 3 – Experiencia con estructuras de madera | B6 N.º de proyectos · B7 Frecuencia por elemento |
| 4 – Sus proyectos en madera *(nuevo)* | **B8** Tipos de edificación · **B9** Pisos máximos (se omite si marcó "Todavía no he usado…") · **B10** Luces más frecuentes (1–5) · **B11** Tipo de madera (+ **B11.1** si marca "Otro") · B12 Barreras |
| 5 – Modelado | B13 Representación en el modelo · B14 Fuente de propiedades |
| 6 – Información que necesita | B15 Importancia del dato · B16 Propósito del dato |
| 7 – Percepción | B17 Grado de acuerdo |
| 8 – Cierre | B18 ¿Usaría la familia? · B19 ¿Asistiría a la difusión? → si responde "Sí…", aparece **B20 Correo** |

## Cambios posteriores

- **Cambiar textos o preguntas:** edite `index.html` en GitHub (lápiz ✏ → Commit). La página se actualiza en uno o dos minutos. Las columnas nuevas se agregan solas al final de la hoja.
  - No cambie el `id` ni el `short` de una pregunta que ya tiene respuestas: se crearía otra columna.
- **Cambiar `Code.gs`:** en Apps Script, pulse **Implementar → Administrar implementaciones → ✏ Editar → Versión: Nueva versión → Implementar**. Así la URL se mantiene. Si crea una implementación nueva, la URL cambia y hay que actualizarla en `index.html`.

## Solución de problemas

| Problema | Causa y solución |
|---|---|
| Aparece "Modo de prueba" al final | `SCRIPT_URL` está vacío en el `index.html` publicado. Péguelo (Parte 2) y haga commit. |
| La encuesta dice "enviado" pero no llega nada a la hoja | 1) El acceso no es "Cualquier persona": vuelva a implementar con esa opción. 2) La URL no termina en `/exec` (no use la que termina en `/dev`). 3) Cambió el código sin crear una versión nueva. |
| Error 404 en el enlace de GitHub | Espere unos minutos. Revise que el archivo se llame exactamente `index.html` y que esté en la raíz del repositorio, no dentro de una carpeta. |
| Una persona perdió conexión a mitad del cuestionario | Sus respuestas quedan guardadas en su navegador: al volver a abrir el enlace las encuentra ya marcadas y solo pulsa «Siguiente». Los envíos que fallaron se reintentan solos. |
| Respuestas de prueba mezcladas con las reales | Bórrelas de la hoja; esto no afecta al formulario. |
