# Cambios de esta versión

- Se completó el paquete PWA: manifest, Service Worker e iconos 192/512.
- Se añadió caché de archivos principales para abrir la aplicación sin conexión después de la primera carga.
- Se corrigió la navegación para llevar la vista seleccionada al inicio.
- Se reforzó la normalización de datos guardados e importados para reducir errores y evitar contenido HTML no confiable en campos dinámicos.
- Se añadió migración de cursos antiguos y guardado de la migración.
- Se corrigió el alta de recordatorios para validar y guardar el título.
- Se retiró el uso de `TimestampTrigger`, que no es una base fiable para alarmas programadas en navegadores comunes.
- Se aclaró que los recordatorios se comprueban mientras la aplicación está abierta o vuelve a primer plano; no se garantizan alarmas locales ni vibración con la aplicación cerrada.
- Se mejoró el respaldo JSON con fecha y confirmación antes de reemplazar registros.
- Se ajustó el horario sugerido de recordatorios: después de cenar a las 20:00, evitando el bloque de cena.
- Se ampliaron las rutas de formación con Excel avanzado aplicado a obra y AutoCAD/Civil 3D.
- El indicador semanal de música ahora solo considera completo un día cuando se acumulan al menos 60 minutos de práctica vocal; sesiones parciales del mismo día se suman.
