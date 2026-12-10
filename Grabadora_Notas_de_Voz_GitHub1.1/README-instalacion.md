# Grabadora de Notas de voz con GitHub Pages

## Qué hace
GitHub Pages aloja una página HTTPS independiente para pedir permiso al micrófono y grabar con `MediaRecorder`. Al pulsar STOP envía el audio en base64 al `doPost(e)` ya existente en tu `Codigo.gs`. Apps Script comprueba `SHORTCUT_TOKEN`, llama a Gemini y guarda la nota y sus tareas en Drive.

## 1. Configura el token privado en Apps Script
1. Abre tu proyecto Apps Script.
2. Ve a Configuración del proyecto → Propiedades de la secuencia de comandos.
3. Agrega `SHORTCUT_TOKEN` como propiedad.
4. Como valor, genera y pega una cadena aleatoria de al menos 32 caracteres. No la publiques en GitHub ni la compartas.
5. Conserva `Gemini API Key 2` como está.

## 2. Publica la grabadora gratis
1. Entra a https://github.com y crea una cuenta o inicia sesión.
2. Pulsa New repository.
3. Nombre sugerido: `notas-voz-recorder`.
4. Selecciona Public (GitHub Free requiere repositorio público para Pages).
5. Crea el repositorio.
6. Pulsa Add file → Upload files y sube `index.html` de esta carpeta.
7. Pulsa Commit changes.
8. En el repositorio abre Settings → Pages.
9. En Build and deployment elige Deploy from a branch.
10. Selecciona Branch `main` y folder `/ (root)`, y pulsa Save.
11. Espera a que GitHub muestre el enlace de Pages. Normalmente será `https://TU-USUARIO.github.io/notas-voz-recorder/`.

## 3. Configura la grabadora
1. Abre el enlace de GitHub Pages.
2. Pega la URL de tu Web App de Apps Script que termina en `/exec`.
3. Pega el mismo valor privado que guardaste como `SHORTCUT_TOKEN`.
4. Pulsa Guardar conexión en este dispositivo.
5. Pulsa GRABAR y acepta el permiso del micrófono.
6. Habla y pulsa STOP. La página enviará el audio a Apps Script.
7. Abre tu app principal de Apps Script y pulsa Actualizar notas y tareas.

## 4. Configuración de la implementación Apps Script
El código actual ya contiene `doPost(e)` y espera JSON con estos campos: `token`, `id`, `filename`, `audio`. No reemplaces esa función por otra.
En Implementar → Administrar implementaciones → Editar, configura:
- Ejecutar como: Yo.
- Quién tiene acceso: Cualquier usuario / Anyone (necesario para que GitHub Pages pueda enviar la solicitud sin sesión Google).
Guarda una Nueva versión y copia la URL `/exec` actualizada a la grabadora.

**Seguridad:** esta configuración hace que el endpoint sea accesible públicamente, pero el `doPost` exige el token secreto. No incluyas el token en el repositorio público. Quien tenga el token podría usar la cuota de Gemini y el almacenamiento de tu Drive. Si crees que se filtró, cambia el valor de `SHORTCUT_TOKEN` y actualiza el valor guardado en tu grabadora.

## Limitaciones importantes
- La página necesita HTTPS y permiso explícito del micrófono.
- La transcripción preliminar depende de SpeechRecognition del navegador; si no está disponible, Gemini hará la transcripción completa al detener.
- El audio máximo del código actual es 15 MB. Graba segmentos más cortos para no superar ese límite.
- La petición usa `no-cors`: el navegador no permite leer la respuesta de Apps Script desde GitHub Pages. Por eso se muestra «Solicitud enviada» y debes actualizar la app principal para ver la nota. Si falla, revisa Apps Script → Ejecuciones.
- GitHub Pages solo aloja la interfaz; no guarda la API key de Gemini ni procesa el audio.
