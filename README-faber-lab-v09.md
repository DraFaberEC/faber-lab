# Faber Lab v0.9 — portada centrada en pacientes

- Opciones de análisis y comparación al inicio, con Faber Clinical debajo.
- Logo original en champán (#DBC6A1) con fondo transparente en la app; logo original a color sin cambios en el informe.
- Basado en v0.7: se conserva la autenticación y el respaldo TOTP, las funciones clínicas y la configuración de Supabase.

## Publicación
Subir `faber-lab-v09.html` al repositorio `DraFaberEC/faber-lab` (main). Mantener el archivo `faber-clinical-config.js` existente; no ejecutar SQL ni cambiar contraseñas.

URL: https://drafaberec.github.io/faber-lab/faber-lab-v09.html

En Supabase > Authentication > URL Configuration > Redirect URLs, agregar la URL exacta nueva. Mantener las anteriores mientras se prueba.

## Alcance
Actualización de presentación; sin cambios de servidor. No implica validación clínica ni de seguridad. Probar con datos ficticios y verificar acceso real y recuperación antes de utilizar información clínica.
