# Protocolo permanente de desarrollo y revisión independiente

Estas instrucciones se aplican a cualquier agente que trabaje en este repositorio.

## Alcance
- Para nuevas funcionalidades, correcciones no triviales, refactorizaciones y cambios con impacto funcional, de seguridad o de datos, sigue el ciclo completo descrito abajo.
- Para cambios exclusivamente tipográficos o documentales de bajo riesgo basta una revisión del diff y las comprobaciones pertinentes. No uses esta excepción para eludir auditorías de cambios funcionales.
- Si el usuario limita el trabajo a una auditoría, no modifiques código sin su autorización.

## Ciclo obligatorio
1. **Desarrollo:** comprende los requisitos y las instrucciones del proyecto, identifica riesgos y criterios de aceptación, implementa el cambio mínimo completo, añade o actualiza las pruebas pertinentes y conserva cambios ajenos.
2. **Primera auditoría independiente:** antes de dar el trabajo por terminado, delega explícitamente una revisión en al menos un subagente distinto del implementador, con contexto independiente cuando la plataforma lo permita. Proporciona requisitos, diff y acceso al código y pruebas, pero evita sesgarlo con las conclusiones del implementador. El auditor no debe editar código. Pídele hallazgos accionables con gravedad, archivo/línea, evidencia y condiciones para reproducirlos. Debe buscar defectos funcionales, regresiones, seguridad y privacidad, pérdida/duplicación de datos, concurrencia, errores de red, reinicios, casos límite y manejo de excepciones, según corresponda.
3. **Corrección:** verifica cada hallazgo, corrige los confirmados que correspondan al alcance y añade pruebas de regresión cuando sea posible. Registra con justificación cualquier hallazgo descartado o pendiente.
4. **Segunda revisión independiente:** solicita a un subagente auditor (preferentemente otro subagente con contexto nuevo) revisar el diff final, comprobar que se hayan resuelto los hallazgos y buscar regresiones. Repite corrección y revisión si aparecen defectos relevantes. No des por aprobado un cambio con defectos críticos o graves confirmados sin resolver; comunica el bloqueo y las decisiones necesarias.
5. **Validación final:** ejecuta las pruebas, análisis estático, compilación y otras comprobaciones disponibles que sean pertinentes al proyecto. Comprueba el diff final, evita cambios ajenos y verifica los criterios de aceptación. No des por superada ninguna comprobación que no hayas ejecutado o cuyo resultado no puedas confirmar.

## Fiabilidad y transparencia
- Los agentes auditores deben trabajar en modo de solo lectura y devolver conclusiones al implementador. No simules una auditoría independiente mediante autorrevisión ni inventes resultados, agentes o evidencias.
- Si no hay subagentes disponibles o no se pueden ejecutar las pruebas, realiza las mejores comprobaciones posibles, pero indica explícitamente qué requisito de auditoría o validación queda pendiente: no presentes el cambio como plenamente auditado ni listo para producción.
- Para sistemas críticos, notificaciones de asistencia o dispositivos físicos, prioriza detección de fallos, recuperación y pruebas reales de extremo a extremo; una compilación correcta o un simulador no sustituyen la prueba sobre dispositivos reales.
- No despliegues, publiques, fusiones ni realices acciones externas no solicitadas. Respeta las instrucciones específicas del proyecto, permisos y seguridad de la plataforma.
- En la entrega final incluye: cambios realizados, auditorías efectuadas, hallazgos y su resolución, comandos y resultados de pruebas/compilación, limitaciones y cualquier riesgo pendiente. Distingue claramente lo verificado de lo supuesto.
