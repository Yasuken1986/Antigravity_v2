# DISEÑO CONSOLIDADO DE `MOTOR_MVSEP-SGM` — V1

**Proyecto:** `MOTOR_MVSEP-SGM` (línea de diseño **Prueba B**)  
**Repositorio destino:** `Yasuken1986/Antigravity_v2` · **Rama:** `main` · **Ruta:** `public/investigaciones/DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md`  
**Lote fuente consolidado:** `Yasuken1986/Antigravity` (`main`, commit `1e08391c4a0dbbccb07cdc071e333135e88e20d6`, carpeta `Designe_MOTOR_MVSEP-SGM/`)  
**Estado:** **ESTRICTAMENTE DOCUMENTAL — Consolidación de referencia para el diseño definitivo de `MOTOR_MVSEP-SGM`.**  
**Restricciones absolutas:** NO declara modelos ganadores · NO aprueba automáticamente estrategias ni propuestas exploratorias · NO habilita ejecución · NO ejecuta modelos MVSEP · NO procesa canciones ni genera WAV · NO implementa motores · **`MOTOR_RR-MK` (Prueba A) permanece independiente e intocable.**

---

## Índice

1. [Alcance, jerarquía documental y control de cambios](#1-alcance-jerarquía-documental-y-control-de-cambios)
2. [Esquema unificado de evidencia y equivalencias](#2-esquema-unificado-de-evidencia-y-equivalencias)
3. [Arquitectura funcional rectora (`MOTOR_MVSEP-SGM` / Prueba B)](#3-arquitectura-funcional-rectora-motor_mvsep-sgm--prueba-b)
4. [Catálogo de rutas, semántica de stems y compuertas de procedencia](#4-catálogo-de-rutas-semántica-de-stems-y-compuertas-de-procedencia)
5. [Decisión independiente por motor, confianza y consenso](#5-decisión-independiente-por-motor-confianza-y-consenso)
6. [Integración con MATA V1, registros, pseudocódigo y especificación operativa](#6-integración-con-mata-v1-registros-pseudocódigo-y-especificación-operativa)
7. [Investigación subordinada I — Modelos complementarios exploratorios](#7-investigación-subordinada-i--modelos-complementarios-exploratorios)
8. [Investigación subordinada II — Taxonomía de métodos de consenso adaptativo (`M01–M14` y `Q1–Q13`)](#8-investigación-subordinada-ii--taxonomía-de-métodos-de-consenso-adaptativo-m01m14-y-q1q13)
9. [Investigación subordinada III — Propuesta de estrategias adaptativas y prototipo conceptual](#9-investigación-subordinada-iii--propuesta-de-estrategias-adaptativas-y-prototipo-conceptual)
10. [Registro de contradicciones, divergencias y resoluciones por jerarquía](#10-registro-de-contradicciones-divergencias-y-resoluciones-por-jerarquía)
11. [Riesgos, decisiones y puntos pendientes de decisión](#11-riesgos-decisiones-y-puntos-pendientes-de-decisión)
12. [Adenda — Diversidad de arquitecturas](#12-adenda--diversidad-de-arquitecturas)
13. [Anexo — Evaluación de las notas del usuario (igualdades y relaciones algebraicas de stems)](#13-anexo--evaluación-de-las-notas-del-usuario-igualdades-y-relaciones-algebraicas-de-stems)
14. [Bibliografía completa, URLs y referencias externas no verificadas](#14-bibliografía-completa-urls-y-referencias-externas-no-verificadas)
15. [Cierre de cumplimiento documental](#15-cierre-de-cumplimiento-documental)

---

## 1. Alcance, jerarquía documental y control de cambios

Este documento unifica, reordena y depura redundancias de las cuatro investigaciones ubicadas en `Designe_MOTOR_MVSEP-SGM/` (commit `1e08391c4a0dbbccb07cdc071e333135e88e20d6`), conservando íntegramente sus fundamentos técnicos, tablas, diagrama, pseudocódigo, adenda, anexo y bibliografía.

### 1.1 Jerarquía documental aplicada

| Prioridad | Documento fuente | Fecha / Autoría | Rol en esta consolidación |
|---|---|---|---|
| **1. Rector vigente** | `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` | Revisión rectora para Prueba B (32.817 B) | **Referencia rectora vigente** para el diseño de `MOTOR_MVSEP-SGM` (Prueba B). Prevalece ante cualquier divergencia con los otros tres archivos. |
| **2. Subordinado (investigación)** | `INVESTIGACION_METODOS_CONSENSO_ADAPTATIVO_ALICE_V1.md` | 2026-12-20 · Alice AI (43.419 B) | Sustento teórico y taxonomía exploratoria (`M01–M14`, `Q1–Q13`, adaptación, residuales). No aprueba ni habilita métodos. |
| **3. Subordinado (propuesta)** | `PROPUESTA_ESTRATEGIAS_ADAPTATIVAS_SDV_SDI_V1.md` | 2026-12-20 · Alice AI (13.935 B) | Propuesta preparatoria de estrategias seleccionables, reglas `R1–R7`, hipótesis `H-A..H-E` y prototipo mínimo conceptual. No aprobada como diseño operativo. |
| **4. Subordinado (catálogo exploratorio)** | `Informe_Modelos_Complementarios_SDV-SDI.md` | 2026-12-19 · Alice AI (38.581 B) | Investigación exploratoria de modelos complementarios, adenda de diversidad arquitectónica y anexo de igualdades de stems. No aprueba inclusiones de catálogo ni estrategias. |

### 1.2 Reglas de resolución editorial

1. Cuando existen diferencias, contradicciones o propuestas no aprobadas entre un documento subordinado y `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md`: **prevalece el Diseño Funcional**, se documenta expresamente la diferencia en §10, se identifica su origen, se conserva su nivel de evidencia y se señala si permanece pendiente de decisión o validación.
2. Ninguna propuesta exploratoria se convierte en requisito aprobado por el simple hecho de aparecer en una investigación previa.
3. Si una contradicción no puede resolverse respetando la jerarquía documental y la evidencia contenida en este lote, **no se inventa una solución**: se deja expresamente identificada como **PENDIENTE**.
4. **`MOTOR_RR-MK` (Prueba A)** —código, parámetros, configuración, fórmulas, ejecución y resultados— **permanece independiente e intocable**.
5. **`Librosa` queda excluida** de las dependencias e implementación de Prueba B, incluso de forma indirecta.

---

## 2. Esquema unificado de evidencia y equivalencias

Toda afirmación en este documento conserva su verdadero nivel de evidencia bajo el esquema unificado **`HD / RP / DT / HIP / DES / PVA`**. Ninguna hipótesis se eleva a hecho demostrado.

### 2.1 Definiciones del esquema unificado

| Etiqueta | Significado exacto |
|---|---|
| **`HD`** | Hecho documentado y verificable en fuente primaria (repositorio, paper, interfaz/API oficial de MVSEP/UVR, especificación del Diseño Funcional rector). |
| **`RP`** | Resultado publicado o reporte técnico externo (métricas, benchmarks o conclusiones declaradas por autores/terceros; incluye resultados autodeclarados). |
| **`DT`** | Deducción técnica (inferencia razonada de ingeniería o matemática derivada de hechos documentados). |
| **`HIP`** | Hipótesis (propuesta razonada sin evidencia cuantitativa propia en el proyecto). |
| **`DES`** | Desconocido / no verificable con las fuentes disponibles, o propuesta de diseño aún no especificada/aprobada. |
| **`PVA`** | Pendiente de validación auditiva (requiere escucha humana comparativa; no sustituye ni reclasifica pruebas técnicas ya ejecutadas). |

### 2.2 Tabla de equivalencias con las etiquetas originales

La conversión **no es automática ni forzada**; se evalúa el contenido real de cada afirmación:

| Etiqueta original (fuente) | Regla de mapeo acordada | Criterio aplicado y cautela metodológica |
|---|---|---|
| `[DOC]` (`Informe_Modelos_Complementarios_SDV-SDI.md`) | → **`HD`** | Solo cuando se trate de un hecho documentado y verificable en fuente primaria. Si el `[DOC]` citaba una métrica de paper/leaderboard sin verificación propia, se aclara si corresponde a `HD` (existencia/contenido del documento) o `RP` (métrica reportada). |
| `[DEV]` (`Informe_Modelos_Complementarios_SDV-SDI.md`) | → **`DES`** o **`DT`** *(según directriz)* | **`DES`** cuando describa una propuesta de diseño o dato sin especificación verificable; **`DT`** cuando presente una derivación técnica. **Nota de rigor sobre el informe original (2026-12-19):** en §0 de `Informe_Modelos_Complementarios_SDV-SDI.md`, el autor definió originalmente `[DEV]` como *«Resultado publicado por el propio desarrollador (p. ej. SDR autodeclarado en Hugging Face)»*. Para no distorsionar la naturaleza de esas cifras autodeclaradas (p. ej. `BS Roformer strings SDR 4.69`, `Denoise SDR 27.99`, `Aspiration SDR 9.85`, `DTTNet 53 stems`), dichas entradas se conservan explícitamente marcadas como **`RP` (autodeclarado por desarrollador; `[DEV]` en origen)** y nunca se elevan a `HD`. |
| `[3RD]` (`Informe_Modelos_Complementarios_SDV-SDI.md`) | → **`RP`** o **`HD`** | **`RP`** cuando corresponda a investigación, comparativa o experiencia técnica externa (p. ej. MusicTech, aimusicpreneur, guías UVR, comentarios de terceros); **`HD`** únicamente cuando sea documentación técnica verificable de terceros (p. ej. aviso oficial de Meta en repo `demucs`). |
| `[HIP]` (`Informe_Modelos_Complementarios_SDV-SDI.md`) | → **`HIP`** | Correspondencia directa. |
| `[TEST]` (`Informe_Modelos_Complementarios_SDV-SDI.md`) | Conservar identificación de prueba y evidencia | **No convertir automáticamente `[TEST]` en `PVA`.** Se conserva explícitamente qué comprobación requiere cada ítem (p. ej. verificación de desplegable MVSEP = `DES / verificación pendiente`, prueba auditiva = `PVA`, o ensayo de correlación de discrepancias = `prueba empírica pendiente + PVA`). `PVA` se reserva estrictamente para **validación perceptual pendiente**. |
| `HD / RP / DT / HIP / DES / PVA` (`INVESTIGACION_METODOS...` y `PROPUESTA_ESTRATEGIAS...`) | → Misma etiqueta | Se mantienen fieles, señalando con nota explícita cualquier caso donde el Diseño Funcional rector introduzca un límite o diferimiento posterior. |

> **Nota sobre métricas (`SDR / SIR / SAR`):** Tanto el informe de modelos como las investigaciones de Alice cumplen la restricción del proyecto de **no usar `SDR/SIR/SAR` como criterio único ni decisor de selección**. Aparecen citadas únicamente como contexto publicado de terceros (`RP`), subordinadas a la prioridad perceptual y a la evaluación auditiva humana (`HD` — prioridad del encargo).

---

## 3. Arquitectura funcional rectora (`MOTOR_MVSEP-SGM` / Prueba B)

*Fuente rectora: `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` §§1–2. Estado: referencia rectora vigente para el diseño posterior de Prueba B; revisión documental que no habilita ejecución.*

### 3.1 Definición central y acoplamiento prohibido

- El motor **SDV estima instrumental (`Î`)** y obtiene **`SDV = Mix − Î`** (`HD` — especificación rectora).
- El motor **SDI estima voz (`V̂`)** y obtiene **`SDI = Mix − V̂`** (`HD` — especificación rectora).
- Cada motor selecciona su propio operando para **la misma mezcla original (`Mix`)**. **Ninguno toma el resultado del otro como entrada obligatoria.**
- En las rutas de resta, el motor parte del `Mix` y del componente estimado. **`S01`** conserva la familia base como referencia y respaldo.
- **Prueba A (`MOTOR_RR-MK`) permanece independiente e intocable.** Para Prueba B, la política de **reutilizar evidencia sin repetir pruebas** prevalece sobre las propuestas históricas de volver a medir; se conservan los contratos de autorización.

### 3.2 Diagrama funcional de arquitectura

```mermaid
flowchart LR
    M[Mix original preparado por el usuario] --> P[PRE guardado compartido]
    M --> S[Motor SDV]
    M --> I[Motor SDI]
    C[Catálogo y salidas con procedencia] --> S
    C --> I
    P --> S
    P --> I
    S --> CS[Estimación individual o consenso SDV]
    I --> CI[Estimación individual o consenso SDI]
    CS -->|estima instrumental| V[SDV = Mix menos estimación instrumental]
    CI -->|estima voz| A[SDI = Mix menos estimación vocal]
    S <-->|evidencia SDV| T[Evidencia MATA]
    I <-->|evidencia SDI| T
    V --> F[Verificar y congelar finales]
    A --> F
    F --> R[Residual diagnóstico si es computable]
```

### 3.3 Componentes funcionales

- **Coordinador y catálogo:** registran el `Mix` exacto, artefactos, procedencia, semánticas, disponibilidad, presupuesto autorizado y dependencias. Una ejecución de una familia puede suministrar stems a ambas ramas; eso **no acopla las decisiones** ni obliga a ejecutar ambas familias para todas las canciones.
- **Constructor de rutas:** declara o deriva una estimación sobre artefactos de **solo lectura**. Cada operación interna y la resta final conservan su comprobación de admisibilidad mediante la evidencia existente. La validez individual de un archivo no acredita compatibilidad ni calidad.
- **Selectores adaptativos:** cada rama determina qué estrategia, entradas y configuración propone. Puede recomendar un candidato para revisión, presentar alternativas o abstenerse. SDV y SDI mantienen modelos, soportes, pesos y métodos propios.
- **Motor de consensos y fusión:** combina estimaciones, máscaras o guías como operación intermedia con una justificación matemática, alcance, condiciones de rechazo y respaldo individual. Su presencia en la arquitectura está aprobada; **cada método se habilitará por separado**. Ningún resultado cerrado vuelve al motor de fusión.
- **Bases y soporte:**
  - **MVSEP Reverb Removal (`RR`)** es la referencia principal de **SDV**.
  - **MVSEP Karaoke (`K`)** es la referencia principal de **SDI**.
  - La ruta individual correspondiente debe permanecer disponible como respaldo técnico, sujeta a su admisibilidad y autorización.
  - El selector adaptativo **no puede desplazar estas bases por una puntuación automática**; ninguna métrica automática puede declarar superioridad acústica. La aceptación sonora definitiva corresponde al usuario.
  - **`BS-Roformer`, `Mel-Band RoFormer`, `BS-PolarFormer` y `SubRoformer`** pueden aportar evidencia o estimaciones complementarias según su stem y procedencia. Su presencia, número o parecido no desplazan la base automáticamente ni cuentan como votos independientes.
- **MATA y su adaptador:** se reutilizan observaciones y comparaciones guardadas. **MATA no selecciona, corrige, renderiza ni sobrescribe audio.** **`Librosa` queda excluida** de las dependencias e implementación de Prueba B, también cuando pudiera incorporarse indirectamente mediante otros componentes.

### 3.4 Independencia estricta respecto de Prueba A (`MOTOR_RR-MK`) y referencias documentales no vinculantes

> **Regla de independencia (aclaración obligatoria sobre el alcance de las citas de Prueba A):** Esta sección sustituye cualquier formulación ambigua previa sobre supuesta «reutilización prevista» de Prueba A y elimina toda autorización implícita para reutilizar, heredar, importar, adaptar, portar o incorporar componentes de `MOTOR_RR-MK` en `MOTOR_MVSEP-SGM`.

- **`MOTOR_RR-MK` (Prueba A) permanece congelado, independiente e intocable.**
- **`MOTOR_MVSEP-SGM` (Prueba B) tendrá diseño, arquitectura e implementación propios.**
- **No se heredarán ni importarán automáticamente** código, algoritmos, fórmulas, interfaces, dependencias, configuraciones, resultados ni mecanismos internos de `MOTOR_RR-MK`.
- **Los archivos de Prueba A citados a continuación no constituyen componentes autorizados para el desarrollo de Prueba B.**
- **Su consulta documental no implica autorización de reutilización**, adaptación, porte ni incorporación en `MOTOR_MVSEP-SGM`.
- **Cualquier eventual reutilización futura requerirá una decisión expresa y específica del propietario del proyecto.**
- **Esa eventual decisión no autorizará modificar ni alterar `MOTOR_RR-MK`.**

Las referencias externas siguientes se conservan **únicamente como antecedentes documentales no vinculantes** y no habilitan código, interfaces ni dependencias en Prueba B:

| Archivo / referencia externa de Prueba A *(en `Project-Alice-SDV-SDI`)* | Carácter documental en Prueba B *(sin autorización de reutilización)* |
|---|---|
| Catálogo y motor de rutas (`alice_sdv_sdi/engines.py`) — `REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL` | **Solo referencia documental no vinculante.** Las cuatro rutas de A (`rr-b`, `rr-a-minus-d`, `k-e` y `k-c-plus-d`) y sus resultados no constituyen componentes autorizados ni heredables para Prueba B. El catálogo exploratorio no habilita rutas nuevas. |
| CLI local de Prueba A (`termux_cli.py`), integración (`route_integration.py`) y ejecutor (`numeric_executor.py`) — `REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL` | **Solo referencia documental no vinculante.** No se autoriza reutilizar, importar, adaptar ni portar este código, sus interfaces, configuraciones ni mecanismos internos hacia Prueba B. Una ruta local de A no sustituye la autorización de una operación nueva. |
| S02 Nivel 1 (`docs/validacion/S02_ETAPA_2.md`) y hoja de evidencia (`HOJA_EVIDENCIA_S02_ELIS.md`) — `REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL` | **Solo referencia documental no vinculante.** No constituyen componentes ni expedientes heredables automáticamente por Prueba B; cualquier uso futuro requerirá decisión expresa y específica del propietario del proyecto sin modificar Prueba A. |

### 3.5 Correspondencia de nomenclaturas entre los documentos consolidados

*(Tabla de mapeo editorial `DT` para evitar confusión entre los códigos `S01–S11` del Diseño Funcional, `M01–M14` de la investigación de Alice y las estrategias `SDV-S1..S5 / SDI-S1..S6` de la propuesta subordinada; no implica aprobación automática de ningún método).*

| Código rector (`DISENO_FUNCIONAL`) | Función en Prueba B | Equivalencia aproximada en Alice (`M01–M14`) | Relación con `PROPUESTA_ESTRATEGIAS` | Estado en Diseño Funcional V1 |
|---|---|---|---|---|
| **`S01`** | Familia base como referencia y respaldo individual | `M01` (línea base) | `SDV-S1`, `SDI-S1` | **Activo en diseño / respaldo obligatorio** |
| **`S02`** | Reglas explicables DCS/DES bajo cobertura aprobada | `M02` (reglas acústicas sin entrenamiento) | `SDV-S2`, `SDI-S2`, `R1–R7` | **Compatible solo bajo cobertura aprobada** (`R1–R7` son `HIP`) |
| **`S03`** | Ponderación interpretable | `M04(a)` (promedio ponderado fijo en potencia/espectro) | `SDV-S4` / `SDI-S4` (conceptualmente afines) | **Opcional — requiere autorización, calibración y escucha** |
| **`S04`** | Diagnóstico de desacuerdo | `M08` (mapas de acuerdo/desacuerdo) | Observador de acuerdo | **Compatible — solo diagnóstico** |
| **`S05`** | Residual diagnóstico `M − (SDV + SDI)` | `M09` (auditoría del residual) | Observador de residual / `SDV-S5` (revisión) | **Compatible — solo diagnóstico; prohibida reinyección** |
| **`S06`** | Compuerta de admisibilidad (A / B / C) | Requisito previo de compatibilidad | No modelado formalmente | **Compuerta obligatoria en Prueba B** |
| **`S07`** | Fusión condicionada de máscaras | `M07` (promedio de máscaras suaves) | — | **Opcional — requiere disponibilidad y compatibilidad real** |
| **`S08-A`** | Fusión compleja o magnitudes con fase de ancla | `M04(a)` / fase anclada en `M05/M07` | `SDV-S3/S4`, `SDI-S3/S4` | **Opcional — requiere evidencia de relación de fase y escucha** |
| **`S08-B`** | Wiener / MWF | `M05` (Wiener multicanal/monofónico) | — | **Diferido** |
| **`S09`** | Huber o mediana geométrica compleja | Relacionado con estimación robusta (`M06`) | — | **Diferido** (mín. 3 estimaciones suficientemente diversas previstas en V1.1) |
| **`S10`** | Separación por objetivo (SDV ≠ SDI) | Separación conceptual (Q11) | Política asimétrica (`HIP`/`PVA`) | **Activo en diseño** |
| **`S11` (Nivel 1)** | Adaptación global por canción | Nivel 1 de `M12` | Selección por canción | **Activo en diseño V1** (conmutación por regiones **diferida**) |
| — | Clasificador / gating entrenado | `M03` / `M13` | Diferido | **Diferido** |
| — | Fusión por bandas heterogéneas | `M11` | Fuera del prototipo | **Diferido / no habilitado** |
| — | Métricas sin referencia como decisores | `M14` | Descartado | **Descartado como decisor automático** |

---

## 4. Catálogo de rutas, semántica de stems y compuertas de procedencia

*Fuente rectora: `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` §3.*

### 4.1 Semántica calificada por familia (`RR` vs. `K`)

**Todas las letras van calificadas por familia y por ejecución.** Los nombres de stems son nomenclatura de trabajo, no un contrato de nombres de archivo ni de disponibilidad. Los documentos históricos citados por la auditoría (`Relaciones en Reverb Removal.md` y `Sistema de Relaciones Algebraicas — Familia MVSEP Karaoke (Lead and Back Vocals).md`) no se localizaron en las fuentes consultadas (**`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`**); queda pendiente contrastar las relaciones con los originales y con el catálogo efectivo.

| Símbolo | Reverb Removal (`RR`) | Karaoke (`K`) |
|---|---|---|
| **`A`** | `Restored`: instrumental más voz principal en la semántica de trabajo | `back-instrum`: instrumental más *backings* |
| **`B`** | `Instrument`: estimación instrumental | `instrum-only`: estimación instrumental sin *backings*, **pendiente de confirmar por salida** |
| **`C`** | `Reverb`: contenido reverberante y posiblemente *backings* u otro contenido | `vocals-back`: *backings* con posible fuga de *lead* |
| **`D`** | `Noreverb`: voz seca; **no representa toda la voz** | `vocals-lead`: voz principal con posible fuga de *backings* |
| **`E`** | `Vocals`: estimación vocal completa | `vocals-full`: estimación de *lead* y *backings* |

- **`Mix` (`M`):** archivo original verificado, **nunca** la salida de otra rama.
- **Relaciones ideales (explican por qué se estudia una ruta; NO prueban que los errores reales se cancelen):**
  - En **`RR`**: $A = B + D$, $E = D + C$, $M = B + D + C$.
  - En **`K`**: $M = A + D$, $A = B + C$, $E = C + D$.
  - **Advertencia crítica:** la similitud formal de las ecuaciones **no equipara** sus stems `C` ni `D` entre familias (`C_RR ≠ C_K`, `D_RR ≠ D_K`).

### 4.2 Estimaciones candidatas por motor

| Motor | Familia | Estimación candidata | Tipo, requisitos y límites |
|---|---|---|---|
| **SDV** | `RR` | `B_RR` | Directa, primera referencia a evaluar dentro de `RR`. Requiere comprobar semántica instrumental y compatibilidad con `M`. |
| **SDV** | `RR` | `A_RR − D_RR` | Derivada de una misma ejecución. Sensible al desajuste o diferencia de nivel entre `Restored` y voz seca. |
| **SDV** | `RR` | `M − E_RR` | Complemento algebraico de la voz estimada; requiere compatibilidad `Mix–E` y **no constituye una observación independiente de `E`**. |
| **SDV** | `K` | `B_K` | Directa y complementaria para SDV. Confirmar que **no es `A`** (instrumental con *backings*). |
| **SDV** | `K` | `A_K − C_K` | Derivada de una misma ejecución y modo, sensible a la contaminación cruzada de `C`. |
| **SDV** | `K` | `M − C_K − D_K` | Derivada del `Mix` y el par *lead/back* de la misma ejecución y modo; exige comprobar ambas relaciones y el riesgo de restar información instrumental. |
| **SDI** | `K` | `E_K` o `C_K + D_K` | Voz completa directa o combinación *lead/back* de la misma ejecución y modo. La combinación puede arrastrar fugas o duplicar contenido. |
| **SDI** | `RR` | `E_RR` o `D_RR + C_RR` | Voz completa directa o derivada complementaria. Confirmar cobertura vocal y comprobar si `C` incluye colas instrumentales antes de retirar la estimación del `Mix`. |

- Bajo axiomas exactos, las rutas instrumentales de una familia coinciden con `B` y las vocales con `E`; por tanto, un desacuerdo real es información para investigar, **no una medida de cuál tiene razón**.
- La doble resta de `Î = M − E` produce `E` en álgebra exacta: registrar esa dependencia y **no contarla como otra fuente de evidencia**; el diseño no promete identidad de bytes en coma flotante.
- **Expresiones de solo diagnóstico (NO son rutas de Prueba B):**
  - En `RR`, `A + E − M − D ≈ 0` es comprobación bajo axiomas, no ruta de B. En `K`, la misma expresión vale `C − D` bajo sus axiomas y **no es un test de nulidad**.
  - En `RR`, `A + E − M` permite contrastar la voz seca `D`, no reemplazar `E` ni `D + C`.
  - `Eq4` (`M + C − A − E`) se interpreta como `C − D` dentro de `RR`, no como inversión global ni como estimador de voz completa.
  - Ningún resultado de estas comprobaciones corrige señales, valida calidad ni determina pesos. Los niveles de *null tests* citados por la auditoría externa son exploratorios; no se adoptan como umbrales universales.

### 4.3 Compuertas de procedencia y `S06`

1. **Misma ejecución:** para las fórmulas internas exigir stems del mismo registro de ejecución, modelo, checkpoint, versión y configuración efectiva, con los componentes requeridos y semánticas confirmadas. Compartir ejecución permite estudiar una identidad; **no certifica** fase, ganancia relativa, rejilla temporal ni independencia de errores.
2. **Pasadas distintas del mismo modelo:** registrar la diferencia de ejecución aunque el `Mix` sea idéntico. **No cruzar `A`, `C` o `D` para reconstruir una ruta interna.** El contraste entre estimaciones completas exige evidencia existente pertinente a esa combinación; una misma familia no implica errores independientes.
3. **Distinta familia, versión o configuración:** conservar el espacio de nombres; solo se pueden contrastar **estimaciones completas del mismo componente** cuando sus semánticas y soportes lo permitan. En Karaoke, registrar el `add_opt2` efectivo (**nota rectora de `DISENO_FUNCIONAL`:** *«la auditoría distingue `0`, usar tal cual, y `1`, extracción vocal previa»*; *ver §10 sobre la referencia externa `AUDITORIA_RELACIONES_ALGEBRAICAS_SDV_SDI_V1.2.md` no verificada en este lote*). No deducirlo de nombres ni combinar modos distintos sin evidencia específica. No extrapolar el alcance de la evidencia si cambia `add_opt1` u otra opción pertinente.
4. **Control `S06` por operación exacta:** para cada suma, resta o fusión, registrar orden, signo, `Mix`, soporte, L/R y referencias a la evidencia de escala, polaridad, fase y correspondencia pertinente. Resolver la admisibilidad con los registros disponibles, sin repetir pruebas:
   - **`S06 A`:** permite evaluar dentro del alcance respaldado.
   - **`S06 B`:** deja pendiente la operación si precisa un intermedio aún no autorizado o acreditado.
   - **`S06 C`:** bloquea la fusión.
   - Si faltan datos, mantener una ruta individual válida, usar el respaldo o abstenerse. Cabeceras iguales, un ID compartido o un *lag* de envolvente por sí solos no autorizan una resta.

---

## 5. Decisión independiente por motor, confianza y consenso

*Fuente rectora: `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` §4.*

### 5.1 SDV: conservar la identidad vocal

1. Empezar por las rutas **`RR`** admisibles. Evaluar si la estimación instrumental incluye por error respiraciones, articulaciones, coros, detalle tímbrico, expresión, reverberación vocal o colas que la resta podría quitar, o si deja instrumentos que permanecerían en SDV.
2. Considerar una ruta **`K`** solo para un problema documentado y con evidencia pertinente frente a la referencia `RR`. Separar la comprobación de que `B` o `A − C` significan instrumental de la comprobación auditiva de que la salida SDV conserva voz y espacio.
3. Conservar una ruta `RR` admisible y aprobada si la alternativa no demuestra beneficio sin dañar naturalidad, dinámica o estéreo. Si ninguna referencia puede usarse sin perder una prioridad crítica o saltar una compuerta, solicitar revisión o abstenerse.

### 5.2 SDI: reducir residuos vocales sin vaciar la instrumental

1. Empezar por **`E` de Karaoke** o **`C + D`** si es admisible y la política lo respalda. `D` sola no cubre *backings* ni toda la reverberación vocal. Evaluar *lead*, coros y reverberación vocal residual mientras se comprueban cuerpo, timbre, ataques, transitorios, colas y estéreo del resultado.
2. Considerar `E` o `D + C` de `RR` ante un problema vocal concreto. No tratar `C` como reverberación exclusivamente vocal ni penalizar indiscriminadamente las colas de instrumentos. La evidencia de actividad coincidente orienta escucha; no demuestra qué fuente permanece.
3. Una reducción vocal apreciable no compensa automáticamente pérdidas de ataques o espacio. Si el beneficio es incierto o amenaza la instrumental, conservar la ruta Karaoke válida y aprobada; si no hay ruta admisible, solicitar revisión o abstenerse.

### 5.3 Confianza, desacuerdo, consenso opcional y regiones

- **Separación de planos:** evidencia técnica, alcance perceptual y decisión se registran por separado. **Confianza** significa requisitos satisfechos con referencias trazables para la canción, ruta, configuración y región. No se deduce de una única cifra, coincidencia entre modelos ni *benchmark* de familia. El desacuerdo puede localizar un pasaje para escucha; un acuerdo puede compartir sesgo.
- **V1 por canción (`S11 Nivel 1`):** elegir una ruta individual antes de considerar un consenso. `S01` es referencia y respaldo; `S02` aplica reglas explicables solo bajo cobertura aprobada; `S04` informa desacuerdo; `S06` valida la operación; `S10` separa las ramas. Sin regla aprobada no se cambia de base por métricas ni por género.
- **Consenso opcional:** justificar qué defecto podría resolver sobre la estimación retirada y qué ruta individual queda como retorno. `S03` exige calibración y evidencia de sesgo, varianza y covarianza de errores y validación auditiva fuera del ajuste, por rama y ámbito. No estimar esos errores solo desde el desacuerdo ni optimizar el residual. La **media aritmética** solo podría evaluarse como comparación experimental: incluso con errores independientes, la reducción de varianza respecto al mejor estimador no está garantizada. Rutas derivadas de la misma pasada no cuentan como votos independientes.
- **Fusión condicionada:**
  - **`S07`** requiere mapas o máscaras realmente disponibles y compatibles.
  - **`S08-A`** requiere representaciones complejas del mismo componente y evidencia existente aplicable a su relación de fase.
  - **`S08-B` (Wiener/MWF)** y **`S09` (Huber o mediana geométrica compleja)** permanecen **diferidos** (`S09` requiere estimaciones suficientemente diversas —al menos tres para el método previsto en V1.1—). Ninguno sustituye la selección individual ni se activa por el mero número de candidatos.
- **Regiones:** en V1 las regiones documentan cobertura, desacuerdo y escucha; **NO conmutan audio**. Una fase posterior podría elegir por regiones únicamente con evidencia equivalente, una regla versionada, continuidad en los bordes, revisión de transiciones y un retorno conocido. **No se autoriza conmutación cuadro a cuadro** ni se presume que una mezcla de rutas por sección preserve ataques, colas y estéreo.

### 5.4 Fundamentos de investigación compatibles con Prueba B

| Fundamento | Aplicación y límite (`HD` — especificación rectora) |
|---|---|
| `DCS/DES` interpretable (`S02`), separación por objetivo (`S10`) y adaptación global (`S11 Nivel 1`) | Compatibles con el selector por rama. Las reglas `R1–R7` de Alice orientan la revisión como hipótesis; `DCS` recomienda un candidato y `DES` propone un subconjunto sin fusionarlo. |
| Desacuerdo y residual (`S04`/`S05`) | Diagnósticos. El desacuerdo orienta la revisión; un acuerdo puede deberse a sesgos compartidos. Minimizar el residual no dice qué rama acertó. |
| Ponderación interpretable, máscaras y fusión compleja o magnitudes con fase de ancla (`S03`/`S07`/`S08-A`) | Opciones para el motor de consenso. Definir objeto combinado, pesos, soporte y representación por rama. En una mezcla lineal, la varianza depende de la covarianza de errores. El acuerdo no estima esa covarianza; una media no es el método por defecto. Sumar complejos puede cancelar señal y usar una fase de ancla tampoco garantiza preservar voz, ataques o estéreo. |
| Wiener/MWF, robustos, adaptación regional y métodos entrenados | **Diferidos.** Dependen de hipótesis y recursos propios (covarianzas, diversidad, continuidad o calibración). Los fundamentos de Alice y Gemini se evalúan aquí sin importar implementaciones, resultados, dependencias ni decisiones de otros proyectos. |

---

## 6. Integración con MATA V1, registros, pseudocódigo y especificación operativa

*Fuente rectora: `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` §§5–10.*

### 6.1 Contrato conceptual con MATA V1

- **Qué entregan los motores:** `Mix` y referencias de solo lectura a stems, estimaciones derivadas o candidatos de salida cuando existan, con IDs, hash, rama, componente, semántica, procedencia y configuración. Cada solicitud declara propósito (`PRE`, observación `POST` individual o comparación), regiones en *frames*, canales, métricas y requisitos temporales. No etiquetar un operando instrumental como salida SDV ni una estimación vocal como salida SDI. Cuando se evalúen tanto el operando como el resultado renderizado, usar artefactos e IDs distintos; una medida de uno no acredita al otro.
- **Qué consumen:** `PRE` del `Mix` compartido, lecturas y cobertura `M1`, observaciones y límites `M3`, correspondencia relativa al `Mix` de `M2`, estados y diferencias de observaciones admitidas de `M4` e informe consolidado `M5`. Reutilizar registros con mismo hash, parámetros, región, escala y revisión compatible; `M5` no repite mediciones. Para contrastar candidatos de salida, comparar solo semánticas equivalentes de la misma rama. El `Mix` puede servir de contexto, no de equivalente de una voz o instrumental aislada. Diferencias de potencia no son un espectro de diferencia de audio.
- **Límite actual:** **`M2` no emite `VERIFIED` operativo** y **`M4` se abstiene** sin evidencia suficiente. Mantener `synthetic_outcome` separado, preservar `NO_COMPARABLE`, `ABSTAINED` y `FAILED` y registrar solicitudes no atendidas. La integración puede entregar `PRE`, `POST` descriptivo y diagnóstico sin esperar calibración. `COMPARABLE` de `M4`, si llega a existir, solo acredita un contraste de observaciones en su ámbito; tampoco habilita restas de señales, `S06` ni una elección automática. La correspondencia de muestras y la calibración autorizada son trabajos distintos. Un informe `M5` completo no amplía el ámbito de evidencia.

### 6.2 Esquema mínimo de registros

| Registro propuesto | Campos y estados mínimos |
|---|---|
| **Ejecución y Mix** | `run_id`, `song_id`, referencia inmutable de `Mix`, hash observado, fuente de la declaración, formato, escala, tasa, canales, *frames* y revisión del manifiesto. |
| **Stem y ruta** | `source_id`, `candidate_id`, rama de objetivo, semántica y estado de confirmación, familia, modelo, checkpoint/revisión y opciones efectivas; ID de pasada, hash de cada padre, fórmula versionada, dirección y orden, y resultado de las comprobaciones por operación. |
| **Evidencia y decisión** | IDs de solicitud y observación, revisión y motivo de cada estado nativo, alcance y cobertura, origen real/sintético declarado, regla de rama, referencias auditivas (revisor, candidatos y hashes, pasajes, prioridades, resultado), alternativas descartadas y motivos. |
| **Resultado de la estrategia** | `RUTA_INDIVIDUAL`, `RESPALDO_BASE`, `CONSENSO_PROPUESTO`, `REQUIERE_REVISION`, `ABSTENCION` o `FALLO`. Un consenso propuesto no es salida aprobada; solo una elección admisible y autorizada permite render. La ausencia de evidencia se conserva como tal. |
| **Entrega y residual** | Referencia y hash de cada final, observaciones y método de verificación, estado del cierre. Si ambos finales están congelados, `S05` registra el residual (o su motivo de no computabilidad) por separado. |

### 6.3 Pseudocódigo de referencia

```text
ejecución := registrar_mix_inmutable(Mix, catálogo, reglas_SDV, reglas_SDI)
PRE := reutilizar_PRE_guardado_del_Mix(ejecución)
para cada rama en {SDV, SDI}, con estrategia y presupuesto propios:
    registrar_stems_disponibles(rama, familia_base, complementos_autorizados)
    para cada receta de la rama con sus operandos declarados:
        vincular_identidad_semántica_procedencia_y_evidencia_existente()
        si la receta deriva una estimación:
            consultar_admisibilidad_registrada_por_operación_y_referencia()
        resolver_admisibilidad_exacta_sin_nuevas_pruebas(Mix, estimación_propuesta)
        si falta algún requisito:
            registrar_motivo_y_no_habilitar_ruta()
        si la ruta es admisible:
            registrar_estimación_y_evidencia_POST_pertinente()
    solicitar_contrastes_M4_para_operandos_o_resultados_de_semántica_equivalente()
    conservar_abstenciones_y_solicitudes_sin_resultado()
    diagnóstico_previo := consolidar_M5_sin_repetir_mediciones()
    decisión := evaluar_rutas_individuales(diagnóstico_previo, regla_y_escucha_de_la_rama)
    si no hay alternativa justificada:
        si la base es admisible y aprobada: elegirla y registrar RESPALDO_BASE
        si no, si falta evidencia revisable: registrar REQUIERE_REVISION
        en otro caso: registrar ABSTENCION
    si se propone consenso:
        exigir autorización, respaldo individual, semánticas compatibles,
            S06 favorable, evidencia de beneficio y revisión de riesgos
        si pasa los controles y la escucha: aprobar la estimación combinada
        en otro caso: conservar elección individual válida o abstenerse
    si hay elección final autorizada:
        generar, verificar y congelar nuevo_final(Mix − estimación_elegida)
        si falla generación, verificación o cierre:
            registrar FALLO; no publicar salida parcial ni habilitar limpieza
    registrar_decisión_y_motivos()
consolidar_informe_M5_con_registros_existentes()
si ambos finales están congelados y la operación residual es admisible:
    registrar_residual_diagnóstico(Mix − (SDV + SDI))
si no: registrar_residual_no_computable_si_corresponde()
verificar_manifiesto_antes_de_cualquier_limpieza_autorizada()
```

### 6.4 Representación final, residual y entradas preparadas

- **Entradas preparadas (condiciones garantizadas por el usuario en `DISENO_FUNCIONAL` §8):**

| Propiedad | Condición garantizada |
|---|---|
| Frecuencia | Exactamente `44.100 Hz` |
| Canales y orden | Estéreo L/R |
| Profundidad | Variable; respetar el subtipo admitido *(única propiedad técnica que puede variar)* |
| Archivos obtenidos de MVSEP | `WAV` |
| `Mix` original | `WAV` o `FLAC`; referencia única de ambas ramas |

- **Precisión interna:** decodificar según el subtipo real y mantener **`FLOAT64`** en el cálculo sin cuantización intermedia a PCM entero o `FLOAT32`. Convertir a **`WAV IEEE Float32`** solo al escribir el final; abortar si el resultado no es finito o representable, sin recortar ni alterar las muestras. No remuestrear, cambiar canales ni alinear archivos de forma rutinaria.
- **Representación final:** `WAV float32`, `44,1 kHz`, estéreo L/R. Verificar formato, integridad y hash; conservar picos representables sin recorte. Si no se puede cumplir sin adaptación externa autorizada, abstenerse de entregar; no duplicar mono ni alterar finales. **No aplicar normalización, ajuste de ganancia, EQ, compresión, limitación ni dither.**
- **Residual diagnóstico `R = M − (SDV + SDI)`:** verdad por definición si se calcula así; **ni que sea pequeño ni que sea grande atribuye errores a una rama**. No reinyectarlo ni usarlo para forzar que ambas salidas sumen el `Mix`. Se conservan los finales inmutables y las reglas de cierre, retención y limpieza de V1.1 (`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`).
- **Verificaciones cerradas:** **Alineación, fase y carga ya se comprobaron.** No repetir esas pruebas, convertirlas en requisitos recurrentes ni sustituirlas por campañas equivalentes. Usar referencias guardadas respetando su alcance por artefacto, pasada y operación. Solo un fallo concreto, verificable y material podrá justificar plantear reconsiderar una verificación (documentando impacto y pidiendo autorización previa).

### 6.5 Memoria, precisión y continuidad

- **Compartir lo necesario:** una referencia al `Mix`, sus metadatos y evidencia para las dos ramas, sin mantener copias completas innecesarias. Ejecución **secuencial** de SDV y SDI por defecto cuando reduzca consumo de memoria. Concurrencia solo con presupuesto suficiente y justificado. Lecturas acotadas o *staging* privado en disco, sin retener archivos decodificados completos en RAM.
- **Presupuestar por etapa:** contar operandos vivos, *frames* por bloque, canales, precisión, estado del método, *buffers* y memoria temporal. Un *buffer* de $B$ *frames* estéreo `FLOAT64` requiere **$B \times 2 \times 8$ bytes** de muestras; sumar decodificador, ventanas, solapamiento, escritura, recursos/memoria nativa de FFT y objetos/buffers de Python. Reutilizar *buffers* solo sin consumidores pendientes; liberar matrices, estimaciones e intermediarios tras su último uso.
- **Operación exacta:** conservar índices absolutos, estado, solapamiento y cola entre bloques. En métodos espectrales definir rejilla, bordes y reconstrucción. Para estadísticas globales preferir acumuladores o dos pasadas sobre la referencia estable. No reducir precisión ni truncar para entrar en memoria.
- **Cierre sin duplicar:** escribir progresivamente en *staging* propio, cerrar, verificar y publicar sin sobrescribir. Conservar resultado anterior ante fallo y limpiar solo temporales propios. No publicar WAV parciales.
- **Medir al implementar:** registrar pico RSS por etapa y extremo a extremo (incluyendo recursos concurrentes y memoria nativa), espacio temporal, tamaño de bloque y duración; comparar duraciones crecientes y validar invariancia numérica. Sin límites arbitrarios ni mediciones nuevas aquí.

### 6.6 Etapas posteriores de Prueba B *(hoja de ruta documental; NO autoriza ejecución)*

1. **Diseño detallado:** definir el diseño, arquitectura e interfaces propias de Prueba B, manteniendo separación estricta respecto de Prueba A (sin reutilización automática); consolidar catálogo, evidencia y respaldo por rama.
2. **Primera implementación autorizada:** conectar selector y ruta individual; definir contrato del motor de consensos (incl. rechazo y respaldo) antes de activar fusiones.
3. **Incremento de consenso:** especificar y evaluar solo métodos con semántica, ecuación, coste, límites y respaldo pertinentes. Pruebas sintéticas futuras para signos, precisión, continuidad, memoria y abstención (sin repetir comprobaciones cerradas).
4. **Evaluación posterior autorizada:** contrastar cada rama con las referencias de A y el `Mix`, separando datos técnicos de escucha. El usuario decide la aceptación sonora.

---

## 7. Investigación subordinada I — Modelos complementarios exploratorios

> **Jerarquía:** contenido íntegro proveniente de `Informe_Modelos_Complementarios_SDV-SDI.md` (2026-12-19, subordinado a `DISENO_FUNCIONAL`). **Ningún modelo listado aquí fuera de las familias ratificadas (`RR`, `K`) y complementos mencionados en §3.3 está aprobado automáticamente.** Las cifras de `SDR` son contexto externo (`RP`), nunca criterio de decisión.

### 7.1 Modelos candidatos exploratorios para SDV

#### A. Familia `Reverb Removal (noreverb)` *(referencia principal ratificada de SDV en §3.3)*
Función documentada: eliminación de reverberación vocal (y de otros stems) con salidas múltiples por ejecución (`HD`, fuente: `mvsep.com` algorithms + noticias 2026):

| Modelo | Arquitectura | Nota documentada / Evidencia |
|---|---|---|
| `MVSep Team (2026.07, BSRoformer)` | BS-Roformer | Mejor del sitio en ambos datasets de validación (80 pistas); validado en 6 escenarios (reverb en vocal, drums, bass, other, simultáneo) sobre stems previamente limpiados con FoxJoy (`HD` / `RP` de benchmark MVSEP). |
| `DeReverb stereo by anvuew (v2, MelRoformer)` | Mel-Band Roformer | Variante del repositorio público de anvuew (`HD` existencia; `RP` autodeclarado, `[DEV]` en origen). |
| `Sucial v2 (MelRoformer)` / `Sucial` | Mel-Band Roformer | Ficha HF de `Sucial/Dereverb-Echo`: la salida `"dry"` **elimina también la mayor parte de las armonías**; la salida `"other"` contiene `reverb/echo + coros` (`HD`). |
| `Reverb removal by aufr33 and jarredou` | MDX23C | Tercera arquitectura dentro de la misma tarea (`HD` — *ver nota de estado pendiente en §10*). |
| `FoxJoy` | VR (UVR) | Base de la validación original de MVSEP (`HD`). |

- **Stems observados por el usuario en el informe (2026-12-19):** `Restored` (instrumental + voz central seca), `Instrument`, `Reverb` (voces laterales reverberantes — coherente con `"other = reverb + armonías"` de Sucial), `NoReverb` (voz central seca), `Vocals` (vocal completa) (`HD` parcial + observación de usuario; lista exacta del desplegable: verificación pendiente, `[TEST]` en origen).
- **Interés y riesgo:** aporta un SDV con reverberación explícita y separada (`HIP` a confirmar con escucha `PVA`). Riesgo documentado (`HD`): Sucial elimina armonías junto con la reverb (grave en metal sinfónico con coros). *Contraste con Diseño Funcional (§3–§5):* prevalece la semántica calificada de §4.1 y la política de no reinyectar ni mezclar stems sin compuerta `S06`.

#### B. `DeEffect vocals (gilliaan)` — candidato exploratorio de alto interés
- Recupera **voz líder limpia y seca** de grabaciones procesadas; elimina simultáneamente reverb, delay/echo, *vocal doubles* y sangrado de coros (*backing-vocal bleed*), suprimiendo además el instrumental. Soporta efectos estéreo y mono; también elimina ruido de público (`HD`, noticias MVSEP).
- **Interés vs. riesgo:** complementa conceptualmente a `Reverb Removal` (uno conserva el espacio, el otro lo extrae; comparación pendiente `[TEST]` / `PVA`). Riesgo serio en metal sinfónico (p. ej. Epica): puede borrar **doblajes vocales deliberados**. Sin métricas publicadas específicas (`DES` — `[DEV parcial]` en origen).

#### C. `BS-Roformer 124 bands (MVSep Team)`
- Líder reportado del leaderboard Multisong: `SDR vocals 12.33 / instrumental 18.64` (`RP` de leaderboard, `[DOC]` en origen).
- **Disponibilidad observada por el usuario:** captura 19:28 (`"5 of 5 free runs left"`): gratuito con cuota ~5 ejecuciones/día para registrados; contradice el texto oficial *«temporalmente solo de pago»* (`HD` discrepancia documental + observación de primera mano).
- Ofrece niveles de *fullness* configurables para vocal e instrumental (*fullness* vs. *bleedless* son ejes opuestos según terminología del sitio, `HD`). Candidato exploratorio de ancla/validación sujeto a cuota.

#### D. `MelBand Roformer (vocals, instrumental)` y variantes
- Paper: `Mel-Band RoFormer` (ByteDance, `arXiv:2310.01809`, `HD`). Bandas Mel superpuestas; el paper reporta superioridad sobre BS-Roformer en `vocals/drums/other` y describe voces *"más suaves, con loudness más consistente"* (`RP`).
- Variantes MVSEP: `ver. 2024.10`, `viperx/aufr33`, `Bas Curtiz`, `unwa (v1e2, big beta)`, `becruily (vocals/instrum fullness, "deux")`, `gabox`; `ver. 2025.01` (`SDR 13.03` según página de algoritmos, `RP`).
- Variantes *fullness* declaradas **`"noisy"`** por MVSEP (`HD`): sesgo opuesto deliberado (su uso en consenso permanece **no aprobado**, ver §10).

#### E. `BS PolarFormer (PoPE)`
- Paper: `PoPE` (*Polar Coordinate Positional Embeddings*, `arXiv:2509.10534`, `HD`). Versión MVSEP: BS-Roformer con embeddings polares y **segmentos largos** (`HD`).
- Multisong: `SDR 12.02` (124 bands, `RP`); `overlap=8` solo premium (`HD`); versión 124 bands **sin cuota observada** en captura 19:32 del usuario (observación de primera mano, pendiente de confirmar vigencia). Función de dos stems adicionales con mayor *fullness* (`HD`).
- Hipótesis SDV (`HIP`): útil para colas de reverb largas y pasajes sostenidos (metal sinfónico).

#### F. `Sub Roformer`
- Paper: *SubRoformer: Subband Time-Domain Representation for Music Source Separation* (Wu, Ding, Smaragdis, Kong; `arXiv:2611.08130`, nov. 2026, `HD`). Representación de subbandas en **dominio del tiempo** (demodulación compleja + reducción de tasa), módulo residual RoFormer y fusión con compuerta; `cIRM` por fuente.
- Resultados del paper (`museval`, `MUSDB18-HQ` test, 50 pistas): `10.63 dB` promedio sin datos extra; `11.59 dB` con 500 canciones extra, modelo único (`RP`).
- Pesos oficiales: `ArchiMickey/SubRoformer` + Hugging Face; checkpoints base y *perceptually fine-tuned* (`HD`). En MVSEP: `Sub Roformer` (`SDR vocals 12.23`, `RP`) y `Sub Roformer high fullness by becruily` (`HD`).
- Hipótesis SDV (`HIP`): resolución local tiempo-frecuencia mejorada para transitorios/ataques; cautela por baja madurez comunitaria.

#### G. `MDX23C / MDX (UVR)`
- Arquitectura en dominio frecuencial del proyecto MDX/UVR (`ZFTurbo/MSST`, `mdx23c`, full-band, `HD`). `MDX23C-InstVoc HQ` elogiado por terceros para rock/pop (`RP`, `[3RD]` en origen). Integra el ensamble oficial MVSEP `2023.09` junto a Demucs4 y VitLarge23 (`HD`).
- Rol exploratorio propuesto: observador discordante de bajo coste ajeno a Roformer (*admisión en Prueba B pendiente, ver §10*).

#### H. Otros candidatos exploratorios para SDV
- **`MVSep Choir (choir, other)` y `MVSep SATB Choir`** (soprano/alto/tenor/bass; SCNet y BS-Roformer, `SDR` internos `8.72/6.72` según ficha, `RP`). Limitación documentada (`HD`): SATB no funciona sobre mezclas completas — requiere `"Extract vocals first"`.
- **`Denoise MelBand Roformer (aufr33)`**: `SDR 27.99` en su tarea según HF (`RP` autodeclarado, `[DEV]` en origen); disponibilidad en MVSEP reportada por guías comunitarias (`RP`, `[3RD]` en origen).
- **`Aspiration (Sucial, MelBand)`**: `SDR aspiration 9.85` (`RP` autodeclarado, `[DEV]` en origen); separa aspiraciones/respiraciones; pesos públicos HF (`CC-BY-NC-SA 4.0`, `HD`); presencia en desplegable MVSEP pendiente de verificación (`DES`, `[TEST]` en origen).

### 7.2 Modelos candidatos exploratorios para SDI

1. **Instrumental por resta de fase (`Instrumental — vocal subtraction`):** MVSEP reconstruye el instrumental como `mix − vocals` invirtiendo polaridad del vocal (*«conserva la fase de la mezcla original; transitorios más limpios que la salida instrumental directa»*, `HD`). La existencia de `Clean Inverted Vocals` confirma que los artefactos de esa resta son problema conocido (`HD`). Guías UVR describen flujos `vocal → karaoke → de-echo` y re-extracción vocal residual (`RP`, `[3RD]` en origen). Es coherente algebraicamente con `SDI = M − V̂`.
2. **`MVSep Karaoke (lead/back vocals)` *(referencia principal ratificada de SDI en §3.3)*:** separa *lead vocal* dejando coros junto al instrumental; `"Extract vocals first"` entrega *backings* aparte (`HD`). Cinco modelos base (`aufr33/viperx` SDR lead `10.22`, `MVSep Team` `10.41` / back `6.61`, `becruily`, `gabox`, fusión) más `BS Roformer 124 bands (MVSep Team)` (`SDR 10.77`, 2.º del leaderboard, cuota observada `5/día`, `RP`).
   - Modelo premium **`Lead/backing vocals (two-stage)`**: extrae primero vocal y luego separa *lead/back* (`HD` — evidencia oficial de que dos etapas mejoran separación de *lead/back*).
   - **`MDX-B Karaoke (UVR)`**: versión directa sobre mezcla y versión dos etapas, ejecutable gratis en UVR local (`HD`).
3. **Modelos por instrumento (exploratorios para auditoría/reparación posterior a SDI):** `MVSep Bass` (HTDemucs4 / BS Roformer / SCNet XL), `MVSep Drums` (3 variantes), `DrumSep` (BS Roformer `jarredou`, 5 stems: kick/snare/cymbals/toms + hh/ride/crash), `MVSep Synth`, `MVSep Piano` (MDX23C, MelRoformer, SCNet Large), `BS Roformer by gilliaan` (strings, `SDR 4.69` `RP` autodeclarado, `[DEV]` en origen), `MVSep Woodwind`, `BS Roformer SW` (`vocals/bass/drums/guitar/piano/other`) (`HD`). Flujo oficial documentado para batería: extraer `drums` primero y luego `DrumSep` (`HD`). Aviso oficial de Meta en repo `demucs`: `htdemucs_6s` tiene *«mucho sangrado y artefactos»* en piano/guitarra (`HD` documentación de terceros, `[3RD]` en origen). *Nota jerárquica: en Prueba B no se modifican finales cerrados ni se ejecutan reparaciones post-SDI.*
4. **`DTTNet 53 stems` (BS-Roformer base, `ZFTurbo/MSST` v1.0.23):** incluye `'back-vocal'`, `'vocals'` e instrumentos individuales (`RP` autodeclarado por autor, `[DEV]` en origen). Advertencias del autor: `≥16 GB VRAM`, menor rendimiento por stem que especialistas, los stems **no suman la mezcla** (solapamientos), solo local. Rol exploratorio (`HIP`): mapa de contenido, no separador de producción.
5. **Coro y voces múltiples:** `MVSep Choir`, `SATB Choir` y `Medley Vox` (`HD`) para segmentación fina del material vocal en coros tipo Epica/Tristania (`HIP`).

### 7.3 Modelos complementarios de uso general

| Modelo / herramienta | Función | Disponibilidad | Evidencia unificada |
|---|---|---|---|
| `DeEffect vocals (gilliaan)` | Voz líder seca: quita reverb, echo, doubles, bleed de coros | MVSEP | `HD` |
| `Reverb Removal` (6 modelos en informe) | Extraer/separar reverberación vocal y de stems | MVSEP | `HD` |
| `Denoise MelBand (aufr33)` | Supresión de ruido | MVSEP / HF | `RP` autodeclarado (`[DEV]` en origen) |
| `MVSep Crowd removal` | Eliminar aplausos, silbidos, público | MVSEP | `HD` |
| `SC-Former (MVSep)` | 4 stems: encoder-decoder SCNet + capas duales tipo RoFormer (atención rotatoria T/F) | MVSEP | `HD` |
| `MVSep Ensemble (2025.06.30)` | Ensamble multi-modelo (`13.67 SDR` medio según TelkNet citando MVSEP) | MVSEP | `HD` existencia / `RP` cifra (`[DOC/3RD]`) |
| `XLANCE-MSR` (MSR Challenge 2025, 1.º) | Restauración de fuentes secuencial (BS-Roformers + denoise + dereverb + reconstrucción) | MIT (`ModistAndrew/xlance-msr`); pago en TelkNet | `HD` repo / `RP` resultado (`[DOC/DEV]`) |
| `SAM Audio (Meta)` | Separación guiada por prompt (texto/visual/espacio-temporal) | Código y pesos públicos (`facebookresearch/sam-audio`) | `HD` |
| `SonicMaster` | Restauración/producción generativa con control por texto | Investigación (Sony) | `HD` |
| `DeFormer (ICLR 2027)` | 12 grupos de instrumentos, `6.59 dB cSDR`; interacción entre fuentes | Paper (`arXiv:2612.27220`), en revisión | `HD` paper / `RP` métrica |
| `Moises` | *Backing vocals*: mejor según test independiente de 7 herramientas | Pago (plan free limitado) | `RP` (`[3RD]`) |
| `AudioShake` | `Vocal SDR 13.5` (MUSDB-HQ) según test de terceros | Pago | `RP` (`[3RD]`) |
| `LALAL.AI` | Transitorios consistentes según MusicTech | Pago | `RP` (`[3RD]`) |
| `UVR5 / MSST / audio-separator` | Ejecución local gratuita (MDX, Demucs, Roformer) | Gratis, código abierto | `HD` |

- **Nota sobre MSR:** `MSR Challenge 2025` mostró que restaurar fuentes *"secas previas a producción"* difiere radicalmente de separar stems (`bass 4.59 dB`, `percusión 0.29 dB`, `RP`). Los sistemas MSR producen audio **más seco y menos procesado que el disco** — opuesto a la naturalidad de SDV (`HIP`).

### 7.4 Matriz problema ↔ modelo y pérdidas/alteraciones conocidas

| Problema del proyecto | Modelo(s) exploratorios propuestos | Mecanismo |
|---|---|---|
| Reverb vocal oculta en SDV / SDV «seco» de más | `Reverb Removal` (Team / anvuew v2 / Sucial v2) | Separa componente reverberante en stem propio (restituible como hipótesis) |
| Voz líder con eco y dobles; sangrado de coros en SDV | `DeEffect vocals (gilliaan)` | De-efectado orientado a *lead vocal* |
| Coros contaminando el SDV | `MVSep Karaoke`; `MDX-B Karaoke`; `Choir/SATB` | Separación *lead* vs. *backing* sobre el vocal |
| Sangrado vocal residual en SDI | `Karaoke` (`instrum-only`); resta de fase; `Inst Main/HQ` UVR | Limpieza en dos niveles + resta |
| Transitorios debilitados en SDI | Instrumental por inversión de fase (fase del Mix) | Reconstrucción con fase original |
| Instrumento sinfónico degradado | `MVSep` strings/bass/drums/synth/piano, `DrumSep` | Auditoría y reparación por instrumento (fuera de V1 Prueba B) |
| Ruido o artefactos localizados | `Denoise MelBand`; `Crowd removal` | Supresión selectiva |
| Verificar contenido de cada stem | `DTTNet 53 stems`; `SATB` | Mapa de contenido |
| Aspiraciones/respiraciones dañadas | `Aspiration (Sucial)` | Separación de aspiraciones (verificación/prueba pendiente, `[TEST]`) |

| Modelo | Pérdida / alteración documentada o plausible | Evidencia |
|---|---|---|
| `Reverb Removal` (Sucial/anvuew) | Elimina también armonías (*backings*) junto con reverb (ficha HF); riesgo en coros | `HD` |
| `DeEffect vocals` | Elimina dobles vocales deliberados; puede sobre-suprimir (sin métricas publicadas) | `HIP` / `DES` |
| `Karaoke lead/back` | Fugas cruzadas *lead/back* (coherente con `SDR back 6.61` `RP`) | `HIP` |
| Resta de fase (instrumental) | Artefactos de sibilancias/transitorios conocidos (evidenciado por `Clean Inverted Vocals`) | `HD` |
| `Dry acapella` (premium) | Versión *de-reverbed* — altera carácter espacial por diseño | `HD` |
| Modelos *fullness* altos | *Fullness* alto ↔ menos *bleedless*: gana cuerpo, gana posible sangrado | `HD` |
| `Denoise` | Puede «ahogar» partes del vocal (experiencia de terceros con MDX Denoise) | `RP` (`[3RD]`) |
| `MDX Inst HQ5` | Artefactos de *chirping* reportados por usuarios | `RP` (`[3RD]`) |
| Ensamble automático de plataforma | Suaviza decisiones y atenúa detalles; caja cerrada sin documentación interna | `HD` / `DES` |
| MSR / restauración generativa | Material más seco que el original; riesgo de alteración tímbrica/generativa | `HD` / `HIP` |

### 7.5 Compatibilidad, disponibilidad, coste, ejecución local y licencias

- **MVSEP (ruta principal, `HD`):** plan gratuito con `50 separaciones/día` (reposición 24 h), `10 min` máx., `WAV 16-bit / FLAC 16-bit`, `1 trabajo concurrente`, API limitada; accesible desde Android por navegador; bot de Discord. Modelos limitados nuevos: `~5 usos/día` **por modelo** según capturas de primera mano del usuario (19:28: BS Roformer 124b con contador `5/5`; 19:32: PolarFormer 124b sin contador). Premium documentado: *Dry acapella (de-reverbed)*, *Ensemble vocals+instrumental 124-bands weighted*, *Lead/backing two-stage*, `overlap=8` de PolarFormer (`HD`). *(Ver §10 sobre diferencia de formato/profundidad frente a `DISENO_FUNCIONAL` §8).*
- **Ejecución local (`UVR5 / MSST / audio-separator`):** UVR5 (Win/Mac/Linux, MDX-Net en CPU lento pero viable, `HD`). MSST (Python + PyTorch; Roformer requiere GPU; DTTNet `≥16 GB VRAM`, `RP`/`[DEV]`). **Android/Termux (solo CPU):** inferencia local de Roformer considerada impracticable en tiempo razonable; MDX-Net en ONNX CPU plausible solo para piezas pequeñas (`HIP` — sin referencia publicada). Lo local queda para álgebra, verificaciones y operaciones ligeras.
- **Licencias:** papers BS/Mel-Band de ByteDance; pesos con licencias diversas (p. ej. `Sucial CC-BY-NC-SA 4.0`, `HD`). Investigación sin redistribución sin problema documentado; **no asumir** que un modelo en plataforma permite descargar pesos.

### 7.6 Estrategias exploratorias, riesgos y evaluación preliminar del informe (2026-12-19)

- **Estrategias analizadas:** (1) paralelo sobre Mix, (2) principal + auxiliar en cascada selectiva (avalada oficialmente solo en `two-stage karaoke` y `drums → DrumSep`, `HD`), (3) combinación selectiva ventanas/bandas/canales, (4) derivaciones algebraicas (coste cero y alineación de misma ejecución), (5) cadenas independientes SDV ≠ SDI (`HIP`, consistente con `S10` del Diseño Funcional). Riesgos de cascada: acumulación de artefactos, fase (mitigable si se resta con fase del Mix, `HD`), latencia (irrelevante offline), alteración tímbrica (`PVA`).
- **Seis riesgos de combinación:** (1) cascadas multiplicativas de error (`HD`/`HIP`), (2) **falso paralelismo** dentro de la superfamilia Roformer (`HIP`), (3) restas entre modelos distintos exigen alineación muestral exacta (`HD`/`HIP` — *ver §6.4: en Prueba B alineación/fase/carga ya se comprobaron*), (4) cuantización `WAV 16-bit` `~−96 dB` frente a errores de modelo `~12 dB SDR` (`DT` aritmética), (5) presupuesto de cuota `~5 usos/día` en modelos limitados (evidencia de primera mano), (6) caja cerrada del ensamble MVSEP (`DES`).
- **Evaluación preliminar de hipótesis iniciales (`H1–H4` del informe 2026-12-19):**
  - `H1` (*Reverb Removal como base de SDV natural*): plausible, condicionada; propuesta reformularla como *«con opción de restituir la reverb extraída»* (`HD` + prueba/escucha pendiente `[TEST]`/`PVA`). *(Ver §10: la reinyección no está habilitada en Prueba B).*
  - `H2` (*MVSep Karaoke como base de SDI limpio*): plausible con matiz (`B` más limpio vs. `A` con coros; `124 bands` con mejor `SDR` `RP` sujeto a cuota) (`HD` + `[TEST]`/`PVA`).
  - `H3` (*Otros modelos especializados corrigen defectos concretos*): confirmado estructuralmente en catálogo; efectividad real pendiente (`HD` + `[TEST]`/`PVA`).
  - `H4` (*Cadenas distintas para SDV y SDI*): recomendación preliminar (`HIP`) alineada con `S10` del Diseño Funcional.
- **Prioridades de prueba propuestas en 2026-12-19 *(NO autorizadas ni ejecutadas)*:** (1) `Reverb Removal MVSep Team 2026.07` en *Lethean River*, (2) `DeEffect vocals (gilliaan)` en la misma pista, (3) `MVSep Karaoke BS Roformer (gratuito)` con *Extract vocals first*, (4) `MelBand Roformer (2025.01 / 2024.10)`, (5) `BS PolarFormer 124 bands`, (6) gestión planificada de cuota de `BS Roformer 124 bands`.
- **Alternativas descartadas o aplazadas (2026-12-19):** `SonicMaster` / restauración generativa (altera contenido, más seco, `HD`/`HIP`), `XLANCE-MSR` (aplazada; salida menos procesada que el disco, `HIP`), `BandIt Plus / DnR` (cine speech/music/sfx, `HD`), `Spleeter` (obsoleto, `HD`/`RP`), `Moises / AudioShake / LALAL.AI` (de pago, caja cerrada, `RP`), `SAM Audio / DeFormer` (vigilancia tecnológica, `HD`/`HIP`), `Demucs` como principal (descartado por SDR; retenido solo como observador discordante exploratorio, `HD`/`RP`).

---

## 8. Investigación subordinada II — Taxonomía de métodos de consenso adaptativo (`M01–M14` y `Q1–Q13`)

> **Jerarquía:** contenido íntegro de `INVESTIGACION_METODOS_CONSENSO_ADAPTATIVO_ALICE_V1.md` (2026-12-20, Alice AI). **Subordinado a `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md`.** Respeta la exclusión de `Librosa`. Los detalles externos de `MATRIZ_COMPARATIVA_METODOS_CONSENSO_V1.csv` y `BIBLIOGRAFIA_Y_REFERENCIAS_TECNICAS_V1.md` son **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`**.

### 8.1 Base documental y restricciones originales

- Base heredada: `SDV — MVSEP Reverb Removal` (naturalidad vocal: timbre, respiraciones, expresión, reverb y colas, coros deliberados) y `SDI — MVSEP Karaoke` (mínima contaminación vocal y de reverb vocal, cuerpo, transitorios y espacialidad).
- Conclusiones operativas de `INVESTIGACION_FAMILIAS_COMPLEMENTARIAS_SDV_SDI_V3.1.md` (*`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`*) citadas por Alice: (1) diversidad arquitectónica ≠ independencia de errores (`DT`); (2) evidencia publicada de ganancia combinada existe pero es limitada y en métricas, no perceptual (`RP`); (3) la familia *dry/other* entrega partición ternaria (`voz seca` vs. `coros + reverb`), no binaria (`RP`).
- **Hipótesis central:** *«Diferentes canciones pueden necesitar métodos distintos»* — plausible según evidencia documental indirecta, confirmación **`PVA`**.

### 8.2 Taxonomía `M01–M14` (con estado frente al Diseño Funcional rector)

| ID | Método | Qué es / Funcionamiento | Aplicación SDV / SDI | Ventajas clave | Limitaciones y riesgos | Evidencia base | Estado en Prueba B (`DISENO_FUNCIONAL`) |
|---|---|---|---|---|---|---|---|
| **`M01`** | **Línea base (1 modelo por objetivo)** | Sin fusión ni selección en ejecución; referencia fija. | Base actual de SDV y SDI. | Coste nulo; sin artefactos de combinación; reproducible. | Hereda sesgos del modelo (todo individual fue superado por ensamble en `arXiv:2410.20773`). | `RP` | **Compatible / obligatorio como `S01` (respaldo)** |
| **`M02`** | **Selección por características (reglas acústicas sin entrenamiento)** | Descriptores globales (reverb, densidad, panorámica, ratio vocal/total) sin `Librosa` → reglas explícitas → estrategia. | SDV: reverb alta → conservadora. SDI: densa → limpieza. | Interpretable, barato, auditable, sin entrenamiento. | Umbrales `HIP`/`DES`; globales no captan secciones mixtas; riesgo de fronteras duras y sobreajuste anecdótico. | `DT` / `RP` (MRX-C) | **Compatible solo bajo cobertura aprobada (`S02`)** |
| **`M03`** | **Selección por clasificador ligero entrenado** | Igual que `M02`, capa de decisión aprendida de preferencias humanas. | Igual que `M02`. | Fronteras suaves, captura interacciones. | Requiere dataset propio de preferencias auditivas; sobreajuste; opaco (`DES`). | `DT` | **Diferido** |
| **`M04(a)`** | **Promedio ponderado fijo en potencia/máscara** | Promedia espectrogramas de potencia o máscaras suaves con fase de la mezcla. Patrón MVSEP en producción: líder `2×` + atenuadores. | Reducción de varianza y artefactos idiosincráticos. | Coherente en fase; coste lineal; sin entrenamiento. | Empuja hacia la media (atenúa respiración/colas); pesos fijos no resuelven errores correlacionados. | `HD` (MVSEP) / `RP` (`arXiv:2410.20773`) / `DT` | **Opcional (`S03` / `S08-A`) — NO es método por defecto; exige calibración, covarianza y escucha** |
| **`M04(b)`** | **Promedio directo de formas de onda estéreo** | Suma ponderada temporal de ondas de modelos distintos. | — | Implementación trivial. | Cancelación de fase y filtrado peine (evidenciado por *phase-corrected instrumental* de MVSEP); rompe suma-igual-a-mezcla. | `HD` (MVSEP) / `DT` | **Descartado como fusión primaria** |
| **`M05`** | **Fusión en dominio de potencia con filtro de Wiener** | Estima varianzas espectrales combinadas y aplica Wiener (monofónico/multicanal) estilo `open-unmix` / UVR. | SDV: protege fase/coherencia. SDI: preserva localización temporal (`HIP`/`PVA`). | Fundamento estadístico sólido; reconstrucción coherente. | Sensible a varianzas con fugas; coste mayor; corrección de fase exacta abierta (`DES`). | `RP` (sigsep / Wiener) / `HD` (UVR) | **Diferido (`S08-B`)** |
| **`M06`** | **Estadísticas robustas por bin (`mediana / min / max`)** | Operación no lineal bin a bin (UVR). | SDV: `min`/`max` conservador. SDI: limpieza agresiva. | Inmune a *outliers*; barato; control por política. | Discontinuidades → *musical noise* y artefactos burbuja; incoherente temporalmente; destruye colas. | `HD` (UVR) / `DT` | **Diferido (`S09`, con mín. 3 estimaciones diversas previstas en V1.1); descartado como primaria SDV** |
| **`M07`** | **Promedio de máscaras suaves** | Promedia máscaras/ganancias y reconstruye con fase de la mezcla. | Fusión de decisión, no señal. | Fase coherente; reduce varianza; barato. | Solo modelos con máscara accesible (RoFormer sí; Demucs waveform no, `DES`); granularidades TF distintas; atenúa matices. | `RP` / `DT` | **Opcional (`S07`) — exige disponibilidad y compatibilidad real** |
| **`M08`** | **Mapas de acuerdo / desacuerdo (diagnóstico epistémico)** | Dispersión normalizada `d` por región TF → `d < umbral_bajo` consenso / `d > umbral_alto` incierto (NO produce señal). | SDV: desacuerdo → conservar. SDI: desacuerdo → candidato a limpieza. | Separa detectar de decidir; barato, auditable, no destructivo. | Umbrales `HIP`; correlación entre modelos da falsa sensación de certeza (*acuerdo ≠ verdad*). | `RP` (deep ensembles / Springer AI Review 2023) / `DT` | **Compatible — solo diagnóstico (`S04`)** |
| **`M09`** | **Verificación suma-igual-a-mezcla (auditoría residual)** | Evalúa `residual = mezcla − (SDV + SDI)` por región como bandera diagnóstica. | Detección de pérdidas / contenido no reclamado (sin recuperación automática). | Barato, objetivo, sin referencia limpia. | Mezcla causas múltiples; umbrales `HIP`; riesgo de interpretar residual como error y rellenar con ruido. | `HD`/`DT` (propiedad algebraica) / `HIP` | **Compatible — solo diagnóstico (`S05`); prohibida atribución causal y reinyección** |
| **`M10`** | **Selección/combinación por segmentos temporales con crossfade** | Ventanas (p. ej. 5–15 s) con solape y rampa (análoga al *Overlap* de Demucs4 HT en MVSEP). | Estrofas vs. puentes ambientales; pasajes densos vs. solo instrumental. | Sigue estructura musical real. | Colas de reverb cruzan fronteras; riesgo de parcheado audible; detector de secciones `DES`. | `HD` (overlap MVSEP) / `DT` / `HIP` | **Diferido para conmutación de audio** (en V1 las regiones solo documentan cobertura, desacuerdo y escucha) |
| **`M11`** | **Ponderación por bandas de frecuencia / multirresolución** | Pesos/modelos por banda (apoyado en `MRX` `arXiv:2212.07327` y `hal-02379796`). | SDV: graves/medios vs. aire/sibilancias. SDI: transitorios de batería en temporal. | Alineado con especialización por dominio/frecuencia. | Sin evidencia directa de fusión cruzada entre familias heterogéneas (`DES`); artefactos de frontera y desequilibrio espectral. | `RP` / `DT` / `HIP` | **Diferido / experimental** |
| **`M12`** | **Marco híbrido global + ajuste local justificado** | Nivel 1 (`M02/M03`) global; Nivel 2 (`M08/M09`) local gobernado por `M10`. | Gobernanza jerárquica de decisiones. | Ajuste local siempre justificado; evita parcheado ciego. | Es marco, no método atómico; complejidad de gobernanza; ninguna pieza validada (`PVA`). | `HIP` | **Solo Nivel 1 global activo en diseño (`S11`); Nivel 2 diferido** |
| **`M13`** | **Enrutamiento aprendido *Mixture-of-Experts* (gating)** | Red de *gating* (`top-k`, *expert-choice*, p. ej. `MoHAVE` `arXiv:2502.10447`). *Nota: `Bandit v2` de MVSEP es modelo cinematográfico, no bandit (`HD`).* | Enrutamiento por canción/segmento entrenado. | Adaptabilidad aprendida si hay datos. | Sin dataset de preferencias; opaco; coste alto. | `RP` / `DT` | **Diferido** |
| **`M14`** | **Indicadores perceptuales sin referencia como decisores** | `PESQ / PEAQ / ViSQOL` y derivados. | — | — | Diseñados para habla/audio general, no stems musicales expresivos (`RP`/`DES`). | `RP` / `DT` | **Descartado como decisor automático** |

### 8.3 Síntesis de respuestas técnicas (`Q1–Q13`)

- **`Q1` (identificar familia/modelo por canción):** plausible indirectamente por dependencia de género/instrumentación (`arXiv:2410.20773`, `RP`), dominio temporal vs. espectral (`hal-02379796`, `RP`) y perfiles Mel-Band (`RP`), pero **sin método automático validado** (`DES` / `HIP`).
- **`Q2` (características orientadoras):** nivel/tipo de reverb (`HD` existencia de dereverb), densidad instrumental, coros/*backings* (`HD`), panorámica/ancho estéreo, ratio energía vocal/instrumental, actividad vocal vs. ambiental (`MRX-C`, `RP`). Reglas concretas: `HIP`/`PVA`.
- **`Q3` (acuerdo y discrepancia):** `M08` y `M09`. Discrepancia = proxy de incertidumbre epistémica, **no certeza de error** (los modelos correlacionados comparten errores, `RP`).
- **`Q4` (evitar mayoría incorrecta):** mediana ante `N≥3` (`M06`), no usar conteo como verdad, tratar consenso correlacionado como débil (`RP`), política conservadora en SDV (`HIP`), y patrón asimétrico de producción (`líder 2×` + atenuadores en MVSEP, `HD`).
- **`Q5` (unidad de combinación):** componentes/fuente (`hal-02379796`, `RP`), multirresolución (`MRX`, `RP`), global fija (MVSEP, `HD`). Propuesta `HIP` de Alice: global primero, segmentos solo donde `M08/M09` marquen, bandas experimental. *(En `DISENO_FUNCIONAL`, V1 opera solo global).*
- **`Q6` (riesgos al promediar):** (1) cancelación de fase/peine, (2) atenuación de hallazgos de un solo modelo, (3) suavizado de transitorios, (4) artefactos combinados nuevos, (5) ruptura de suma-igual-a-mezcla (`DT`/`HD`).
- **`Q7` (cuándo seleccionar 1 en vez de fusionar):** discrepancia alta y sistemática; objetivo de preservación (SDV); coste computacional/cuota; base validada auditivamente (`DT`/`HIP`).
- **`Q8` (proteger respiraciones, matices, reverb, transitorios):** dominio de potencia con fase anclada en lugar de ondas (`M04b`), política conservadora ante duda, continuidad (`M10`), auditoría residual (`M09`) y arbitraje auditivo (`DT`/`HIP`).
- **`Q9` (mejora real vs. reducción de energía):** residual no crece anómalamente (`M09`), sin supresión en consenso (`M08`), escucha ciega A/B y distinción perceptual entre contaminación y expresión (`DT`/`HIP`/`PVA`).
- **`Q10` (indicadores automáticos):** `M08`, `M09`, descriptores `M02` — son proxies de **riesgo**, no de **bondad** (`DT`/`HIP`).
- **`Q11` (estrategia SDV ≠ SDI):** sí — objetivos asimétricos, especialización por dominio (`hal-02379796`, `RP`) y familias/ensambles distintos en MVSEP (`HD`).
- **`Q12` (selección sin entrenamiento):** `M02` + `M08/M09` + escucha humana (`HIP`).
- **`Q13` (complejidad computacional y operativa, `DT`):**

| Método | Coste computacional adicional | Coste operativo | Nota |
|---|---|---|---|
| `M01` | Nulo | Nulo | Línea base |
| `M02` | Bajo (descriptores) | Bajo | Reglas a mantener |
| `M03` / `M13` | Medio (inferencia de *gating*) | Alto (datos, entrenamiento) | Diferido |
| `M04` | `n ×` separaciones | Medio | `n` modelos |
| `M05` | `n ×` separaciones + Wiener | Medio | Coste del filtro |
| `M06` / `M07` | Fusiones baratas tras `n` separaciones | Bajo-medio | — |
| `M08` / `M09` | Bajo (sobre stems ya calculados) | Bajo | Diagnóstico |
| `M10` / `M11` | Según granularidad | Medio-alto | Decisiones múltiples |
| `M12` | Suma de lo anterior | Alto | Marco completo |

*Consideración operativa:* en MVSEP, las cuotas y tiempos convierten `n ≥ 3` separaciones en coste real (`HD`: MVSEP marca sus ensambles como lentos o premium).

### 8.4 Situaciones musicales y análisis canción vs. sección *(hipótesis `PVA`)*

| Situación | Método(s) relevantes | Justificación | Evidencia |
|---|---|---|---|
| Voz principal muy reverberante | `M02`, `M05/M07` conservadora | Proteger colas; evitar atenuación | `HIP`/`PVA` |
| Dobles, coros y armonías | `M08`, `M09` | Zona de mayor discrepancia esperada | `HIP` / `RP` |
| Voz panoramizada/estéreo | `M02` (ancho), `M11` | Espacialidad por banda | `DT`/`HIP` |
| Instrumentación densa | `M02`, `M04/M05` | Fusión más agresiva tolerable | `HIP` |
| Guitarras distorsionadas | `M04/M05` espectral | Contenido armónico denso | `RP`/`DT` |
| Batería compleja | Dominio temporal | Transitorios mejor preservados | `RP` (`hal-02379796`) |
| Teclados/capas atmosféricas | `M11`, `M02` | Espacialidad y bandas | `HIP` |
| Grandes cambios de densidad | `M10`/`M12` | Decisión por sección | `HIP` |
| Voz protagonista vs. ambiental | `M02`/`M10` | Estrategia distinta por región | `HIP` |

- **Canción vs. sección:** canción completa es estable pero subóptima ante contrastes internos; por secciones responde a estructura musical pero las colas de reverb no respetan fronteras (`DT`); marco híbrido `M12` exige justificación por `M08/M09` (`HIP`). **En `DISENO_FUNCIONAL` V1 prevalece la decisión global por canción (`S11 Nivel 1`).**
- **Compatibilidades e incompatibilidades (`DT`/`HIP`):** incompatibles estructuralmente `M04(b)`, `M06` como primaria SDV y `M14` como decisor; combinables `M02 + M08 + M09` (columna vertebral `M12`), `M04(a)/M05/M07` (mismo dominio) y `M10 + M12`. `M08/M09` no fusionan.
- **Límites declarados por Alice (`§12`):** no existe método publicado y validado de selección automática por canción para este contexto (`HIP`); la correlación de errores solo es medible empíricamente (`PVA`); los umbrales de `M02/M08/M09` son incógnitas (`DES`); toda calidad perceptual es `PVA`.

---

## 9. Investigación subordinada III — Propuesta de estrategias adaptativas y prototipo conceptual

> **Jerarquía:** contenido íntegro de `PROPUESTA_ESTRATEGIAS_ADAPTATIVAS_SDV_SDI_V1.md` (2026-12-20, Alice AI). **Nada de esta sección está aprobado como requisito operativo en Prueba B**; las reglas `R1–R7` orientan la revisión como hipótesis (`DISENO_FUNCIONAL` §4).

### 9.1 Principios rectores propuestos *(subordinados)*

1. **Política asimétrica por objetivo (`DT`/`HIP`):** *SDV:* ante desacuerdo, **conservar** (respiraciones, reverb, matices). *SDI:* ante desacuerdo, **limpiar**, con salvaguarda de transitorios. Es hipótesis de dirección a comprobar auditivamente (`PVA`).
2. **La fusión es la excepción, no la regla (`DT`):** solo en potencias/magnitudes con fase anclada y acuerdo justificante; el resto es selección/decisión.
3. **Los observadores no producen stems (`DT`):** `M08` y `M09` solo diagnostican.
4. **Toda decisión queda registrada (`DT`):** características, estrategia, indicadores, acuerdo resumido y residual.
5. **La evaluación auditiva es el árbitro final (`HD` — prioridad del encargo).**

### 9.2 Estrategias candidatas por objetivo (`HIP`/`PVA`, salvo líneas base `HD`)

- **SDV (voz):**
  - `SDV-S1` — Línea base directa (`Reverb Removal` sin combinación, referencia obligatoria, `HD`).
  - `SDV-S2` — Selección previa entre bases según régimen de reverb (`RR` vs. observador `Mel-Band` por canción, `DT`/`HIP`/`PVA`).
  - `SDV-S3` — Fusión de potencia con fase anclada (`RR`) condicionada a desacuerdo *localizado*, con *crossfade* de magnitudes (`HIP` — *ver §10: conmutación regional diferida en V1*).
  - `SDV-S4` — Fusión global de magnitudes con fase anclada para desacuerdo global extenso (solo contraste; evidencia de superioridad `DES`, `HIP`/`PVA`).
  - `SDV-S5` — Recuperación asistida de respiraciones (exploratoria: `M09` sugiere usar base más conservadora, **NO** reinyección literal desde residual, `DES`/`HIP`).
  - *Descartados para SDV:* mediana/min como primaria; fusión por bandas heterogéneas; enrutamiento entrenado (`M03/M13`).
- **SDI (instrumental):**
  - `SDI-S1` — Línea base directa (`Karaoke` sin combinación, `HD`).
  - `SDI-S2` — Selección previa según densidad instrumental y tipo de voz (contraste con `HT-Demucs`, `RP` en benchmark consultado, `HIP`).
  - `SDI-S3` — Limpieza local condicionada por desacuerdo (reducción vocal solo en regiones discrepantes con transiciones suaves, `HIP`).
  - `SDI-S4` — Fusión de potencias con fase anclada al instrumental más limpio (candidato `HT-Demucs` por dominio temporal nativo, `DT`/`HIP`/`PVA`).
  - `SDI-S5` — Tratamiento de coros y *backings* residuales (segunda pasada selectiva con checkpoints de *backings* RoFormer; acumulación de pérdidas `DES`, `HIP`).
  - `SDI-S6` — Reducción selectiva de reverb vocal sin tocar reverb instrumental (`HIP`/`PVA`).
  - *Descartados para SDI:* mediana/min como primaria; votación mayoritaria sin verificar independencia; métricas sin referencia como decisor.
- **Extracción instrumental posterior a SDI *(fuera de Prueba B V1)*:** `C2` (extracción directa desde el Mix) como hipótesis de partida, `C1` alternativa, `C3` (SDI con limpieza intermedia) en reserva con cascada de profundidad 1 (`RP`/`DT`, según `INVESTIGACION_FAMILIAS_COMPLEMENTARIAS_SDV_SDI_V3.1.md`, `REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`).

### 9.3 Reglas interpretables `R1–R7` (`HIP` — solo orientación de revisión)

- **`R1`** *(reverb vocal alto)* → SDV: contrastar `S2`; SDI: activar `S6` prioridad baja.
- **`R2`** *(coros/backings en residual)* → SDV: alerta para no eliminar coros deliberados; SDI: activar `S5` selectivamente.
- **`R3`** *(desacuerdo global extenso)* → no fusionar por defecto; registrar, audición y luego decidir entre `S4` (`DT`).
- **`R4`** *(desacuerdo localizado)* → activar `S3` solo en esas regiones *(diferido para conmutación en Prueba B V1)*.
- **`R5`** *(transitorios degradados en SDI)* → contrastar con observador de dominio temporal; evaluar `S4` con ancla temporal.
- **`R6`** *(residual con estructura tonal coherente)* → revisar estrategia en SDI/SDV; **no asumir contenido recuperable**.
- **`R7`** *(grandes cambios de densidad)* → considerar partición por secciones (`M10`); por defecto, canción completa.
- **Regla meta:** ante contradicción entre reglas, prevalece la política asimétrica (conservar en SDV, limpiar en SDI) y se registra como ambiguo para revisión auditiva; **no se promedian decisiones contradictorias**.

### 9.4 Hipótesis `H-A..H-E` y prototipo mínimo conceptual

- **Hipótesis (`PVA`):** `H-A` (asimetría SDV/SDI), `H-B` (correlación de `M08` con defectos y falsas alarmas), `H-C` (fusión de potencias con fase anclada vs. selección simple; riesgo de correlación de errores), `H-D` (la estrategia óptima varía entre canciones, escucha ciega), `H-E` (distinguir acuerdo de corrección: tasa de falsos acuerdos/desacuerdos).
- **Prototipo mínimo conceptual de Alice (estudio, NO implementación):** `2 objetivos (SDV, SDI) × 2 estrategias (S1 + S3/S2) + 2 observadores (M08, M09) + reglas R1–R7 + registro`. Criterios de éxito propuestos: (1) no dañar casos donde la base ya basta, (2) mejora perceptual en casos extremos, (3) trazabilidad completa. Fuera del prototipo: fusión por bandas heterogéneas, enrutamiento entrenado, reinyección desde residual, votación >3 modelos, aprendizaje con datos etiquetados. *(Compárese con el alcance real de etapas de Prueba B en §6.6, que prevalece).*

---

## 10. Registro de contradicciones, divergencias y resoluciones por jerarquía

| # | Tema | Documentos involucrados | Descripción exacta de la diferencia | Resolución según jerarquía (`DISENO_FUNCIONAL` prevalece) / Estado |
|---|---|---|---|---|
| **C-01** | Semántica de letras `A..E` entre `RR` y `K` | `Informe` (§1.1, §2.2, Anexo) vs. `DISENO_FUNCIONAL` (§3) | `Informe` presenta nombres de stems sin calificación estricta de familia en algunas igualdades (`SDV1=M−B`, `SDV2=M−A+D`, `SDI2=M−C−D`). `DISENO_FUNCIONAL` exige calificar toda letra por familia/ejecución (`B_RR`, `A_RR−D_RR`, `E_K`, `C_K+D_K`, etc.) y advierte que `C_RR ≠ C_K` y `D_RR ≠ D_K`. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §3. **PENDIENTE** contrastar con los dos textos históricos no presentes en el lote (`REFERENCIA EXTERNA NO VERIFICADA`). |
| **C-02** | `add_opt2` de Karaoke | `DISENO_FUNCIONAL` (§3) citando auditoría externa | `DISENO_FUNCIONAL` registra textualmente que *«la auditoría distingue `0`, usar tal cual, y `1`, extracción vocal previa»*. No existe otro documento del lote que verifique esos valores contra el catálogo actual de MVSEP. | **PENDIENTE DE VERIFICACIÓN EXTERNA:** se conserva literalmente lo citado en `DISENO_FUNCIONAL`, señalando que `AUDITORIA_RELACIONES_ALGEBRAICAS_SDV_SDI_V1.2.md` es **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`**. |
| **C-03** | Acoplamiento entre ramas y cascadas / reparación post-SDI | `Informe` (§1.1, §2.3, §7.2) y `PROPUESTA` (§3.2 `SDI-S5`, §3.3) vs. `DISENO_FUNCIONAL` (§1, §2, §6) | `Informe` y `PROPUESTA` plantean restituir reverb extraída, segundas pasadas selectivas y reparar instrumentos debilitados en el SDI. `DISENO_FUNCIONAL` fija `SDV = M − Î` y `SDI = Mix − V̂` independientes sobre `Mix` inmutable; ningún resultado cerrado vuelve al motor. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` (ramas desacopladas; finales inmutables). Cascadas/reparación post-SDI quedan como exploratorias **no habilitadas** en V1. |
| **C-04** | Profundidad de bits, entrada/salida y precisión interna | `Informe` (§6.1, §8.4) vs. `DISENO_FUNCIONAL` (§6, §8) | `Informe` habla del plan gratuito MVSEP `WAV 16-bit / FLAC 16-bit` (`~−96 dB`). `DISENO_FUNCIONAL` define `Mix WAV/FLAC 44.100 Hz`, MVSEP `WAV` de **profundidad variable**, cálculo interno **`FLOAT64`** y salida **`WAV IEEE Float32`**. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §§6 y 8 para el motor Prueba B. `16-bit` queda como dato del plan gratuito MVSEP reportado en 2026-12-19 (`HD`). |
| **C-05** | Repetición de pruebas de alineación, fase, carga y campañas nuevas | `Informe` (§8.3, §10.1) e `INVESTIGACION_METODOS` (§11) vs. `DISENO_FUNCIONAL` (§1, §8, §10) | Los informes subordinados sugieren verificar alineación muestral y correr pruebas nuevas sobre *Lethean River* / paneles de escucha. `DISENO_FUNCIONAL` declara: *«Alineación, fase y carga ya se comprobaron. No repetir esas pruebas»*. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §8 (reutilizar evidencia sin repetir verificaciones cerradas). |
| **C-06** | Adaptación por secciones (`M10`/`M12`) con *crossfade* | `INVESTIGACION_METODOS` (§10.1) y `PROPUESTA` (`SDV-S3`, `SDI-S3`, `R4`, `R7`) vs. `DISENO_FUNCIONAL` (§4) | Alice recomienda pasar `M10` condicionada y conmutación local con *crossfade*. `DISENO_FUNCIONAL` prohíbe conmutar audio por regiones en V1 (`S11 Nivel 1` global) y prohíbe conmutación cuadro a cuadro. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §4. En V1 las regiones solo documentan cobertura, desacuerdo y escucha; conmutación regional **diferida**. |
| **C-07** | Estado de Wiener/MWF (`M05` / `S08-B`) y robustos (`M06` / `S09`) | `INVESTIGACION_METODOS` (§10.1) vs. `DISENO_FUNCIONAL` (§4) | Alice recomienda pasar `M04(a)/M05/M07` a la siguiente etapa. `DISENO_FUNCIONAL` **difiere** explícitamente **`S08-B` (Wiener/MWF)** y **`S09` (Huber/mediana geométrica compleja)** y aclara que ni la media aritmética es método por defecto. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §4 (`S08-B` y `S09` **diferidos**). |
| **C-08** | Interpretación del residual (`M09` / `S05`) | `INVESTIGACION_METODOS` (§3 `M09`, §8) y `PROPUESTA` (`SDV-S5`, `R6`) vs. `DISENO_FUNCIONAL` (§3, §6) | Alice describe `M09` como detección de pérdidas/subextracción/sobreextracción con umbrales por banda. `DISENO_FUNCIONAL` establece que `R = M − (SDV + SDI)` **no atribuye errores a ninguna rama**, no valida calidad, no fija pesos ni se reinyecta. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` (§§3, 6). `S05` es puramente diagnóstico. |
| **C-09** | Política asimétrica SDV/SDI (`R1–R7`) | `PROPUESTA` (§2, §4) vs. `DISENO_FUNCIONAL` (§4) | `PROPUESTA` la plantea como principio rector (conservar en SDV / limpiar en SDI). `DISENO_FUNCIONAL` trata `R1–R7` como **hipótesis de orientación** (`HIP`), sin desplazar `RR`/`K` automáticamente. | **RESUELTO EN JERARQUÍA:** prevalece `DISENO_FUNCIONAL` §4. La asimetría permanece como `HIP`/`PVA` pendiente de decisión y escucha. |
| **C-10** | Alcance de modelos candidatos (`MDX23C`, `SCNet`, `HT-Demucs`, `Fullness`, `Ensembles`, `DeEffect`, `Choir`, `DTTNet`, `Denoise`, `Aspiration`) | `Informe` / `PROPUESTA` vs. `DISENO_FUNCIONAL` (§2) | `Informe` y `PROPUESTA` citan o recomiendan `HT-Demucs`, `SCNet`, `MDX23C`, *Fullness*, etc. `DISENO_FUNCIONAL` solo nombra explícitamente bases (`RR`, `K`) y cuatro complementos (`BS-Roformer`, `Mel-Band RoFormer`, `BS-PolarFormer`, `SubRoformer`), sin aprobar ni prohibir en su propio texto el resto del catálogo. | **PENDIENTE DE DECISIÓN DE CATÁLOGO:** los candidatos fuera de `RR`/`K` y los 4 complementos citados en §3.3 permanecen **exploratorios no aprobados** hasta consolidar el catálogo autorizado de Prueba B. |
| **C-11** | Disponibilidad y cuota de `BS Roformer 124 bands` y `BS PolarFormer 124 bands` | `Informe` (§1.3, §1.5, §6.1, §11) vs. texto oficial MVSEP | El usuario reportó `5/5 free runs left` (captura 19:28) frente al aviso oficial *«temporalmente solo de pago»*, y PolarFormer 124b sin contador (captura 19:32). | **PENDIENTE:** discrepancia documental conservada tal como aparece; requiere contraste vigente con el catálogo efectivo de MVSEP antes de depender de esos modelos. |
| **C-12** | Definición original de `[DEV]` en `Informe` vs. regla de mapeo | `Informe` (§0) vs. directriz de unificación | `Informe` usaba `[DEV]` para métricas autodeclaradas por desarrolladores (`SDR` en HF), mientras la directriz mapea `[DEV]` → `DES`/`DT`. | **DOCUMENTADO TRANSPARENTEMENTE (§2.2):** se preserva la regla acordada para propuestas/derivaciones y se marcan las métricas autodeclaradas explícitamente como `RP` (`[DEV]` en origen) sin elevarlas a `HD`. |
| **C-13** | Proyectos de origen (`SDV-SDI_SGM` vs. `Project-Alice-SDV-SDI` / Prueba A vs. Prueba B) | Los 4 documentos | `Informe` refiere `SDV-SDI_SGM`; Alice declara no importar estructuras ni fórmulas de `SDV-SDI_SGM` ni `MQR`; el texto fuente de `DISENO_FUNCIONAL` incluía menciones ambiguas a posible reutilización de Prueba A (`MOTOR_RR-MK`). | **RESUELTO EN JERARQUÍA Y ACLARADO EN §3.4:** este consolidado sirve exclusivamente al diseño propio de **`MOTOR_MVSEP-SGM` (Prueba B)**. **`MOTOR_RR-MK` (Prueba A) permanece congelado, independiente e intocable**, sin herencia ni reutilización automática; sus archivos citados son referencias documentales no vinculantes y cualquier reutilización futura requerirá decisión expresa y específica del propietario del proyecto sin autorizar modificar Prueba A. |

---

## 11. Riesgos, decisiones y puntos pendientes de decisión

### 11.1 Riesgos consolidados (`DISENO_FUNCIONAL` §7 + investigación subordinada)

| Riesgo o pendiente | Condición para avanzar |
|---|---|
| Referencia y respaldo | Familias `RR` y `K` ratificadas. Mantener las cuatro referencias de A e identificar el alcance de candidatos B sin aprobar equivalencias por similitud de nombres. |
| Fugas, contenido de `C`/`D`, errores compartidos (falso paralelismo RoFormer), cancelación o desalineación | Conservar evidencia disponible y su alcance. Si no respalda una combinación, dejarla en revisión o abstención sin abrir ensayos de fase, alineación o carga. |
| Naturalidad, reverb vocal o instrumental, transitorios, doblajes/coros y espacialidad | Definir escucha comparativa por rama, con pasajes y archivos identificados, referencia base y criterios de daño (`PVA`). No se fijan tolerancias universales. |
| Ausencia de `M2` operativo o de evidencia comparable | Permitir abstención sin inventar `VERIFIED` ni reabrir comprobaciones cerradas. |
| Riesgos de cascada, cuotas `~5/día` y cajas cerradas (`MVSep Ensemble`, `Restored`) | Justificar cada etapa, respetar límites de cuota y no tratar salidas de caja cerrada como evidencia de cómo combinar. |

### 11.2 Puntos que continúan pendientes de decisión o validación

1. Contraste de las relaciones de `RR` y `K` contra los dos documentos históricos no incluidos en este lote (`Relaciones en Reverb Removal.md` y `Sistema de Relaciones Algebraicas — Familia MVSEP Karaoke (Lead and Back Vocals).md`) y verificación de `add_opt2` de Karaoke contra catálogo efectivo (`C-01`, `C-02`).
2. Decisión formal de catálogo para Prueba B sobre modelos exploratorios no mencionados en `DISENO_FUNCIONAL` (`DeEffect`, `Choir/SATB`, `MDX23C`, `SCNet`, `HT-Demucs`, `Fullness`, `Denoise`, `Aspiration`, `DTTNet`, modelos por instrumento) (`C-10`).
3. Vigencia real de cuotas gratuitas de `BS Roformer 124 bands` y `BS PolarFormer 124 bands` (`C-11`).
4. Especificación exacta y autorización de reglas `S02` (umbrales de `R1–R7` actualmente `HIP`/`DES`), políticas `S03`/`S07`/`S08-A` y eventuales criterios de `S08-B`/`S09`/`S11 Nivel 2`.
5. Diseño del protocolo de escucha comparativa ciega por rama (`PVA`) para evaluar `H-A..H-E`, `H1–H4` y correlación empírica de errores entre familias RoFormer.
6. Confirmación sobre disponibilidad real en el desplegable MVSEP de `Aspiration (Sucial)` y lista exacta de salidas `A–E` por variante de `Reverb Removal` y `Karaoke`.
7. Consulta futura independiente (si fuese necesaria para resolver `C-01`, `C-02` o detalles de contratos) de las referencias externas listadas en §14.5.

---

## 12. Adenda — Diversidad de arquitecturas

*Contenido íntegro de la Adenda de `Informe_Modelos_Complementarios_SDV-SDI.md` (subordinada; no constituye aprobación de catálogo).*

### A.1 Principio de funcionamiento y diferencias entre familias

| Familia | Principio | Diferencia respecto a las demás |
|---|---|---|
| **`BS-Roformer`** | Divide el espectrograma complejo en ~62 subbandas **no superpuestas** (heurísticas: más resolución en graves); transformers jerárquicos con `RoPE` intra/inter-banda; máscaras complejas por banda | Partición empírica y fija; resolución máxima en graves |
| **`Mel-Band Roformer`** | Misma columna vertebral `Roformer+RoPE`, proyecta a ~60 bandas Mel **superpuestas** (escala perceptual) | Cambia solo el *front-end*; el paper reporta `vocal/drums/other` mejores y voz *«más suave, loudness más consistente»*; **peor en `bass`** (entrenamiento lento, excluido de resultados) |
| **`BS PolarFormer`** | `BS-Roformer` con embeddings de posición en **coordenadas polares (`PoPE`)** | Misma partición, codificación posicional distinta → **contexto largo** (segmentos más largos); diferencial temporal, no espectral |
| **`SubRoformer`** | **Subbanda en dominio del tiempo** (demodulación compleja, reducción de tasa) + módulo residual RoFormer sobre rasgos comprimidos temporalmente, fusión por compuerta, máscara compleja | Cambia la representación de entrada (tiempo → subbandas → tiempo): resolución T-F adaptativa por subbanda |
| **`SCNet / SCNet XL / SC-Former`** | Compresión dispersa del espectrograma (densidad uniforme, no sesgada al rango vocal) + red *dual-path*; `SC-Former` añade atención rotatoria tipo RoFormer | Vista «informacional» del espectro; según paper de *Quality Checker*, `SCNet` supera en `bass/drums/other` mientras Roformers ganan en `vocal` |
| **`MDX23C / MDX`** | Dominio frecuencial convolucional-transformer (ecosistema MDX/UVR, `SDX23`) | Familia de entrenamiento y época distintas; menor exactitud observacional pero potencialmente menos correlacionada con Roformer |
| **`HTDemucs`** | Doble U-Net (*waveform* + espectrograma) con transformer *cross-domain* en el cuello | Dominio temporal y señal hibridada: perfil estructuralmente distinto (`SDR` menor, transitorios *«más naturales»* según terceros) |

> **`HD`:** La afirmación *«una arquitectura diferente implica errores independientes»* es **falsa como regla**: `BS` y `Mel` comparten núcleo y datos afines; `Polar`/`Sub` comparten módulo RoFormer residual. La diversidad debe demostrarse por comportamiento, no asumirse por linaje.

### A.2 Modelos disponibles y especialidades (por familia)

- **`BS-Roformer`:** `vocals/instr` (`2025.07`, `124 bands`), `karaoke 124` (`10.77` `RP`), `reverb` (`MVSep Team 2026.07`), instrumentos (`strings`, `bass`, `drums`), `53-stem DTTNet`, `DeEffect`.
- **`Mel-Band`:** `vocals` (`viperx/aufr33`, `2025.01` `13.03` `RP`), *fullness* (`unwa`, `becruily`, `gabox`), `karaoke` (`aufr33/viperx`), `dereverb` (`anvuew v2`, `Sucial v2`), `denoise`, `aspiration`.
- **`PolarFormer`:** `vocals/instr` (`12.02`, `124 bands`, `RP`), stems de *fullness* adicionales.
- **`SubRoformer`:** `vocals/instr` (`12.23`, `RP`), *high fullness* (`becruily`); pesos oficiales locales (`12.69 voc / 11.59 mean MUSDB+500`, `RP`).
- **`SCNet`:** `XL` (`11.83`, `RP`), `XL IHF`, `Large`, `karaoke` (`becruily SCNet XL IHF`), `SATB`, instrumentos.
- **`MDX`:** `MDX23C`, `InstVoc HQ`, `Kim vocal 1/2`, `MDX-B Karaoke`.
- **`Demucs`:** `htdemucs`, `_ft`, `_6s`, `Demucs4 vocals 2023`.

### A.3–A.5 Potencial SDV / SDI y defectos por familia

| Familia | Potencial SDV | Potencial SDI | Defectos conocidos/inferidos | Evidencia de errores distintos |
|---|---|---|---|---|
| `BS-Roformer` | Alto (`SDR` máx.); *fullness* configurable | Alto; transitorios por resta de fase | *Gating*/artefactos de banda (`RP`, `[3RD]`); sesgo de partición heurística en agudos | — |
| `Mel-Band` | Alto; voz «más suave» (paper) | Bueno; **peor en `bass`** (paper) | Variantes *fullness* ruidosas (`HD`) | Paper: `+0.43/+0.58 dB` vocales vs. BS (`RP`, `[DOC]` en origen) |
| `PolarFormer` | Alto; contexto largo para colas | Alto | Menos maduro; *overlap* premium | Distinto comportamiento bajo chunks largos (`HD`, *«SDR from chunk size»*) |
| `SubRoformer` | Alto; resolución local de transitorios | Alto | Muy reciente; validación comunitaria mínima | Paper: `10.63` sin extra vs. `10.02` BS comparado (`RP`, `[DOC]` en origen) |
| `SCNet` | Medio-alto | **Alto en `bass/drums/other`** (*Quality Checker*) | Vocal ligeramente inferior a Roformers (`RP`) | `SCNet > Roformer` fuera de banda vocal (`RP`, `[DOC]` en origen) |
| `MDX` | Medio (*full-band*, sin artefactos graves `RP`) | Medio | Menor `SDR`; *chirping* en `Inst HQ5` (`RP`) | Familia y época distintas (`HIP` → comprobar) |
| `Demucs` | Medio-bajo | Medio-bajo | `SDR` bajo | Perfil estructuralmente distinto (*waveform*, `HD`) |

### A.6 Combinaciones entre pares de familias

| Par | Análisis | Riesgo principal | Rol sugerido (exploratorio) |
|---|---|---|---|
| `BS + Mel` | Máxima calidad combinada; ensamble oficial los usa juntos | Correlación de núcleo (`transformer+RoPE`) | Principal (SDV) |
| `BS + Polar` | Contextos largos como segundo criterio | Comparten *band-split* | Polar como «observador de colas» |
| `BS + Sub` | Distinta representación (espectral vs. subbanda temporal) — diferencia más profunda en MVSEP | Sub poco validado | Sub como «observador de transitorios» |
| `Mel + Polar` | Complemento temporal (*chunk*) + perceptual (Mel) | Correlación parcial | Apoyo SDV |
| `Mel + Sub` | Análogo a `BS + Sub` | — | Apoyo |
| `Polar + Sub` | Las dos vías no-*band-split* heurístico | Ambas novedosas | Vigilar |

- **Complementariedad real vs. hipotética:** el ensamble oficial (`BS + Mel + SCNet XL IHF`) y su ganancia de `SDR` es la única evidencia publicada en este lote de que combinar familias mejora resultados en métricas (`RP`/`HD`). Todo lo demás —incluyendo si `Sub`/`Polar` aportan errores decorrelacionados— es **`HIP`** pendiente de validación auditiva (`PVA`) y medición de correlación de residuos.
- **Selección preliminar exploratoria (NO aprobada):** (1) SDV: `Reverb Removal (Team)` ± `Mel-Band (2025.01)`; (2) SDI: `Karaoke (Team, gratis)` → stem `B` con resta de fase como variante; (3) observadores de consenso: `Sub Roformer`, `PolarFormer 124`, `SCNet XL`, `MDX23C`, `Demucs4`; (4) apoyo puntual: `DeEffect`, `Choir/SATB`, instrumentos.

---

## 13. Anexo — Evaluación de las notas del usuario (igualdades y relaciones algebraicas de stems)

*Contenido íntegro del Anexo de `Informe_Modelos_Complementarios_SDV-SDI.md` (sobre formulario del 2026-12-19, con verificación auditiva propia reportada por Will), contrastado con la semántica calificada rectora de `DISENO_FUNCIONAL` §3.*

1. **¿Son correctas las relaciones según el funcionamiento real?** Parcialmente confirmable por documentación: MVSEP define varios stems como complementos por resta (`karaoke two-stage`, instrumental por inversión de fase, `HD`) y la ficha `Sucial` confirma `"other = reverb + armonías"` (`HD`). Las igualdades son estructuralmente coherentes con el diseño del sitio, aunque la lista exacta de stems por modelo sigue pendiente de verificar contra el desplegable (`DES`, `[TEST]` en origen). *Nota rectora (§4.1): toda letra debe calificarse siempre por familia (`_RR` vs. `_K`).*
2. **¿Qué contiene realmente cada salida?** Documentado parcialmente (`dry/other` en `Sucial`; `lead/back` en `karaoke`, `HD`). El resto queda pendiente de verificación con audio (`DES` / `PVA`).
3. **¿Aportan información complementaria las derivaciones?** Sí en principio: `SDV1` (`M − B_RR`) y `SDV2` (`M − A_RR + D_RR`) construyen el mismo objetivo desde restas distintas → perfiles de error potencialmente distintos (`HIP`). **Regla estricta ratificada:** **no deben tratarse como votos independientes**, pues provienen del mismo modelo y comparten origen de errores (`HD` — `DISENO_FUNCIONAL` §§3–4).
4. **¿La diferencia entre derivaciones predice errores reales?** `HIP`: la discrepancia local (`SDV1 − SDV2`) es candidata a mapa de confianza, pero puede reflejar desacuerdo de rutas, no error. Distinguible solo empíricamente frente a artefactos audibles (prueba empírica pendiente + `PVA`, `[TEST]` en origen).
5. **¿Combinar salidas de familias distintas ofrece ventaja demostrable?** La única demostración publicada en este lote es el ensamble oficial (`SDR` superior, `RP`). Ventajas perceptuales: no demostradas (`PVA`). Prohibido recomendar promedios sin ventaja demostrada.

*(Cierre del informe de 2026-12-19: recomendaba validar auditivamente `(1) Reverb Removal Team`, `(2) DeEffect` y `(3) Karaoke Team` con `extract-first` en Lethean River antes de fijar arquitectura — recomendación exploratoria subordinada a los controles de autorización y no repetición de `DISENO_FUNCIONAL` §§8 y 10).*

---

## 14. Bibliografía completa, URLs y referencias externas no verificadas

### 14.1 Papers y referencias `arXiv` primarias (citadas en el lote)

- **BS-RoFormer:** `arXiv:2309.02612` (ByteDance; 1.er puesto SDX23) — `https://arxiv.org/abs/2309.02612`
- **Mel-Band RoFormer:** `arXiv:2310.01809` — `https://arxiv.org/abs/2310.01809`
- **PoPE / BS PolarFormer:** `arXiv:2509.10534` (citado vía *release notes* de `ZFTurbo` v1.0.20)
- **SubRoformer:** `arXiv:2611.08130` (Wu, Ding, Smaragdis, Kong; nov. 2026; repo oficial `ArchiMickey/SubRoformer`)
- **HT Demucs:** `arXiv:2211.08553` (repo `facebookresearch/demucs`)
- **Dominio temporal vs. espectral (Défossez et al.):** `hal-02379796`
- **MRX (multirresolución):** `arXiv:2212.07327`; **MRX-C (Petermann et al.):** `TISMIR CDX23`
- **Ensamble jerárquico de MSS:** `arXiv:2410.20773`
- **MoE en audio (`MoHAVE`):** `arXiv:2502.10447`
- **Adaptive Mixture of Local Experts:** Jacobs et al., 1991
- **SCNet:** *Sparse Compression Network for Music Source Separation* (Tong et al., 2024; citado en paper *MVSep Quality Checker*)
- **MSR Challenge 2025:** resumen de Helin Wang (`catalyzex`) y sistema ganador `XLANCE-MSR` (`github.com/ModistAndrew/xlance-msr`)
- **DeFormer:** `arXiv:2612.27220` (ICLR 2027)
- **MVSep Quality Checker:** `TISMIR 10.5334/tismir.366`
- **Incertidumbre en *deep ensembles*:** `Springer AI Review 2023` y literatura de *deep ensembles*
- **Wiener multicanal / *Consistent Wiener Filtering*:** `sigsep/open-unmix`, tutorial `sigsep`

### 14.2 Plataforma, documentación oficial, repositorios y terceros

- **MVSEP algoritmos:** `mvsep.com/en/algorithms` (karaoke, resta de fase, Clean Inverted Vocals, SC-Former, coro/SATB, instrumentos, ensambles, Bandit v2)
- **MVSEP noticias:** `mvsep.com/news/69` (DeEffect, 124 bands, DrumSep jarredou, fullness, multichannel)
- **MVSEP calidad:** `mvsep.com/quality_checker/` (Multisong, MUSDB18, Bleedless/Fullness)
- **Hugging Face:** `Sucial/Dereverb-Echo_Mel_Band_Roformer`; `Sucial/Aspiration_Mel_Band_Roformer`; `anvuew` (dereverb/karaoke); `KimberleyJensen/Mel-Band-Roformer-Vocal-Model`
- **GitHub:** `ZFTurbo/Music-Source-Separation-Training` (releases: SubRoformer, DTTNet 53 stems, PolarFormer); `ZFTurbo/MVSEP-MDX23-music-separation-model`; `facebookresearch/sam-audio`; `facebookresearch/demucs`; `ModistAndrew/xlance-msr`; repo de `UVR` (modos *Averaging*, `max/min/median`, `Wiener`)
- **Terceros (`RP`, opinión no probatoria):** `MusicTech` (test de 9 separadores; `bs_reformer_mt_81_vocals` destacado); `aimusicpreneur` (test de 7 herramientas; Moises en *backing vocals*, AudioShake `13.5 dB`); guías `UVR` (GitHub discussions `#689`; `audiosex.pro`); `aihub.gg` / `RVC docs` (`UVR-DeEcho-DeReverb`, karaoke UVR)

### 14.3 Evidencia de primera mano reportada por el usuario

- Captura `19:28` (2026-12-19): `BS Roformer 124 bands` con etiqueta `"5 of 5 free runs left"`.
- Captura `19:32` (2026-12-19): `BS PolarFormer 124 bands` sin contador de cuota visible.
- Verificación auditiva propia reportada por Will sobre las igualdades de stems del formulario `2026-12-19`.

### 14.4 Enlaces exactos citados en `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md`

*(Preservados literalmente; su contenido no forma parte de la carpeta `Designe_MOTOR_MVSEP-SGM`, ver §14.5).*

- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/88c73f77a638af6e3e81df355a8cd05281e6d430/AUDITORIA_RELACIONES_ALGEBRAICAS_SDV_SDI_V1.2.md`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/c45be88c800ad9ef2f9726795a28caa8c006f306/INVESTIGACION_METODOS_CONSENSO_ADAPTATIVO_ALICE_V1.md`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/a5cd9cd17c24024d76bcf9fa71689962c19295fc/docs/diseno_motores_adaptativos/DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.1.md`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/4ee3f9d4b66b0ee77e9045b9b074c2ffe6bf5db4/docs/diseno_motores_adaptativos/DISENO_TECNICO_SISTEMA_MODULAR_SDV_SDI_V1.md`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/6c4fd032da122b85eb2619ff50ca1a3616d797e8/docs/diseno_motores_adaptativos/DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/51d288c5a98c384bffe84bedb3a4baf3d939ad23/alice_sdv_sdi/engines.py`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/51d288c5a98c384bffe84bedb3a4baf3d939ad23/alice_sdv_sdi/termux_cli.py`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/51d288c5a98c384bffe84bedb3a4baf3d939ad23/alice_sdv_sdi/route_integration.py`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/51d288c5a98c384bffe84bedb3a4baf3d939ad23/alice_sdv_sdi/numeric_executor.py`
- `https://github.com/Yasuken1986/Project-Alice-SDV-SDI/blob/51d288c5a98c384bffe84bedb3a4baf3d939ad23/docs/validacion/S02_ETAPA_2.md`

### 14.5 Registro de referencias externas no verificadas en este lote documental

Ninguno de los siguientes archivos estuvo incluido en `Designe_MOTOR_MVSEP-SGM/` ni ha sido consultado en esta etapa. No se les atribuye contenido más allá de la mención literal hecha por los cuatro documentos fuente:

| Archivo / referencia citada | Estado de verificación en este lote |
|---|---|
| `MATRIZ_COMPARATIVA_METODOS_CONSENSO_V1.csv` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `BIBLIOGRAFIA_Y_REFERENCIAS_TECNICAS_V1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `CONTRATO_INTEGRACION_MATA_MOTORES_SDV_SDI_V1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `AUDITORIA_RELACIONES_ALGEBRAICAS_SDV_SDI_V1.2.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `INVESTIGACION_FAMILIAS_COMPLEMENTARIAS_SDV_SDI_V3.1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `SDV-SDI_ARCHIVO_MAESTRO_CONTINUIDAD_v2.0.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `INFORME_INTEGRACION_CONSENSOS_ADAPTATIVOS_CODE_RABBIT_V1.1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `INVESTIGACION_INDEPENDIENTE_CONSENSOS_ADAPTATIVOS_GEMINI_V1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `DISENO_TECNICO_SISTEMA_MODULAR_SDV_SDI_V1.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` *(versión previa commit `6c4fd032...`)* | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `Relaciones en Reverb Removal.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `Sistema de Relaciones Algebraicas — Familia MVSEP Karaoke (Lead and Back Vocals).md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `docs/validacion/S02_ETAPA_2.md` y `HOJA_EVIDENCIA_S02_ELIS.md` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |
| `alice_sdv_sdi/engines.py`, `termux_cli.py`, `route_integration.py`, `numeric_executor.py` | **`REFERENCIA EXTERNA NO VERIFICADA EN ESTE LOTE DOCUMENTAL`** |

---

## 15. Cierre de cumplimiento documental

- **Unificación completada:** se consolidaron los cuatro documentos de `Yasuken1986/Antigravity/Designe_MOTOR_MVSEP-SGM/` (commit `1e08391c4a0dbbccb07cdc071e333135e88e20d6`), respetando la precedencia de `DISENO_FUNCIONAL_MOTORES_ADAPTATIVOS_SDV_SDI_V1.md` y preservando diagrama Mermaid, pseudocódigo, Adenda, Anexo, tablas comparativas, bibliografía/URLs, contradicciones y pendientes.
- **Límites respetados:** trabajo estrictamente documental; **no** se ejecutaron modelos MVSEP, **no** se procesaron canciones ni WAV, **no** se implementaron motores, **no** se declaró ningún modelo ganador ni se aprobaron propuestas exploratorias, y **`MOTOR_RR-MK` (Prueba A) permanece independiente e intocable**.
- **Publicación:** destinado exclusivamente a `Yasuken1986/Antigravity_v2` (`main`) en `public/investigaciones/DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md`. No se ha modificado ni publicado nada en `Yasuken1986/Antigravity` ni en otro repositorio.
