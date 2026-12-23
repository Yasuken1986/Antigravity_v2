<!-- coderabbit-ai-generated:v1 -->

# Construcción de las guías maestras G_I y G_V — propuesta técnica V1

**Proyecto:** MOTOR_MVSEP-SGM. **Estado:** propuesta para evaluación del propietario; no aprueba ni habilita un método. Fuentes rectoras: [Especificación Funcional V1, §§2–8 y 10–13](./ESPECIFICACION_FUNCIONAL_MOTOR_MVSEP_SGM_V1.md) (`aff55283533978eeec7b2f9a81733d91a19b8c2d`), [Diseño Técnico Modular V1, §§4–9 y DT07](./DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md) (`e7c548e6ffab46136bb4325c3ee2e93a89274865`) y [Consolidado V1, catálogo exploratorio](./DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md) (`03643344ed699440ad271adebac636c923d83e27`, §§7 y 12). Las identidades de las familias RR y K se toman de la especificación sin reabrir su auditoría.

## 1. Objetivos distintos y entradas comunes

| Rama | Base y guía obligatoria | Beneficio que debe demostrarse frente a la base individual S01 | Daño que obliga a rechazar |
|---|---|---|---|
| **SDV** | Instrumental RR más soportes **instrumentales** → `G_I`; `SDV = Mix Original − G_I`. | Retener voz, respiraciones, coros y colas vocales que la base instrumental podría sustraer, sin dejar una fuga instrumental inaceptable. | Pérdida de naturalidad vocal o aumento de acompañamiento residual. |
| **SDI** | Vocal Karaoke más soportes **vocales** → `G_V`; `SDI = Mix Original − G_V`. | Reducir voz residual identificada, incluso coros y colas pertinentes, sin sustraer componentes instrumentales. | Pérdida de ataques, cuerpo, colas instrumentales o imagen estéreo; voz fantasma por fase. |

**Deducción:** un error en la guía se transfiere con signo opuesto al resultado respecto de la misma resta con la guía de referencia ideal. Energía vocal incluida por error en `G_I` puede suprimir voz en SDV. Energía instrumental incluida por error en `G_V` puede suprimir instrumentos en SDI. Una guía de mayor energía no es necesariamente mejor; el desacuerdo tampoco dice cuál estimación se equivoca.

**Entradas exigidas antes de un intento autorizado:** Mix Original identificado, stems WAV seleccionados por el propietario, identidad y hash de cada archivo, semántica confirmada por variante y modo, origen en el mismo Mix, procedencia de modelo/configuración/pasada, soporte en muestras, tasa, orden L/R, escala y evidencia S06 aplicable a cada operación y a la resta final. Registrar opciones efectivas en Karaoke. Igualdad de cabeceras, de duración o de familia no acredita correspondencia, polaridad ni fase. Usar solo la evidencia existente; si falta o hay incompatibilidad, detener la operación, registrar causa y consultar al propietario. No corregir automáticamente ni reabrir campañas de alineación, fase o compatibilidad. Se mantienen las restricciones de cierre de la EF y la independencia de MOTOR_RR-MK.

### Candidatos de soporte: hipótesis, no selección de catálogo

| Candidato contemplado | Información a evaluar para `G_I` | Información a evaluar para `G_V` |
|---|---|---|
| **BS-Roformer**, incluida la variante 124 bands citada en DT | Un instrumental completo como contraste para detectar dónde RR podría contener energía vocal. | Un vocal completo como contraste para buscar coros, voz principal o colas omitidas por K; comprobar que no añada acompañamiento. |
| **Mel-Band RoFormer** | Un instrumental de la variante admisible como segunda observación de la cobertura de RR; su representación Mel es una diferencia arquitectónica, no evidencia de menor fuga. | Un vocal de la variante admisible para comparar cobertura y fugas de K. |
| **BS PolarFormer y SubRoformer** | Instrumental completo, si está identificado y disponible, para contrastar discrepancias de RR. | Vocal completo, si está identificado y disponible, para contrastar discrepancias de K. |

