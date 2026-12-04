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

## Morfología valvular y Carpentier

- Aórtica: «válvula aórtica trivalva / bicúspide / unicúspide / cuadricúspide», «fusión derecha izquierda», «esclerosis aórtica leve», «calcificación aórtica moderada», «apertura aórtica restringida», «mecanismo aórtico tipo dos».
- Mitral: «válvula mitral mixomatosa / reumática», «engrosamiento mitral moderado», «calcificación del anillo mitral leve», «prolapso mitral posterior P2», «rotura de cuerdas valva posterior», «Carpentier mitral tipo dos» (I, II, IIIa, IIIb).
- Tricúspide y pulmonar: «válvula tricúspide normal», «anillo tricuspídeo 43», «Carpentier tricuspídeo tipo uno», «válvula pulmonar engrosada».
- Negaciones: «sin calcificación aórtica», «sin prolapso mitral», «no hay estenosis mitral».

Las mismas opciones se pueden marcar con clic en el paso de hallazgos.

## Organización por estructura

- Pestañas: PLAX, PSAX, Apical VI, **Válvulas**, Derechas, Subcostal, Supraesternal, Segmentos, **Prótesis** y Otros. El dictado llena el campo sin importar la pestaña abierta.
- Cada válvula es un bloque en el orden morfología → estenosis → insuficiencia.
- Los campos opcionales (PISA, planimetría, gradientes de estenosis, detalle morfológico) aparecen solos cuando lo dictado los hace pertinentes o cuando reciben un valor; «＋ campos más» los despliega todos.
- Orden de voz y botón **«válvulas normales»**: completa como normales las válvulas nativas sin datos, sin modificar lo ya dictado.
- **Verificaciones de coherencia**: avisa en pantalla y antes del PDF si hay datos contradictorios (sistólico ≥ diastólico, fracción de eyección que no coincide con los volúmenes, gradiente medio ≥ pico, velocidad que no corresponde al gradiente, etc.).
- En ⚙️ cada cardiólogo define su comparación por defecto y si quiere el aviso de presión arterial.

## Criterios y estándar de reporte

- **Función diastólica:** ASE 2025 (Nagueh et al.), algoritmo de presión de aurícula izquierda en ritmo sinusal y en fibrilación auricular. Campos nuevos: «strain auricular 22», «relación S D 0,6», «relajación isovolumétrica 65».
- **Hipertensión pulmonar:** probabilidad ESC/ERS 2022.
- **Corazón derecho:** cortes ASE 2025 para grado de disfunción (TAPSE, S', cambio de área fraccional) y de dilatación de aurícula derecha (área o volumen indexado).
- **Presión de aurícula derecha:** 3, 8, 15 o 20 mmHg según cava y colapso; sin cava, «no valorable» y no se calcula la presión sistólica pulmonar.
- **Estándar de reporte ASE 2025:** presión arterial, calidad de imagen, equipo (⚙️), contraste, comparación con estudio previo, hallazgos críticos, conclusiones sin abreviaturas.
- **Elementos nuevos:** obstrucción del tracto de salida («gradiente del tracto de salida 45», «gradiente con Valsalva 80», «movimiento sistólico anterior presente»), tabiques («tabique interauricular foramen oval permeable», «prueba de burbujas negativa», «comunicación interventricular perimembranosa»), masas y vegetaciones («vegetación mitral 8», «sin vegetaciones»), pericardio («signos de taponamiento colapso auricular»), venas pulmonares y suprahepáticas, fracción regurgitante, insuficiencia tricuspídea masiva y torrencial, prótesis tricuspídea y pulmonar.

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

## Registro de mediciones por enfermería (formato ICB RE-UN-DNI-027)

Vía de entrada adicional, activa solo en los perfiles que la marcan en ⚙️ («Registro de mediciones por enfermería»):

1. Al elegir ese cardiólogo se abre el formato digital, igual al de papel (unidades en cm, valores normales impresos).
2. La enfermera transcribe las medidas dictadas y pulsa **Guardar registro**; queda en «Registros guardados» como pendiente.
3. El cardiólogo pulsa **Abrir en la plataforma**: las medidas migran convertidas (cm → mm, cm/s → m/s, indexados → absolutos con la superficie corporal) y continúa con hallazgos, conclusiones y PDF como siempre.

El formato marca en amarillo lo que está fuera del normal impreso y en rojo lo que es imposible (por ejemplo 48 en un campo en cm), con corrección de un clic; no deja guardar con valores imposibles. Los registros se guardan en el navegador; **Exportar / Importar** los pasa a otro computador. Los demás perfiles no cambian.
