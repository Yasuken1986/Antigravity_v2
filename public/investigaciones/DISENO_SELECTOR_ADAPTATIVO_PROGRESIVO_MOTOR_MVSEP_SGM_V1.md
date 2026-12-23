<!-- coderabbit-ai-generated:v1 -->

# Diseño del subsistema de selección adaptativa progresiva V1

**Estado:** diseño documental propuesto; los niveles, reglas y transiciones requieren autorización antes de su implementación o uso. No se implementa el selector ni se ejecuta audio. Las bases y las dos guías obligatorias siguen el contrato vigente.

## 1. Alcance y contrato heredado

Fuentes en la revisión `c50d5f83aefcf6d1c1fc9506033d4d611ce3b917`: [Especificación Funcional](./ESPECIFICACION_FUNCIONAL_MOTOR_MVSEP_SGM_V1.md) §§2–3 y 6–9, 12–14; [Diseño Técnico Modular](./DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md) §§4–6, 8 y DT03/DT07; [Consolidado](./DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md) §§4–6; [Protocolo de Evaluación](./PROTOCOLO_EVALUACION_GUIAS_MAESTRAS_MOTOR_MVSEP_SGM_V1.md) §§1–5 y [Primera Campaña](./PROTOCOLO_PRIMERA_CAMPANA_EXPERIMENTAL_MOTOR_MVSEP_SGM_V1.md) §§1–4.

**Interpretación de la ruta individual:** la solicitud conserva la selección individual y el respaldo; EF §§6–8 y 12 exige G_I y G_V con base y soportes y reserva S01 como referencia y respaldo de evaluación. Este diseño permite elegir S01 para observar o comparar, sin presentarla por sí sola como entrega final. Si faltan soporte, método o evidencia, la rama queda pendiente o se abstiene. Para permitir una entrega final individual sería necesario cambiar expresamente el contrato rector; este documento no propone ni ejecuta ese cambio.

SDV conserva la base RR y evalúa soportes instrumentales para G_I; SDI conserva la base Karaoke y evalúa soportes vocales para G_V. Ninguna rama consume la guía ni la decisión de la otra. La aceptación perceptual final es del propietario y se vincula al hash del archivo entregado.

Los **niveles de autonomía** 1–3 que se definen aquí no son los niveles de S11: S11 nivel 1 mantiene decisión global por canción; S11 nivel 2 regional sigue diferido. S03, S07 y S08-A siguen deshabilitados. No se habilita un método o modelo por elegir un nivel; no se presupone una fórmula de fusión, no se usa SDR como criterio decisorio y S05 residual es solo diagnóstico. No se transfieren código, dependencias, configuraciones ni resultados de MOTOR_RR-MK, ni se repiten sus cuatro rutas básicas sin justificación independiente y autorización.

## 2. Arquitectura propuesta

El contrato común admite tres políticas de autonomía sin cambiar los componentes de evaluación:

| Componente | Entrada → salida | Responsabilidad y límite |
|---|---|---|
| Inventario por rama | Mix, catálogo y manifiesto → rutas con identidad, padres, opciones y estado | Identifica referencia S01, soportes, candidatas de guía y autorizaciones; nunca habilita rutas diferidas. |
| Admisibilidad | Operación exacta, evidencia previa y autorización → S06 A/B/C y alcance | A permite evaluar dentro de su cobertura; B deja pendiente; C bloquea la combinación. No convierte falta de evidencia ni `COMPARABLE` en A. Aplicar también a la resta final. |
| Evaluador SDV / SDI | Rutas y evidencia admisible → informe por criterio | Evaluadores separados, con controles de §4 y sin compensar daño por beneficio. Una señal no identificada queda desconocida. |
| Política de autonomía por rama | Informe, nivel activo y reglas versionadas → elección, recomendación o abstención | Usa el mismo expediente. Los niveles pueden diferir entre ramas; una decisión no cambia el nivel de la otra ni habilita el render. |
| Registro y control del propietario | Decisión, alternativas y escucha → historial auditable | Guarda motivos, actor, cambios y aceptación; separa selección de ruta, autorización de ejecución, entrega y aceptación perceptual. |