Los artículos de [BS-RoFormer](https://arxiv.org/abs/2309.02612) y [Mel-Band RoFormer](https://arxiv.org/abs/2310.01809) sustentan la diferencia de representación, no el rendimiento de un checkpoint servido ni su compatibilidad. PolarFormer y SubRoformer figuran como candidatos en el [Consolidado, §§7 y 12](./DISENO_CONSOLIDADO_MOTOR_MVSEP_SGM_V1.md); esta revisión no verificó su disponibilidad, cuota, nombres de salida ni cobertura efectiva en MVSEP. No contar variantes correlacionadas ni múltiples stems de la misma pasada como votos independientes. Para K, partir de una estimación vocal autorizada con alcance explícito: un stem de lead solo no equivale a vocal completo. Para RR, evitar presentar un stem con voz o coros como instrumental completo. Ninguna guía consume la otra ni sus finales.

## 2. G_I (SDV): propuesta principal de atenuación instrumental acotada, anclada en RR

**Qué combina:** un WAV instrumental RR admisible y al menos un WAV instrumental complementario admisible. Solo en zonas respaldadas donde la hipótesis sea **fuga de voz dentro de RR**, el soporte aporta una referencia de magnitud inferior; RR mantiene su papel de ancla. No extrapolar esta hipótesis a una base RR que omite instrumentos: este método no los recupera.

**Construcción candidata, aún sin parámetros aprobados.** Sea `T` una STFT común con ventana, salto, bordes e inversa definidos; `A_c = T(base RR_c)` y `B_c = T(soporte instrumental_c)` para cada canal `c`. En una celda tiempo-frecuencia, comparar las magnitudes estéreo conjuntas `a = ||A||₂`, `b = ||B||₂`. Donde `a > 0` y el ámbito de intervención esté respaldado, usar como objetivo `m = min(a,b)` y reconstruir a partir de:

`Z_I,c = A_c · [1 − λ_I · (1 − m/a)]`, con `0 ≤ λ_I ≤ 1`.

Fuera de ese ámbito o con `a = 0`, conservar `A_c`. `λ_I` representa la intervención que habría que justificar y aprobar, no un valor elegido. Conservar un factor real común L/R y aplicar síntesis inversa: el factor no aumenta la magnitud de las celdas intervenidas y conserva su relación compleja estéreo donde es positivo, antes de la reconstrucción. No presume que el soporte tenga la fase de RR, ni que la fase de RR sea correcta respecto al Mix; la resta conserva su propio requisito S06. Una STFT modificada puede ser inconsistente; la reconstrucción no garantiza preservar exactamente cada celda ni la imagen estéreo percibida. La condición de inversibilidad y bordes tiene fundamento en [ShortTimeFFT: síntesis y ventana dual](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.ShortTimeFFT.html); la referencia no prescribe librería.

**Ventaja y límite verificable:** es una intervención direccional: actúa sobre posible sustracción indebida de voz, sin sumar indiscriminadamente energía al operando instrumental. Una magnitud menor también puede deberse a instrumentación perdida, diferencia de escala o cancelación; entonces la reducción puede dejar más acompañamiento en SDV. Una intervención abrupta puede producir modulación, flanging percibido o textura musical artificial. Requerir evidencia atribuible al defecto y alcance estéreo; no equiparar `b < a` a una detección de voz. Definir continuidad y tratamiento de bordes antes de habilitar. La regla se elige globalmente por canción; los valores por celda solo parametrizan la misma operación propuesta, sin conmutar rutas, seleccionar modelos por región ni cambiar de ancla.

**Abstenerse** si no hay un soporte pertinente que aporte una corrección admisible, si el origen de la discrepancia no se distingue de instrumentación faltante, si S06 bloquea la operación o la resta, si no se pueden justificar los límites, o si la evidencia/escucha muestra deterioro de voz o fuga instrumental no aceptable. Conservar RR individual como referencia de evaluación, no entregar un resultado fuera del contrato de guía.

## 3. G_V (SDI): propuesta principal de corrección vocal compleja acotada, anclada en Karaoke

**Qué combina:** una estimación vocal K admisible y al menos un WAV vocal de soporte con cobertura pertinente al defecto. Para una voz residual identificada, incorporar parte de la diferencia del soporte respecto de K, manteniendo su información de fase en la corrección. La corrección no es una adición de un stem vocal completo a otro.

**Construcción candidata, aún sin parámetros aprobados.** En la misma rejilla de análisis e inversa dentro de esta rama, `A_c = T(base K_c)`, `B_c = T(soporte vocal_c)`, `D_c = B_c − A_c`. Allí donde exista evidencia de que la diferencia aporta voz omitida o reduce fuga instrumental de la base, considerar:

`Z_V,c = A_c + λ_V · D_c`, con `0 ≤ λ_V ≤ 1`.

En las demás celdas, `λ_V = 0`. Es una interpolación compleja condicionada, no un promedio predeterminado: `λ_V` es común a L/R, necesita una justificación de alcance, límite y continuidad, y no exige que SDV use ese mismo criterio. Sintetizar `G_V` desde `Z_V`. Si el soporte es idéntico a la base en una celda, no hay aportación; si ambas fases son opuestas e iguales sus módulos, una interpolación a mitad de camino cancela la celda. Por ello una coincidencia de magnitud o un nivel mayor no acredita una corrección vocal. Admitir la diferencia solo con evidencia S06 para fase/escala y atribución del defecto; exigir protección explícita de transitorios e imagen estéreo. Un factor común evita ajustes independientes de L/R, pero el vector mixto puede cambiar las relaciones espaciales.

**Ventaja y límite verificable:** la corrección puede recuperar una componente compleja que K no contiene, incluso cuando una fase de ancla K no es representativa de esa componente. También puede introducir fuga instrumental o cancelar una voz que estaba correctamente estimada; tras la resta se pueden oír ataques debilitados o voz residual nueva. Una segunda candidata que concuerda localmente no resuelve por sí sola la atribución, sobre todo si comparte sesgos o procede de un modelo relacionado. La regla y el soporte se eligen globalmente por canción; no se conmuta entre rutas por región.

**Abstenerse** si no hay soporte vocal completo o pertinente con contribución admisible, si la diferencia se confunde con transitorios o colas instrumentales, si la fase relativa y correspondencia requeridas no están acreditadas, si no hay límites y continuidad justificados, o si el beneficio vocal no pasa el control de preservación instrumental. Si la base está cerca de cero, el soporte solo puede rellenar ese defecto con evidencia suficiente de su correspondencia al Mix y de voz omitida; de otro modo no se completa la guía. K individual queda como referencia de evaluación.

## 4. Comparación de alternativas y disponibilidad de información

| Alternativa | Datos requeridos y viabilidad | G_I / G_V: uso, riesgo y condición de parada |
|---|---|---|
| **Magnitud con fase de ancla y corrección direccional** | WAV más STFT derivada e inversa; el factor externo se construye desde WAV, no es una máscara nativa de MVSEP. | Principal G_I según §2. Secundaria G_V solo si el defecto se puede corregir en magnitud y la fase K es pertinente; abstenerse si la voz omitida carece de fase de ancla fiable. |
| **Corrección compleja condicionada** | WAV más STFT derivada; compatibilidad y S06 para corrección compleja y resta final. | Principal G_V según §3. Secundaria G_I si domina un defecto instrumental que el método direccional no puede corregir y hay evidencia de que el soporte preserva voz; abstenerse ante incoherencia o atribución dudosa. |
| **Combinación global en el tiempo con coeficientes fijos** | WAV compatibles muestra a muestra; mezcla lineal de amplitudes, sin transformada. | Referencia comparativa o secundaria si se demuestra error suficientemente homogéneo. Con dos estimadores insesgados y errores de igual varianza, la media tiene varianza `σ²(1+ρ)/2`, siendo `ρ` su correlación; con `ρ=1` desaparece el beneficio de varianza. Sesgo, fase opuesta o varianzas dispares pueden empeorar el resultado; los WAV sin referencia no identifican por sí solos la covarianza de errores. Abstenerse sin justificación y escucha aprobadas. Un precedente de ensamble documentado es [Danna-Sep](https://arxiv.org/abs/2112.03752); no valida pesos ni transferencia a estas ramas. S03 sigue deshabilitado. |
| **Wiener/MWF externo** | Puede estimarse a partir de WAV si existen estimaciones separadas de fuentes competidoras y Mix, rejilla y modelos de varianza/covarianza adecuados; no basta con varios WAV de la misma fuente objetivo. | Referencia diferida S08-B: asigna energía del Mix bajo hipótesis estadísticas que pueden fallar en fugas y correlación espacial. No procede sin fuentes, evidencia y aprobación; no usar para forzar complementariedad entre G_I y G_V. [Open-Unmix](https://doi.org/10.21105/joss.01667) es antecedente, no una dependencia adoptada. |
| **Fusión de máscaras nativas, latentes o confianza del separador** | Requiere exportación documentada, correspondencia de rejilla, semántica de cada tensor y configuración reproducible. Estos datos no están acreditados por los WAV entregados. | No es evaluable bajo el contrato de solo WAV. Un cociente calculado externamente no recupera de forma demostrada la máscara interna; no inferirla en celdas nulas ni comparar máscaras no documentadas. S07 y S08-A no se habilitan con esta propuesta; S09 y métodos entrenados siguen diferidos. |

Para ambas propuestas principales, la STFT analiza las muestras entregadas sin remuestrear ni desplazar. El eventual protocolo debe especificar representación, tratamiento de extremos y síntesis, validar el camino sin modificación, acotar cambios y documentar los riesgos sobre el **resultado de la resta**, no solo sobre la guía aislada. La transformación matemática no acredita que dos señales estén en correspondencia. No se ensayó ningún valor de ventana, salto, umbral, peso o tolerancia.

## 5. Recomendación y decisiones del propietario

**Prioridad para evaluación futura:** G_I por reducción instrumental acotada con ancla RR cuando se demuestre fuga vocal en esa base; G_V por diferencia compleja acotada desde K cuando se demuestre voz omitida y una corrección compatible. Evaluar cada una contra su propia referencia individual, en condiciones comparables y con protocolos separados: voz preservada y fuga instrumental para SDV; voz residual y preservación instrumental para SDI. Si falla una propuesta, evaluar una secundaria solo con autorización y si resuelve la causa; una rama que se abstiene no bloquea la otra.

**Decisiones pendientes de aprobación:**

1. Defecto y criterio perceptual de aceptación en cada rama, modelos/checkpoints, stems, modos y origen admisibles.
2. Método por guía y clasificación de habilitación en el diseño (DT07); alcances y parámetros de intervención, regla global, límites, continuidad, tratamiento de bordes y requisitos S06. No se eligen valores ni se habilita S03, S07 o S08-A en este documento.
3. Protocolo y orden de evidencias para comparación, retorno a revisión y aceptación por escucha del propietario conforme al registro de hash de final del diseño técnico. Si faltan método, soporte o evidencia, registrar revisión o abstención por rama. Una guía idéntica por falta de aportación no satisface por sí sola el contrato obligatorio.
4. Autorización separada para implementar y validar, y cualquier acceso futuro a audio. La EF sigue rigiendo la precisión, el formato y el cierre sin sobrescritura.

**Verificación de esta entrega:** contraste documental con EF, Diseño Técnico y Consolidado, y fuentes sobre representación y precedentes citadas arriba. No se verificó desempeño acústico ni disponibilidad de datos internos, no se reabrió la auditoría algebraica, no se añadió código, no se ejecutaron motores o MVSEP y no se procesó ni escuchó audio.
