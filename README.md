# Eco TT — Dictado inteligente

Plataforma de dictado, redacción e informe en PDF para ecocardiograma transtorácico.
Dr. Juan Fernando Carvajal — Cardiólogo.

**Abrir la aplicación:** https://carvajaljuanfernando-prog.github.io/eco-dictado/

## Flujo

1. **Captura por dictado** — siguiendo el orden de adquisición: PLAX → PSAX → Apical → Subcostal → Supraesternal. Se dice la medición y el valor («diastólico 48», «tapse 18», «insuficiencia mitral leve»).
2. **Hallazgos** — cada sección marca con ★ lo que sugieren las mediciones; se elige el hallazgo y queda redactado, editable.
3. **Informe y PDF** — conclusiones generadas con los hallazgos elegidos, vista previa y exportación.

## Dictado

- Solo acepta *medición conocida + valor dentro de rango fisiológico*; la conversación de la sala se ignora.
- Órdenes: «siguiente vista», «vista anterior», «vista apical», «borrar», «terminar dictado».
- Clic en la pista «…» de una casilla para enseñar una palabra propia.
- Contractilidad segmentaria (17 segmentos): «hipocinesia anterior basal», «acinesia inferior basal y medio», «hipocinesia difusa», «segmentos normales».
- Valvulopatías: «estenosis aórtica severa», «estenosis mitral moderada», «insuficiencia pulmonar leve».
- PISA: «pisa mitral 9, aliasing mitral 38, velocidad insuficiencia mitral 5,2, integral insuficiencia mitral 150» (igual para aórtico y tricuspídeo).
- Trombos y dispositivos: «trombo apical 15», «dispositivo marcapasos».
- Prótesis valvulares (pestaña Segmentos): «prótesis aórtica mecánica número 23», «tiempo de aceleración aórtico 72», «movilidad prótesis aórtica normal», «fuga paravalvular aórtica leve»; «gradiente pico prótesis aórtica 24», «gradiente medio prótesis aórtica 12», «área prótesis aórtica 1,6»; «prótesis mitral biológica 29», «gradiente medio prótesis mitral 4», «área prótesis mitral 2,4», «velocidad mitral 2,1», «integral mitral 52», «gradiente medio mitral 7», «fuga paravalvular mitral no». Con los gradientes, el TSVI y las integrales se calculan índice adimensional, área efectiva, relación VTI mitral/TSVI y área indexada, y se sugiere prótesis normofuncionante, posible estenosis o estenosis significativa (umbrales ASE 2009) y desproporción prótesis-paciente.
- Requiere **Chrome o Edge** y HTTPS (GitHub Pages). El reconocimiento de voz del navegador procesa el audio en servidores externos: dictar solo mediciones, no datos de identificación del paciente.

## Cálculos y referencias

SC (Du Bois), masa VI (Devereux/ASE), grosor relativo de pared y patrón geométrico, E/A, E/e', volumen AI indexado, AVA por continuidad, área mitral por PHT, PAD por VCI, PSAP, PAP media por tiempo de aceleración, TAPSE/PSAP, orificio regurgitante efectivo y volumen regurgitante por PISA, índice adimensional, volumen latido, índice de motilidad parietal.
Referencias: ASE/EACVI 2015 (cuantificación de cavidades), ASE/EACVI 2016 (función diastólica), ASE 2017 (insuficiencias valvulares), EAE/ASE 2009 (estenosis valvulares), ESC/ERS 2022 (probabilidad de hipertensión pulmonar).

## Datos

Archivo único `index.html`, sin servidor ni dependencias. El estudio en curso, los datos del médico y las palabras aprendidas se guardan únicamente en el navegador (localStorage).

## Aviso

Herramienta de apoyo para uso profesional. Las sugerencias y el texto generado deben ser revisados por el médico que firma el informe.

© 2026 Juan Fernando Carvajal Estupiñán. Todos los derechos reservados.

## Importar un dictado grabado

Botón **📁 Importar audio / texto** (barra de dictado, paso 1):

1. Elija el audio (m4a, mp3, wav, ogg) y pulse **Transcribir**. La transcripción se hace en el propio navegador con Whisper (Transformers.js); el audio no sale del computador. La primera vez se descarga el modelo desde huggingface.co y queda guardado.
2. Revise y corrija el texto.
3. Pulse **Llenar campos con este texto**. Se usan el mismo analizador y las mismas órdenes del dictado en vivo («siguiente vista», «vista apical», «borrar»).

También se puede pegar un texto ya transcrito y saltar al paso 3. Requiere Chrome o Edge actualizados.

## Perfiles por cardiólogo y calibración

Botón **👤** de la cabecera:

- Cada cardiólogo tiene su perfil: nombre y especialidad para la firma, logo, palabras aprendidas y modelo de transcripción. Con dos o más perfiles, la página pregunta quién va a dictar al abrirla.
- **Calibrar con un audio:** se carga una grabación real de ese cardiólogo, se transcribe y se analiza sin tocar el estudio en curso. Las frases no reconocidas se asignan a su campo y quedan aprendidas; en «Así se interpretó cada dato» se corrige cualquier frase mal asignada. La palabra aprendida tiene prioridad sobre la de fábrica.
- **Exportar / Importar perfil:** archivo `.json` para llevar un perfil a otro computador. Los perfiles se guardan solo en el navegador (localStorage).
