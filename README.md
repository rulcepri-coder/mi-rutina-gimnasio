# Mi Rutina de Gimnasio — PWA v2

## Mejoras incluidas

- Botón **Iniciar entrenamiento**: el cronómetro general ya no comienza al abrir la app.
- Botón **Finalizar y guardar**: registra el entrenamiento y detiene el tiempo.
- Al guardar:
  - se conserva el entrenamiento en el historial;
  - se limpian los checks;
  - permanecen los últimos kg y repeticiones como referencia para la siguiente sesión.
- Apartado **Historial y progreso**.
- Comparativas de las últimas 8 semanas:
  - tiempo total;
  - repeticiones;
  - volumen registrado (kg × reps).
- Comparativa por ejercicio:
  - peso máximo;
  - repeticiones completadas;
  - tiempo aproximado dedicado al ejercicio.
- Cabecera con **semana actual**, rango de fechas y estado de los entrenamientos A/B/C.
- Posibilidad de **añadir ejercicios extra** durante una sesión.
- Migración de registros básicos de la versión anterior cuando sea posible.

## Cómo actualizar el repositorio existente

Sustituye en la raíz del repositorio los archivos de la versión anterior por los de este paquete y haz un commit.

Los principales archivos que cambian son:

- `index.html`
- `sw.js`
- `manifest.webmanifest`

También puedes volver a subir `icons/` y `.nojekyll`.

GitHub Pages desplegará automáticamente la actualización.

## Caché de la PWA

El Service Worker ahora utiliza `mi-rutina-v2`, de modo que la aplicación puede descartar la caché de la versión anterior.

Si el móvil siguiera mostrando temporalmente la versión antigua, cierra completamente la PWA, vuelve a abrir la URL en el navegador y recarga una vez.

## Datos

Los datos continúan almacenándose en `localStorage` bajo la misma URL de GitHub Pages. Actualizar los archivos del repositorio no debería borrar los registros del navegador.

## Tiempo por ejercicio

El tiempo por ejercicio es aproximado: comienza con la primera interacción registrada en ese ejercicio y termina al marcar su última serie. Sirve para comparar tendencias entre semanas.
