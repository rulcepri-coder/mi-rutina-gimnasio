# Mi Rutina de Gimnasio — PWA

Paquete listo para publicar con **GitHub Pages**.

## Archivos

- `index.html` — aplicación completa.
- `manifest.webmanifest` — configuración de instalación PWA.
- `sw.js` — funcionamiento offline / caché.
- `icons/` — iconos para Android, iPhone y escritorio.
- `.nojekyll` — evita procesamiento innecesario de Jekyll.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo: `mi-rutina-gimnasio`.
2. Sube **todo el contenido de esta carpeta a la raíz del repositorio**.
3. En GitHub abre:
   **Settings → Pages**.
4. En **Build and deployment**, elige:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Pulsa **Save**.
6. Espera a que GitHub publique la web. La URL tendrá este formato:

   `https://TU-USUARIO.github.io/mi-rutina-gimnasio/`

GitHub Pages sirve la web por HTTPS, requisito para que el Service Worker y la PWA funcionen correctamente.

## Instalarla en el móvil

### Android / Chrome
Abre la URL publicada y utiliza:
**Menú → Instalar aplicación** o **Añadir a pantalla de inicio**.

### iPhone / Safari
Abre la URL publicada en Safari:
**Compartir → Añadir a pantalla de inicio**.

## Uso sin conexión

Después de abrir la aplicación publicada al menos una vez, el Service Worker guarda la app para que pueda seguir abriéndose aunque no tengas conexión.

## Dónde se guardan los entrenamientos

Los pesos, repeticiones, series y notas se guardan con `localStorage` en el navegador del dispositivo.

Eso significa:

- Permanecen al cerrar y volver a abrir la PWA.
- No se sincronizan todavía entre móviles.
- Borrar los datos del sitio/navegador puede eliminar el historial.
- Cambiar la URL del repositorio crea un origen distinto y el historial anterior no se traslada automáticamente.

## Actualizaciones

Cuando cambies archivos y los vuelvas a subir a GitHub, el Service Worker puede conservar temporalmente una versión anterior en caché.  
Si haces cambios importantes en el futuro, cambia en `sw.js`:

`const CACHE_NAME = "mi-rutina-v1";`

por ejemplo a:

`const CACHE_NAME = "mi-rutina-v2";`

para forzar la actualización del caché.

## Nota de seguridad sobre la espalda

La aplicación conserva el aviso incluido en la rutina: sigue la pauta del fisioterapeuta y detén/modifica ejercicios si aumentan claramente el dolor o aparecen síntomas neurológicos.
