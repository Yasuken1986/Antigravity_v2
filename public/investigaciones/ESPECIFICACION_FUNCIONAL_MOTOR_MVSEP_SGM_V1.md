<!-- coderabbit-ai-generated:v1 -->

# Especificación funcional de MOTOR_MVSEP-SGM — V1

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:d3ee7a56ad6e8601ccc6900b7e38ffe1d26ce80d571fbbaa8c9c106bd24cb558 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:872d0d96aa2f47168dedf9f26000b9d908ee1c46a30e7b813c80fb36a7991844 -->

**Proyecto:** MOTOR_MVSEP-SGM · **Estado:** entrega documental para revisión; no autoriza implementación, ejecución, procesamiento ni validación perceptual.

<!-- /coderabbit-ai-generated:v1 -->

**Línea base:** [Diseño consolidado V1](DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md), commit `03643344ed699440ad271adebac636c923d83e27`.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:fab3f095449060bf92661dfc95eb98b292f7ad17fb06dfe9592c5aee8592f87e -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:497fc18a811a9959ace310fd8a71d4cdd63439db9c1f4acf4ae0414b900f0aa1 -->

**Alcance:** Esta especificación complementa al consolidado y no lo sustituye. Sus decisiones ratificadas prevalecen. Los contratos operativos de este documento precisan el diseño dentro de esos límites; donde faltan política, datos o autorización, el resultado es revisión o abstención, no una decisión inventada.

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

## 1. Autoridad, fuentes y nivel de evidencia

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:5a2f7f3a2e54fe74034957d75d5085c21392c6c13f6538088918f400a7971d6f -->

1. La instrucción expresa vigente del propietario prevalece. El Maestro v3.0 rige continuidad y gobierno; el consolidado V1, especialmente §§3–6 y 10–11, precisa la arquitectura funcional aprobada. Su §3.4 y la instrucción de esta tarea imponen independencia estricta de Prueba A, incluso frente a referencias más generales a reutilización de componentes previos.

