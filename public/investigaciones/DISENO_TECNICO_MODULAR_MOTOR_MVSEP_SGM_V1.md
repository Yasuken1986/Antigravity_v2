<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:19638b906c854b0162e1e8b7acb90a19d2ab493a24ad3d13352f4bfcb21bd588 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:82725c2e3fcf7953b84f003adfc206e6d8f62f3c68a064ef4c12cb161d3e002b -->

# Diseño técnico modular de MOTOR_MVSEP-SGM — V1

**Estado:** actualización documental de la propuesta técnica; incorpora decisiones expresas del propietario, con diseño operativo y métodos aún pendientes. Su publicación no autoriza implementación, ejecución, pruebas, acceso a MVSEP ni tratamiento de audio. **Base de la versión anterior:** commit `e2bc873253d793772ca7ee9a55f9a9b9eea82b01`.

## 1. Fuentes y alcance

- **EF:** [Especificación funcional V1 aprobada](https://github.com/Yasuken1986/Antigravity_v2/blob/a07f17184d6b797534c73203e776cb2ef874b653/public/investigaciones/ESPECIFICACION_FUNCIONAL_MOTOR_MVSEP_SGM_V1.md), commit `a07f17184d6b797534c73203e776cb2ef874b653`.
- **DC:** [Diseño consolidado V1](https://github.com/Yasuken1986/Antigravity_v2/blob/03643344ed699440ad271adebac636c923d83e27/public/investigaciones/DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md), especialmente §§3–6, 10–11. El texto rector y EF permanecen intactos.
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:3cbd4d780c1b3533c0d712db320c04c0e792bc3ff2440956516ccb9fee8bfb59 -->

- **MC:** Maestro de Continuidad v3.0, adjunto de 21-12-2026, SHA-256 `a36c8132e54b2a0b1d7d113528db2700a2369293a44f17a82314b8c8991bfb07`, §§0–3, 5–9 y 11. La instrucción expresa vigente del propietario delimita este encargo.
- **Instrucción posterior del propietario:** adjunto de este encargo, SHA-256 `3ce987f9dc1335e6488d50b4873ee4a3cfa4c27310e20d897589f6fb8656b188`. Aprueba las decisiones de identidad y el contrato obligatorio de dos guías maestras.

En este encargo, **sugerencias S01 y S02** designan identidad de la escucha e identidad de entradas; los códigos funcionales S01 y S02 de §6 son otros y conservan su significado original.

<!-- /coderabbit-ai-generated:v1 -->

**Heredado:** EF C01–C08 y sus estados, compuertas y límites, salvo la diferencia expresa señalada abajo. P01 está cerrado en lo documental; no se repite su auditoría algebraica. **Aprobado por la instrucción vigente del propietario:** construcción obligatoria de las dos guías maestras con base y soporte complementario, selección y auditoría personal de archivos, y vinculación de identidad mediante hashes (§§3–5 y 8). **Propuesta técnica:** mecanismo sencillo de comprobación de identidad y los nombres de módulos y registros. **Pendiente:** fórmula y método de construcción, modelos concretos, parámetros y autorizaciones enumerados en §11. Los casos de §10 son criterios futuros, no resultados.

**Cambio autorizado y relación con EF:** EF §§6–8 y 12 conserva S01 como respaldo individual y presenta el consenso como opcional, con posibilidad de elegir una ruta individual. La nueva instrucción del propietario exige construir para cada rama una guía maestra con información de su base y soporte complementario; la salida individual por sí sola deja de ser una vía final suficiente bajo esta instrucción. S01 sigue siendo referencia y respaldo para evaluación, sin habilitar automáticamente una entrega final sin guía. Esta es una diferencia deliberada de alcance, no una corrección algebraica ni autorización para activar un método. EF y DC no se modifican en este encargo; su alineación formal con la instrucción posterior queda pendiente de una tarea autorizada. Los demás requisitos de EF, incluidas S06 y las restricciones de formato y cierre, continúan aplicando. Si la evidencia pertinente falta o se detecta incompatibilidad concreta, detener o dejar pendiente la operación e informar; no abrir campañas nuevas ni atribuir compatibilidad por defecto.

El diseño usa una única identidad del Mix y dos motores independientes. **Contrato central obligatorio:** SDV construirá una guía maestra instrumental `G_I` a partir de RR como base y la información de soportes instrumentales pertinentes, y obtendrá `SDV = Mix Original − G_I`. SDI construirá una guía maestra vocal `G_V` a partir de Karaoke como base y soportes vocales pertinentes, y obtendrá `SDI = Mix Original − G_V`. Las guías son independientes; su construcción es objetivo obligatorio, no un método de fusión ya aprobado. Las recetas de EF §5.3 aportan candidatos y referencias. La fórmula concreta y la autorización para combinar permanecen pendientes. MOTOR_RR-MK permanece congelado y fuera del grafo de dependencias: no se importan ni se portan sus algoritmos, fórmulas, interfaces, código, dependencias, configuraciones o resultados. Librosa queda excluida directa y transitivamente.

## 2. Módulos y dependencias propuestas

```mermaid
flowchart TD
    IN["Mix y entradas declaradas"] --> ING["Identidad, manifiesto y catálogo"]
    ING --> CO["Coordinador y plan de recursos"]
    CO --> V["Motor SDV: constructor, evaluador y selector propios"]
    CO --> I["Motor SDI: constructor, evaluador y selector propios"]
    E["Registros MATA y evidencia aprobada, de solo lectura"] --> V
    E --> I
    V --> GI["Guía maestra instrumental G_I: base RR + soportes"]
    I --> GV["Guía maestra vocal G_V: base K + soportes"]
    GI --> VV["SDV = Mix menos G_I: render y cierre"]
    GV --> II["SDI = Mix menos G_V: render y cierre"]
    VV --> R["Diagnóstico S05, solo con los dos finales congelados"]
    II --> R
```

| Módulo | Entrada → salida | Responsabilidad y límite |
|---|---|---|
| Identidad y manifiesto | Mix y artefactos declarados → referencias identificadas o rechazadas | Inspección de identidad, formato, hash y metadatos declarados. Puede entregar un Mix común aunque falte un stem de una rama. No corrige señales ni concede admisibilidad. |
| Catálogo | Manifiesto, declaraciones de pasadas y autorizaciones → instantánea de variantes y recetas | Registra disponibilidad, base o complemento, semántica, opciones y límites. Una pasada puede servir a ambas ramas; se registra una vez. No solicita trabajos a MVSEP ni presupone salidas por nombre. |
| Coordinador y planificador | Mix identificado, instantánea, políticas y presupuesto → dos planes independientes | Asigna recursos y coordina cancelación, registro y consolidación. No ejecuta selectores ni decide qué salida suena mejor. |
| Constructor SDV / SDI | Plan, base y soportes de su rama → candidatos y plan de guía maestra | SDV proyecta G_I desde RR y soportes instrumentales; SDI proyecta G_V desde K y soportes vocales. Registra padres y solicita S06 por operación. La construcción es obligatoria; la fórmula no está habilitada. |
| Compuerta S06 | Operación y evidencia guardada admitida → estado y referencias aplicables | Verifica alcance y procedencia. No suplanta a MATA ni mide de nuevo para cubrir una ausencia. |
| Adaptador MATA y almacén de evidencia | Solicitudes con referencias inmutables → observaciones existentes o ausencia documentada | Selecciona registros por identidad y alcance; preserva estados nativos. La integración es conceptual; el contrato de transporte sigue pendiente. |
| Evaluador y selector SDV / SDI | Candidatos, S06 y expediente → evaluaciones y decisión propia | Evaluadores con criterios distintos; selectores con sus propias reglas, autorizaciones y respaldo. Registran alternativas y motivos. |
| Consenso por rama | Base, soportes y respaldo individual → propuesta de construcción de G_I o G_V, o bloqueo motivado | Interfaz común con instancias aisladas; cada método requiere aprobación. No acepta finales congelados ni altera la otra rama. Una guía incompleta no habilita un final. |
| Render y cierre por rama | Autorización de render, plan y referencias fijadas → final congelado o fallo | Lectura por bloques, cómputo, staging, verificación y entrega. No decide rutas ni modifica finales previos. |
| Diagnóstico y consolidación | Finales congelados y registros → S05 o no computable, resumen por rama | Usa ambas salidas solo después del cierre; consolida sin recalcular mediciones ni retroalimentar los motores. |

**Regla de dependencia:** los motores pueden compartir tipos, catálogo, entradas inmutables, evidencia pertinente y servicios genéricos de lectura y registro. Cada uno posee candidatos, política, evaluador, selector, instancia de consenso, presupuesto y directorio temporal propios. No hay enlace desde un resultado, decisión o temporal SDV a SDI, ni en sentido contrario. Un fallo del Mix común impide ambos planes; un fallo local afecta solo a su rama y puede impedir S05. La consolidación no causa espera entre ramas.

## 3. Interfaces y contratos de datos propuestos

Las interfaces son lógicas, independientes del lenguaje y del almacenamiento. Cada operación consume registros de revisión fijada y produce un registro con estado y motivo, aun cuando no genere artefacto. IDs son opacos; el hash acredita identidad de contenido, no semántica. Un path o nombre no sustituye una referencia identificada. El hash y el inventario de versiones permiten determinar qué se evaluó; el perfil físico y sus mecanismos se aprueban en DT01.

| Contrato | Campos y restricciones |
|---|---|
| **Ejecución / manifiesto** | Versión de esquema, `run_id`, `song_id`, revisión de manifiesto, referencia al Mix, instantánea del catálogo, políticas y presupuesto por rama, registro de autorizaciones, referencias a expedientes y entregas. Un cambio en cualquier entrada efectiva produce nueva revisión y obliga a reevaluar las operaciones dependientes. |
| **Referencia de artefacto** | ID, función (Mix, stem, estimación, salida candidata, final o diagnóstico), rama cuando corresponda, fuente, ubicación de solo lectura, hash observado y algoritmo declarado, contenedor/subtipo, escala, Hz, canales y orden, frames y soporte. Semántica declarada y estado de confirmación. Final, estimación y observación tienen identidades distintas aunque estén relacionados. |
| **Variante y pasada de catálogo** | Familia, identificación de modelo, checkpoint y versión, opciones efectivas, ID de pasada, Mix identificado, mapa de salidas conocidas, disponibilidad y evidencia, permiso y alcance por rama/propósito. Para K, documentar `add_opt1` y `add_opt2` efectivos; desconocido no se interpreta como valor predeterminado. Un modelo disponible no equivale a autorizado; una receta descrita tampoco. |
| **Candidato / grafo de operaciones** | ID y revisión, rama, componente objetivo, receta EF y versión, padres ordenados con hashes, orden y signos, referencia de Mix, soporte en frames absolutos, L/R, tipo de representación, dependencias, presupuesto y evidencia. Grafo acíclico; procedencia de intermedios propagada hasta las entradas. El último paso de cada plan de render identifica la resta autorizada por separado. |
| **S06 por operación** | ID/revisión de operación, padres y orden, ámbito e intervalo, referencia al Mix, cobertura de tiempo, fase, polaridad, escala y L/R; referencias y revisiones de evidencia, alcance de autorización, estado S06 si lo respalda la evidencia y motivo. Si no hay estado acreditado, conservar ausencia; no producir A por defecto ni fabricar B/C. |
| **Solicitud / observación MATA** | Solicitud: finalidad PRE, POST o comparación, IDs/hashes, componente y semántica, parámetros, regiones en frames, canales y requisitos temporales. Observación: ID/revisión, fuente M1–M5, estado nativo, alcance, métrica/escala, límites, motivo y origen real o sintético. Una solicitud sin resultado permanece registrada. |
| **Escucha / evaluación / decisión** | Escucha: propietario, rama, pasajes, ID del archivo escuchado, algoritmo y hash, referencias, fecha y aceptación explícita por ámbito. Evaluación: candidato, S06, evidencia técnica y riesgos, separada de escucha. Decisión: rama, guía, respaldo de referencia, revisiones, alternativas, motivo y autorización. La aprobación auditiva solo es válida para el archivo efectivamente entregado cuyo hash coincide con el escuchado; un cambio exige nueva aprobación. |
| **Autorización / entrega / residual** | Autorización: emisor, acto y alcance. Entrega SDV o SDI: ID de decisión y guía, identidad y hash del archivo entregado, hash y aceptación del propietario para el archivo escuchado, comparación y estado de aprobación auditiva por rama. Diferencia o ausencia de hash/aprobación implica aprobación no válida, sin adjudicar calidad. S05: referencias de Mix y finales, evidencia o motivo de no computabilidad; separado de entregas. |

**Flujo de interfaces:** Identidad devuelve un manifiesto fijado; Planificación devuelve un plan por rama o impedimento; Construcción y consenso proponen la guía maestra propia a partir de base y soportes; Evaluación conserva evidencia y S06; Selección decide dentro de la rama; Render recibe la guía admisible y un plan autorizado; Cierre devuelve el hash del archivo entregado y el vínculo con la aprobación del propietario. Un método de construcción no aprobado bloquea la guía y la entrega de esa rama. Toda invalidación remite al registro previo.

**Configuración propuesta:** separar perfil de ejecución (entrada, entorno y permisos), instantánea del catálogo, perfil de cada rama (base, complementos admitidos, reglas y versiones, habilitación y ámbito por método, requisitos de escucha y retorno), y perfil de recursos (límites aprobados de RAM, disco y concurrencia; estrategia de bloques y staging). Guardar referencias exactas de las configuraciones resueltas en el manifiesto. Falta o ambigüedad de política nunca habilita una regla; desconocer un límite no equivale a recursos ilimitados. Los valores de tolerancia, pesos y activaciones pendientes no tienen valores implícitos.

**Registros propuestos:** historial por ejecución con entradas de identidad, operación, evidencia, transición, error y decisión, y un índice de las revisiones vigentes. Cada transición registra entidad, revisión anterior, estado anterior/nuevo, motivo, actor o módulo y entradas que la justifican. Mantener distinguibles declaraciones, mediciones, inferencias y aceptación. Una selección se puede explicar por ID sin leer WAV ni recalcular una medición.

## 4. Coordinación, procedencia y MATA

1. El propietario selecciona los archivos y audita personalmente sus características. Identificar Mix preparado (WAV o FLAC, 44.100 Hz estéreo L/R) y stems MVSEP WAV mediante hash y metadatos declarados. El procedimiento sencillo de hash de §4.1 verifica identidad, no compatibilidad acústica. Un cambio detectado bloquea la operación, invalida la evidencia afectada y se informa al propietario.
2. Vincular cada pasada y catálogo con el Mix declarado y los archivos identificados, preservar procedencia y disponibilidad por variante. Aplicar alcance de permisos por rama y operación. Reusar la referencia a una pasada entre ramas no permite construir internamente con padres de pasadas diferentes.
3. Construir dos planes con el mismo ID/hash de Mix y su propio perfil, candidatos y presupuesto. La admisión de una estimación requiere semántica confirmada, padres completos y procedencia aplicable. Comparar entre familias solo estimaciones completas del mismo componente, con soporte y evidencia pertinentes; no equiparar stems por etiqueta.
4. Solicitar evidencia guardada por operación, con padres, signos, orden, soporte, alcance y referencias exactas a la correspondencia con el Mix. Revisar S06 para cada suma, resta o fusión y para la resta final. Una sustitución de padre, orden, operación, modo o revisión de evidencia invalida las autorizaciones de cálculo que dependían de ella. Misma pasada o encabezados iguales no acreditan S06.
5. Reutilizar PRE compatible del Mix, M1 para lecturas/cobertura, M2 para el estado de correspondencia disponible, M3 para observaciones y límites, M4 para comparaciones permitidas y M5 para consolidación. Exigir hash, parámetros, región, escala, revisión y origen compatibles con la solicitud. Recoger `NO_COMPARABLE`, `ABSTAINED`, `FAILED` y `synthetic_outcome` por separado. M2 no emite `VERIFIED` operativo; `COMPARABLE` describe un contraste y no concede S06 ni decisión. Consolidar con M5 no amplía alcance ni inicia mediciones.
6. El propietario responde por la selección y auditoría personal de características. Conservar los registros pertinentes y S06 sin realizar campañas nuevas. Ante una incompatibilidad concreta o ausencia de evidencia exigida, detener o dejar pendiente la operación e informar; no alinear, remuestrear, convertir, desplazar, corregir ni alterar los archivos. No crear una compatibilidad ficticia.

### 4.1 Identidad de los archivos de entrada (S02 aprobado)

**Mecanismo sencillo propuesto para una futura implementación autorizada:** (1) registrar SHA-256 de los bytes de cada archivo seleccionado por el propietario; (2) copiar esos bytes sin transformación a un espacio temporal privado de la ejecución y comprobar que el hash de cada copia coincide con el inicial; (3) procesar exclusivamente las copias verificadas y comparar sus hashes antes y después de su uso; volver a contrastar también los archivos seleccionados al cierre del intento. Un desacuerdo o error de lectura bloquea o detiene el procesamiento afectado, registra el motivo y no publica el resultado parcial. Las copias permanecen de solo lectura para el motor; respetar el presupuesto de disco y las reglas de retención autorizadas.

La comprobación detecta cambios presentes en los puntos de comparación, no garantiza detectar una alteración transitoria revertida entre ellos. Si el entorno no puede mantener estable la copia durante la lectura, bloquear la operación; no afirmar una garantía que el almacenamiento no proporciona. La lectura de bytes para identidad no autoriza investigar ni corregir alineación, fase o carga. Los originales nunca se modifican.

## 5. Motores de rama, guías maestras y selección

| Paso | Motor SDV | Motor SDI |
|---|---|---|
| Base | RR, con candidatas instrumentales documentadas | Karaoke, con candidatas vocales documentadas |
| Soportes | Información instrumental pertinente de BS-Roformer 124 bands, Mel-Band Roformer, BS PolarFormer 124 bands, SubRoformer u otros modelos justificables | Información vocal pertinente de esas familias u otros especialistas vocales justificables |
| Contrato central | Construir obligatoriamente `G_I` desde RR y soportes instrumentales; `SDV = Mix Original − G_I` | Construir obligatoriamente `G_V` desde K y soportes vocales; `SDI = Mix Original − G_V` |
| Evaluación y selección | Evaluador y selector propios, con criterios de conservación de voz | Evaluador y selector propios, con criterios de conservación instrumental |
| Salida | Guía admisible, autorizada y su resta al Mix → candidata vocal | Guía admisible, autorizada y su resta al Mix → candidata instrumental |

Los modelos son candidatos, no inclusiones de catálogo aprobadas ni promesas de disponibilidad. Los soportes pueden coincidir entre ramas solo si su semántica y pertinencia están justificadas; pesos, métodos y decisiones son independientes. El propietario selecciona y audita personalmente los archivos. Los evaluadores registran evidencia técnica por rama separada de la valoración perceptual.

**Selección:** evaluar la base y los soportes admisibles para cada guía; conservar S01 como referencia y respaldo individual para evaluación, sin presentar por sí sola la entrega como cumplimiento de la guía combinada. Si faltan soportes, evidencia o una solución autorizada para construir una guía, registrar revisión o abstención y no generar su final. S02 DCS/DES solo usa reglas aprobadas. No declarar ganadores por métricas. La definición concreta de cómo entra cada soporte en la guía queda pendiente; no se impone suma, promedio, máscaras ni pesos.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:ff6a9760fe46689154783f442c9ebe5055a594baf2432daef4de4036a345d410 -->

**Escucha:** un archivo candidato autorizado puede ponerse a disposición del propietario para escucha sin atribuirle aprobación. La aprobación auditiva se registra por rama junto al hash del archivo escuchado y solo corresponde al archivo efectivamente entregado con el mismo hash (protocolo de §8). Si cambia el archivo, la aprobación deja de ser válida y se solicita nueva escucha. La autorización de cálculo o entrega no sustituye la aprobación auditiva.

<!-- /coderabbit-ai-generated:v1 -->

## 6. Consenso: contrato y habilitación

**Contrato:** la construcción de G_I y G_V con sus bases y soportes es obligatoria; la elección de una técnica de consenso o fusión concreta sigue pendiente de diseño y aprobación. La solicitud futura identifica rama, guía objetivo, base, soportes, IDs/hashes, evidencia disponible, operaciones, ámbito, recursos y referencia individual S01. La respuesta será una guía propuesta trazable o bloqueo motivado. Sin método aprobado o evidencia de admisibilidad no se calcula ni entrega la guía; una individual no se transforma automáticamente en solución final. El propietario audita personalmente los archivos y una incompatibilidad concreta detiene la operación sin corrección automática.

| Grupo | Punto de integración | Condición de habilitación o límite (EF §8) |
|---|---|---|
| S01 | Referencia y respaldo del selector | Referencia individual admisible y aprobada para evaluación; no satisface por sí sola el nuevo contrato de guía con soporte complementario. |
| S02 | Evaluador/selector | Condicionado a regla explicable y autorización por ámbito; umbrales y R1–R7 pendientes. |
| S03 | Estrategia de fusión ponderada | Deshabilitada hasta aprobar pesos y calibración por rama, evidencia de sesgo/varianza/covarianza y escucha fuera del ajuste. La media aritmética no es opción predeterminada. |
| S04, S05, S06 | Diagnóstico de desacuerdo, residual y compuerta | S04/S05 no deciden ni corrigen. S06 se aplica a la operación exacta; no es método de fusión. |
| S07 | Estrategia con guías/máscaras | Deshabilitada hasta disponer de guías autorizadas de semántica, soporte y representación compatibles y aprobar ecuación, límites, riesgos y retorno. |
| S08-A | Estrategia compleja o magnitud con fase de ancla | Deshabilitada hasta acreditar relación de fase para el mismo componente, definir rejilla, bordes, reconstrucción y retorno y autorizar su alcance con evidencia y escucha. |
| S08-B, S09 | Sin estrategia invocable en este diseño | Diferidos. El número de entradas no habilita; el criterio documentado de diversidad para S09 tampoco basta. |
| S10 / S11 | Aislamiento de rama y alcance global | V1 por canción. Conmutación regional, cuadros y modelos entrenados permanecen diferidos. |

Una combinación usa solo estimaciones o representaciones del mismo componente y rama, nunca una salida final. Rutas de la misma pasada o con fuentes correlacionadas no equivalen a votos independientes. Un registro del método declarará producto, semántica de entradas, operaciones, contrato de bloques, coste y criterios de rechazo; sin esos campos y su aprobación, el método permanece sin activar.

## 7. Estados, aceptación y gestión de errores

Se conservan los estados de EF §3. Separar estado de artefacto, ruta, decisión, entrega y residual; el estado de una capa no representa el éxito de otra.

| Entidad | Transición y condiciones | Rechazo, espera o fallo |
|---|---|---|
| Mix / artefacto | `DECLARADO` → `IDENTIFICADO` con referencia, hash y formato coherentes, procedencia y alcance registrados | `RECHAZADO` por identidad o formato incompatibles. La semántica pendiente impide su uso como operando. |
| Operación / ruta | `PROPUESTA` → `ADMISIBLE` si cada operación tiene evidencia S06 favorable, semántica y autorización aplicables | `PENDIENTE` cuando falta evidencia o un intermedio/autorización (S06 B cuando corresponda). `RECHAZADA` por incompatibilidad acreditada o fusión bloqueada (S06 C). A permite evaluar solo el ámbito respaldado. |
| Decisión | `EN_EVALUACION` puede registrar `RUTA_INDIVIDUAL` o `RESPALDO_BASE` como referencia; `CONSENSO_PROPUESTO` requiere controles y autorización. La salida final exige además la guía maestra de la rama. | `REQUIERE_REVISION` ante guía incompleta o evidencia recuperable; `ABSTENCION` sin elección admisible; `FALLO` ante error operativo. No se publica una ruta individual como sustituto automático de la guía. |
| Entrega | `NO_INICIADA` → `EN_STAGING` → `VERIFICADA` → `CONGELADA` con guía y cierre autorizados; la aprobación auditiva se registra por separado y requiere hash escuchado igual al entregado. | `FALLO` ante lectura, cálculo, recursos, verificación o publicación fallida. No se publica un parcial ni se habilita limpieza. Si cambia el archivo, aprobación invalidada y nueva escucha del propietario. |
| Residual | `NO_EVALUADO` → `DIAGNOSTICO` con ambos finales congelados y operación admisible | `NO_COMPUTABLE` si falta final, evidencia admisible o recursos/permiso necesarios; registrar motivo. No invalida entregas. |

**Política de fallo propuesta:** anotar etapa, rama, entidad, expectativa, observación, impacto y condición para un nuevo intento. Ejemplos: un cambio de hash obliga a reevaluar; falta de evidencia no desencadena retry; recursos insuficientes detectados al planificar impiden habilitar el plan; un agotamiento durante entrega se registra como fallo del intento. Reintentar solo con causa atendida, autorización vigente y revisión de las dependencias afectadas. Mantener la evidencia y la entrega anterior. Una ruta rechazada permite seguir evaluando el respaldo de referencia; la rama solo puede entregar si la guía completa está construida y autorizada.

## 8. Render, recursos y cierre

**Cálculo heredado.** Mantener `FLOAT64` desde la decodificación según subtipo hasta el escritor; convertir a WAV IEEE Float32 solo al escribir el final, 44.100 Hz, estéreo L/R. No aplicar normalización, ganancia, EQ, compresión, limitación, dither ni correcciones no autorizadas. No remuestrear, realinear ni convertir canales rutinariamente; si la ruta exige adaptación externa no autorizada, abstenerse. Fallar ante no finitos o fuera de representabilidad Float32, sin recortar picos ni cambiar escala.

**Plan de bloques propuesto.** Hacer explícitos el índice inicial absoluto, número de frames, orden de canales, los buffers vivos, estado continuo y final de flujo. La resta autorizada consume exactamente el soporte acreditado, sin truncamiento tácito, relleno ni desplazamientos inferidos. Usar buffers reutilizables después del último consumidor. Una futura estrategia espectral autorizada especificará rejilla, ventanas, memoria nativa, bordes, solapamiento, cola y reconstrucción; no comparte por defecto bloques de un método temporal. Un método sin contrato de continuidad no admite render.

**Recursos.** Para un buffer estéreo FLOAT64 de B frames, contabilizar `B × 2 × 8 bytes` (DC §6.5). Sumar buffers simultáneos, estado del decodificador y escritor, ventana/solapamiento, scratch nativo, FFT cuando proceda y coste del proceso; reservar espacio para temporales y para publicar sin sobrescribir. Limitar B y concurrencia al presupuesto aprobado; ningún tamaño o tolerancia se fija aquí. Reutilizar referencia al Mix y PRE, no duplicar la señal completa en RAM. Preferir secuencia de ramas cuando reduzca memoria; concurrencia solo si el presupuesto agregado incluye los picos simultáneos y la presión de disco. Si no cabe, reevaluar el plan con bloques/orden admitidos, o no habilitarlo. No reducir precisión ni cortar señal.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:dfae4ab615171207ec052a3ce5d9bd9b7a317741cb99482d6a2d2acb7cc4bdeb -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f1b16a0d93f358d0af2cd29ce0566f4197f926380c07fd1090cb238c765f4dae -->

**Protocolo de entrega propuesto.**

1. Fijar la guía de la rama, grafo, hashes, soporte, alcance autorizado, reserva y destino. Confirmar identidad de entrada mediante §4.1 y que la decisión y evidencias siguen aplicando antes de escribir.
2. Escribir en un staging privado identificado por ejecución y rama, separado de finales y de entradas de solo lectura. Registrar propiedad de los temporales; no seguir referencias fuera del ámbito gestionado. Mantener espacio reservado; un fallo conserva el estado y no crea una entrega.
3. Cerrar completamente y verificar subtipo, tasa, orden L/R, número de frames previsto, integridad y hash del resultado candidato. Registrar método y resultado y confirmar que la autorización y decisión correspondan al artefacto verificado. Antes de publicar, comparar los hashes de las entradas según §4.1; ante una diferencia detectada, bloquear el resultado y registrar el fallo sin publicar parciales. El propietario puede escuchar el candidato autorizado; registrar su aprobación expresa y el hash exacto escuchado por rama. La aprobación aún no acredita una entrega cuyo hash no se haya comparado.
4. Publicar sin sobrescritura el WAV completo con su recibo vinculado al hash. Calcular el hash del archivo efectivamente entregado y compararlo con el registrado en la escucha: solo si coinciden y consta la aprobación expresa del propietario para esa rama, la aprobación auditiva es válida. Si no coinciden, falta la aprobación o el archivo cambia, registrar aprobación pendiente o invalidada y solicitar nueva escucha; nunca atribuir automáticamente la aceptación anterior. La entrega y la aprobación auditiva son estados distintos. La visibilidad de un archivo suelto no acredita congelación. La propuesta de DT06 usa staging y destino en el mismo volumen para publicación atómica del conjunto verificado, previa confirmación de la semántica sin reemplazo y durabilidad. Ante colisión no reemplazar; ante interrupción reconciliar identidad, estado y recibo, y solo reconocer una publicación íntegra y coincidente. No reparar un WAV final.
5. Congelar la referencia publicada y preservar la entrega anterior. Nunca se reescribe una entrega congelada. Antes de cualquier limpieza, comprobar manifiesto, autorización y propiedad de temporales; excluir entradas y finales. Un fallo no habilita limpieza automática. Retención pendiente (DT06).

<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->

**S05.** Solo después de verificar ambas entregas congeladas, consultar S06 para la operación del residual de EF §11 usando los dos hashes finales y el Mix. Si procede, calcular y registrar el diagnóstico por separado, en lectura; si no, registrar causa de no computabilidad. El residual no habilita ni invalida una decisión, no fija pesos, no se reinyecta y no fuerza compatibilidad ni suma al Mix.

## 9. Secuencia futura y tramos de implementación

1. El propietario selecciona y audita personalmente los archivos. Registrar sus identidades y comprobar hashes como en §4.1; preparar catálogo y planes independientes sin transformar entradas.
2. Por rama evaluar la base (RR para SDV, Karaoke para SDI) y sus soportes pertinentes. Registrar procedencia, evidencia y compatibilidad S06 existente. Ante incompatibilidad concreta, detener la operación e informar.
3. Diseñar y someter a aprobación el método específico para construir G_I y G_V. Solo después de su autorización y con evidencia aplicable se podrá construir cada guía. Mientras falte, registrar bloqueo; S01 es referencia para evaluación, no entrega final sustitutiva.
4. Con guía y resta autorizadas, generar la candidata correspondiente, verificarla y permitir la escucha del propietario. Entregar sin sobrescribir y vincular la aprobación auditiva al hash exacto del archivo efectivamente entregado; si cambia, pedir nueva aprobación.
5. Con ambos finales congelados, evaluar S05 como diagnóstico. Aplicar retención y limpieza solo con autorización.

**Etapas posteriores:** primero contratos de identidad, registros y evaluación de las bases; después diseño y aprobación de la solución de construcción de ambas guías; finalmente, bajo autorización separada, las actividades de implementación, validación y entrega. La identificación como primer tramo de una ruta individual no autoriza sustituir el objetivo obligatorio de las guías maestras.

## 10. Estrategia de validación futura

Los siguientes casos son criterios para una etapa posterior y requieren su autorización. No reabren alineación, fase o carga cerradas ni reauditan el álgebra. Los artefactos sintéticos acreditarán mecanismos técnicos, no calidad perceptual.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:2e316b78258d536b2f2168e20f7e9a28dd73d127420120b24e2f72f8303de9fc -->

| Capa | Caso futuro | Evidencia de aceptación |
|---|---|---|
| Identidad y contratos | Cambiar contenido, modo o revisión; simular permisos ausentes, archivos seleccionados y copias privadas modificadas | Comparar hashes según §4.1; bloquear ante cambio detectado, sin publicar parcial. La verificación de identidad no reabre campañas cerradas. |
| Independencia de ramas | Inyectar fallo local o ausencia de base en una rama y repetir la decisión de la otra con entradas propias iguales | La otra conserva su decisión, evidencia y entrega independiente. S05 informa ausencia cuando corresponde. |
| S06 y MATA | Evidencia de otro hash, región u operación, M2 sin verificación y M4 `COMPARABLE` sin S06 | Estado nativo preservado, sin nueva medición ni camino de render. Registro sintético separado de la evidencia real. |
| Selección y retorno | Falta de soporte, guía no construida o método sin aprobar | Registrar referencia individual, revisión o abstención; no publicar una individual como sustituto automático de la guía. Sin selección por métrica. |
| Bloques y recursos | Comparar ejecución sintética única y por bloques en distintos bordes, incluir último bloque incompleto y fallos de reserva | Orden, longitud, continuidad y precisión conforme al criterio numérico por aprobar (DT05); reportar picos RSS, nativos y espacio temporal. |
| Cierre y escucha | Inyectar no finitos, fuera de rango, fallo de disco, interrupción de cierre, colisión y discrepancia entre hash escuchado y entregado | Sin recorte, parcial como final, sobrescritura ni limpieza automática. Verificar formato, frames, hash, recibo y recuperación; aprobación auditiva válida solo para hash coincidente, cambio exige nueva aprobación del propietario. |
| Residual y permisos | Final faltante o ámbito S06 no cubierto; intentar suministrar final al consenso | Residual no computable o diagnóstico aislado; ninguna mutación o retroalimentación. |
| Revisión de dependencias | Inspeccionar dependencias directas/transitivas, artefactos y fronteras entre módulos | Ausencia de Librosa y de componentes, configuración y resultados RR-MK. Aceptación técnica separada de la eventual escucha del propietario. |

<!-- /coderabbit-ai-generated:v1 -->

## 11. Decisiones que requieren aprobación y alternativas

Las propuestas siguientes concretan puntos de implementación. La construcción de las dos guías es una decisión del propietario; no está pendiente su obligatoriedad. Si falta un método o soporte aprobado, se detiene la operación de la guía afectada. No se reabre P01.

| ID | Decisión por aprobar | Propuesta y alternativa | Dependencia / limitación |
|---|---|---|---|
| DT01 | Esquema persistido, identificadores, revisiones y registro de autorizaciones | Proponer manifiestos versionados por ejecución y registros referenciados; alternativa: almacenamiento transaccional con exportación equivalente. | Acordar esquema de serialización, semántica de integridad y fuente de permisos; §3 es el contrato lógico, no un formato físico aprobado. |
| DT02 | Inventario efectivo de catálogo y complementos por rama, variante, modo y propósito | Registrar entradas seleccionadas por el propietario con procedencia y evidencia pertinentes; son necesarios soportes para proyectar cada guía. | EF P02–P03. Si los soportes no están listos, bloquear la guía afectada. No se confirma disponibilidad ni cuota de MVSEP. |
| DT03 | Políticas de selección, criterios de daño y protocolo de escucha | Las guías son obligatorias; la aprobación auditiva por rama exige hash escuchado idéntico al entregado y nueva escucha ante cambio. | EF P04, P06, P08. Pendientes criterios perceptuales y autorización separada de cálculo y entrega; no se vuelve a decidir la regla de hash ya aprobada. |
| DT04 | Integración MATA, aceptación de evidencia previa y huecos de cobertura | Adaptador de registros de solo lectura; alternativa: importar un expediente permitido con el mismo contrato. | EF P05 y §9. Falta especificar transporte, esquema fuente y revisiones disponibles; no hay base para dar M2 por operativo. |
| DT05 | Backend de lectura/escritura, precisión y recursos | Preferir lectura por bloques secuencial, con presupuesto y continuidad explícitos; concurrencia solo con reserva agregada justificada. | EF P09. Aprobar subtipos admitidos, dependencias sin Librosa, límites, bloques y criterio de comparación numérica; medir solo en fase autorizada. |
| DT06 | Staging, publicación, durabilidad, recuperación y retención | Proponer publicación atómica sin sobrescritura del conjunto verificado; alternativa: repositorio inmutable con publicación transaccional del puntero de entrega. | Verificar garantías del destino y acordar inventario y autorización de limpieza. Ninguna alternativa admite un final parcial. |
| DT07 | Solución de construcción de G_I/G_V y habilitación individual de métodos | Diseñar y aprobar por separado el mecanismo de cada guía; S03, S07 y S08-A permanecen deshabilitados hasta su aprobación, y los diferidos fuera de la ruta invocable. | No está pendiente construir las guías, sino cómo hacerlo. Faltan fórmula, parámetros, soportes, evidencia, presupuesto y escucha. |
| DT08 | Autorizaciones de tramos y alcance de verificación posterior | Autorizar por separado implementación, validación técnica, ejecuciones y aceptación sonora. | §10 es un plan. Esta entrega no habilita ninguna de esas actividades. |

## 12. Trazabilidad y cierre

| Herencia | Ubicación técnica |
|---|---|
| EF C01–C05, §§4–6 / DC §§3–4 / MC §§1, 7 y 9 / instrucción posterior del propietario §§3–5 | §§1–5: Mix, ramas, guías obligatorias, selección de archivos y diferencia autorizada frente a EF |
| EF C06–C07, §§3, 7–9 / DC §§4.3, 5–6.2 | §§3–7: evidencia, S06, decisión, abstención y métodos |
| EF C08, §§10–12 / DC §§6.3–6.5 / MC §6 | §§7–10: render, cierre, recursos, diagnóstico y validación futura |
| EF §13 / DC §§10–11 / MC §§3, 8 y 11 | §11: resolución pendiente y autorización |

**Historial de esta actualización:** se incorporan S01 de aprobación auditiva por hash y S02 de identidad de entradas, el contrato obligatorio de guías maestras y la responsabilidad del propietario sobre selección y auditoría. Se identifica la diferencia con EF y quedan pendientes el método de guía y la alineación formal de EF. **Entrega documental:** no hubo implementación, ejecución de motores, uso de MVSEP, pruebas con señales ni procesamiento de canciones o audio. La auditoría funcional y algebraica aprobada queda como antecedente, sin repetición.


<!-- /coderabbit-ai-generated:v1 -->

<!-- /coderabbit-ai-generated:v1 -->