**Estados propuestos:** `PROPUESTA → ADMISIBLE / PENDIENTE / RECHAZADA` para ruta y operación, conforme a EF §3; una evaluación admisible puede terminar en `RECOMENDADA`, `SELECCIONADA`, `REQUIERE_REVISION` o `ABSTENCION`. Una selección individual para evaluación tiene alcance distinto de una candidata de guía completa. Cambio de Mix, padres, configuración, operación, evidencia, regla o autorización invalida la decisión afectada y exige reevaluación. No propagar automáticamente esa invalidación a decisiones independientes de la otra rama salvo que compartan la entrada modificada.

## 3. Flujo de los niveles de autonomía

| Nivel | Flujo de decisión por canción y rama | Autoridad |
|---|---|---|
| **1 — Manual** | Presentar rutas admisibles y pendientes, base S01, cobertura y causas de bloqueo. El usuario elige una alternativa admisible para su alcance o pide revisión; si ninguna cumple, se registra abstención. | El propietario decide la ruta SDV y la ruta SDI. Elegir S01 solo autoriza la comparación expresamente permitida, no una entrega sin guía. |
| **2 — Semiautomático** | El evaluador aplica una regla de rama aprobada y versionada. Recomienda una ruta admisible con criterios, alternativas y motivos, o se abstiene si no hay evidencia suficiente. | El propietario acepta, elige otra ruta admisible o rechaza la recomendación. La recomendación no es selección final ni permiso para construir. |
| **3 — Automático** | Una política autorizada selecciona solo dentro de un ámbito validado y con todos los controles de fiabilidad y admisibilidad satisfechos; fuera de ámbito, ante empate no resuelto o evidencia insuficiente, se abstiene y solicita intervención. | La selección técnica no sustituye autorización de operaciones ni la aceptación auditiva final del propietario. No hay activación automática por defecto. |

En cualquier nivel, una ruta bloqueada no puede seleccionarse para ejecución. La elección manual tampoco elude S06 o el requisito de guía. Ante abstención, conservar S01 como referencia y respaldo de evaluación; no generar un final alternativo fuera del contrato. El selector registra una decisión global por canción y rama: los pasajes sirven para documentar la evidencia, no para cambiar de ruta por región o cuadro.

## 4. Evidencia y criterios por rama

La evaluación registra por separado evidencia directa de identidad/señal, escucha atribuida al propietario, indicadores indirectos e hipótesis. Un stem estimado no es referencia aislada auténtica: sin referencia independiente del mismo Mix no se puede cuantificar con certeza la fuga de cada fuente o atribuir una discrepancia ambigua.

| Dimensión | SDV / G_I | SDI / G_V |
|---|---|---|
| **Composición y cobertura** | Confirmar semántica y procedencia de RR y soporte instrumental; identificar qué acompañamiento y qué posible voz contiene cada estimación. | Confirmar alcance vocal de Karaoke y soporte: lead, coros y colas pertinentes; distinguir instrumental presente en la guía. |
| **Fugas y pérdidas** | Controlar voz en G_I y acompañamiento residual en SDV. Un soporte de menor energía puede perder instrumentos; comprobar ambos por separado. | Controlar voz residual en SDI y fuga instrumental en G_V. Vigilar que no se pierda voz ya estimada en K ni se retire acompañamiento útil. |
| **Protección perceptual** | Comparar con S01 voz, articulación, timbre, respiraciones, coros, reverb, espacio y naturalidad; proteger también ataques y cuerpo del acompañamiento. | Comparar con S01 limpieza instrumental, ataques, cuerpo, timbre, colas, dinámica y estéreo; proteger cobertura vocal para no dejar nueva voz residual. |
| **Soporte y combinación** | Exigir evidencia localizada de que el soporte ayuda al defecto vocal atribuido a RR y protege instrumento. | Exigir evidencia de que el soporte aporta voz omitida por K y protege el instrumental. |

