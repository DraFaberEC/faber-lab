# Faber Lab v1.0 — IA local (piloto)

Publicar `faber-lab-v10.html` en main del repositorio DraFaberEC/faber-lab. Conservar `faber-clinical-config.js`, las versiones anteriores y la base de datos. No se requiere clave OpenAI, Edge Function, nueva migración SQL ni créditos de ChatGPT. La tabla de cuota ya creada queda sin uso por este módulo.

URL: https://drafaberec.github.io/faber-lab/faber-lab-v10.html

Añadir la URL exacta a Supabase Authentication > URL Configuration > Redirect URLs. Después de comprobar la nueva versión, establecerla como Site URL si se desea. No eliminar la URL de v0.9 durante el piloto.

## Prueba profesional
1. Abrir desde Chrome actualizado en la computadora personal, iniciar sesión con correo, contraseña y MFA.
2. Elegir Ejemplo mujer o Ejemplo hombre (ficticios).
3. Localizar Faber Lab IA local. Seleccionar modelo ligero Qwen 1.5B o ampliado 3B. Comprobar compatibilidad WebGPU y shader-f16.
4. Pulsar Descargar / activar modelo. Usa Wi-Fi y espacio disponible. Los pesos y el motor se descargan desde terceros; puede requerir varios GB y memoria gráfica. El navegador puede cachearlos. No se garantiza disponibilidad sin conexión ni compatibilidad en móviles.
5. Seleccionar hasta 8 resultados, preparar el lote y confirmar que es ficticio. Pulsar Analizar con IA local. Revisar el texto y copiar a observaciones editables si es pertinente. No altera las alertas ni prescribe.

WebLLM 0.2.89, importación desde CDN fijada por versión; modelos MLC Qwen2.5. Referencia: https://webllm.mlc.ai/docs/user/get_started.html

## Seguridad y alcance
No existe una ruta de inferencia remota de respaldo. El análisis normal sigue disponible sin el modelo. El motor local se mantiene como piloto profesional con casos ficticios; no usar datos reales, ni siquiera seudonimizados. La descarga de dependencias de terceros y la ejecución en el navegador requieren revisión de seguridad antes de uso clínico. Los modelos pequeños no están validados para interpretar cualquier prueba clínica. No hay búsqueda bibliográfica automática. Se conservan autenticación, base de datos, diseño y los informes de v0.9. Los costos de infraestructura, conectividad y equipo no se eliminan; GitHub y Supabase dependen de límites de sus planes.

Pruebas: sintaxis JS y flujo de preparación, generación simulada y bloqueo de datos no demo en Chromium. No se ha descargado ni ejecutado un modelo real en este entorno; verificar en el equipo de destino. No se han probado la base de datos real ni la seguridad integral.
