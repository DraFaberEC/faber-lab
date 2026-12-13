# Faber Lab v0.6 — integración de IA (piloto profesional)

**Estado:** integración cliente-servidor preparada; interfaz probada en Chromium con respuestas simuladas, TypeScript revisado. No se ha desplegado Supabase ni conectado una clave OpenAI real. No usar datos reales antes de auditoría clínica, técnica y legal. El análisis local v0.5 sigue disponible sin API.

## 1. GitHub Pages

Sube `faber-lab-v06.html` y conserva `faber-clinical-config.js` de v0.5 (URL y clave publicable, nunca secreta). Publica en `main`, raíz `/`. URL esperada: https://drafaberec.github.io/faber-lab/faber-lab-v06.html. El módulo IA solo se muestra tras acceso profesional con MFA y un análisis verificado. No hace peticiones automáticamente. La aplicación no permite al paciente invocar el motor IA directamente en este piloto.

## 2. Preparar Supabase (proyecto de prueba)

Sigue `README-faber-lab-v05.md` y ejecuta `faber-clinical-instalacion.sql` solo si la estructura aún no existe, en una base nueva. Crea tu usuario médico y asigna su UUID al registro privado de médicos; activa TOTP y configura recuperación de contraseña. Actualiza las URLs de redirección de Auth para v0.6. Verifica los permisos y acceso de cada rol. Después ejecuta en SQL Editor `faber-ai-migracion.sql`, que añade la cuota diaria atómica (20 intentos por médica y día UTC; los fallidos también cuentan). No guarda contenido de las consultas IA. No repitas la instalación base si ya está instalada.

## 3. OpenAI API

1. En https://platform.openai.com/ crea un proyecto de API propio, configura facturación y límites/alertas de gasto. Una suscripción de ChatGPT no cubre el consumo de API.
2. Crea una clave API del proyecto. **No la pegues en ChatGPT, GitHub, el archivo HTML, el config público ni capturas.**
3. En Supabase > Edge Functions > Deploy a new function > Via Editor, crea una función `faber-ai`. Sustituye el archivo del editor por el contenido de `faber-ai-edge.ts`. Despliega con autenticación de usuario. El código también comprueba el JWT mediante Auth y el rol médico AAL2 por RPC. No elimines esas verificaciones.
4. En Edge Functions > Secrets crea `OPENAI_API_KEY` (la clave privada), `FABER_AI_MODEL` (ID exacto de un modelo disponible en tu proyecto, compatible con Responses API y Structured Outputs), `FABER_AI_ENABLED` (`true` para probar) y `FABER_ALLOWED_ORIGIN` (`https://drafaberec.github.io`). La función utiliza además las variables Supabase URL y ANON KEY inyectadas por el servidor. Deja `FABER_AI_ALLOW_CLINICAL` ausente/false. Si falla el despliegue, no relajes permisos; revisa las credenciales y el entorno.
5. Configura un modelo compatible y prueba con datos completamente inventados. Puedes desactivar el motor cambiando `FABER_AI_ENABLED` a `false` en Secrets. No hay un modelo ni precios garantizados por el archivo; el coste depende del modelo, los tokens y el proveedor. La cuota limita solicitudes, no sustituye controles de presupuesto del proveedor.

Documentación oficial: https://supabase.com/docs/guides/functions/quickstart-dashboard ; https://supabase.com/docs/guides/functions/secrets ; https://platform.openai.com/docs/guides/structured-outputs ; https://platform.openai.com/docs/guides/your-data ; https://platform.openai.com/pricing/ .

## 4. Prueba profesional

1. Abre v0.6, accede con tu correo y contraseña en Faber Clinical y completa el segundo factor. Usa «Ejemplo mujer» o «Ejemplo hombre». La cuenta es la de Supabase, no una contraseña incluida en el HTML.
2. En Faber Lab IA, selecciona hasta 25 resultados por lote. Los prioritarios son la selección inicial. Puedes revisar cualquier otra prueba del catálogo o del control actual, incluidas las adicionales ya detectadas/introducidas. Si un informe no es reconocido, usa el ingreso manual de v0.5; no se ha implementado extracción universal mediante IA de PDFs, imágenes o archivos genómicos.
3. Pulsa «Preparar y revisar datos». La vista previa exacta incluye edad, sexo clínico, ayuno, enfermedad aguda y filas con nombre de examen, resultado, unidad, límites, referencia textual, estado local y dato anterior compatible si corresponde. No incluye nombre del paciente, cédula, correo, código Faber, fecha de nacimiento, documento original, antecedentes libres ni fecha del examen. Revisa los campos libres: pueden contener identificadores inadvertidos. El filtro de patrones no garantiza anonimización.
4. Autoriza explícitamente el envío de datos ficticios sin identificadores. Pulsa «Analizar con IA». La función llama a OpenAI Responses con `store:false` y respuesta JSON estructurada; no invoca búsquedas externas ni garantiza citas clínicas. Si una respuesta falla, es incompleta o no coincide con los IDs, no se acepta. El análisis local no cambia.
5. Revisa la salida. «Copiar a observaciones editables» copia un borrador etiquetado; edítalo, luego pulsa «Actualizar borrador» e imprime. En el piloto no se modifica la clasificación clínica automática ni se guarda una respuesta IA de forma independiente. Las observaciones que apruebes y guardes en una revisión del sistema clínico usarán el mecanismo existente. No confíes en textos IA sin verificación.

## 5. Privacidad y paso a uso clínico

La IA es opcional y externa. `store:false` desactiva el almacenamiento de estado de la respuesta, pero no garantiza retención cero; OpenAI documenta registros de monitoreo de abuso hasta 30 días por defecto y controles adicionales sujetos a elegibilidad. La seudonimización tampoco vuelve anónimos los resultados de salud. Revisa contratos, tratamiento de datos, transferencias internacionales, seguridad, base jurídica y consentimiento cuando corresponda, con asesoría local. Los datos no se usan para entrenamiento por defecto en la API, salvo opción explícita de compartir.

El piloto requiere `isDemo` en la interfaz y la declaración de datos ficticios en servidor. Esta declaración no es un mecanismo infalible para verificar anonimato; no edites los ejemplos con información real. El código admite habilitación clínica futura mediante `FABER_AI_ALLOW_CLINICAL=true` en servidor y `allowClinicalAI:true` en la configuración pública, pero **no actives ambos antes de validar el sistema**. El rol médico con MFA, la cuota, la revisión previa y la autorización de envío siguen siendo obligatorios. Los pacientes permanecen en modo local y pueden enviar su análisis al consultorio con la reserva clínica opcional de v0.5. Para IA directa a pacientes se requiere un flujo adicional de seguridad clínica y privacidad; no está implementado.

## 6. Pruebas pendientes

Pruebas realizadas: sintaxis JavaScript, revisión TypeScript, casos ficticios femenino/masculino en Chromium, visibilidad según rol simulado, vista previa del lote, respuesta simulada, copia a observaciones y limpieza de sesión de pantalla. Pendientes: despliegue y pruebas reales de autenticación, MFA, SQL, cuota, API, manejo de errores, abuso y costos, protección de datos, análisis de documentos reales, validación médica y de fuentes. No hay credenciales reales en estos archivos. La seguridad y el resultado remoto no están certificados. No es un dispositivo médico validado.