<!-- /coderabbit-ai-generated:v1 -->
2. Se consultó el [diseño funcional SDV–SDI V1 original](https://github.com/Yasuken1986/Antigravity/blob/1e08391c4a0dbbccb07cdc071e333135e88e20d6/Designe_MOTOR_MVSEP-SGM/DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md), §§2–10. Las referencias de ese texto a reutilización de Prueba A quedan desplazadas por la aclaración posterior del consolidado §3.4.
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:bbe5a15c02cb8b44f3a3d9b2c1773970e9e3264830197003658230805b43fdab -->

3. Se consultó la [auditoría algebraica V1.2](https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/88c73f77a638af6e3e81df355a8cd05281e6d430/AUDITORIA_RELACIONES_ALGEBRAICAS_SDV_SDI_V1.2.md), §§2–4 y 7–9, como antecedente documental. Su propuesta de verificaciones nuevas no prevalece sobre la política de no repetición. El contraste directo con los dos originales consta en §1.2.

<!-- /coderabbit-ai-generated:v1 -->
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c010b687f5ecc56b547e61c2ea8d8708c2361331b277da7fb5b5dc780db4f917 -->

4. **Maestro de continuidad v3.0:** `PROYECTO_ALICE_SDV_SDI_DOCUMENTO_MAESTRO_CONTINUIDAD_v3.0.md`, emitido el 21-12-2026; adjunto proporcionado por el propietario, SHA-256 `a36c8132e54b2a0b1d7d113528db2700a2369293a44f17a82314b8c8991bfb07`. Consultados §§0, 1, 5–7 y 9. Declara obsoleta la versión 2.0 para instrucciones operativas; las fuentes anteriores de continuidad quedan como antecedentes históricos, no como autoridad vigente.
5. **Manual técnico RR-MK v1.0:** `MANUAL_TECNICO_FUNCIONAMIENTO_MOTOR_RR-MK.md`, corte 22-12-2026; adjunto proporcionado por el propietario, SHA-256 `ae5f88a17070abe3c8a94ea645187fbe865ca3e34cd915fb80b7dc000cd1ab89`. Consultados §§0–1, 11.5, 12.1 y 14 exclusivamente para delimitar Prueba A; no se ha verificado independientemente el código ni ejecutado el motor. Sus afirmaciones sobre código, pruebas y antecedentes son reportes del manual, no resultados nuevos de esta revisión.

<!-- /coderabbit-ai-generated:v1 -->
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:14245f681ff68bca2bee84e55e6fcc32e83ba3c0fc5799951fb8e0dcabb90ad7 -->

6. Se usaron las etiquetas del consolidado: **HD** hecho documentado en la fuente indicada; **RP** resultado externo publicado; **DT** deducción; **HIP** hipótesis; **DES** no especificado o no verificado; **PVA** validación perceptual pendiente. Una especificación de operación futura no demuestra que exista una implementación ni habilita una ejecución. Los hashes identifican los adjuntos consultados; no acreditan una publicación o revisión independiente de su contenido.

### 1.1 Contraste de los adjuntos recibidos

- **Maestro v3.0 §§1.1–1.2, 6–7:** confirma RR como base SDV, K como base SDI, ramas independientes, Mix común, validación final del usuario, restricciones de formato y exclusión de Librosa. La arquitectura y las compuertas del consolidado permanecen sin cambios. Una mención general del Maestro §7.1 a evaluar componentes previos no autoriza reutilizar componentes de RR-MK: prevalece la prohibición específica C05 del encargo y del consolidado §3.4.
- **Manual RR-MK §§1.2, 11.5, 12.1 y 14.1:** describe el alcance de Prueba A y declara que su recorrido local no acredita por sí mismo la procedencia, correspondencia, fase, polaridad o escala de las señales; también distingue componentes de Prueba B y componentes compartidos. El informe de una limitación de la CLI de A no invalida las verificaciones previamente cerradas ni acredita su cobertura para otra operación de B. Se mantiene C07: usar solo evidencia permitida y aplicable a su ámbito, sin repetir verificaciones cerradas salvo el procedimiento autorizado allí. No se transfiere código, fórmulas, interfaces, resultados ni mecanismos de A.
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f8696def418d67ea46d1b9ddc46d239ecf259b17bc27bae99074bd03e7e79bb2 -->

- **Estado de evidencia:** el manual atribuye al usuario una aceptación auditiva y visual de una ejecución de A (§11.5); es un antecedente comunicado, no validación de B ni prueba de que sus candidatos sean superiores. El contraste algebraico con los dos originales se registra en §1.2 y P01.

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:7ae9f37c0d0cbddf2432b468c190c40c6c736f757eb98fc5f80f1b7166004a21 -->

### 1.2 Contraste directo de los originales algebraicos

- **RR — «Relaciones en Reverb Removal.md»**, adjunto del propietario, SHA-256 `48a71f4a060a49ffc247d105f55d3783dcad380126a6f80b7727d12b5475a774`. Se contrastaron las definiciones, axiomas, ecuaciones empíricas, aislamientos, Eq 4 y Grupo 1. El aislamiento con cuatro términos atribuye a B una expresión que vale cero bajo los propios axiomas; la tabla resumen del original la clasifica correctamente como comprobación. Eq 4 tiene el valor ideal `C_RR − D_RR`; las explicaciones sobre su utilidad vocal son hipótesis, no criterios aprobados.
- **K — «Sistema de Relaciones Algebraicas — Familia MVSEP Karaoke (Lead and Back Vocals).md»**, adjunto del propietario, SHA-256 `d19df5ec60cf592178e40bf5e07a16658762988bf12837dad7e505a8e0e6f7bb`. Se contrastaron §§1–8 y §10. Las descripciones de objetivo de §§4–5 y §10 están invertidas frente a la arquitectura rectora (C01); se corrige la correspondencia funcional conservando las fórmulas y las identidades. Las medias descritas en el original siguen siendo hipótesis.
- **Alcance:** contraste documental cerrado. No se reproducen los ensayos reportados ni se adoptan los umbrales, propuestas de pruebas o criterios exploratorios de selección del original RR. Los hashes identifican los adjuntos revisados.

## 2. Decisiones cerradas y límites

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:e6d5da1694ded32d97adb1b96d7afd4159f92f08b92ef9b3a05ba058c7d50aa8 -->

| ID | Decisión cerrada | Trazabilidad |
|---|---|---|
| C01 | Un único `Mix Original`, inmutable y compartido. Es obligatorio construir una guía maestra instrumental `G_I` para SDV y una guía maestra vocal `G_V` para SDI. `SDV = Mix Original − G_I` y `SDI = Mix Original − G_V`. Ninguna rama depende del resultado de la otra. | Rector §3.1–3.3; Diseño Técnico Modular V1 §§1 y 5; decisión del propietario |
| C02 | SDV parte de Reverb Removal (RR) e incorpora soportes instrumentales pertinentes a `G_I`. SDI parte de MVSEP Karaoke (K) e incorpora soportes vocales pertinentes a `G_V`. S01 conserva la ruta individual base como referencia, respaldo y candidata de evaluación, sujeta a admisibilidad y autorización. Por sí sola no satisface el contrato de entrega. No se desplaza la base por puntuación automática. | Rector §§3.3, 5.1–5.3; Diseño Técnico Modular V1 §§1 y 5 |
| C03 | Los selectores deciden por rama; pueden proponer una ruta, alternativas o abstenerse. Las configuraciones, soportes, reglas y métodos no se imponen iguales. La aceptación sonora definitiva corresponde al usuario. | Rector §§3.3, 5 |
| C04 | Construir ambas guías es obligatorio por decisión del propietario. El método concreto de cada guía sigue sin aprobarse; cada técnica de consenso o fusión requiere habilitación específica. Los resultados finales cerrados no regresan a la fusión. | Rector §§3.3, 5.3; Diseño Técnico Modular V1 §§6 y 11 (DT07) |
| C05 | RR-MK (Prueba A) está congelado, independiente e intocable. No heredar, importar, adaptar, portar ni reutilizar automáticamente código, algoritmos, fórmulas, interfaces, dependencias, configuración, resultados o mecanismos de A. Toda reutilización futura requiere autorización expresa y específica y nunca autoriza modificar A. | Rector §3.4; instrucciones de la tarea |
| C06 | MATA solo aporta evidencia; no selecciona, corrige, renderiza ni sobrescribe. Librosa queda excluida directa e indirectamente. | Rector §§3.3, 6.1 |
| C07 | No repetir las verificaciones cerradas de alineación, fase o carga. Una ausencia de evidencia se registra sin crearla. Solo un fallo concreto, verificable y material permite plantear su reconsideración con impacto documentado y autorización previa. | Rector §6.4; C-05 |
| C08 | Salida futura WAV IEEE Float32, 44.100 Hz, estéreo L/R; cálculo interno FLOAT64, conversión solo al escribir final; sin normalización, ganancia, EQ, compresión, limitación ni dither. Cierre inmutable; residual solo diagnóstico. | Rector §§6.4–6.5 |

<!-- /coderabbit-ai-generated:v1 -->

**No hay aprobación implícita** de modelos complementarios, pesos, umbrales, reglas R1–R7, métodos de fusión, conmutación por regiones, pruebas nuevas o implementación. El catálogo exploratorio y los reportes publicados no declaran ganadores.

## 3. Objetos, estados y transiciones funcionales

Los identificadores y campos siguientes son contratos funcionales propuestos para B, no interfaces heredadas de A. Un registro siempre conserva identidad, versión, alcance, estado y motivo. Una operación futura solo puede usar evidencia cuya procedencia y alcance correspondan a sus operandos y a esa operación exacta.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:177de00982045f2d53367c43d2a6c22d440c7eb75f134ac85c2952fafa9b0753 -->

| Objeto | Estados funcionales y transición permitida | Condición de aceptación |
|---|---|---|
| Mix y artefacto | `DECLARADO` → `IDENTIFICADO` o `RECHAZADO`; cambio de contenido o configuración exige nueva identidad y reevaluación. | Identidad y hash observados, procedencia, semántica, formato y alcance registrados; identidad individual no prueba compatibilidad. |
| Ruta / operación | `PROPUESTA` → `ADMISIBLE`, `PENDIENTE` o `RECHAZADA`. Solo `ADMISIBLE` pasa a evaluación; un cambio de padres, operación o evidencia reinicia su evaluación. | Cada operación interna y resta final cuenta con S06 favorable en su alcance; semántica y autorización completas. |
| Decisión de rama | `EN_EVALUACION` → `RUTA_INDIVIDUAL`, `RESPALDO_BASE`, `CONSENSO_PROPUESTO`, `REQUIERE_REVISION`, `ABSTENCION` o `FALLO`. Los dos estados de ruta individual registran referencia o respaldo de evaluación; `CONSENSO_PROPUESTO` requiere autorización, controles y escucha antes de una elección final. Método o soporte admisible faltante: revisión si puede resolverse; abstención si no hay guía admisible y autorizada. | Registrar rama, candidato o guía, regla y versión, motivos, alternativas, evidencia y aceptación exigida. La guía completa de esa rama es requisito del final; la otra rama puede avanzar por separado. |
| Entrega de cada rama | `NO_INICIADA` → `EN_STAGING` → `VERIFICADA` → `CONGELADA`; ante error → `FALLO`. Solo la guía maestra construida y admisible, con resta y render autorizados, habilita staging del final. | Formato, integridad y hash comprobados; publicación completa sin sobrescritura. `FALLO` no publica parcial ni habilita limpieza. |
| Residual | `NO_EVALUADO` → `DIAGNOSTICO` o `NO_COMPUTABLE`, con motivo. | Ambos finales congelados y operación admisible; registro separado sin modificar los finales. |

<!-- /coderabbit-ai-generated:v1 -->

S06 tiene estados propios: **A** permite evaluar la operación dentro del alcance respaldado; **B** deja pendiente una operación que requiere un intermedio no autorizado o acreditado; **C** bloquea la fusión. La falta de evidencia no se transforma en A. Registrar los estados nativos de MATA sin convertirlos en S06. Revisión significa información o autorización recuperable; abstención significa que no existe una elección admisible y autorizada con la evidencia disponible. Fallo describe un error operativo concreto; ninguno equivale a éxito.

## 4. Coordinador y catálogo

- **Propósito:** identificar el Mix y sus entradas, planificar recursos autorizados y coordinar dos flujos independientes. **Entradas:** Mix preparado, manifiesto, catálogo, disponibilidad, presupuesto y políticas por rama. **Salidas:** expediente por ejecución, referencias compartidas de solo lectura y planes de rama.
- **Decisiones:** registrar una ejecución de familia una sola vez aunque aporte artefactos a ambas ramas; procesar secuencialmente cuando reduzca memoria, y solo permitir concurrencia con presupuesto suficiente y justificado. Resolver dependencias sin imponer que una rama espere el resultado de la otra.
- **Dependencias y restricciones:** Mix WAV/FLAC 44.100 Hz estéreo L/R; salidas MVSEP WAV a la misma tasa y canales, profundidad variable según subtipo. El catálogo registra familia, modelo, checkpoint, versión, opciones efectivas, pasada, disponibilidad, semántica, hash y alcance de autorización; no inventa salidas por su nombre. RR y K son bases por función, no promesa de disponibilidad de un stem concreto.
- **Errores / abstención:** Mix no identificable o modificado, formato no admitido, procedencia ausente, datos contradictorios, presupuesto insuficiente o lectura fallida → registrar motivo y detener lo afectado. No transformar entradas ni repetir pruebas cerradas para llenar lagunas.
- **Aceptación:** cada rama recibe el mismo ID y hash de Mix, políticas y presupuesto propios; los artefactos no autorizados o desconocidos permanecen excluidos de las operaciones. Compartir procedencia no fusiona decisiones ni evidencia perceptual.

## 5. Semántica y constructor de rutas

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:a834178fc95318bf1ffab88af390e4975e66e7f3a56a7021fc1776a3cab920d2 -->

Las letras se califican por **familia y pasada**. `M` identifica el mismo Mix Original en ambas ramas. La nomenclatura no garantiza que todas las salidas estén disponibles en el catálogo efectivo.

| Símbolo | Reverb Removal (RR) | Karaoke (K) |
|---|---|---|
| A | `A_RR` = Restored | `A_K` = back-instrum |
| B | `B_RR` = Instrument | `B_K` = instrum-only; confirmar semántica por salida |
| C | `C_RR` = Reverb | `C_K` = vocals-back |
| D | `D_RR` = Noreverb; voz seca en la semántica de trabajo | `D_K` = vocals-lead |
| E | `E_RR` = Vocals | `E_K` = vocals-full |
| M | Mix | Mix |

### 5.1 Reverb Removal: identidades y aislamientos ideales

Bajo la **convención positiva ideal** del rector §4.1: `A_RR = B_RR + D_RR`, `E_RR = D_RR + C_RR`, `M = B_RR + D_RR + C_RR`. Las siguientes igualdades se deducen de esos axiomas (`DT`); no establecen tolerancias ni garantizan cancelación en archivos reales.

| Aislamiento o expresión | Igualdad ideal | Alcance |
|---|---|---|
| Instrument | `B_RR = A_RR − D_RR = M − E_RR` | Dos derivaciones de B; no constituyen votos independientes. |
| Reverb | `C_RR = M − A_RR = E_RR − D_RR` | `E_RR − D_RR` exige la convención positiva. |
| Noreverb | `D_RR = A_RR − B_RR = E_RR − C_RR = A_RR + E_RR − M` | `E_RR − C_RR` exige la convención positiva. La última expresión aísla D, no B. |
| Vocals y Restored | `E_RR = M + D_RR − A_RR`; `A_RR = M + D_RR − E_RR` | Reordenaciones de la identidad maestra. |
| Comprobación de consistencia | `A_RR + E_RR = M + D_RR`; `A_RR + E_RR − M − D_RR = 0` | Identidad de comprobación; el lado izquierdo de la segunda igualdad no estima B. |
| Diferencia diagnóstica | `M + C_RR − A_RR − E_RR = C_RR − D_RR` | Bajo los axiomas positivos; no se espera nulidad general ni se habilita una ruta. |

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:1887c0bf24683eee3cf5256e3d96f154e07ea25e5af85393679af3832fa8cb09 -->

Bajo los axiomas positivos, las comprobaciones de RR se expresan como `A_RR − B_RR − D_RR = 0`, `E_RR − D_RR − C_RR = 0`, `M − B_RR − E_RR = 0`, `M − A_RR − C_RR = 0` y `A_RR + E_RR − M − D_RR = 0`. Un residuo real mide discrepancia frente a la relación evaluada; no determina la calidad del modelo.

**Observaciones empíricas reportadas por Will en el original RR (Eq 1–3):** `A_RR − D_RR = B_RR`, `M − (A_RR − D_RR) = E_RR` y `D_RR ± C_RR = E_RR`, con signo dependiente del modelo. Esta revisión no reprodujo esas observaciones. La polaridad se debe acreditar con evidencia pertinente al modelo y a la configuración efectivos antes de admitir la operación (S06). No se presume signo universal ni se repiten verificaciones cerradas por esta observación. La cancelación real o su tolerancia siguen sin acreditarse mediante la derivación ideal.

<!-- /coderabbit-ai-generated:v1 -->

### 5.2 Karaoke: identidades y correspondencia funcional

Identidades ideales del rector §4.1: `A_K = B_K + C_K`, `E_K = C_K + D_K`, `M = B_K + C_K + D_K`, `M = A_K + D_K`. Las comprobaciones ideales se expresan con componentes de K: `A_K − B_K − C_K = 0`, `E_K − C_K − D_K = 0`, `M − B_K − C_K − D_K = 0`, `M − A_K − D_K = 0` y `M − B_K − E_K = 0`. La expresión `A_K + E_K − M − D_K = C_K − D_K` no es una prueba de nulidad de K.

| Resultado | Componente retirado | Reconstrucciones Karaoke bajo los axiomas ideales |
|---|---|---|
| SDV (voz) | Estimación instrumental | `M − B_K`; `M − A_K + C_K`. |
| SDI (instrumental) | Estimación vocal | `M − E_K`; `M − C_K − D_K`. |

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:fd6c7d7bc65b45b8c7ab7c6e99dfe3b20e8891b643a08197069d1dbd355fb488 -->

Las relaciones empíricas son aproximadas: puede haber fuga de lead en `C_K` y fuga de backings en `D_K`. El original K §3 plantea como hipótesis empíricas `A_K − C_K ≈ B_K`, `M − (A_K − C_K) ≈ E_K` y `C_K + D_K ≈ E_K`. Según el original K §8 y la auditoría §3.6, `add_opt2=0` corresponde a usar tal cual y `add_opt2=1` a extracción vocal previa; registrar el modo efectivo y no intercambiar salidas de modos o pasadas distintos dentro de una derivación. La vigencia de esas opciones en el catálogo efectivo sigue pendiente (P02).

<!-- /coderabbit-ai-generated:v1 -->

**Separación de familias:** `C_RR` (Reverb) y `D_RR` (Noreverb) no son `C_K` (vocals-back) ni `D_K` (vocals-lead). La semejanza formal de una ecuación no acredita equivalencia semántica, compatibilidad de artefactos ni un resultado acústico. Una hipótesis sobre fugas, cancelación o calidad requiere evidencia propia y no se deduce de estas igualdades.

### 5.3 Estimaciones candidatas y admisibilidad


<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:858840b6d1c76c09f86b2d46ab47105eba271e6bacadcd87362e3df3774b2e13 -->

| Rama | Referencia y candidatos funcionales (no activación) | Controles específicos |
|---|---|---|
| SDV | RR: `B_RR`, `A_RR − D_RR`, `Mix − E_RR`. K complementaria: `B_K`, `A_K − C_K`, `Mix − C_K − D_K`. | Confirmar componente instrumental; en K no confundir `A` con `B`; registrar riesgo de sustraer voz o instrumento. La doble resta con `Mix − E` depende de `E`, no constituye una fuente independiente. |
| SDI | K: `E_K` o `C_K + D_K`. RR complementaria: `E_RR` o `D_RR + C_RR` solo si la convención positiva está acreditada para el modelo y la configuración efectivos. | Confirmar cobertura vocal y fugas; `D` sola no representa voz completa y `C_RR` puede incluir colas instrumentales. |

<!-- /coderabbit-ai-generated:v1 -->

- **Propósito y entradas:** construir recetas de estimación con Mix y artefactos de solo lectura, identidad, semántica, configuración y evidencia guardada. **Salida:** candidato y grafo de padres con fórmula versionada, orden y signos, ámbito, decisiones y estados por operación.
- **Decisiones / dependencias:** una receta interna combina solo stems pertinentes de la misma pasada, modelo, checkpoint y configuración; no reconstruye una ruta cruzando pasadas. Se contrastan estimaciones completas de igual componente entre familias únicamente con semánticas, soportes y evidencia compatibles. Registrar `add_opt1` y `add_opt2` efectivos de K; los significados 0/1 figuran en la auditoría consultada §3.6, pero su vigencia en el catálogo efectivo sigue sin verificar. No inferir modos por nombres.
- **Restricciones:** evaluar S06 para cada suma, resta o fusión y para la resta final, con Mix, soporte, L/R, escala, polaridad, fase y correspondencia según evidencia existente. Misma pasada, cabeceras iguales o lag de envolvente no bastan. La discrepancia local puede orientar escucha; no identifica por sí sola el error.
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:686a39fae65de8cec69ea29d9016c834aef873deb6461fcf68e73a2f633e0e3f -->

- **Errores / abstención:** falta de padre, semántica o evidencia aplicable, fórmula o signos inconsistentes, modo desconocido o S06 B/C → pendiente o rechazo según el motivo; conservar respaldo válido para evaluación y dejar pendiente la guía o abstenerse. **Aceptación:** no se ofrece como admisible ninguna ruta incompleta ni se cuentan como independientes derivaciones de la misma pasada.

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:c6c3d77e954183d2573e9c9de66ccc291333e84c8f89d75c68cc3f16ea30cae2 -->

## 6. Flujo SDV y flujo SDI

### 6.1 SDV: conservar identidad vocal

- **Propósito:** retirar del Mix Original la guía maestra instrumental `G_I` para conservar voz, respiraciones, articulaciones, coros, timbre, expresión, reverb vocal, dinámica y espacio. **Entradas:** Mix Original, candidatos instrumentales de RR como base, soportes instrumentales pertinentes y evidencia por operación.
- **Decisiones / dependencias:** evaluar primero la base RR admisible y los soportes justificados. Construir `G_I` es obligatorio; requiere método aprobado y contribución de la base y los soportes admitidos. Registrar por separado la semántica del operando y la evidencia perceptual del resultado.
- **Salida y aceptación:** tras autorización futura, `SDV = Mix Original − G_I`. Exigir guía completa y trazable, resta S06 admisible y valoración perceptual del propietario. Si falta método, soporte admisible o evidencia exigida, dejar la rama pendiente o abstenerse. Una candidata RR individual no sustituye `G_I`.

### 6.2 SDI: reducir voz sin vaciar la instrumental

- **Propósito:** retirar del Mix Original la guía maestra vocal `G_V` para preservar cuerpo, timbre, ataques, transitorios, colas instrumentales y estéreo. **Entradas:** Mix Original, candidatas vocales de MVSEP Karaoke como base, soportes vocales pertinentes y evidencia por operación.
- **Decisiones / dependencias:** comenzar por la base K admisible. Considerar RR u otro soporte vocal justificado sin asumir que `C_RR` es reverb exclusivamente vocal. Registrar riesgos para lead, coros, espacio y preservación instrumental. Construir `G_V` es obligatorio; requiere método aprobado y contribución de la base y los soportes admitidos.
- **Salida y aceptación:** tras autorización futura, `SDI = Mix Original − G_V`. Exigir guía completa y trazable, resta S06 admisible y valoración perceptual del propietario. Si falta método, soporte admisible o evidencia exigida, dejar la rama pendiente o abstenerse. Una candidata K individual no sustituye `G_V`.

<!-- /coderabbit-ai-generated:v1 -->

## 7. Modelos, evaluación y selector adaptativo

**Modelos.** RR y K proporcionan referencias para sus ramas. BS-Roformer, Mel-Band RoFormer, BS-PolarFormer y SubRoformer son complementos potenciales, sujetos a justificación técnica, semántica, procedencia, disponibilidad, autorización y evidencia pertinente. Los demás modelos citados en la investigación son exploratorios y su admisión al catálogo está pendiente. La arquitectura compartida o una salida parecida no prueban independencia de errores; modelos o derivaciones correlacionadas no se cuentan como votos independientes.

**Evaluador de rutas.** Propósito: separar admisibilidad técnica, observaciones, riesgos y valoración perceptual. Entradas: rutas completas, S06, evidencia MATA aplicable y política por rama. Salidas: expediente con cobertura, riesgos y candidatos comparables; no declara calidad acústica por una cifra. Dependencias: identidad, semántica y soporte equivalentes para el contraste. Error o abstención: evidencia incompatible, parcial o contradictoria → registrar límites y solicitar revisión. Aceptación: una ruta es evaluable solo dentro de la cobertura acreditada; `COMPARABLE` no autoriza una resta.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:6256906dd4b913ff5b2e41b9a235d490a1d26cf7377aae369989138f68dacaa8 -->

**Selector por rama.** Entradas: evaluaciones, base individual, soportes pertinentes, presupuesto, regla versionada autorizada y, cuando exista, escucha identificada. Salida: estado de §3, alternativas y motivos. Evalúa la base individual como referencia y selecciona información admisible para construir la guía de su rama mediante un método aprobado. S01 puede conservarse como respaldo de evaluación; no habilita un resultado final individual. S02 (DCS recomienda candidato, DES propone subconjunto) solo opera bajo cobertura y regla aprobadas. R1–R7 son hipótesis. La confianza expresa cobertura de requisitos, no calidad estimada a partir de métricas, acuerdo o género. Si falta método, soporte admisible o evidencia exigida, registrar revisión o abstención según §3. La recomendación técnica no sustituye la aceptación del propietario.

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:94aebb14c7cdf69fdc287e643b200a8507f24e9ebb4668c84cbfe1fc7a84db22 -->

## 8. Consenso y fusión: condiciones de habilitación

**Propósito:** construir las guías maestras obligatorias de §6. **Entradas:** base y soportes admisibles del mismo componente y rama, semántica y soporte compatibles, S06 por operación, política y método autorizados. **Salida:** propuesta de guía con trazabilidad de padres, configuración, alcance, riesgos y referencia individual. Ningún resultado final cerrado vuelve a la fusión. **Dependencias:** autorización específica, justificación matemática, coste, límites, evidencia de beneficio y escucha del propietario.

**Método pendiente:** la obligación de construir ambas guías está aprobada. El método concreto de `G_I` y `G_V` no está aprobado; no se asume promedio, ponderación, fusión de máscaras ni otra fórmula. S03, S07 y S08-A permanecen deshabilitados hasta aprobación específica. Si falta método o soporte admisible, o una incompatibilidad impide una operación, dejar pendiente la rama o abstenerse, sin sustituir la guía por S01. Solo habilitar el render del final con la guía completa y admisible, los controles de la resta y las autorizaciones aplicables.

| Método / función | Estado y condiciones por rama |
|---|---|
| S01 referencia individual | Referencia, respaldo y candidata de evaluación si es admisible y autorizada. No sustituye `G_I` ni `G_V`. |
| S02 DCS/DES | Condicionado a regla explicable, cobertura y autorización; umbrales y R1–R7 pendientes. DES propone subconjunto, no fusiona. |
| S03 ponderación interpretable | Deshabilitada hasta aprobación específica; exige autorización y calibración por rama y ámbito; evidencia de sesgo, varianza y covarianza de errores y escucha fuera del ajuste. No derivar covarianza solo del desacuerdo. La media aritmética es comparación experimental, no valor por defecto ni garantía de superar el mejor estimador. |
| S04 desacuerdo | Diagnóstico; señala pasajes para revisión, no estima cuál candidato acierta. |
| S05 residual | Diagnóstico posterior al cierre; condiciones y límites en §11. |
| S06 admisibilidad | A/B/C según §3; aplicar a operación exacta usando evidencia ya disponible. |
| S07 máscaras / guías | Deshabilitado hasta aprobación específica; exige mapas o máscaras realmente disponibles, compatibles y autorizados; definir su semántica, soporte, ecuación, límites y retorno. No modificar finales cerrados. |
| S08-A complejo o magnitud con fase de ancla | Deshabilitado hasta aprobación específica; exige representaciones complejas del mismo componente, evidencia aplicable de relación de fase, definición del objeto, reconstrucción, riesgos y retorno. La fase de ancla no garantiza calidad. |
| S08-B Wiener/MWF; S09 Huber o mediana geométrica compleja | Diferidos; no habilitar por cantidad de entradas. Una eventual propuesta deberá especificar hipótesis, recursos y evidencia; S09 prevé al menos tres estimaciones suficientemente diversas, condición necesaria no suficiente. |
| S10 / S11 nivel 1 | Separación por objetivo y decisión global por canción. Las regiones documentan cobertura, desacuerdo y escucha; no conmutan audio en V1. Nivel 2 regional, conmutación cuadro a cuadro y métodos entrenados permanecen diferidos. |

<!-- /coderabbit-ai-generated:v1 -->

## 9. Evidencia, procedencia y MATA

- **Propósito:** conservar evidencia independiente de la decisión y hacer recuperable su alcance. **Entradas:** manifestaciones de origen, hashes observados, parámetros, solicitudes y resultados MATA, decisiones y escucha. **Salidas:** registros versionados y referencias de solo lectura, incluidos estados nativos y motivos.
- **Campos mínimos:** `run_id`, `song_id`, hash y fuente del Mix, formato, tasa, canales, frames y revisión; `source_id`, `candidate_id`, rama, componente y semántica confirmada o pendiente; familia, modelo, checkpoint, versión, opciones, pasada, padres y hashes; fórmula, orden, signos y S06 por operación; solicitud, observación, revisión, región, escala, origen real o sintético, límites, regla, alternativa y motivo; escucha con revisor, candidatos y hashes, pasajes, prioridades y resultado; final y hash, método de verificación y estado; residual o motivo de no computabilidad.
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:446448de7a011d219e10c7d42c49169895c51ff176474abb80d091d8c3f936c9 -->

- **Intercambio MATA:** entregar Mix y referencias a stems, operandos o resultados distintos, con finalidad PRE, POST o comparación, regiones en frames, canales y requisitos. Consumir PRE guardado, cobertura M1, correspondencia M2, observaciones M3, estados M4 y consolidación M5. Reutilizar registros solo con hash, parámetros, región, escala y revisión compatibles, y procedencia permitida para B. La referencia a registros existentes no autoriza importar resultados de RR-MK ni otros componentes de A: para ello se requiere autorización expresa y específica del propietario. M5 no repite mediciones ni amplía su alcance. Mix es contexto, no equivalente a voz o instrumental; diferencias de potencia no son espectro de diferencia de audio.

<!-- /coderabbit-ai-generated:v1 -->
- **Límites y decisiones:** M2 no emite `VERIFIED` operativo; M4 puede abstenerse. Conservar `NO_COMPARABLE`, `ABSTAINED`, `FAILED`, `synthetic_outcome` separado y solicitudes no atendidas. Un `COMPARABLE` eventual solo acredita el contraste de observaciones dentro de su ámbito: no acredita S06, una resta ni una selección. Si no hay PRE compatible, registrar ausencia; no producir uno nuevo bajo este encargo.
- **Errores / abstención:** evidencia de otra revisión, región, señal, escala o propósito; identificación ambigua; contradicción; estado fallido o no comparable → no extrapolar; solicitar revisión o abstenerse. **Aceptación:** una decisión y cada operación pueden reconstruirse desde referencias con alcance y estado sin adjudicar resultados no emitidos.

## 10. Protección y cierre de los finales

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:7a18e4f650ad348ebf92702ffebc63c106e0a9e579b9e6ef4a509bddf8db3f79 -->

- **Propósito / entradas / salidas:** producir en una etapa futura autorizada una entrega por rama a partir del Mix y la guía maestra obligatoria de esa rama, construida con método aprobado, base y soportes admisibles, con su decisión y S06; salida completa identificada y congelada o fallo registrado.

<!-- /coderabbit-ai-generated:v1 -->
- **Decisiones / dependencias:** decodificar según subtipo real; cálculo interno FLOAT64 sin cuantización intermedia a entero o FLOAT32; escribir progresivamente en staging privado y convertir a WAV IEEE Float32 solo al final. Mantener 44.100 Hz y estéreo L/R. Preservar índices absolutos, estado, solapamiento y cola entre bloques; presupuestar buffers, decodificación, FFT nativa, escritura, espacio temporal y concurrencia. No reducir precisión ni truncar para caber en memoria.
- **Restricciones:** no remuestrear, realinear ni cambiar canales rutinariamente; no normalizar, ajustar ganancia, aplicar EQ, compresión, limitación o dither. No recortar muestras: si un valor no es finito o representable, abortar. Cerrar, verificar formato, integridad y hash antes de publicar sin sobrescribir; conservar entregas anteriores. Sin autorización de limpieza y manifiesto verificado, no limpiar; solo temporales propios son candidatos de limpieza autorizada.
- **Errores / abstención:** espacio o memoria insuficientes, lectura/escritura fallida, valor no representable, verificación o publicación fallidas → `FALLO`, sin publicar parcial, sobrescribir ni habilitar limpieza. Adaptación externa necesaria pero no autorizada → abstención. **Aceptación:** final completo, verificable, identificado e inmutable; nunca vuelve a fusión o reparación.

## 11. Residual diagnóstico

- **Propósito / entradas / salida:** si ambos finales están congelados y la operación es admisible, registrar por separado `R = Mix − (SDV + SDI)`; en caso contrario `NO_COMPUTABLE` con motivo. Sus referencias deben identificar Mix, finales y alcance de evidencia.
- **Decisiones / restricciones:** su valor pequeño o grande no atribuye errores a una rama, no mide calidad, no fija pesos y no garantiza recuperación de contenido. No optimizarlo, reinyectarlo, forzar suma al Mix ni cambiar finales. **Error / abstención:** final ausente, no congelado o S06 no favorable → no computar. **Aceptación:** diagnóstico separado, trazable y sin efecto sobre las decisiones o archivos cerrados.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:ee2d4df59abb67b4acbf6a9bd9f94a17a53bbf2050be143710c9674c1adddf37 -->

## 12. Secuencia operativa futura, condicionada a autorización

1. Registrar Mix, manifiesto, presupuesto y políticas separadas. Reutilizar PRE compatible, o registrar ausencia. Identificar stems disponibles, sin ejecutar MVSEP por esta especificación.
2. En cada rama, enumerar rutas base y complementarias justificadas; registrar padres, semántica y operaciones. Aplicar S06 con evidencia existente a cada operación exacta y a la resta final; dejar pendiente o rechazar lo no respaldado.
3. Evaluar base, soportes y observaciones MATA por rama; conservar estados nativos, riesgos y S01 como referencia o respaldo de evaluación. No elegir una individual como final.
4. Construir cada guía con su base y soportes admisibles solo tras la aprobación específica del método y los controles de §8. Si falta método, soporte o evidencia aplicable, dejar pendiente la rama o abstenerse. La otra rama conserva su decisión independiente.
5. Solo con guía maestra admisible y resta y render autorizados, escribir la salida de §6 en staging, verificar y congelar por rama. El propietario conserva la aceptación sonora definitiva. Un fallo no entrega un parcial ni cambia otra entrega. Consolidar registros existentes.
6. Con ambos finales congelados, evaluar admisibilidad del residual y registrarlo o declarar no computabilidad. Verificar manifiesto antes de cualquier limpieza autorizada.

<!-- /coderabbit-ai-generated:v1 -->

## 13. Pendientes, riesgos y condiciones para diseño técnico modular

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:70df0fd080d6e520234eb68f44a489b8d2a2e5c2bf8777a887b8f782ae054b38 -->

<!-- coderabbit-ai-generated-section:v1:79cedf4e130f2c4d0d9d7a1acd5263d7535796f54b752ae59f27bbdce9d3569d -->
<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:2d729c3375fee517156dc047aaedb58b72a1910df15057b576b1d27fa9e1da87 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:45a2c61dbd750f4b0fdb933a36cfe0fd355cfe2619751656824b97346ca39d94 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:33782aa4aeb0fb8808c41065cdbc4bb78e68f2c76617d01cbffb2a1a06342254 -->

| ID | Pendiente o riesgo | Condición para avanzar / evidencia requerida |
|---|---|---|
| P01 | Contraste documental cerrado: originales RR y K consultados (§1.2); discrepancias corregidas en §5. | No acredita cumplimiento empírico para un modelo o configuración. La comprobación de catálogo sigue en P02. |
| P02 | Salidas reales A–E por variante, semántica `B_K`, opciones K y disponibilidad/cuotas. | Contraste documental del catálogo efectivo y origen de cada artefacto; sin ejecutar MVSEP ni repetir pruebas cerradas. La auditoría §3.6 documenta los valores observados de `add_opt2`, no acredita su vigencia actual. |
| P03 | Catálogo efectivo y elección de soportes pertinentes para cada guía obligatoria. | Decisión explícita por modelo, stem, propósito, versión y rama; justificación y admisibilidad. Sin soporte admisible, dejar pendiente la guía o abstenerse. |
| P04 | Método concreto de construcción de `G_I` y `G_V`, políticas S02 y criterios de daño. | Diseñar y aprobar por rama, operación y ámbito (DT03 y DT07). S03, S07 y S08-A siguen deshabilitados hasta aprobación específica; no adoptar fórmulas, pesos ni umbrales por defecto. |
| P05 | Ausencia de correspondencia M2 operativa o evidencia para una combinación; cambios de configuración. | Registrar alcance y estados. Conservar base como referencia de evaluación; dejar pendiente la guía o abstenerse. No inventar S06 A ni repetir verificaciones cerradas. |
| P06 | Sesgos compartidos, fugas, cancelación, deterioro de voz, transitorios y estéreo. | Evidencia pertinente y protocolo de escucha con criterios de daño, comparaciones y revisión del usuario; sin declarar ganador por métricas. |
| P07 | S08-B, S09, métodos entrenados y selección regional. | Permanecen diferidos; requieren propuesta, condiciones y autorización separadas. En V1 no hay conmutación regional. |
| P08 | Protocolo perceptual y criterios de aceptación por canción. | Acordar pasajes, candidatos, referencias, prioridades y registro; aceptación final del usuario (`PVA`). |
| P09 | Presupuesto de memoria, staging y continuidad numérica. | Diseño técnico debe especificar límites, representación, bloques y fallos; futuras mediciones solo con autorización y sin repetir ensayos cerrados. |

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f1d0e1ba4130385de1409a22fe5d3f686ba70e93233d5db2a38ee2e9a598b600 -->

**Puerta para diseño técnico modular:** conservar C01–C08 y los contratos de §§3–12; identificar por componente responsabilidades, entradas, salidas, estados, errores, abstenciones y trazabilidad; conservar el contraste documental de P01 y atender P02–P09 según el método o decisión afectados. El diseño técnico puede especificar interfaces propias y un plan de validación futura, pero la implementación, la ejecución, las campañas y el procesamiento de audio requieren autorización separada. Un método sin condiciones aprobadas permanece deshabilitado.

<!-- /coderabbit-ai-generated:v1 -->

## 14. Trazabilidad al rector y cierre

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:9d4e0d85ccea27f3b4a9fb9f014b1965ae08fb40f75154bfcc28aaa3df2599ff -->

<!-- coderabbit-ai-generated-section:v1:047a844db7273452c2dc12a6d762d5dfcc30bba001b439f8206c91754a19df5c -->
<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:8c91dd91a73837f8bd94c12bda0c358533bf6dcd8ce32630cb35f1b60604e87a -->

| Área | Rector | Especificación |
|---|---|---|
| Arquitectura, bases e independencia de A | §§3.1–3.4 | §§2, 4, 6, 7 |
| Semántica, rutas y S06 | §4; original RR (axiomas, aislamientos, Eq 3–4 y Grupo 1); original K §§1–8 y 10 | §§1.2, 3, 5, 6, 13 (P01) |
| Selectores, consenso y regiones | §5 | §§6–8 |
| MATA y registros | §§6.1–6.2 | §9 |
| Secuencia, formato, cierre, residual y recursos | §§6.3–6.5 | §§10–12 |
| Contradicciones y pendientes | §§10–11 | §§1, 2, 13 |
| Continuidad y límites de A | Maestro v3.0 §§0, 1, 6–7; manual RR-MK §§1.2, 11.5, 12.1, 14.1 | §§1–2, 9, 13 |

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:faa4ccf7d6fd5e494dd0d567cf197e9ee7a6935952b4c9ee90797b02fd87a856 -->

### 14.1 Registro de actualización y contradicciones eliminadas

**Base:** EF V1 en commit `a07f17184d6b797534c73203e776cb2ef874b653`. **Alineación:** [Diseño Técnico Modular V1](https://github.com/Yasuken1986/Antigravity_v2/blob/e7c548e6ffab46136bb4325c3ee2e93a89274865/public/investigaciones/DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md), commit `e7c548e6ffab46136bb4325c3ee2e93a89274865`; [Consolidado V1](https://github.com/Yasuken1986/Antigravity_v2/blob/03643344ed699440ad271adebac636c923d83e27/public/investigaciones/DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md), commit `03643344ed699440ad271adebac636c923d83e27`. La decisión posterior del propietario prevalece sobre la alternativa individual como final y la opcionalidad de la construcción de guías en el marco anterior. El consolidado conserva su redacción histórica.

| Contradicción eliminada en EF | Cambio y trazabilidad |
|---|---|
| Una estimación individual podía ser operando final. | §§2–3, 5.3, 6–8, 10 y 12 exigen la guía propia con su base y soportes. S01 queda como referencia de evaluación. Diseño Técnico §§1, 5, 7–9. |
| El flujo podía prescindir de construir la guía o entregar una individual ante falta de condiciones. | §§3, 6, 8 y 12 separan la obligación aprobada de la habilitación del método. Si faltan método o soportes admisibles, revisión o abstención de esa rama. Diseño Técnico §§6–7 y 9. |
| La tabla de métodos podía leerse como habilitación opcional vigente. | §8 y P04 mantienen S03, S07 y S08-A deshabilitados hasta aprobación específica. **El método concreto de ambas guías sigue pendiente.** Diseño Técnico §6 y DT07. |

**Contraste documental:** coinciden los componentes, bases, soportes, restas, independencia, bloqueo y criterio de entrega con el Diseño Técnico citado. Se conservan S06, los controles de cierre, el residual diagnóstico y las restricciones de dependencias. Se preservan las identidades algebraicas auditadas de §§5.1–5.2; no se repitió su auditoría.

Esta entrega es únicamente documental. No se implementó código, no se ejecutaron motores ni MVSEP y no se procesaron canciones o audio. La especificación no declara ganadores ni modifica RR-MK, el documento consolidado o los WAV finales.

<!-- /coderabbit-ai-generated:v1 -->
