<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:19638b906c854b0162e1e8b7acb90a19d2ab493a24ad3d13352f4bfcb21bd588 -->

# Diseño técnico modular de MOTOR_MVSEP-SGM — V1

**Estado:** propuesta técnica documental para auditoría de Cris y aprobación del propietario. Su publicación no autoriza implementación, ejecución, pruebas, acceso a MVSEP ni tratamiento de audio.

## 1. Fuentes y alcance

- **EF:** [Especificación funcional V1 aprobada](https://github.com/Yasuken1986/Antigravity_v2/blob/a07f17184d6b797534c73203e776cb2ef874b653/public/investigaciones/ESPECIFICACION_FUNCIONAL_MOTOR_MVSEP_SGM_V1.md), commit `a07f17184d6b797534c73203e776cb2ef874b653`.
- **DC:** [Diseño consolidado V1](https://github.com/Yasuken1986/Antigravity_v2/blob/03643344ed699440ad271adebac636c923d83e27/public/investigaciones/DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md), especialmente §§3–6, 10–11. El texto rector y EF permanecen intactos.
- **MC:** Maestro de Continuidad v3.0, adjunto de 21-12-2026, SHA-256 `a36c8132e54b2a0b1d7d113528db2700a2369293a44f17a82314b8c8991bfb07`, §§0–3, 5–9 y 11. La instrucción expresa vigente del propietario delimita este encargo.

**Heredado:** EF C01–C08 y sus estados, compuertas, límites y prioridades. P01 está cerrado en lo documental; no se repite su auditoría algebraica. **Propuesta técnica:** los nombres de módulos, interfaces, registros y mecanismos de persistencia de este diseño. **Pendiente:** todo valor, aprobación o acreditación no dado por EF. §11 identifica las decisiones por propietario. Los casos de §10 son criterios de validación futura, no resultados.

El diseño usa una única identidad inmutable del Mix y dos motores independientes. SDV produce voz a partir de una estimación instrumental; SDI produce instrumental a partir de una estimación vocal. Los dos usan la resta aprobada de EF C01 y las recetas de EF §5.3. RR es la base de SDV y Karaoke la de SDI. MOTOR_RR-MK permanece congelado y fuera del grafo de dependencias: no se importan ni se portan sus algoritmos, fórmulas, interfaces, código, dependencias, configuraciones o resultados. Librosa queda excluida directa y transitivamente.

## 2. Módulos y dependencias propuestas

```mermaid
flowchart TD
    IN["Mix y entradas declaradas"] --> ING["Identidad, manifiesto y catálogo"]
    ING --> CO["Coordinador y plan de recursos"]
    CO --> V["Motor SDV: constructor, evaluador y selector propios"]
    CO --> I["Motor SDI: constructor, evaluador y selector propios"]
    E["Registros MATA y evidencia aprobada, de solo lectura"] --> V
    E --> I
    V --> VV["Render y cierre SDV"]
    I --> II["Render y cierre SDI"]
    VV --> R["Diagnóstico S05, solo con los dos finales congelados"]
    II --> R
```

| Módulo | Entrada → salida | Responsabilidad y límite |
|---|---|---|
| Identidad y manifiesto | Mix y artefactos declarados → referencias identificadas o rechazadas | Inspección de identidad, formato, hash y metadatos declarados. Puede entregar un Mix común aunque falte un stem de una rama. No corrige señales ni concede admisibilidad. |
| Catálogo | Manifiesto, declaraciones de pasadas y autorizaciones → instantánea de variantes y recetas | Registra disponibilidad, base o complemento, semántica, opciones y límites. Una pasada puede servir a ambas ramas; se registra una vez. No solicita trabajos a MVSEP ni presupone salidas por nombre. |
| Coordinador y planificador | Mix identificado, instantánea, políticas y presupuesto → dos planes independientes | Asigna recursos y coordina cancelación, registro y consolidación. No ejecuta selectores ni decide qué salida suena mejor. |
| Constructor SDV / SDI | Plan de su rama y catálogo → candidatos tipados, operaciones y expediente por ruta | Cada constructor conoce solo las recetas EF para su objetivo. Construye el grafo y solicita S06 para cada operación exacta. |
| Compuerta S06 | Operación y evidencia guardada admitida → estado y referencias aplicables | Verifica alcance y procedencia. No suplanta a MATA ni mide de nuevo para cubrir una ausencia. |
| Adaptador MATA y almacén de evidencia | Solicitudes con referencias inmutables → observaciones existentes o ausencia documentada | Selecciona registros por identidad y alcance; preserva estados nativos. La integración es conceptual; el contrato de transporte sigue pendiente. |
| Evaluador y selector SDV / SDI | Candidatos, S06 y expediente → evaluaciones y decisión propia | Evaluadores con criterios distintos; selectores con sus propias reglas, autorizaciones y respaldo. Registran alternativas y motivos. |
| Consenso por rama | Solicitud con respaldo individual → propuesta intermedia o rechazo | Interfaz común con instancias aisladas; métodos habilitados individualmente. No acepta finales congelados ni cambia decisiones de la otra rama. |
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
| **Escucha / evaluación / decisión** | Escucha: revisor, pasajes, candidatos de salida y hashes, referencias, hallazgos y aceptación explícita por ámbito. Evaluación: candidato, S06, evidencia técnica, observaciones no comparables, riesgos, requisitos cubiertos/faltantes; escucha como registro separado. Decisión: rama, estado EF, candidato y respaldo cuando procedan, revisiones de política, evaluaciones, opciones descartadas, motivo, revisión pendiente y autorización pertinente. |
| **Autorización / entrega / residual** | Autorización verificable: emisor, acto permitido, ámbito e identidades/revisiones cubiertas. Entrega: ID de decisión, plan autorizado, Mix, hashes de entrada, identidad final, formato y método de verificación, estado, ámbito de publicación. S05: IDs/hashes del Mix y ambos finales, operación y evidencia admisible o motivo de no computabilidad; registro separado de las entregas. |

**Flujo de interfaces:** Identidad devuelve un manifiesto fijado; Planificación devuelve un plan por rama o el impedimento; Construcción devuelve rutas y las decisiones S06; Evaluación devuelve expedientes por candidato; Selección devuelve decisión sin llamar al escritor; Consenso devuelve una propuesta tratada como candidata y un retorno; Render solo recibe un plan y una autorización aplicables; Cierre devuelve recibo de entrega congelada o fallo. Toda invalidación remite al registro previo, sin reasignar identidades ni cambiar un resultado anterior.

**Configuración propuesta:** separar perfil de ejecución (entrada, entorno y permisos), instantánea del catálogo, perfil de cada rama (base, complementos admitidos, reglas y versiones, habilitación y ámbito por método, requisitos de escucha y retorno), y perfil de recursos (límites aprobados de RAM, disco y concurrencia; estrategia de bloques y staging). Guardar referencias exactas de las configuraciones resueltas en el manifiesto. Falta o ambigüedad de política nunca habilita una regla; desconocer un límite no equivale a recursos ilimitados. Los valores de tolerancia, pesos y activaciones pendientes no tienen valores implícitos.

**Registros propuestos:** historial por ejecución con entradas de identidad, operación, evidencia, transición, error y decisión, y un índice de las revisiones vigentes. Cada transición registra entidad, revisión anterior, estado anterior/nuevo, motivo, actor o módulo y entradas que la justifican. Mantener distinguibles declaraciones, mediciones, inferencias y aceptación. Una selección se puede explicar por ID sin leer WAV ni recalcular una medición.

## 4. Coordinación, procedencia y MATA

1. Resolver la identidad del Mix preparado (WAV o FLAC, 44.100 Hz, estéreo L/R) usando referencia inmutable, hash y metadatos. El formato de los stems MVSEP es WAV con la tasa y canales indicados, profundidad según subtipo. Un cambio de bytes, revisión, semántica o procedencia invalida el uso de evidencia dependiente; un cambio de ubicación con identidad confirmada no acredita una señal nueva.
2. Vincular cada pasada y catálogo con el Mix declarado y los archivos identificados, preservar procedencia y disponibilidad por variante. Aplicar alcance de permisos por rama y operación. Reusar la referencia a una pasada entre ramas no permite construir internamente con padres de pasadas diferentes.
3. Construir dos planes con el mismo ID/hash de Mix y su propio perfil, candidatos y presupuesto. La admisión de una estimación requiere semántica confirmada, padres completos y procedencia aplicable. Comparar entre familias solo estimaciones completas del mismo componente, con soporte y evidencia pertinentes; no equiparar stems por etiqueta.
4. Solicitar evidencia guardada por operación, con padres, signos, orden, soporte, alcance y referencias exactas a la correspondencia con el Mix. Revisar S06 para cada suma, resta o fusión y para la resta final. Una sustitución de padre, orden, operación, modo o revisión de evidencia invalida las autorizaciones de cálculo que dependían de ella. Misma pasada o encabezados iguales no acreditan S06.
5. Reutilizar PRE compatible del Mix, M1 para lecturas/cobertura, M2 para el estado de correspondencia disponible, M3 para observaciones y límites, M4 para comparaciones permitidas y M5 para consolidación. Exigir hash, parámetros, región, escala, revisión y origen compatibles con la solicitud. Recoger `NO_COMPARABLE`, `ABSTAINED`, `FAILED` y `synthetic_outcome` por separado. M2 no emite `VERIFIED` operativo; `COMPARABLE` describe un contraste y no concede S06 ni decisión. Consolidar con M5 no amplía alcance ni inicia mediciones.
6. Si una prueba cerrada no cubre una nueva operación, registrar el hueco y aplicar respaldo, revisión o abstención según EF. Solo un fallo concreto, verificable y material permite elevar al propietario una solicitud para reconsiderar esa verificación, con impacto documentado. No se reabre automáticamente.

## 5. Motores de rama y selección adaptativa

| Paso | Motor SDV | Motor SDI |
|---|---|---|
| Entrada central y base | Mix, candidatas instrumentales RR de EF §5.3 y evidencia propia | Mix, candidatas vocales K de EF §5.3 y evidencia propia |
| Construcción y controles propios | Verificar significado de estimación instrumental; no tomar una salida con backings como instrumental equivalente. K u otro complemento se considera para atender un problema documentado y dentro de un ámbito autorizado. | Verificar cobertura vocal; separar fugas y posible inclusión de colas instrumentales. RR u otro complemento requiere motivo documentado; la derivación positiva de RR exige convención acreditada según EF. |
| Evaluador | Expone riesgo de restar voz, reverb vocal o colas y de dejar instrumental; registra riesgo para identidad, dinámica y espacio. | Expone voz incompleta o duplicada, fuga vocal y pérdida de cuerpo, ataques, colas o estéreo instrumental. |
| Selector | Parte de RR admisible y aprobada. Conserva el respaldo ante alternativa sin beneficio acreditado o con daño no resuelto. | Parte de K admisible y aprobada. Conserva el respaldo ante beneficio incierto o riesgo para la instrumental. |
| Plan de salida | Una estimación instrumental autorizada y la resta aprobada por EF C01 dan una candidata vocal para render SDV. | Una estimación vocal autorizada y la resta aprobada por EF C01 dan una candidata instrumental para render SDI. |

Ambos evaluadores entregan un inventario de requisitos satisfechos, faltantes o contradictorios, por candidato, con referencias. Cobertura no significa probabilidad de calidad. Un registro de escucha nunca acredita compatibilidad técnica; una admisibilidad técnica no suple la escucha del usuario. Las regiones sirven para cobertura y escucha; la decisión es global por canción (S11 nivel 1).

**Orden de selección propuesto:** excluir rutas no admisibles o fuera de autorización; evaluar primero la familia base de la rama; fijar una individual o respaldo admisible y aprobado; considerar alternativas justificadas por regla versionada dentro de su cobertura; pedir revisión si falta evidencia recuperable o autorización y no existe respaldo aplicable; abstenerse si no hay elección admisible y autorizada. No resolver empates con un orden inventado, un benchmark, una puntuación única ni cantidad de votos. Si hay varias bases admisibles sin una política autorizada para resolverlas, registrar alternativas para revisión. DCS recomienda una candidata y DES propone un subconjunto bajo S02 aprobado; ninguno fusiona. R1–R7 siguen como hipótesis.

**Render de evaluación y cierre:** los candidatos de escucha, cuando existan y estén autorizados, son artefactos distintos de operandos y finales. Si falta escuchar un resultado, una autorización separada puede permitir generar una salida candidata en staging sin publicarla como final. La aprobación sonora se vincula al resultado escuchado y su hash; cambios de contenido, parámetros o alcance requieren nueva decisión pertinente. Autorizar evaluación no autoriza publicar un final; la aprobación de una ruta no autoriza por sí sola abrir un escritor. El procedimiento de escucha y su autoridad se especifican en DT03.

## 6. Consenso: contrato y habilitación

**Solicitud propuesta:** rama, componente, defecto objetivo, IDs/hashes de padres, compatibilidad de representación y soporte, evidencia por operación, propuesta matemática y versión, política específica por rama, recursos, riesgo y retorno a una individual válida. **Respuesta:** `CONSENSO_PROPUESTO` con grafo, referencias, cobertura, límites y respaldo, o rechazo motivado. Rechazar si no se cumple alguno de los requisitos; la selección posterior vuelve a la individual autorizada o registra revisión/abstención. Una propuesta no activa cálculo ni publica. La eventual estimación se somete a S06, evidencia y autorizaciones de su propia resta final.

| Grupo | Punto de integración | Condición de habilitación o límite (EF §8) |
|---|---|---|
| S01 | Referencia y respaldo del selector | Activo en diseño para la familia base admisible y aprobada. |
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
| Decisión | `EN_EVALUACION` → `RUTA_INDIVIDUAL` o `RESPALDO_BASE` justificadas; `CONSENSO_PROPUESTO` requiere otra decisión autorizada tras controles y escucha | `REQUIERE_REVISION` por una carencia recuperable; `ABSTENCION` sin elección admisible y autorizada; `FALLO` por error operativo concreto. |
| Entrega | `NO_INICIADA` → `EN_STAGING` → `VERIFICADA` → `CONGELADA` con autorización, cierre íntegro y publicación completa | `FALLO` ante lectura, cálculo, recursos, verificación o publicación fallida. No se publica un parcial ni se habilita limpieza. |
| Residual | `NO_EVALUADO` → `DIAGNOSTICO` con ambos finales congelados y operación admisible | `NO_COMPUTABLE` si falta final, evidencia admisible o recursos/permiso necesarios; registrar motivo. No invalida entregas. |

**Política de fallo propuesta:** anotar etapa, rama, entidad, expectativa, observación, impacto y condición para un nuevo intento. Ejemplos: un cambio de hash obliga a reevaluar; falta de evidencia no desencadena retry; recursos insuficientes detectados al planificar impiden habilitar el plan; un agotamiento durante entrega se registra como fallo del intento. Reintentar solo con causa atendida, autorización vigente y revisión de las dependencias afectadas. Mantener la evidencia y la entrega anterior. Una ruta técnicamente rechazada puede coexistir con una rama que avanza usando un respaldo.

## 8. Render, recursos y cierre

**Cálculo heredado.** Mantener `FLOAT64` desde la decodificación según subtipo hasta el escritor; convertir a WAV IEEE Float32 solo al escribir el final, 44.100 Hz, estéreo L/R. No aplicar normalización, ganancia, EQ, compresión, limitación, dither ni correcciones no autorizadas. No remuestrear, realinear ni convertir canales rutinariamente; si la ruta exige adaptación externa no autorizada, abstenerse. Fallar ante no finitos o fuera de representabilidad Float32, sin recortar picos ni cambiar escala.

**Plan de bloques propuesto.** Hacer explícitos el índice inicial absoluto, número de frames, orden de canales, los buffers vivos, estado continuo y final de flujo. La resta autorizada consume exactamente el soporte acreditado, sin truncamiento tácito, relleno ni desplazamientos inferidos. Usar buffers reutilizables después del último consumidor. Una futura estrategia espectral autorizada especificará rejilla, ventanas, memoria nativa, bordes, solapamiento, cola y reconstrucción; no comparte por defecto bloques de un método temporal. Un método sin contrato de continuidad no admite render.

**Recursos.** Para un buffer estéreo FLOAT64 de B frames, contabilizar `B × 2 × 8 bytes` (DC §6.5). Sumar buffers simultáneos, estado del decodificador y escritor, ventana/solapamiento, scratch nativo, FFT cuando proceda y coste del proceso; reservar espacio para temporales y para publicar sin sobrescribir. Limitar B y concurrencia al presupuesto aprobado; ningún tamaño o tolerancia se fija aquí. Reutilizar referencia al Mix y PRE, no duplicar la señal completa en RAM. Preferir secuencia de ramas cuando reduzca memoria; concurrencia solo si el presupuesto agregado incluye los picos simultáneos y la presión de disco. Si no cabe, reevaluar el plan con bloques/orden admitidos, o no habilitarlo. No reducir precisión ni cortar señal.

**Protocolo de entrega propuesto.**

1. Fijar el grafo, hashes, soporte, alcance autorizado, reserva y destino. Validar que la decisión y evidencias siguen aplicando antes de escribir.
2. Escribir en un staging privado identificado por ejecución y rama, separado de finales y de entradas de solo lectura. Registrar propiedad de los temporales; no seguir referencias fuera del ámbito gestionado. Mantener espacio reservado; un fallo conserva el estado y no crea una entrega.
3. Cerrar completamente y verificar subtipo, tasa, orden L/R, número de frames previsto, integridad y hash del resultado candidato. Registrar método y resultado. Confirmar que los datos de la autorización y de la decisión corresponden al artefacto verificado.
4. Publicar mediante una operación sin sobrescritura que exponga juntos el WAV completo y su recibo o puntero de entrega vinculado al hash. La visibilidad de un archivo suelto no acredita congelación. Propuesta física: staging y destino en el mismo volumen con publicación atómica de un conjunto validado; confirmar semántica sin reemplazo y durabilidad del almacenamiento elegido en DT06. Una colisión no autoriza reemplazar. Si se interrumpe el cierre, reconciliar usando identidad, estado y recibo; solo reconocer una publicación previa íntegra y coincidente. No reparar un WAV final.
5. Congelar la referencia publicada y preservar la entrega anterior. Antes de cualquier limpieza, comprobar manifiesto, autorización y pertenencia de los temporales a la ejecución; excluir entradas y finales. En fallo, no habilitar limpieza como efecto automático. Política de retención y recuperación pendiente (DT06).

**S05.** Solo después de verificar ambas entregas congeladas, consultar S06 para la operación del residual de EF §11 usando los dos hashes finales y el Mix. Si procede, calcular y registrar el diagnóstico por separado, en lectura; si no, registrar causa de no computabilidad. El residual no habilita ni invalida una decisión, no fija pesos, no se reinyecta y no fuerza compatibilidad ni suma al Mix.

## 9. Secuencia futura y tramos de implementación

1. Identificar Mix y entradas y resolver catálogo, registros existentes y planes independientes.
2. Por rama: documentar candidatos y respaldo, resolver admisibilidad por operación, registrar observaciones y seleccionar una individual o proponer alternativas. Una rama puede avanzar si la otra queda en revisión.
3. Solo con autorización específica: evaluar una propuesta de consenso que tenga retorno conocido; mantener el cierre bloqueado mientras falten evidencia, escucha o aprobación.
4. Para cada elección autorizada: calcular, verificar y cerrar la entrega. Consolidar los registros disponibles sin reprocesar una rama que ya cerró.
5. Con ambos finales congelados: evaluar S05. Aplicar retención y, si se autoriza, limpieza del inventario de temporales.

**Prioridad propuesta para una futura autorización:** primero identidad, contratos, evidencia y S01 individual por rama con cierre sin sobrescritura; luego diagnóstico S05 y trazabilidad de entrega; finalmente solo métodos cuya habilitación completa esté aprobada. Es posible definir las interfaces de consenso en el primer tramo sin implementar estrategias. No se propone una dependencia de un método experimental para entregar S01.

## 10. Estrategia de validación futura

Los siguientes casos son criterios para una etapa posterior y requieren su autorización. No reabren alineación, fase o carga cerradas ni reauditan el álgebra. Los artefactos sintéticos acreditarán mecanismos técnicos, no calidad perceptual.

| Capa | Caso futuro | Evidencia de aceptación |
|---|---|---|
| Identidad y contratos | Cambiar contenido, modo o revisión; simular permisos ausentes y semántica desconocida | Nueva revisión o bloqueo trazable; ningún operando no identificado llega al escritor. |
| Independencia de ramas | Inyectar fallo local o ausencia de base en una rama y repetir la decisión de la otra con entradas propias iguales | La otra conserva su decisión, evidencia y entrega independiente. S05 informa ausencia cuando corresponde. |
| S06 y MATA | Evidencia de otro hash, región u operación, M2 sin verificación y M4 `COMPARABLE` sin S06 | Estado nativo preservado, sin nueva medición ni camino de render. Registro sintético separado de la evidencia real. |
| Selección y retorno | Alternativas sin beneficio, base autorizada/no autorizada, método deshabilitado, revisión sin datos suficientes | Estados EF y razones verificables; solo respaldo válido, revisión o abstención. Sin selección por métrica. |
| Bloques y recursos | Comparar ejecución sintética única y por bloques en distintos bordes, incluir último bloque incompleto y fallos de reserva | Orden, longitud, continuidad y precisión conforme al criterio numérico por aprobar (DT05); reportar picos RSS, nativos y espacio temporal. |
| Cierre | Inyectar no finitos, fuera de rango, fallo de disco, interrupción entre escritura y cierre y colisión de destino | Sin recorte, parcial visible como final, sobrescritura ni limpieza automática. Verificación de formato, frames, hash y recibo, y recuperación trazable. |
| Residual y permisos | Final faltante o ámbito S06 no cubierto; intentar suministrar final al consenso | Residual no computable o diagnóstico aislado; ninguna mutación o retroalimentación. |
| Revisión de dependencias | Inspeccionar dependencias directas/transitivas, artefactos y fronteras entre módulos | Ausencia de Librosa y de componentes, configuración y resultados RR-MK. Aceptación técnica separada de la eventual escucha del propietario. |

## 11. Decisiones que requieren aprobación y alternativas

Las propuestas siguientes concretan puntos de implementación. El valor o elección que falte se deja sin resolver; si afecta al camino individual, se detiene esa operación, y si solo afecta a un método opcional, se mantiene deshabilitado. No se reabre P01.

| ID | Decisión por aprobar | Propuesta y alternativa | Dependencia / limitación |
|---|---|---|---|
| DT01 | Esquema persistido, identificadores, revisiones y registro de autorizaciones | Proponer manifiestos versionados por ejecución y registros referenciados; alternativa: almacenamiento transaccional con exportación equivalente. | Acordar esquema de serialización, semántica de integridad y fuente de permisos; §3 es el contrato lógico, no un formato físico aprobado. |
| DT02 | Inventario efectivo de catálogo y complementos por rama, variante, modo y propósito | Registrar únicamente entradas con procedencia y evidencia pertinentes; limitar el primer tramo a bases autorizadas si el resto no está listo. | EF P02–P03. No implica confirmar qué stems o cuotas ofrece hoy MVSEP. |
| DT03 | Políticas de selección, criterios de daño y protocolo de escucha/aceptación | Ruta individual y respaldo acreditado con revisión humana; alternativa futura: S02 explicable, aprobado por rama. | EF P04, P06, P08. Acordar autorizaciones distintas para candidata y final y registros con referencias de escucha. |
| DT04 | Integración MATA, aceptación de evidencia previa y huecos de cobertura | Adaptador de registros de solo lectura; alternativa: importar un expediente permitido con el mismo contrato. | EF P05 y §9. Falta especificar transporte, esquema fuente y revisiones disponibles; no hay base para dar M2 por operativo. |
| DT05 | Backend de lectura/escritura, precisión y recursos | Preferir lectura por bloques secuencial, con presupuesto y continuidad explícitos; concurrencia solo con reserva agregada justificada. | EF P09. Aprobar subtipos admitidos, dependencias sin Librosa, límites, bloques y criterio de comparación numérica; medir solo en fase autorizada. |
| DT06 | Staging, publicación, durabilidad, recuperación y retención | Proponer publicación atómica sin sobrescritura del conjunto verificado; alternativa: repositorio inmutable con publicación transaccional del puntero de entrega. | Verificar garantías del destino y acordar inventario y autorización de limpieza. Ninguna alternativa admite un final parcial. |
| DT07 | Habilitación individual de S03, S07 y S08-A; evaluación de diferidos | Mantener opcionales apagados hasta aprobación del expediente por rama; conservar diferidos fuera de la ruta invocable en V1. | EF P04, P06–P07. Hacen falta método, parámetros, evidencia, presupuesto, retorno y escucha. |
| DT08 | Autorizaciones de tramos y alcance de verificación posterior | Autorizar por separado implementación, validación técnica, ejecuciones y aceptación sonora. | §10 es un plan. Esta entrega no habilita ninguna de esas actividades. |

## 12. Trazabilidad y cierre

| Herencia | Ubicación técnica |
|---|---|
| EF C01–C05, §§4–6 / DC §§3–4 / MC §§1, 7 y 9 | §§2–5: Mix común, ramas, catálogo, procedencia y límites |
| EF C06–C07, §§3, 7–9 / DC §§4.3, 5–6.2 | §§3–7: evidencia, S06, decisión, abstención y métodos |
| EF C08, §§10–12 / DC §§6.3–6.5 / MC §6 | §§7–10: render, cierre, recursos, diagnóstico y validación futura |
| EF §13 / DC §§10–11 / MC §§3, 8 y 11 | §11: resolución pendiente y autorización |

**Entrega documental:** no hubo implementación, ejecución de motores, uso de MVSEP, pruebas con señales ni procesamiento de canciones o audio. La auditoría funcional y algebraica aprobada queda como antecedente, sin repetición.


<!-- /coderabbit-ai-generated:v1 -->
