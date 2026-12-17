---
layout: single
title: "Buenas Prácticas de Mantenimiento de Sistemas"
permalink: /buenas-practicas/
author_profile: true
---

## Presentación del Proyecto
- **Autora:** Rossy Elida Churata Jinchuña
- **Proyecto:** Proyecto Final de Buenas Prácticas de Mantenimiento de Sistemas de Información
- **Entorno:** Sitio web estático en Jekyll alojado en GitHub (`ROSSY-ELIDA`)

## Buenas Prácticas Aplicadas
1. **Control de versiones:** Registro de cambios mediante *commits* claros y descriptivos antes de hacer *push*.
2. **Organización de archivos:** Separación entre configuración (`_config.yml`), contenido y recursos estáticos (`assets/`).
3. **Verificación continua:** Revisión de textos, rutas de imágenes y despliegue antes de presentar el avance.

## Estructura del Repositorio
- `_config.yml`: Configuración general del sitio, título, descripción, autor y URL.
- `index.html`: Página principal de entrada del sitio web.
- `assets/`: Carpeta destinada a imágenes, estilos y recursos del proyecto.
- `_layouts/`, `_includes/` y `_data/`: Plantillas, fragmentos reutilizables y archivos de datos del tema.

## Evidencias y Mantenimiento
- **Actualizaciones realizadas:** Personalización de datos del sitio en `_config.yml` y creación de documentación del proyecto final.
- **Próximos pasos:** Agregar capturas o evidencias propias en `assets/` y subir los cambios al repositorio.

## Mantenimiento Preventivo

El mantenimiento preventivo consiste en realizar revisiones y ajustes planificados antes de que ocurran fallos, prolongando la vida útil de los equipos, reduciendo tiempos de inactividad y protegiendo la información.

### 1. Mantenimiento de Software y Sistema
- **Actualizaciones:** Aplicar parches de seguridad del sistema operativo, navegadores y software instalado, probando cambios críticos cuando sea necesario.
- **Limpieza y optimización:** Eliminar archivos temporales, caché excesiva y aplicaciones que ya no se usan o que ralentizan el arranque.
- **Seguridad y cuentas:** Ejecutar análisis antimalware, revisar reglas de firewall y retirar accesos o cuentas que ya no correspondan.
- **Respaldos (Backups):** Mantener copias de seguridad actualizadas de documentos, configuraciones y bases de datos (siguiendo la regla de guardar en más de un lugar y verificar su restauración).

### 2. Mantenimiento de Hardware y Entorno
- **Limpieza física:** Retirar polvo de rejillas, ventiladores y áreas de trabajo con aire comprimido y brocha/paño antiestático (nunca con líquidos directamente sobre componentes energizados).
- **Monitoreo de estado:** Vigilar temperaturas, ruidos anormales de ventiladores y salud del almacenamiento/batería.
- **Energía y cableado:** Revisar que cables, conectores y protecciones eléctricas estén firmes, ordenados y en un lugar ventilado.

### 3. Rutina Recomendada y Registro
- **Mensual:** Revisar espacio en disco, actualizaciones pendientes, estado del antivirus y verificación de copias de seguridad.
- **Cada 3 a 6 meses:** Realizar limpieza física más profunda, revisión de temperaturas y depuración de software/archivos antiguos.
- **Registro de control:** Llevar un pequeño registro con fecha, responsable, equipo o servicio intervenido y observaciones.

## Control de Versiones

El control de versiones permite registrar cada cambio realizado en el código, la configuración o la documentación del proyecto, facilitando el trabajo ordenado, la trazabilidad y la recuperación ante errores.

### 1. Flujo de Trabajo y Commits
- **Ramas ordenadas:** Separar el trabajo en ramas (por ejemplo `main` o `gh-pages` para publicación estable y ramas de trabajo o pruebas cuando corresponda).
- **Commits claros y frecuentes:** Guardar cambios pequeños con mensajes descriptivos que indiquen qué se modificó y por qué.
- **Revisión antes de subir:** Verificar archivos, rutas y nombres (por ejemplo extensiones de imagen y estructura de carpetas) antes de hacer `push`.

### 2. Organización y Respaldo en el Repositorio
- **Archivos limpios:** Evitar archivos temporales, duplicados o nombres confusos dentro del proyecto.
- **Sincronización constante:** Mantener al día el repositorio local y el remoto en GitHub para contar con historial y respaldo de versiones anteriores.
- **Verificación de despliegue:** Revisar el estado de publicación y comprobar la vista en el navegador tras cada actualización.

---

## Soporte Técnico

El soporte técnico se encarga de diagnosticar, resolver y documentar incidencias de software, hardware o configuración de forma rápida y ordenada para mantener el sistema operativo.

### 1. Diagnóstico y Resolución de Incidencias
- **Recolección de datos:** Identificar el síntoma exacto, cuándo empezó, qué cambio ocurrió antes y si aparece algún mensaje de error o código de estado.
- **Aislamiento del problema:** Probar paso a paso para separar fallos de ruta/archivo, configuración, permisos, red o caché del navegador.
- **Solución y comprobación:** Aplicar el ajuste correcto y verificar en el entorno real que el problema quedó resuelto y no generó nuevos errores.

### 2. Documentación y Prevención Futura
- **Registro de incidencias:** Anotar el problema detectado, la causa encontrada y la solución aplicada para resolverlo más rápido si vuelve a ocurrir.
- **Comunicación clara:** Explicar los pasos realizados y las recomendaciones de uso de manera sencilla y directa.
- **Mejora continua:** Actualizar configuraciones, guías o listas de verificación a partir de los fallos atendidos.