**Complementariedad:** comparar la candidata y sus controles con S01 de su propia rama y el mismo Mix. Una diferencia de arquitectura, una coincidencia o un desacuerdo entre modelos no prueban errores independientes. Para un aporte demostrado se necesita un evento atribuible, beneficio reproducible en el ámbito respaldado, controles protegidos satisfechos y validación en datos reservados; con solo stems se puede concluir «plausible» cuando la fuente no sea identificable. Una combinación debe justificar además sus propios riesgos, autorización y S06 por operación; no recibe preferencia por tener más modelos.

**Regla de veto:** una mejora no compensa un daño relevante en voz, instrumento, transitorios, colas, estéreo o naturalidad. La importancia del daño, el método de escucha, cobertura y tolerancias requieren aprobación antes de aplicarse; no se inventan umbrales. Desacuerdo, controles incompletos, falta de correspondencia o atribución ambigua producen revisión o abstención, no una confianza numérica asumida.

## 5. Registro y transición de autonomía

Por cada canción y rama guardar: ID y hash del Mix y artefactos; procedencia, modelo, modo, versión y padres; alcance de la operación y S06 con evidencia; alternativas, criterios y pasajes; resultados separados de observación, medida indirecta, hipótesis y escucha; riesgos y controles sin resolver; regla, revisión, nivel y ámbito; recomendación y motivo; elección o abstención, actor y fecha; autorización y referencias de ejecución; hash escuchado, decisión perceptual y hash entregado. Conservar rechazos y cambios como eventos trazables. Si el archivo cambia, la aceptación previa no se transfiere.

| Cambio propuesto | Evidencia necesaria y autorización |
|---|---|
| **1 → 2 por rama** | Definir y aprobar criterios, vetos, cobertura y protocolo de escucha. En una etapa futura autorizada, comparar recomendaciones registradas frente a decisiones documentadas del propietario en casos variados y datos reservados, contando también errores, desacuerdos y abstenciones; revisar si los controles identifican daños y si los motivos son comprensibles. La evidencia de una rama no habilita la otra. Requiere autorización expresa y ámbito definido. |
| **2 → 3 por rama** | Establecer de antemano límites aceptables de selección errónea y daño no detectado, cobertura, tamaños y composición de muestra, procedimiento de evaluación independiente, manejo de incertidumbre y abstención. En evaluación futura con casos reservados y fuera de ajuste, demostrar que se cumplen esos límites frente a referencias y escucha válidas; documentar errores, casos fuera de ámbito y su frecuencia, no solo aciertos. Sin datos suficientes para estimar la fiabilidad no se habilita. Autorizar explícitamente nivel, rama, tipos de material y reglas; mantener aceptación perceptual del propietario. |

Los valores y el plan estadístico aún no están aprobados; estas condiciones no afirman que la automatización sea alcanzable. Validar y aprobar de nuevo ante cambios que afecten modelo, datos, entorno o regla. Cualquier discrepancia relevante, pérdida de cobertura o retirada de autorización devuelve la rama a revisión o nivel manual según política aprobada; hasta entonces se abstiene.

## 6. Límites pendientes

Están pendientes métodos de G_I/G_V, reglas S02, criterios de daño, escucha, evidencia de complementariedad y límites verificables de fiabilidad. Sin ellos solo puede diseñarse la interfaz y registrarse que falta decisión; no puede declararse óptima ni ejecutarse una selección. La escucha del propietario no sustituye procedencia ni S06, y una comprobación técnica no garantiza naturalidad perceptual. Esta propuesta no modifica los documentos rectores, no implementa motores, no usa MVSEP y no procesa audio.
