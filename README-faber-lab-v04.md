# Faber Lab v0.4

Dra. Faber · Health Tech — prototipo educativo de análisis y comparación de laboratorios para adultos.

## Publicación en GitHub Pages

1. Crear o abrir el repositorio `DraFaberEC/faber-lab`. Subir `faber-lab-v04.html` y este README. No subir informes de pacientes.
2. Settings → Pages → Deploy from a branch → main → /(root) → Save. Si ya está activado, conservar la configuración.
3. URL esperada (una vez publicado): https://drafaberec.github.io/faber-lab/faber-lab-v04.html . Si Android cambia el nombre, renombrarlo antes de subirlo. Opcionalmente renombrar el HTML a `index.html` para que sea la página principal.

## Funciones implementadas

- Inicio separado: análisis individual o comparación de dos controles. Se admite PDF, fotografías, texto pegado o ingreso manual.
- 150 entradas de catálogo (incluye resultados cualitativos, valores derivados y pruebas dependientes del método). Casos ficticios: 151 resultados mujer y 152 hombre, incluidos cuatro exámenes adicionales.
- PDF.js y Tesseract.js se cargan bajo demanda desde CDN. El texto se extrae en el navegador. El OCR no es infalible; el parser reconoce filas con nombre, valor, unidad y, cuando es compatible, referencia. Reconoce también filas adicionales que no pertenecen al catálogo fijo, incluyendo resultados cualitativos y títulos. Los exámenes adicionales pueden introducirse manualmente con nombre, unidad, resultado y referencia. No es un lector universal. No se garantiza detectar todos los campos de un documento real. Los nombres y demás datos identificativos se introducen manualmente; la fecha puede detectarse en un formato común. Nunca sustituye el cotejo contra el laboratorio original.
- Formulario de identidad temporal, nombres/apellidos normalizados, fecha de nacimiento/edad, sexo clínico, género, correo y código previamente asignado si se conoce.
- Metas preventivas Faber separadas de criterios clínicos cuando se dispone de referencia; no hay un diagnóstico automático. No se afirma normalidad en pruebas sin referencia, salvo reglas explícitas o resultados cualitativos reconocidos. HOMA-IR puede calcularse para el control actual con ayuno confirmado y unidades compatibles. Se informa disponibilidad de los nueve biomarcadores BioAge, sin calcular PhenoAge.
- PDF visual con logo del recetario, datos profesionales, resumen, barras, hábitos, nutrición, agua, caldos y gelatina. El detalle tabular queda al final. La comparación utiliza exclusivamente resultados comunes con unidades compatibles; los resultados actuales sin antecedente aparecen sin comparación y los exclusivos del control anterior se omiten. Restricción digestiva temporal de 5–10 días bajo indicación médica. Las restricciones específicas son un filtro simple por texto, no una validación exhaustiva de alergias o dietas terapéuticas.
- Editor local de borradores, tres proporciones editables del plato (proteína, vegetales y carbohidratos, con redistribución automática al 100%) y comandos simples (ej.: `reducir proteína a 20%`, `retirar garbanzo`). No usa IA generativa ni reconocimiento de voz. El modelo general de plato 25/50/25 (proteína/vegetales/carbohidratos) es orientativo; la propuesta Faber de 50% proteína es editable en casos adecuados, no universal. Alertas renales y potasio impiden recomendar automáticamente una dieta alta en proteínas o fijar cantidad de líquidos.

## Privacidad, seguridad y siguientes pasos

Esta es una **versión de prueba, sin servidor ni base de datos**. No utiliza almacenamiento persistente del navegador para información clínica. La página carga bibliotecas de terceros para leer PDF y fotos: antes de utilizar datos reales, auditar y autoalojar las dependencias, revisar controles de privacidad y validar clínicamente la aplicación. Los archivos PDF generados contienen los datos introducidos por el usuario; deben guardarse de forma segura. No subir nunca documentos clínicos a GitHub.

No se generan identificadores permanentes en esta versión: se admite ingresar un código existente. Los códigos de los casos ficticios son exclusivamente ilustrativos. No existe acceso médico autenticado, registro de pacientes, recuperación por cédula, ni historial entre sesiones. El editor es de borradores locales, no un sistema de prescripción. Se incorpora la rúbrica ilustrativa de marca expresamente autorizada por la titular, con aviso visible de que no es firma electrónica ni acredita aprobación médica. No se incluyen certificados ni claves privadas.

Próxima etapa: servidor autenticado, verificación de identidad, HMAC de identificador nacional con secreto exclusivamente del servidor, clave única de huella y código aleatorio con restricción UNIQUE, control de acceso por paciente/profesional, MFA, registro de acceso, cifrado, eliminación/retención y respaldo. No almacenar cédula, nombre o correo en las tablas clínicas; si se requiere correo para autenticación, gestionar por separado con base jurídica y controles. Los datos seudonimizados continúan siendo datos sensibles. Antes de implementar, revisar LOPDP de Ecuador y obligaciones aplicables con asesoría profesional.

## Referencias orientativas

- NIDDK, Diabetes Tests & Diagnosis: https://www.niddk.nih.gov/health-information/diabetes/overview/tests-diagnosis
- UK Kidney Association, Hyperkalaemia: https://guidelines.ukkidney.org/hyperkalaemia/
- NIH Office of Dietary Supplements, Vitamin D: https://ods.od.nih.gov/factsheets/VitaminD-HealthProfessional/
- Los intervalos dependen del laboratorio y del contexto. Metas Faber de glucosa, TG y ferritina son preventivas, no equivalentes a umbrales diagnósticos.

## Pruebas de esta entrega

Sintaxis JavaScript y ejecución de Chromium mediante carga del contenido HTML: casos de demostración, detección de texto con valores y unidades, análisis individual, comparación con exclusión de un examen anterior, modificación del plato con suma 100%, detección de VIH/VDRL/ASO/Widal y un marcador adicional, generación PDF A4 sin páginas vacías en los ejemplos. No se verificó OCR/PDF real con bibliotecas remotas en el entorno de pruebas; probar primero con archivos anonimizados. No es un producto clínico validado.
