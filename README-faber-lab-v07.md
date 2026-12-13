# Faber Lab v0.7 — acceso médico con autenticador alternativo

## Publicación
Subir `faber-lab-v07.html` a `main` en el repositorio `DraFaberEC/faber-lab`. Conservar `faber-clinical-config.js` y la versión anterior. No ejecutar de nuevo el instalador SQL. No cambiar claves ni permisos de la base de datos.

URL: https://drafaberec.github.io/faber-lab/faber-lab-v07.html

En Supabase > Authentication > URL Configuration, añadir esa URL a Redirect URLs. Conservar la URL anterior mientras se prueba la nueva. Tras las pruebas se puede actualizar Site URL a v0.7. No usar comodines amplios.

## Configuración del respaldo
1. En la computadora personal, instalar un autenticador TOTP de confianza, por ejemplo Ente Auth: https://ente.io/auth/ .
2. Abrir Faber Lab v0.7 en esa computadora. Iniciar sesión como médica y confirmar el código del autenticador actual del celular.
3. En Segundo factor de seguridad, pulsar Añadir autenticador de computadora / respaldo. El servidor genera una clave TOTP nueva, distinta de la existente.
4. Añadir esa clave manualmente al autenticador de computadora (tipo basado en tiempo); usar el nombre Faber Clinical - computadora. Introducir el código de seis dígitos del nuevo autenticador en Faber Lab y confirmar.
5. Verificar que ambos autenticadores figuren como verificados. Cerrar sesión y volver a iniciar seleccionando el respaldo para comprobarlo. No eliminar el autenticador original. Cada factor tiene un nombre independiente; el respaldo aparece como Faber respaldo seguido de un sufijo.
6. Si hay una configuración sin terminar, se puede cancelar desde la interfaz de gestión. No se eliminan factores verificados. Si hay un respaldo pendiente y un factor ya verificado, se conserva la posibilidad de entrar con el factor verificado.

## Alcance y límites
Se conserva el requisito AAL2 del servidor. No se han añadido contraseñas estáticas de emergencia ni excepciones de acceso. Los códigos de recuperación de un solo uso para usuarios de la aplicación no se han implementado: no se ha confirmado su disponibilidad en el SDK fijado (Supabase JS 2.49.4) y el proyecto. Los códigos de recuperación del panel administrativo de Supabase corresponden a una cuenta distinta y no sustituyen el MFA de Faber Clinical. Si se pierde el acceso a todos los factores, se requiere recuperación administrativa con comprobación de identidad.

Pruebas realizadas con respuestas simuladas en Chromium: selección de factores, verificación alternativa, registro de respaldo, prevención de duplicación, reintento tras código incorrecto, cancelación de factor sin verificar y cierre de sesión. No se han probado operaciones reales contra el proyecto Supabase. La integración clínica y de IA conserva el estado de piloto de v0.6. No utilizar datos clínicos reales hasta completar las pruebas de seguridad y privacidad.
