# Mi organizador profesional — PWA

Versión web instalable del organizador personal para Ingeniería Civil, Música y Estudios.

## Archivos

- `index.html`: aplicación y lógica principal.
- `manifest.webmanifest`: identidad y parámetros de instalación PWA.
- `sw.js`: caché offline y manejo de clic en notificaciones.
- `icon-192.png`, `icon-512.png`: iconos de la aplicación.

## Ejecutar localmente

Se puede abrir `index.html` para revisar la interfaz, pero las funciones PWA, el Service Worker y las notificaciones requieren HTTPS (o `localhost`). Para instalar en Android, publica **todos los archivos de esta carpeta** en un alojamiento HTTPS.

## Publicar en GitHub Pages desde el navegador

1. Crea un repositorio en GitHub.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio, conservando sus nombres.
3. Abre `Settings` → `Pages`.
4. En `Build and deployment`, selecciona `Deploy from a branch`.
5. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio y abre la URL HTTPS generada.
7. En Android, abre esa URL con Chrome → menú ⋮ → `Instalar aplicación` o `Añadir a pantalla de inicio`.

## Uso y almacenamiento

Los registros se guardan en `localStorage` del navegador/dispositivo. No se sincronizan automáticamente entre laptop y teléfono. Usa `Exportar respaldo` en el dispositivo de origen y `Importar respaldo` en el otro dispositivo para transferirlos.

## Recordatorios y vibración: límite importante

Esta versión comprueba los recordatorios cada 15 segundos mientras la página está activa y también al volver a primer plano. Puede mostrar notificaciones del navegador cuando se concedió permiso, y solicitar vibración cuando el navegador y el dispositivo exponen esa función.

Una PWA estática **no puede garantizar alarmas locales ni vibración cuando está cerrada o detenida**. Para avisos fiables con la aplicación cerrada se requiere un servicio Push con backend y claves VAPID, o una aplicación Android nativa que programe alarmas del sistema. El código no utiliza `TimestampTrigger`, porque no es una API web interoperable/estable.

## Privacidad

La aplicación no envía tus registros a ningún servidor. Todo se conserva localmente en el navegador. El alojamiento HTTPS sirve únicamente los archivos estáticos.
