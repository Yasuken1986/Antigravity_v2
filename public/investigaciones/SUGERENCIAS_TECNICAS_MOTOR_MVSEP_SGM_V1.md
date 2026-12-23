<!-- coderabbit-ai-generated:v1 -->

# Sugerencias técnicas para MOTOR_MVSEP-SGM — revisión documental

**Para:** Cris / ChatGPT y propietario. **Estado:** propuestas pendientes de evaluación; no modifican ni aprueban la especificación ni el diseño técnico. **Alcance revisado:** diseño técnico en [commit e2bc873](https://github.com/Yasuken1986/Antigravity_v2/blob/e2bc873253d793772ca7ee9a55f9a9b9eea82b01/public/investigaciones/DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md) y [especificación funcional aprobada](https://github.com/Yasuken1986/Antigravity_v2/blob/a07f17184d6b797534c73203e776cb2ef874b653/public/investigaciones/ESPECIFICACION_FUNCIONAL_MOTOR_MVSEP_SGM_V1.md). No se revisó una implementación de MOTOR_MVSEP-SGM ni se ejecutó audio; no se afirma que exista un fallo real del motor.

## S01 — Vincular explícitamente la escucha con el archivo final

**Evidencia documental:** el diseño técnico [§5](https://github.com/Yasuken1986/Antigravity_v2/blob/e2bc873253d793772ca7ee9a55f9a9b9eea82b01/public/investigaciones/DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md#L96) vincula la aprobación sonora al resultado escuchado y su hash; el [§8](https://github.com/Yasuken1986/Antigravity_v2/blob/e2bc873253d793772ca7ee9a55f9a9b9eea82b01/public/investigaciones/DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md#L137-L143) exige verificar el candidato y su autorización antes de publicarlo. El mecanismo concreto que demuestra la continuidad entre el archivo escuchado y el que se publica no está detallado; la escucha y el cierre forman parte de las decisiones DT03 y DT06 pendientes.

**Riesgo inferido:** si en una futura implementación se escucha una candidata y se vuelve a generar o copiar la salida, podría publicarse un contenido distinto del aceptado sin que baste la identidad de la ruta o de la decisión para demostrar equivalencia. Es un escenario posible, no una incidencia observada.

**Propuesta para aprobación:** conservar referencias separadas de candidata y final, y registrar en el recibo el vínculo entre la aceptación de escucha, su alcance, el hash de la candidata escuchada y el hash verificado de la entrega. Cuando se pretenda trasladar esa aceptación a una entrega idéntica, exigir igualdad de contenido verificada y coincidencia de parámetros y alcance. Si cambian, mantener la entrega en revisión hasta que exista la aceptación pertinente. Una opción es publicar, con permiso específico y sin modificarlo, el mismo contenido verificado de staging; otra es generar la salida y demostrar su igualdad antes de atribuirle la aceptación.

**Comprobación futura propuesta:** con autorización, usar fixtures sintéticos para comprobar que una entrega diferente no hereda la aceptación y que una coincidencia de contenido no elimina los controles de autorización y cierre. La aceptación acústica sigue a cargo del usuario; un hash no evalúa calidad.

## S02 — Garantizar la identidad de las entradas durante su uso

**Evidencia documental:** el diseño técnico [§3–4](https://github.com/Yasuken1986/Antigravity_v2/blob/e2bc873253d793772ca7ee9a55f9a9b9eea82b01/public/investigaciones/DISENO_TECNICO_MODULAR_MOTOR_MVSEP_SGM_V1.md#L54-L78) exige identidad, hash y revisión de cada artefacto y señala que un cambio de bytes invalida la evidencia dependiente. El mecanismo físico de persistencia e integridad sigue pendiente en DT01 y DT06.

**Riesgo inferido:** una referencia de solo lectura para el motor no demuestra por sí sola que otro proceso no cambie o sustituya el archivo mientras se prepara o ejecuta una operación. Un hash registrado antes del uso no demuestra, por sí solo, que todos los bytes leídos posteriormente sean los identificados. No se ha observado esa situación en una implementación.

**Propuesta para aprobación:** definir cómo se fija la identidad del Mix y los operandos durante cada operación futura. Entre las opciones están una instantánea inmutable identificada o un mecanismo del almacenamiento que garantice la lectura de una versión inmutable; si no puede demostrarse la identidad aplicable, bloquear la operación y conservar la evidencia sin atribuirle resultados. Definir cómo se manejan los cambios y la recuperación sin sustituir ni modificar entradas, finales o resultados de RR-MK.

**Comprobación futura propuesta:** con autorización, simular el cambio o sustitución de una entrada entre identificación y uso y durante la lectura; verificar que no se publique una entrega atribuida a una identidad distinta. Estas comprobaciones de identidad no autorizan reabrir campañas cerradas de alineación, fase o carga.

## Límites y decisión

Ambas sugerencias precisan decisiones ya pendientes del diseño; no activan métodos, cambian la arquitectura ni solicitan modificar WAV finales. Cris puede auditarlas y el propietario decidir si incorporarlas a una etapa posterior. No se fijan dependencias, algoritmos, formatos, tolerancias o umbrales nuevos como aprobados.
