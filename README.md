# TutorBot | Gestión de tutorías académicas

Proyecto académico de automatización que facilita la coordinación entre estudiantes y tutores mediante bots de Telegram, flujos de n8n y Google Sheets.

## ¿Qué hace?

- Permite a estudiantes solicitar, consultar y cancelar tutorías desde Telegram.
- Busca tutores según la materia y la disponibilidad registrada.
- Permite a tutores consultar y actualizar el estado de sus tutorías.
- Registra solicitudes y estados en Google Sheets.
- Incluye flujos para recordatorios y reportes periódicos.

Los estados contemplados son: `Solicitada`, `Asignada`, `Confirmada`, `Finalizada` y `Cancelada`. El comportamiento depende de la configuración de los flujos y de la hoja de cálculo.

## Tecnologías

- n8n
- Telegram Bot API
- Google Sheets
- Workflows JSON

## Estructura

- `workflows/TutorBot_-_Reportes_y_Recordatorios.json`: portal del estudiante, asignación, recordatorios y reporte semanal.
- `workflows/TutorBot_-_Portal_Tutor.json`: consulta y actualización de tutorías por parte del tutor.
- `TUTOR.json`: archivo adicional incluido en el proyecto.
- `docs/capturas/`: imágenes de apoyo.

## Configuración

1. Crea una instancia de n8n y dos bots de Telegram: uno para estudiantes y otro para tutores.
2. Crea tu propia hoja de Google Sheets con pestañas `TUTORES`, `DISPONIBILIDAD`, `TUTORIAS`, `SESSIONS` y `SESSIONS_TUTOR`, usando los encabezados descritos en los workflows.
3. Importa los archivos JSON desde `workflows/` en n8n.
4. Configura tus credenciales de Telegram y Google Sheets en n8n. Actualiza en los nodos el identificador de tu hoja y el chat del coordinador.
5. Revisa los horarios de los nodos programados, activa los flujos y realiza pruebas con tus propios bots y datos.

> Por seguridad, este repositorio no comparte la hoja de cálculo ni credenciales funcionales. Usa recursos propios y guarda tokens y datos personales fuera del repositorio.

## Alcance

Trabajo académico desarrollado en colaboración por Anderson Buitrago y Mariana Colmenares. Los workflows requieren configuración de credenciales e infraestructura propia antes de ejecutarse.
